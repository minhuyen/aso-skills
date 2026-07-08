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
