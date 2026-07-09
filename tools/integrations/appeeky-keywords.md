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
