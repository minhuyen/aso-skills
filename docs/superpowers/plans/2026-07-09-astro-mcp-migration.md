# Astro MCP Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Astro as an MCP integration for keyword tracking, keeping Appeeky for everything else (app metadata, reviews, intelligence, screenshots, market data, ASC Connect), and update every doc/skill that references the old Appeeky-only keyword tooling.

**Architecture:** Two MCP integrations documented side by side under `tools/integrations/`. `tools/REGISTRY.md` gets a new Astro capability table plus an updated Skill → Tool Mapping table showing per-skill tool sources. Five SKILL.md files that name Appeeky's keyword endpoints explicitly get their keyword-research snippets rewritten to call Astro tools, following a "check tracked state, confirm before adding" workflow. README.md consolidates the integration docs into one "Data Integrations" section.

**Tech Stack:** Markdown only. No application code, no test framework — this repo is a documentation/skill-content repo. "Tests" in this plan are `grep`/`wc` verification commands run against the edited files, plus `./validate-skills.sh` as the final gate.

## Global Constraints

- Astro has no public REST API or documented MCP connection URL in this repo — do not fabricate one. `astro.md` documents MCP tool names/params only, with a placeholder note to "configure the Astro MCP server per your provider's instructions" (per user decision during brainstorming).
- Astro requires tracking apps/keywords before querying them (`add_app`, `add_keywords`). Every skill edit that could add something new to tracking must include: check what's tracked (`list_apps`/`get_app_keywords`) → tell the user what would be added → get confirmation → then add. Never auto-add silently.
- `remove_keywords` already requires listing keywords and getting explicit confirmation per its own tool description — do not add extra wrapping for it.
- Follow `AGENTS.md`'s existing file structure convention: one file per integration under `tools/integrations/`, capability matrix in `tools/REGISTRY.md`.
- Do not touch `tools/integrations/appeeky.md`, `appeeky-aso.md`, `appeeky-connect.md`, `appeeky-market.md`, or any skill/doc content unrelated to the keyword-tracking capability split (see design doc's "Out of Scope").
- SKILL.md files must keep their existing frontmatter untouched and stay under 500 lines (`validate-skills.sh` warns above that).
- Every skill file edited must keep working links/references intact — no skill should end up telling the user to call a tool name that isn't documented in `astro.md` or the trimmed `appeeky-keywords.md`.

---

### Task 1: Create `tools/integrations/astro.md`

**Files:**
- Create: `tools/integrations/astro.md`

**Interfaces:**
- Produces: the canonical tool reference for all later tasks — every Astro tool name/params cited in Tasks 3, 5–10 must match what's documented here exactly: `list_apps()`, `add_app(appStoreId, platform?, temporary?, name?)`, `add_keywords(keywords[], store, appId?, appName?, platform?)`, `get_app_keywords(appId?, appName?, store?)`, `search_rankings(keyword, store, appId?, appName?, includeHistory?, includeStatistics?, period?, daysBack?)`, `get_keyword_suggestions(store, appId?, appName?, highPopularity?)`, `extract_competitors_keywords(keyword, store)`, `search_app_store(keyword, store, appId?, platform?, limit?)`, `get_app_ratings(appId?, appName?, store?, includeHistory?)`, `manage_tag(action, name?, color?, newName?)`, `set_keyword_tag(keyword, tag, action, appId?, appName?, store?)`, `set_keyword_note(keyword, note?, appId?, appName?, store?)`, `remove_keywords(keyword?, keywords[]?, appId?, appName?, store?)`.

- [ ] **Step 1: Write `tools/integrations/astro.md`**

```markdown
# Astro — Keyword Tracking

Keyword rank tracking, suggestions, and competitor keyword discovery for tracked apps.

**Scope:** Astro is a *tracking-based* keyword tool — apps and keywords must be added to tracking before they can be queried. This is different from Appeeky, which is stateless (query anything on demand). See [appeeky.md](appeeky.md) for app metadata, reviews, download/revenue intelligence, screenshots, and market data — Astro does not cover those.

## MCP Setup

Astro is available as MCP tools only (no REST API documented here). Configure the Astro MCP server per your provider's instructions; once connected, the tools below are available directly.

## Tracked-State Workflow

Every Astro read tool (`get_app_keywords`, `search_rankings`, `get_keyword_suggestions`, `extract_competitors_keywords`) operates on **tracked** apps/keywords. Before calling a read tool for something new:

1. Call `list_apps` (or `get_app_keywords` for a specific app) to check what's already tracked.
2. If the target app or keyword isn't tracked, tell the user exactly what would be added (app name, keyword list, store) and get their confirmation.
3. Only then call `add_app` / `add_keywords`.

`remove_keywords` is destructive and already requires the assistant to list the keywords and get explicit confirmation before calling it — no extra wrapping needed.

## Tools

### List Tracked Apps

Returns all tracked applications with keyword counts and stores.

**MCP:** `list_apps()`

**Use in skills:** any skill that needs to check tracked state before adding.

### Add App

Add an app to tracking by App Store ID, or create a temporary placeholder for a pre-launch app.

**MCP:** `add_app(appStoreId, platform?, temporary?, name?)`

- `appStoreId` — numeric App Store ID (required unless `temporary: true`)
- `platform` — `iphone` (default), `ipad`, `mac`, `appletv`, `realityDevice`
- `temporary` — `true` to create a placeholder for an app not yet published
- `name` — custom name for a temporary app

**Use in skills:** any skill that tracks a new app, only after the user confirms (see Tracked-State Workflow).

### Add Keywords

Add up to 100 keywords to track for an app. Fetches ranking, popularity, and difficulty in batch.

**MCP:** `add_keywords(keywords[], store, appId?, appName?, platform?)`

- `keywords` — list of keywords to add (max 100), required
- `store` — country code (e.g. `us`, `it`, `uk`), required
- `appId` — exact App Store ID match
- `appName` — partial app name match

**Use in skills:** any skill that tracks new keywords, only after the user confirms which ones.

### Get App Keywords

All keywords currently tracked for an app.

**MCP:** `get_app_keywords(appId?, appName?, store?)`

**Use in skills:** `keyword-research`, `aso-audit`, `competitor-tracking`, `app-marketing-context`

### Search Rankings

Search keyword rankings across tracked apps, with optional historical data and statistics.

**MCP:** `search_rankings(keyword, store, appId?, appName?, includeHistory?, includeStatistics?, period?, daysBack?)`

- `includeHistory` — include historical ranking data points
- `includeStatistics` — average/min/max ranking, volatility, trend direction (requires `includeHistory`)
- `period` — `week` / `month` / `year` / `all` (overrides `daysBack`)
- `daysBack` — days of history when `period` isn't set (default 30)

**Use in skills:** `keyword-research`, `apple-search-ads`, `competitor-tracking`, `app-clips`, `android-aso`, `ua-campaign`, `in-app-events`, `seasonal-aso`, `localization`

### Get Keyword Suggestions

AI-powered keyword suggestions for an app, with popularity, difficulty, and app count.

**MCP:** `get_keyword_suggestions(store, appId?, appName?, highPopularity?)`

**Use in skills:** `keyword-research`, `localization`, `seasonal-aso`, `in-app-events`, `android-aso`, `apple-search-ads`, `app-launch`

### Extract Competitor Keywords

Keyword ideas mined from competitor apps ranking for an already-tracked keyword — generates word combinations, fetches popularity, returns keywords with popularity > 5 sorted by score.

**MCP:** `extract_competitors_keywords(keyword, store)`

Note: `keyword` must already be tracked (add it with `add_keywords` first if needed).

**Use in skills:** `keyword-research`, `competitor-analysis`

### Search App Store

Search the App Store by keyword or app name; optionally pass your own app ID to see its ranking position for that term.

**MCP:** `search_app_store(keyword, store, appId?, platform?, limit?)`

**Use in skills:** `app-marketing-context`, `app-launch`, `competitor-tracking`, `press-and-pr`, `category-positioning`, `creator-ugc-marketing`

### Get App Ratings

Current average rating and review count by store/country; optionally full rating history.

**MCP:** `get_app_ratings(appId?, appName?, store?, includeHistory?)`

**Use in skills:** none currently — Appeeky's `get_app` covers ratings as part of full metadata. Documented here for completeness when a skill needs Astro's tracked-app view specifically.

### Keyword Tags & Notes

Organize tracked keywords with tags and notes:

- `manage_tag(action, name?, color?, newName?)` — `list` / `create` / `update` tags (colors: red, orange, yellow, green, blue, purple, gray)
- `set_keyword_tag(keyword, tag, action, appId?, appName?, store?)` — `add` / `remove` a tag on a tracked keyword
- `set_keyword_note(keyword, note?, appId?, appName?, store?)` — set/update a note; omit `note` to delete it

**Use in skills:** none currently — documented for completeness; no skill requires a tag/note workflow today.

### Remove Keywords

Remove one or more tracked keywords. **Destructive** — list the keywords to be removed and get explicit user confirmation before calling this.

**MCP:** `remove_keywords(keyword?, keywords[]?, appId?, appName?, store?)`

## Common Workflows

### Research new keywords for a tracked app

```
1. list_apps()                              — confirm the app is tracked
2. get_keyword_suggestions(appId, store)    — seed candidates
3. add_keywords(keywords, store, appId)     — after user confirms which to track
4. search_rankings(keyword, store, appId)   — check current rank per keyword
```

### Research keywords for a not-yet-tracked app

```
1. list_apps()                                    — confirm it's not tracked
2. Ask user to confirm before tracking
3. add_app(appStoreId)                            — start tracking
4. get_keyword_suggestions(appId, store)          — seed candidates
5. add_keywords(keywords, store, appId)           — after user confirms which to track
```

### Check rank history and trend for a keyword

```
1. search_rankings(keyword, store, appId, includeHistory: true, includeStatistics: true, period: "month")
```

### Find competitor keyword ideas

```
1. get_app_keywords(appId, store)                          — see what's tracked
2. extract_competitors_keywords(keyword, store)             — for a tracked keyword of interest
```
```

- [ ] **Step 2: Verify the file exists and documents every tool**

Run: `grep -c '\*\*MCP:\*\*' tools/integrations/astro.md`
Expected: `10` (one `**MCP:**` line per single-tool section: List Tracked Apps, Add App, Add Keywords, Get App Keywords, Search Rankings, Get Keyword Suggestions, Extract Competitor Keywords, Search App Store, Get App Ratings, Remove Keywords — the "Keyword Tags & Notes" section documents three tools as a bulleted list instead of a single `**MCP:**` line, so it isn't counted here).

Run: `grep -n 'appeeky.com\|mcp.appeeky.com' tools/integrations/astro.md`
Expected: no output (confirms no fabricated Astro URL and no accidental Appeeky URL leakage).

- [ ] **Step 3: Commit**

```bash
git add tools/integrations/astro.md
git commit -m "docs: add Astro MCP keyword-tracking integration guide"
```

---

### Task 2: Trim `tools/integrations/appeeky-keywords.md`

**Files:**
- Modify: `tools/integrations/appeeky-keywords.md` (full rewrite)

**Interfaces:**
- Consumes: none.
- Produces: `compare_keywords(app_id_1, app_id_2, country)` and `get_trending_keywords(country, days, limit)` — the two Appeeky keyword tools referenced by Task 3's REGISTRY.md update and by no SKILL.md edits in this plan (they're pre-existing capabilities, unchanged behavior).

- [ ] **Step 1: Read the current file** (required before Write can overwrite it)

Run: `cat -n tools/integrations/appeeky-keywords.md`

- [ ] **Step 2: Overwrite with the trimmed content**

```markdown
# Appeeky — Keyword Intelligence (Supplementary)

Keyword-pair comparison and store-wide trending keywords — the two keyword capabilities Astro doesn't cover. For keyword suggestions, metrics, rankings, and tracking, see [astro.md](astro.md).

**Base URL:** `https://api.appeeky.com`
**Auth:** `X-API-Key` header (REST) or `Authorization: Bearer` (MCP)

## Endpoints

### Keyword Comparison

Compare keyword overlap between two apps — find gaps and shared keywords.

```bash
GET /v1/keywords/compare?appId1=544007664&appId2=493145008&country=us
```

**MCP:** `compare_keywords(app_id_1, app_id_2, country)`

**Use in skills:** `keyword-research`, `competitor-analysis`

**Response includes:**
- `shared` — Keywords both apps rank for
- `onlyApp1` — Keywords only the first app ranks for
- `onlyApp2` — Keywords only the second app ranks for (keyword gaps)
- `overlap` — Overlap percentage

### Trending Keywords

Keywords with the fastest-growing reach in the App Store.

```bash
GET /v1/keywords/trending?country=us&days=7&limit=50
```

**MCP:** `get_trending_keywords(country, days, limit)`

**Use in skills:** `keyword-research`, `app-launch`, `seasonal-aso`, `market-pulse`

**Response includes:**
- `keyword` — The trending keyword
- `growthPercent` — Growth rate
- `volumeScore` — Current search volume
- `difficulty` — Competition level

## Credit Costs

| Endpoint | Credits |
|----------|---------|
| Keyword comparison | 3 |
| Trending keywords | 2 |
```

- [ ] **Step 3: Verify the old suggestions/metrics/ranks/track content is gone**

Run: `grep -n 'get_keyword_suggestions\|get_keyword_metrics\|get_keyword_ranks\|track_keyword' tools/integrations/appeeky-keywords.md`
Expected: no output.

Run: `grep -n 'compare_keywords\|get_trending_keywords' tools/integrations/appeeky-keywords.md`
Expected: both present.

- [ ] **Step 4: Commit**

```bash
git add tools/integrations/appeeky-keywords.md
git commit -m "docs: trim appeeky-keywords.md to capabilities Astro doesn't cover"
```

---

### Task 3: Restructure `tools/REGISTRY.md`

**Files:**
- Modify: `tools/REGISTRY.md` (full rewrite)

**Interfaces:**
- Consumes: tool names from Task 1 (`astro.md`) and Task 2 (trimmed `appeeky-keywords.md`).
- Produces: the Skill → Tool Mapping table other engineers/agents read to know which MCP server to call for a given skill. Tasks 5–9 must not contradict this table.

- [ ] **Step 1: Read the current file** (required before Write can overwrite it)

Run: `cat -n tools/REGISTRY.md`

- [ ] **Step 2: Overwrite with the restructured content**

```markdown
# Tool Registry

Tools and integrations that ASO skills can use for real-time App Store data.

## Astro — Keyword Tracking

[Astro] provides keyword rank tracking via an MCP server. Apps and keywords must be added to tracking before they can be queried — see [astro.md](integrations/astro.md) for the tracked-state workflow.

### Capability Matrix

| Capability | MCP Tool | Integration Guide |
|-----------|----------|-------------------|
| List tracked apps | `list_apps` | [astro.md](integrations/astro.md) |
| Track an app | `add_app` | [astro.md](integrations/astro.md) |
| Track keywords for an app | `add_keywords` | [astro.md](integrations/astro.md) |
| App keyword rankings (tracked) | `get_app_keywords` | [astro.md](integrations/astro.md) |
| Keyword rank + history/trend | `search_rankings` | [astro.md](integrations/astro.md) |
| Keyword suggestions | `get_keyword_suggestions` | [astro.md](integrations/astro.md) |
| Competitor keyword extraction | `extract_competitors_keywords` | [astro.md](integrations/astro.md) |
| App Store search / own-app rank | `search_app_store` | [astro.md](integrations/astro.md) |
| App ratings (tracked) | `get_app_ratings` | [astro.md](integrations/astro.md) |
| Keyword tags & notes | `manage_tag`, `set_keyword_tag`, `set_keyword_note` | [astro.md](integrations/astro.md) |
| Remove tracked keywords | `remove_keywords` (destructive, confirm first) | [astro.md](integrations/astro.md) |

## Appeeky — App Intelligence

[Appeeky](https://appeeky.com) provides real-time App Store intelligence via REST API and MCP Server: app metadata, reviews, download/revenue estimates, screenshots, market data, and first-party ASC data. For keyword tracking, see Astro above.

### Connection Methods

| Method | Best For | Setup |
|--------|----------|-------|
| **MCP Server** | Claude Code, Cursor, AI agents | Add to MCP config |
| **REST API** | Scripts, dashboards, custom tools | HTTP requests with API key |

### Capability Matrix

| Capability | REST API | MCP Tool | Integration Guide |
|-----------|----------|----------|-------------------|
| App metadata & lookup | `GET /v1/apps/:id` | `get_app` | [appeeky.md](integrations/appeeky.md) |
| App intelligence (downloads, revenue) | `GET /v1/apps/:id/intelligence` | `get_app_intelligence` | [appeeky.md](integrations/appeeky.md) |
| User reviews | `GET /v1/apps/:id/reviews` | `get_app_reviews` | [appeeky.md](integrations/appeeky.md) |
| Country rankings | `GET /v1/apps/:id/country-rankings` | `get_country_rankings` | [appeeky.md](integrations/appeeky.md) |
| Screenshots | `GET /v1/apps/:id/screenshots` | — | [appeeky.md](integrations/appeeky.md) |
| Competitor screenshots | `GET /v1/apps/:id/screenshots/competitors` | — | [appeeky.md](integrations/appeeky.md) |
| App search | `GET /v1/search` | `search_apps` | [appeeky.md](integrations/appeeky.md) |
| Keyword comparison | `GET /v1/keywords/compare` | `compare_keywords` | [appeeky-keywords.md](integrations/appeeky-keywords.md) |
| Trending keywords | `GET /v1/keywords/trending` | `get_trending_keywords` | [appeeky-keywords.md](integrations/appeeky-keywords.md) |
| ASO audit | — | `aso_full_audit` | [appeeky-aso.md](integrations/appeeky-aso.md) |
| Metadata validation | — | `aso_validate_metadata` | [appeeky-aso.md](integrations/appeeky-aso.md) |
| Metadata suggestions | — | `aso_suggest_metadata` | [appeeky-aso.md](integrations/appeeky-aso.md) |
| Keyword opportunities | — | `aso_find_opportunities` | [appeeky-aso.md](integrations/appeeky-aso.md) |
| Competitor ASO report | — | `aso_competitor_report` | [appeeky-aso.md](integrations/appeeky-aso.md) |
| Market movers (gainers/losers) | `GET /v1/market/movers` | `get_market_movers` | [appeeky-market.md](integrations/appeeky-market.md) |
| Market activity feed | `GET /v1/market/activity` | `get_market_activity` | [appeeky-market.md](integrations/appeeky-market.md) |
| Category charts | `GET /v1/categories/:id/top` | `get_category_top` | [appeeky-market.md](integrations/appeeky-market.md) |
| Downloads to top | `GET /v1/categories/:id/downloads-to-top` | `get_downloads_to_top` | [appeeky-market.md](integrations/appeeky-market.md) |
| Featured apps | `GET /v1/featured` | `get_featured_apps` | [appeeky-market.md](integrations/appeeky-market.md) |
| New releases | `GET /v1/new-releases` | `get_new_releases` | [appeeky-market.md](integrations/appeeky-market.md) |
| Discovery feed | `GET /v1/discover` | `discover` | [appeeky-market.md](integrations/appeeky-market.md) |
| New #1 apps | `GET /v1/discover/new-number-1` | `get_new_number_1` | [appeeky-market.md](integrations/appeeky-market.md) |
| ASC overview metrics | `GET /v1/connect/metrics` | — | [appeeky-connect.md](integrations/appeeky-connect.md) |
| ASC list apps | `GET /v1/connect/metrics/apps` | — | [appeeky-connect.md](integrations/appeeky-connect.md) |
| ASC app detail (daily + countries) | `GET /v1/connect/metrics/apps/:appId` | — | [appeeky-connect.md](integrations/appeeky-connect.md) |

> **Note:** ASC Connect endpoints return **exact first-party data** from App Store Connect (not estimates). Requires connected ASC account (Indie plan+).

## Skill → Tool Mapping

Which skills use which tools. **Astro** = keyword tracking cluster; **Appeeky** = everything else.

| Skill | Astro Tools Used | Appeeky Tools Used |
|-------|-------------------|---------------------|
| `aso-audit` | `get_app_keywords`, `search_rankings` | `aso_full_audit`, `get_app`, `get_app_reviews`, `get_category_top` |
| `keyword-research` | `get_keyword_suggestions`, `search_rankings`, `get_app_keywords`, `extract_competitors_keywords` | `compare_keywords`, `get_trending_keywords` |
| `metadata-optimization` | — | `aso_validate_metadata`, `aso_suggest_metadata`, `get_app` |
| `competitor-analysis` | `extract_competitors_keywords` | `aso_competitor_report`, `compare_keywords`, `get_app_intelligence` |
| `screenshot-optimization` | — | `get_app` (screenshots), competitor screenshots endpoint |
| `review-management` | — | `get_app_reviews`, `get_app` |
| `localization` | `get_keyword_suggestions`, `search_rankings` (per country) | — |
| `app-launch` | `search_app_store`, `get_keyword_suggestions` | `get_category_top`, `get_trending_keywords` |
| `ua-campaign` | `search_rankings` | `get_app_intelligence` |
| `app-store-featured` | — | `get_featured_apps`, `get_app` |
| `retention-optimization` | — | `get_app_reviews`, `get_app_intelligence` |
| `monetization-strategy` | — | `get_app_intelligence`, `get_app` |
| `app-analytics` | — | `get_app_intelligence`, `get_country_rankings` |
| `ab-test-store-listing` | — | `get_app` (screenshots), `get_app_intelligence` |
| `app-marketing-context` | `get_app_keywords`, `search_app_store` | `get_app` |
| `market-movers` | — | `get_market_movers`, `get_market_activity`, `get_category_top`, `get_app` |
| `market-pulse` | — | `get_market_movers`, `get_market_activity`, `get_trending_keywords`, `get_featured_apps`, `get_new_releases`, `get_new_number_1`, `get_downloads_to_top` |
| `asc-metrics` | — | `GET /v1/connect/metrics`, `GET /v1/connect/metrics/apps/:appId` (REST only) |
| `seasonal-aso` | `get_keyword_suggestions`, `search_rankings` | `get_trending_keywords` |
| `in-app-events` | `get_keyword_suggestions`, `search_rankings` | `get_app` |
| `android-aso` | `get_keyword_suggestions`, `search_rankings` | `get_app_reviews`, `get_app` |
| `onboarding-optimization` | — | `get_app_intelligence`, `get_app_reviews` |
| `rating-prompt-strategy` | — | `get_app`, `get_app_reviews` |
| `app-icon-optimization` | — | `get_app` (screenshots, competitor screenshots) |
| `subscription-lifecycle` | — | `get_app_intelligence`, `get_app_reviews` |
| `app-clips` | `search_rankings` | `get_app` |
| `apple-search-ads` | `search_rankings`, `get_keyword_suggestions` | — |
| `press-and-pr` | `search_app_store` | `get_app` |
| `competitor-tracking` | `get_app_keywords`, `search_rankings`, `search_app_store` | `get_app`, `get_app_reviews`, `get_market_movers`, `get_market_activity` |
| `crash-analytics` | — | `get_app`, `get_app_reviews` |
| `paywall-optimization` | — | `get_app_intelligence`, `get_app_reviews` (signal on paywall complaints) |
| `app-preview-video` | — | `get_app` (existing video URL), competitor screenshots/videos |
| `attribution-setup` | — | — (configuration skill, not data-driven) |
| `custom-product-pages` | — | `get_app`, `get_app_intelligence` (per-CPP analysis post-launch in ASC) |
| `app-rejection-recovery` | — | — (Apple/Google reviewer-facing, no data source) |
| `referral-program` | — | `get_app_intelligence` (organic vs referred install lift) |
| `creator-ugc-marketing` | `search_app_store` | `get_app`, `get_app_reviews` (creator-driven sentiment) |
| `web-to-app-funnel` | — | `get_app_intelligence` (web-driven install lift) |
| `category-positioning` | `search_app_store` | `get_category_top`, `get_downloads_to_top`, `get_app` |
| `aso-router` | — | — (router; loads other skills) |

## Other Useful Tools

| Tool | Purpose | Integration |
|------|---------|-------------|
| **App Store Connect** | Official Apple analytics, releases, IAP management | [app-store-connect.md](integrations/app-store-connect.md) |
| **Appeeky Connect** | Exact ASC sales/revenue data synced into Appeeky | [appeeky-connect.md](integrations/appeeky-connect.md) |
| **RevenueCat** | Subscription analytics, paywall A/B testing | [revenuecat.md](integrations/revenuecat.md) |
| **Firebase** | In-app analytics, crash reporting, A/B testing | [firebase.md](integrations/firebase.md) |
```

- [ ] **Step 3: Verify no orphaned tool references**

Run: `grep -n 'get_keyword_metrics\|get_keyword_ranks\b' tools/REGISTRY.md`
Expected: no output (these Appeeky tool names are fully superseded and must not appear).

Run: `grep -c '^| \`' tools/REGISTRY.md`
Expected: 40 (one row per skill in the Skill → Tool Mapping table, matching the 40 directories under `skills/`; recount against the table above if this plan's table changes before implementation).

- [ ] **Step 4: Commit**

```bash
git add tools/REGISTRY.md
git commit -m "docs: split REGISTRY.md capability matrix between Astro and Appeeky"
```

---

### Task 4: Update `AGENTS.md`

**Files:**
- Modify: `AGENTS.md`

**Interfaces:** none — single-line documentation edit.

- [ ] **Step 1: Edit the structure block**

Old:
```
tools/integrations/        — API integration guides (Appeeky, Firebase, etc.)
```

New:
```
tools/integrations/        — API integration guides (Appeeky, Astro, Firebase, etc.)
```

- [ ] **Step 2: Verify**

Run: `grep -n 'API integration guides' AGENTS.md`
Expected: `tools/integrations/        — API integration guides (Appeeky, Astro, Firebase, etc.)`

- [ ] **Step 3: Commit**

```bash
git add AGENTS.md
git commit -m "docs: mention Astro in AGENTS.md integration guide listing"
```

---

### Task 5: Edit `skills/android-aso/SKILL.md`

**Files:**
- Modify: `skills/android-aso/SKILL.md`

**Interfaces:**
- Consumes: `get_keyword_suggestions`, `add_keywords`, `search_rankings`, `list_apps`, `get_app_keywords`, `add_app` from Task 1.

- [ ] **Step 1: Edit the "Keyword Research for Play Store" section**

Old:
```
## Keyword Research for Play Store

Use Appeeky keyword tools, then adapt for Play:

```bash
GET /v1/keywords/metrics?keywords=meditation,mindfulness,sleep sounds&country=us
GET /v1/keywords/suggestions?term=meditation&country=us
```
```

New:
```
## Keyword Research for Play Store

Use Astro to research keywords, then adapt for Play:

1. Check tracked state — `list_apps()` / `get_app_keywords(appId, store)`
2. If needed, confirm with the user and `add_app(appStoreId)`
3. `get_keyword_suggestions(appId, store)` — seed keyword ideas
4. `add_keywords(keywords, store, appId)` — after user confirms which to track
5. `search_rankings(keyword, store, appId)` — check volume/difficulty/current rank per candidate
```

- [ ] **Step 2: Verify**

Run: `grep -n 'Appeeky\|GET /v1/keywords' skills/android-aso/SKILL.md`
Expected: no output.

Run: `grep -n 'get_keyword_suggestions\|search_rankings' skills/android-aso/SKILL.md`
Expected: both present.

- [ ] **Step 3: Commit**

```bash
git add skills/android-aso/SKILL.md
git commit -m "docs(android-aso): switch keyword research to Astro"
```

---

### Task 6: Edit `skills/apple-search-ads/SKILL.md`

**Files:**
- Modify: `skills/apple-search-ads/SKILL.md`

**Interfaces:**
- Consumes: `get_keyword_suggestions`, `search_rankings`, `add_keywords` from Task 1.

- [ ] **Step 1: Edit the keyword validation snippet**

Old:
```
Use Appeeky to validate volume and difficulty:
```bash
GET /v1/keywords/metrics?keywords=meditation+app,mindfulness,sleep+sounds&country=us
GET /v1/keywords/suggestions?term=meditation&country=us
```
```

New:
```
Use Astro to validate volume and difficulty:
1. `get_keyword_suggestions(appId, store)` — seed keyword ideas
2. `search_rankings(keyword, store, appId)` — volume/difficulty/current rank per candidate

(Add unrated candidates to tracking first — confirm with the user, then `add_keywords(keywords, store, appId)` — before calling `search_rankings` on them.)
```

- [ ] **Step 2: Verify**

Run: `grep -n 'Appeeky\|GET /v1/keywords' skills/apple-search-ads/SKILL.md`
Expected: no output.

Run: `grep -n 'search_rankings' skills/apple-search-ads/SKILL.md`
Expected: present.

- [ ] **Step 3: Commit**

```bash
git add skills/apple-search-ads/SKILL.md
git commit -m "docs(apple-search-ads): switch keyword validation to Astro"
```

---

### Task 7: Edit `skills/aso-audit/SKILL.md`

**Files:**
- Modify: `skills/aso-audit/SKILL.md`

**Interfaces:**
- Consumes: `get_app_keywords`, `search_rankings` from Task 1; `get_app`, `aso_full_audit`, `get_category_top`, `get_app_reviews` remain Appeeky (unchanged tool names, documented in `appeeky.md`/`appeeky-aso.md`/`appeeky-market.md`, not modified by this plan).

- [ ] **Step 1: Edit the "Data Collection" section**

Old:
```
## Data Collection

If Appeeky MCP or API is available, fetch:
- App metadata (title, subtitle, description, screenshots, ratings)
- Current keyword rankings
- Competitor data (top 3-5 in same category)
- Category chart position
- Review sentiment

If not available, ask the user to provide their current metadata.
```

New:
```
## Data Collection

If Appeeky and/or Astro MCP are available, fetch:
- App metadata, screenshots, ratings — Appeeky `get_app`
- Current keyword rankings — Astro `get_app_keywords` / `search_rankings` (check tracked state first; confirm with the user before `add_app`/`add_keywords` for anything not yet tracked)
- Competitor data (top 3-5 in same category) — Appeeky `aso_full_audit`
- Category chart position — Appeeky `get_category_top`
- Review sentiment — Appeeky `get_app_reviews`

If neither is available, ask the user to provide their current metadata.
```

- [ ] **Step 2: Verify**

Run: `grep -n 'If Appeeky MCP or API is available' skills/aso-audit/SKILL.md`
Expected: no output.

Run: `grep -n 'Astro \`get_app_keywords\`' skills/aso-audit/SKILL.md`
Expected: present.

- [ ] **Step 3: Commit**

```bash
git add skills/aso-audit/SKILL.md
git commit -m "docs(aso-audit): split data collection sources between Astro and Appeeky"
```

---

### Task 8: Edit `skills/competitor-tracking/SKILL.md`

**Files:**
- Modify: `skills/competitor-tracking/SKILL.md`

**Interfaces:**
- Consumes: `search_app_store`, `get_app_keywords`, `search_rankings` from Task 1.

- [ ] **Step 1: Edit the "identify competitors" snippet**

Old:
```
Use Appeeky to identify competitors if unknown:
```bash
GET /v1/keywords/ranks?keyword=meditation&country=us&limit=10
GET /v1/apps/:id/intelligence  # check competitors array
```
```

New:
```
Use Astro and Appeeky to identify competitors if unknown:
```
Astro:   search_app_store(keyword, store, limit=10)   — see who ranks for a core keyword
Appeeky: GET /v1/apps/:id/intelligence                  — check competitors array
```
```

- [ ] **Step 2: Edit the "Keyword Ranking Changes" section**

Old:
```
### Keyword Ranking Changes

```bash
GET /v1/apps/:id/keywords  # their ranking keywords
GET /v1/keywords/ranks?keyword=[shared keyword]  # who's ranking where
```
```

New:
```
### Keyword Ranking Changes

Use Astro (check tracked state first; confirm with the user before adding a new competitor to tracking):
```
get_app_keywords(appId, store)      — their tracked ranking keywords
search_rankings(keyword, store)     — who's ranking where for a shared keyword
```
```

- [ ] **Step 3: Edit the closing MCP section**

Old:
```
### Appeeky MCP (in Claude/Cursor)

Ask your agent each Monday:
```
"Run a competitor check on apps [ID1], [ID2], [ID3] and 
compare their metadata and top keywords to last week."
```

The agent will use `get_app`, `get_app_keywords`, `get_app_reviews` to produce the report.
```

New:
```
### MCP (in Claude/Cursor)

Ask your agent each Monday:
```
"Run a competitor check on apps [ID1], [ID2], [ID3] and 
compare their metadata and top keywords to last week."
```

The agent will use Appeeky's `get_app` and `get_app_reviews` for metadata and reviews, and Astro's `get_app_keywords` (tracked keywords) to produce the report — confirming before tracking any competitor not already tracked.
```

- [ ] **Step 4: Verify**

Run: `grep -n 'GET /v1/keywords/ranks\|GET /v1/apps/:id/keywords' skills/competitor-tracking/SKILL.md`
Expected: no output (both moved to Astro tool calls).

Run: `grep -n 'search_app_store\|get_app_keywords\|search_rankings' skills/competitor-tracking/SKILL.md`
Expected: all three present.

Run: `grep -n 'GET /v1/apps/\$APP_ID"' skills/competitor-tracking/SKILL.md`
Expected: the semi-automated script's metadata curl call is still present, unchanged (it stays on Appeeky).

- [ ] **Step 5: Commit**

```bash
git add skills/competitor-tracking/SKILL.md
git commit -m "docs(competitor-tracking): move keyword monitoring to Astro"
```

---

### Task 9: Edit `skills/seasonal-aso/SKILL.md`

**Files:**
- Modify: `skills/seasonal-aso/SKILL.md`

**Interfaces:**
- Consumes: `get_keyword_suggestions`, `search_rankings`, `add_keywords` from Task 1; `get_trending_keywords` remains Appeeky (Task 2 output).

- [ ] **Step 1: Edit the "Research Seasonal Keywords" section**

Old:
```
### Step 2 — Research Seasonal Keywords

Use Appeeky to find volume on seasonal terms:

```bash
GET /v1/keywords/metrics?keywords=christmas+planner,holiday+tracker
GET /v1/keywords/suggestions?term=christmas&country=us
GET /v1/keywords/trending?country=us&days=7
```
```

New:
```
### Step 2 — Research Seasonal Keywords

Use Astro to find volume on seasonal terms, and Appeeky for what's broadly trending:

```
Astro:   get_keyword_suggestions(appId, store)   — seasonal term ideas
Astro:   search_rankings(keyword, store, appId)  — volume/difficulty per candidate
                                                    (confirm with the user, then add_keywords
                                                    before tracking a new seasonal term)
Appeeky: GET /v1/keywords/trending?country=us&days=7  — is this term trending store-wide right now?
```
```

- [ ] **Step 2: Verify**

Run: `grep -n 'GET /v1/keywords/metrics\|GET /v1/keywords/suggestions' skills/seasonal-aso/SKILL.md`
Expected: no output.

Run: `grep -n 'get_keyword_suggestions\|search_rankings\|GET /v1/keywords/trending' skills/seasonal-aso/SKILL.md`
Expected: all three present.

- [ ] **Step 3: Commit**

```bash
git add skills/seasonal-aso/SKILL.md
git commit -m "docs(seasonal-aso): switch keyword volume research to Astro"
```

---

### Task 10: Restructure the integrations section of `README.md`

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `astro.md` link (Task 1).

- [ ] **Step 1: Edit line ~32 (intro paragraph)**

Old:
```
Each skill contains battle-tested frameworks, scoring rubrics, and output templates. The agent reads the skill, pulls real data from the App Store (via Appeeky), and gives you actionable recommendations — not generic advice.
```

New:
```
Each skill contains battle-tested frameworks, scoring rubrics, and output templates. The agent reads the skill, pulls real data from the App Store (via Appeeky and Astro), and gives you actionable recommendations — not generic advice.
```

- [ ] **Step 2: Edit line ~159 ("How It Works" example flow)**

Old:
```
  2. Calls Appeeky API → fetches metadata, keywords, ratings, competitors
```

New:
```
  2. Calls Appeeky → fetches metadata and competitors; calls Astro → fetches tracked keyword rankings
```

- [ ] **Step 3: Replace the "## Appeeky Integration" section (lines ~192-223) with a combined "## Data Integrations" section**

Old:
```
## Appeeky Integration

Skills work standalone with general ASO knowledge. Connect [Appeeky](https://docs.appeeky.com/mcp) for real-time App Store data:

```json
{
  "mcpServers": {
    "appeeky": {
      "url": "https://mcp.appeeky.com/mcp",
      "headers": { "Authorization": "Bearer apk_your_key_here" }
    }
  }
}
```

With Appeeky connected, skills can pull live keyword rankings, competitor metadata, download estimates, trending keywords, and featured apps.

### Appeeky Connect — First-Party ASC Data

The `asc-metrics` skill uses **Appeeky Connect**, a new integration that syncs your exact App Store Connect data (downloads, revenue, subscriptions, trials, IAP, and country breakdowns) into Appeeky nightly.

Connect once at [appeeky.com → Settings → Integrations](https://appeeky.com) and then ask:

```
"How are my downloads trending this month?"
"What are my top 5 markets by revenue?"
"Compare this month's subscriptions to last month"
```

Requires Indie plan( coffee price: $8/month) or higher. See [tools/integrations/appeeky-connect.md](tools/integrations/appeeky-connect.md) for the full API reference.

See [tools/REGISTRY.md](tools/REGISTRY.md) for the full capability matrix.
```

New:
```
## Data Integrations

Skills work standalone with general ASO knowledge. Connect Appeeky and/or Astro for real-time App Store data — Appeeky covers app metadata, reviews, download/revenue estimates, screenshots, and market data; Astro covers keyword rank tracking.

### Appeeky

Connect [Appeeky](https://docs.appeeky.com/mcp):

```json
{
  "mcpServers": {
    "appeeky": {
      "url": "https://mcp.appeeky.com/mcp",
      "headers": { "Authorization": "Bearer apk_your_key_here" }
    }
  }
}
```

With Appeeky connected, skills can pull app metadata, reviews, download/revenue estimates, competitor intelligence, and market data (movers, featured, new releases).

#### Appeeky Connect — First-Party ASC Data

The `asc-metrics` skill uses **Appeeky Connect**, a new integration that syncs your exact App Store Connect data (downloads, revenue, subscriptions, trials, IAP, and country breakdowns) into Appeeky nightly.

Connect once at [appeeky.com → Settings → Integrations](https://appeeky.com) and then ask:

```
"How are my downloads trending this month?"
"What are my top 5 markets by revenue?"
"Compare this month's subscriptions to last month"
```

Requires Indie plan( coffee price: $8/month) or higher. See [tools/integrations/appeeky-connect.md](tools/integrations/appeeky-connect.md) for the full API reference.

### Astro

Connect your Astro MCP server per your provider's setup instructions. Astro is a tracking-based keyword tool — apps and keywords must be added to tracking (`add_app`, `add_keywords`) before skills can query rankings, suggestions, or competitor keyword ideas for them. Skills check what's tracked first and confirm with you before adding anything new.

With Astro connected, skills can pull live keyword rankings, rank history/trends, keyword suggestions, and competitor keyword extraction.

See [tools/integrations/astro.md](tools/integrations/astro.md) for the full tool reference.

See [tools/REGISTRY.md](tools/REGISTRY.md) for the full capability matrix.
```

- [ ] **Step 4: Verify**

Run: `grep -n '^## ' README.md`
Expected: `## Appeeky Integration` is gone, `## Data Integrations` is present, and `### Appeeky` / `### Astro` appear as subsections (check with `grep -n '^### ' README.md`).

Run: `grep -n 'tools/integrations/astro.md' README.md`
Expected: present.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "docs: consolidate Appeeky and Astro into one Data Integrations section"
```

---

### Task 11: Final validation

**Files:** none (verification only).

- [ ] **Step 1: Run the skill validator**

Run: `./validate-skills.sh`
Expected: `Results: 0 errors, N warnings` (N should match whatever it reported before this plan's changes — none of these edits touch frontmatter or push a file over 500 lines, so the error/warning count for the 5 edited skills should be unchanged from baseline).

- [ ] **Step 2: Confirm no dangling references to removed Appeeky keyword endpoints**

Run: `grep -rn 'GET /v1/keywords/metrics\|GET /v1/keywords/suggestions\|GET /v1/keywords/ranks\b\|/v1/keywords/track' skills/ tools/ README.md AGENTS.md`
Expected: no output.

- [ ] **Step 3: Confirm every internal link to new/trimmed files resolves**

Run: `grep -rn 'integrations/astro.md' . --include='*.md' | grep -v docs/superpowers`
Expected: at least `tools/REGISTRY.md` and `README.md` reference it, and `tools/integrations/astro.md` exists at that path (`ls tools/integrations/astro.md`).

- [ ] **Step 4: Review the full diff for stray edits**

Run: `git diff main --stat` (or `git log --oneline -12` to see the 11 commits from this plan)
Expected: only the files listed in this plan's tasks are touched — `tools/integrations/astro.md` (new), `tools/integrations/appeeky-keywords.md`, `tools/REGISTRY.md`, `AGENTS.md`, `skills/android-aso/SKILL.md`, `skills/apple-search-ads/SKILL.md`, `skills/aso-audit/SKILL.md`, `skills/competitor-tracking/SKILL.md`, `skills/seasonal-aso/SKILL.md`, `README.md`.

No commit for this task — it's verification-only. If Step 1 or Step 2 fails, fix the offending file and amend that file's own commit from its task, not this task.
