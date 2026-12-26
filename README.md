
# FlipForge UK

**FlipForge UK** is a private, internal Discord alert bot that monitors newly listed UK consumer electronics across online marketplaces (including eBay UK via the official Buy Browse API) to surface underpriced resale opportunities.

## Purpose & Flow

1. **Scheduled Rotating Scans:** Every 90 seconds, the bot queries a rotating batch of 4 search categories (out of 12 total) using the eBay Buy Browse API (`/item_summary/search`, `EBAY_GB`). This completes a full cycle every ~4.5 minutes while keeping request volume low and evenly distributed.
2. **Filtering & Deduplication:** Results are filtered locally to exclude accessories, collectibles/figures, non-GBP listings, and faulty items. Previously alerted items are skipped via a local deduplication store (`seen_listings.json`).
3. **Price Comparison & Caching:** Matched hardware listings are evaluated against locally cached market averages (`sold_comps_cache.json`, **6-hour TTL**) to minimise repeat API calls.
4. **Alerts:** Qualified deals with estimated profit margins are posted privately to authorised Discord users with links back to the original marketplace listing.

## API Efficiency & Rate-Limit Safeguards

- **Rotating 4-Feed Cadence:** Processes 4 categories per tick instead of sweeping all 12 categories simultaneously.
- **6-Hour Local Caching:** Stores price comparison data locally for 6 hours to avoid redundant lookups.
- **Automatic Circuit Breaker:** If an `HTTP 429` response is returned, all eBay Browse API requests pause automatically for 15 minutes (or longer if `Retry-After` is specified).
- **Concurrency Limits:** Requests are throttled to prevent bursts or overlapping scan loops.

## Data Handling & Privacy

- **No PII Stored:** FlipForge UK does not collect, store, or process eBay buyer/seller personal data, usernames, addresses, or account credentials.
- **Minimal Local Storage:** Only public listing metadata (title, price, URL, and cached category averages) is retained locally for deduplication and profit estimation.
- **Credentials Excluded:** All API keys, OAuth secrets, and Discord tokens are loaded exclusively from local environment variables and are never committed to this repository.

## Forecasted Usage

- **Marketplace:** `EBAY_GB` (Production)
- **API:** eBay Buy Browse API (`/item_summary/search`)
- **Estimated Call Volume:** ~25,000 calls/day (requested growth limit to support reliable rotation and growth across all 12 categories).
