# Provenance: Utah 2025 Second Special Session

This repo is the archive of one finished legislative session: **Utah 2025 Second Special Session**
(OpenStates session id `2025S2`, 2025-12-09 to 2025-12-12). It holds only that session's folder:

    country:us/state:ut/sessions/2025S2/

| | |
|---|---|
| Bills | 5 |
| Files | 37 |
| Bills with roll-call votes | 5 |
| OpenStates' count when copied | 5 (API 2026-11-28) |
| Copied from | [`govbot-history/ut-legislation-data`](https://github.com/govbot-history/ut-legislation-data) (until 2026-11-27: `govbot-data/ut-legislation`) |
| Source commit | [`69fe59391f4709e2ad0fb06d6768a5ca806fb98b`](https://github.com/govbot-history/ut-legislation-data/tree/69fe59391f4709e2ad0fb06d6768a5ca806fb98b) (2026-11-25T02:06:00-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/ut-legislation-scraper`](https://github.com/govbot-history/ut-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/ut-legislation-data.git src
    git -C src checkout 69fe59391f4709e2ad0fb06d6768a5ca806fb98b
    diff -r src/country:us/state:ut/sessions/2025S2 country:us/state:ut/sessions/2025S2   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
