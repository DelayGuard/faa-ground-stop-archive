# Reconciliation & Audit Report — FAA Ground Stop & GDP Advisory Archive (v1.0.0)

- **Checked / Built:** Friday, December 25, 2026, 5:22 PM ET

---

## 1. Before vs. After Day Coverage (2000-01-01 through 2026-12-25)

| Metric | Before (25 Dec 2026, 3:20 PM ET) | After (25 Dec 2026, 5:06 PM ET) | Delta |
|---|---:|---:|---:|
| Date range covered | 2000-01-01 to 2026-12-01 | 2000-01-01 to 2026-12-25 | +24 days |
| Calendar days in range | 9,832 | 9,856 | +24 |
| `completed` days in cursor | 9,351 | 9,854 | +503 |
| `incomplete` days in cursor | 481 | **0** | **-481 (100% recovered)** |
| `open` days (fetched & parsed, Dec 24–25) | 0 | 2 | +2 |
| Daily JSONL files with >=1 advisory | 8,262 | 8,292 | +30 |
| Raw parsed advisory rows (all scopes) | 195,796 | 197,917 | +2,121 |

### Root causes resolved during the 481-day repair
1. **Transient network failures (2019–2026):** Re-fetched cleanly from `fly.faa.gov/adv` with polite pacing (`0.22s–0.4s`) and exponential backoff.
2. **Legacy blank control-element headers (2000–2006):** Older advisories such as `ATCSCC ADVZY 146 02/25/2000 GROUND STOP CANCELLATION` omit the control-element token between the advisory number and date. Updated `_HEADER_RE` in `dg_faa/adv.py` to make the control element optional.
3. **Non-standard agency prefixes (16 days, 2001–2011):** Real FAA advisories on `2001-12-18` (`?????? ADVZY`), `2011-01-17` and `2011-01-18` (`TCSCC ADVZY`, missing leading `A`), and 2004–2006 NAV CANADA / `CYYZ/CZY ADVZY` entries failed the strict `ATCSCC` prefix check. Widened `_HEADER_RE` in `dg_faa/adv.py`; all 65 existing unit tests in `tests/` pass.

### Two US airport days recovered after the coverage audit

The 5:06 PM ET audit marked every cursor day complete or open, but two days with US airport Ground Stops had no daily JSONL and therefore no rows in the release:

- **2009-11-09:** fetched and parsed on 25 Dec 2026. The FAA list has `023 EWR/ZNY CDM GROUND STOP` and `024 EWR/ZNY CDM GS CNX`. Both are now in the daily JSONL (2 US airport advisory rows) and form 1 unique EWR Ground Stop.
- **2019-09-25:** the saved list has 14 GS/GDP advisories. Eleven detail pages were already on disk; `047 LGA/ZNY CDM GROUND STOP`, `002 MSP/ZMP CDM GS CNX`, and `001 DFW/ZFW CDM GROUND DELAY PROGRAM CNX` were missing and were fetched. All 14 are now in the daily JSONL. They add 6 unique Ground Stops (EWR twice, plus LGA, PHL, JFK, and TEB). The DFW and MSP cancels close programs that started on 2019-09-24.

After that recovery, daily JSONL files with at least one advisory rose from 8,292 to 8,294. A scan of saved raw days found no remaining day with US airport advisory pages and no daily JSONL. **2009-02-02** still has 3 raw pages and no daily JSONL because those pages are nationwide `TRS ONLY` Ground Stop advisories (`DESTINATION AIRPORT: ALL`), which are outside the US airport tables. Cursor status is 9,854 completed days plus 2 open days (24–25 Dec 2026).

### Zero-advisory days verification
- **2000-01-01 to 2000-02-23 (54 days):** All 54 days returned HTTP 200 with `NO ADVISORIES MATCH` on `fly.faa.gov/adv`. The FAA's online ATCSCC Advisory Database begins on **2000-02-24**.
- **2000-02-24 to 2026-12-23 (1,508 zero-GS/GDP days):** All 1,508 days returned valid HTTP 200 list pages with zero GS/GDP advisories (e.g. fair-weather days and 2020 pandemic low-traffic days). Zero failed fetches remain.

---

## 2. Row Accounting: Raw JSONL -> US Advisories -> Unique Programs -> Summary

| Stage | Count | Notes |
|---|---:|---|
| Raw parsed JSONL rows (8,294 daily files) | **197,933** | All scopes and countries from ATCSCC |
| Excluded: `scope == "group"` (e.g. `IAD/DCA/BWI`, `EWR/LGA`) | -1,212 | Multi-airport group advisories |
| Excluded: `scope == "facility"` (e.g. `ATCSCC`, ARTCCs) | -1,119 | Facility-level advisories |
| Excluded: `scope == "nationwide"` | -183 | Nationwide advisories |
| Excluded: non-US airports (e.g. `CYYZ` 2,888, `CYUL` 1,410, `CYVR` 660, `CYYC` 412, `YYZ` 84, `MYNN` 46) | -5,734 | Non-US 4-char ICAO & non-US 3-char IATA codes |
| **US Domestic Airport Advisories (`faa_ground_stops_gdp_advisories`)** | **189,685** | **109,659 GS + 80,026 GDP across 341 US airports** |
| Excluded from program creation: `event_kind == "proposed"` | -11,924 | Kept in `advisories`; not activated programs |
| Excluded from program creation: unmatched orphan `cancel` advisories | -5,303 | Cancels with no prior active program within window |
| Operational advisories collapsed into unique programs | 172,458 | Average 2.46 advisories per unique program |
| **Unique Programs (`faa_ground_stops_gdp_programs`)** | **70,182** | **46,372 GS + 23,810 GDP** at 330 US airports (50,044 with explicit cancel; 63,878 with valid duration) |
| **Airport-Year Summary (`faa_ground_stops_gdp_by_airport_year`)** | **2,341 rows** | `SUM(total_programs) = 70,182` (exact match) |

---

## 3. Spot-Checks Against Raw FAA HTML (`raw/adv/YYYY-MM-DD/advn-NNN.html.gz`)

Every spot-checked program below was verified directly against the archived raw FAA ATCSCC HTML page on disk:

1. **`LGA-GS-2026-12-24-047` (Christmas Eve 2026 wind Ground Stop):**
   - Collapsed **7 consecutive advisories** (`ADVZY 047, 048, 050, 058, 060, 063, 069`) into 1 continuous Ground Stop.
   - Start `2026-12-24T12:52:00Z`, end `2026-12-24T17:00:00Z`, duration **248 min**, max avg delay **98 min**, max delay **235 min**, reason `WEATHER / WIND`.
   - Raw HTML header verified: `ATCSCC ADVZY 047 LGA/ZNY 12/24/2026 CDM GROUND STOP`.
2. **`EWR-GDP-2026-12-24-076` (Christmas Eve 2026 wind GDP):**
   - Collapsed **2 advisories** (issue `ADVZY 076` + cancel `ADVZY 112`; proposed `ADVZY 074` kept in advisories only).
   - Start `2026-12-24T16:00:00Z`, actual cancel end `2026-12-24T23:06:00Z`, duration **426 min**, max avg delay **216 min**, max delay **685 min**, reason `WEATHER / WIND`.
   - Raw HTML header verified: `ATCSCC ADVZY 076 EWR/ZNY 12/24/2026 CDM GROUND DELAY PROGRAM`.
3. **`EWR-GDP-2026-11-29-111` (Recovered from incomplete-day repair):**
   - Issue `ADVZY 111`, start `2026-11-29T21:45:00Z`, end `2026-11-30T03:59:00Z`, duration **374 min**, max avg delay **71 min**, max delay **153 min**, reason `VOLUME / VOLUME`.
   - Raw HTML header verified: `ATCSCC ADVZY 111 EWR/ZNY 11/29/2026 CDM GROUND DELAY PROGRAM`.
4. **`SFO-GS-2011-01-17-027` (Recovered via `TCSCC` header fix; legacy null-timestamp check):**
   - Collapsed **6 advisories**; the parser stored no start/end timestamps for these legacy advisories, although the raw text includes a period such as `171555-171900`. `start_utc`, `end_utc`, and `duration_min` are `null`. `end_utc` is not the midnight placeholder `2011-01-17T00:00:00Z`.
   - Raw HTML header verified: `ATCSCC ADVZY 027 SFO/ZOA 01/17/2011 GROUND STOP`.

---

## 4. Automated Sanity Checks

All checks enforced by the release build script passed with exit code 0:
- Exact schema match on all 3 tables (zero schema drift).
- Zero null or duplicate primary keys (`record_id`, `program_id`).
- All dates within `2000-02-24..2026-12-25`.
- All 341 airport codes match US 3-character FAA/IATA regex and exclude non-US codes.
- CSV and Parquet row counts match 100% (`189,685` advisories, `70,182` programs).
- `SUM(total_programs)` in airport-year summary equals `70,182` exactly.
- No program has a blank `start_utc` and an `end_utc` of midnight UTC (`T00:00:00Z`). The 793 legacy placeholder midnight end times are null.
- `sha256sum -c SHA256SUMS.txt` passes on every file in the release folder.
