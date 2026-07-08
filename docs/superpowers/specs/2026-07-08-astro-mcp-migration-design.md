# Astro MCP Migration — Design

## Problem

The repo's ASO skills currently source real App Store data exclusively from Appeeky (REST API + MCP server), documented in `tools/integrations/appeeky*.md` and `tools/REGISTRY.md`. We want to add Astro as an MCP integration and move keyword-tracking workloads onto it.

Astro and Appeeky are not equivalent tools. Astro is a keyword-rank-tracking tool: you explicitly track apps and keywords, then query rankings, suggestions, ratings, and tag/note metadata on tracked entities. Appeeky is a broader, stateless App Store intelligence API covering app metadata, reviews, download/revenue estimates, screenshots, market-wide data, and first-party App Store Connect data (Appeeky Connect).

Because Astro has no equivalent for reviews, download/revenue intelligence, screenshots, market data, or ASC Connect, this is not a full swap — it's a split by capability.

## Integration Model

Two MCP servers coexist, split by capability:

- **Astro — keyword tracking.** Tools: `add_app`, `add_keywords`, `get_app_keywords`, `search_rankings` (rank + history/trend/statistics), `get_keyword_suggestions`, `extract_competitors_keywords`, `search_app_store` (keyword search / app lookup with optional own-app rank), `get_app_ratings`, `list_apps`, `manage_tag`, `set_keyword_tag`, `set_keyword_note`, `remove_keywords`.
- **Appeeky — everything else.** General app metadata, reviews, download/revenue intelligence, screenshots (incl. competitor screenshots), market data (movers, activity, category top, downloads-to-top, featured, new releases, discovery, new #1), keyword trending, keyword-pair comparison, and Appeeky Connect (ASC first-party data).

### Tracked-state workflow

Astro requires apps/keywords to be tracked before they can be queried (`add_app`, `add_keywords`), unlike Appeeky's stateless on-demand queries. Every skill that touches Astro follows this pattern:

1. Call `list_apps` / `get_app_keywords` to check what's already tracked.
2. If the target app or keyword isn't tracked, tell the user what would be added (app name, keyword list, store) and ask for confirmation before calling `add_app` / `add_keywords`.
3. Proceed with read tools (`search_rankings`, `get_keyword_suggestions`, etc.) once tracked.

`remove_keywords` already requires explicit user confirmation per its own tool description — no additional wrapping needed.

## File Changes

### New: `tools/integrations/astro.md`

Same structure as `appeeky.md`: auth/MCP setup, each tool documented with params, example call, "use in skills," plus a "Common Workflows" section demonstrating the check-before-add pattern (e.g., "Research new keywords for a tracked app," "Check rank history for a keyword").

### Trimmed: `tools/integrations/appeeky-keywords.md`

Kept, not deleted — reduced to the two capabilities Astro has no equivalent for:
- `compare_keywords` (keyword-gap comparison between two apps)
- `get_trending_keywords` (store-wide trending terms)

Suggestions, metrics, ranks, and track endpoints are removed (superseded by Astro). A note at the top points to `astro.md` for keyword tracking.

### Restructured: `tools/REGISTRY.md`

- New "Astro — Keyword Tracking" capability table (tool list above) alongside the existing Appeeky table (now minus the rows that moved to Astro).
- Skill → Tool Mapping table updated per skill to list the correct tool source(s). Many rows become mixed — e.g., `keyword-research` uses only Astro; `competitor-tracking` uses Astro for keyword rank changes and Appeeky for metadata/reviews/market data.

### `AGENTS.md`

One-line update: `tools/integrations/ — API integration guides (Appeeky, Astro, Firebase, etc.)`.

### SKILL.md edits (5 files)

Only these name Appeeky explicitly in body text; all other skills describe capabilities generically and only need the REGISTRY.md mapping updated.

- **`skills/android-aso/SKILL.md`** (~line 89) — "Use Appeeky keyword tools, then adapt for Play" → Astro's `get_keyword_suggestions` / `search_rankings`.
- **`skills/apple-search-ads/SKILL.md`** (~line 82) — "Use Appeeky to validate volume and difficulty" → Astro's `search_rankings` / `get_keyword_suggestions`.
- **`skills/aso-audit/SKILL.md`** (~line 21) — fetch-list bullet split by source: metadata/ratings/review sentiment/category chart → Appeeky; current keyword rankings → Astro.
- **`skills/competitor-tracking/SKILL.md`** — heaviest edit: "identify competitors" and "keyword ranking changes" blocks (~lines 28-32, 49-54) move to Astro (`search_app_store`, `get_app_keywords` / `search_rankings`); metadata/reviews/chart-position blocks stay Appeeky; closing "Appeeky MCP" section (~lines 158-166) becomes a combined note naming which tool covers which part.
- **`skills/seasonal-aso/SKILL.md`** (~line 42) — "Use Appeeky to find volume on seasonal terms" → Astro's `get_keyword_suggestions` (per-country via `store` param).

Each edit applies the tracked-state workflow above wherever the skill would touch an untracked app or keyword.

### `README.md`

- Line ~32 ("pulls real data from the App Store via Appeeky") → "via Appeeky and Astro."
- Line ~159 example flow ("Calls Appeeky API → fetches metadata, keywords, ratings, competitors") → split: metadata/competitors via Appeeky, keywords/ratings via Astro.
- Existing `## Appeeky Integration` section (192-221) becomes one combined `## Data Integrations` heading with `### Appeeky` and `### Astro` subsections: MCP config block, capability list, and (for Astro) a short note on the tracked-state model. The `asc-metrics` / Appeeky Connect content is unchanged, just re-nested under `### Appeeky`.

## Validation

- Run `./validate-skills.sh` after edits to confirm SKILL.md frontmatter/format still passes for the 5 edited skills.
- Spot-check that `tools/REGISTRY.md` internal links (`astro.md`, trimmed `appeeky-keywords.md`) resolve.
- No runtime/code path to exercise — this is documentation and skill-instruction content only. Astro's MCP tool schemas were already verified directly against the live tool list before this design was written.

## Out of Scope

- Any change to Appeeky-only skills or capabilities (reviews, intelligence, screenshots, market data, ASC Connect) — these are unaffected.
- Adding new capabilities Astro offers but Appeeky never had (e.g., keyword tagging/notes) beyond documenting them in `astro.md` — no skill currently requires tag/note workflows, so no skill body changes are proposed for those tools.
