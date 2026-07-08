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

**Use in skills:** `keyword-research`, `apple-search-ads`, `competitor-tracking`, `app-clips`, `android-aso`, `ua-campaign`, `in-app-events`, `seasonal-oso`, `localization`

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
