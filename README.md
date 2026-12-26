# FAA Ground Stop & Ground Delay Program Advisory Archive (2000–present)

**Version:** 1.0.0 (25 December 2026). Release: https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.0.0  
**Concept DOI (cite all versions):** [10.5281/zenodo.25643611](https://doi.org/10.5281/zenodo.25643611)  
**Version DOI (v1.0.0):** [10.5281/zenodo.25643612](https://doi.org/10.5281/zenodo.25643612)  
**Also available at:** [Zenodo](https://zenodo.org/records/25643612) · [GitHub release](https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.0.0) · [Kaggle](https://www.kaggle.com/datasets/delayguard/faa-ground-stop-and-gdp-archive-2000-present) · [Hugging Face](https://huggingface.co/datasets/delayguard/faa-ground-stop-archive)  
**Coverage:** February 24, 2000 through December 25, 2026 (9,856 / 9,856 calendar days checked; 0 incomplete days). The previously missing US airport days 2009-11-09 and 2019-09-25 are included. 2009-02-02 has only nationwide TRS ONLY advisories, which are outside the US airport tables.  
**Scope:** US domestic airports only (341 unique US airports in the advisories table; 330 in the unique-program tables)  
**Source:** FAA Air Traffic Control System Command Center (ATCSCC) Advisory Database (`https://www.fly.faa.gov/adv/adv_list`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Prepared by:** Matt van Arnhem, airline pilot and founder, DelayGuard (`https://www.delayguard.ai`)

---

## Why this dataset exists

The FAA publishes Ground Stop (GS) and Ground Delay Program (GDP) advisories one day at a time as HTML pages on `fly.faa.gov/adv`, with no bulk CSV download and no unique-program grouping. When a single storm hits Newark or LaGuardia, the FAA often issues five to ten consecutive advisories (initial issue, revisions, extensions, and cancellation) for the same disruption.

DelayGuard parsed the entire public ATCSCC archive from 2000 through December 25, 2026, filtered to US domestic airports, and collapsed consecutive advisories into **unique Ground Stops and Ground Delay Programs** so journalists, researchers, and aviation analysts can cite accurate event counts, durations, reasons, and delay figures—with every advisory linked back to its original FAA URL.

---

## Headline findings (2000–2026, verified 25 Dec 2026, 5:22 PM ET)

- **70,182 unique FAA traffic-management programs** at 330 US airports (**46,372 Ground Stops** and **23,810 Ground Delay Programs**), deduplicated from **189,685 US airport-level advisories** at 341 US airports.
- **Most Ground-Stopped US airports (2000–2026):**
  1. **Newark (EWR):** 4,184 Ground Stops (7,348 total GS + GDP programs — #1 overall)
  2. **LaGuardia (LGA):** 3,661 Ground Stops (6,051 total)
  3. **Chicago O'Hare (ORD):** 2,996 Ground Stops (4,871 total)
  4. **Philadelphia (PHL):** 2,793 Ground Stops (4,375 total)
  5. **Atlanta (ATL):** 2,463 Ground Stops (3,371 total)
- **#1 US airport for Ground Delay Programs (2000–2026):** **San Francisco (SFO)** with **3,612** unique GDPs (ahead of EWR's 3,164 and LGA's 2,390); the most common cited reason is low ceilings.
- **2025 set the 27-year record:** **3,799** unique programs (2,338 GS + 1,461 GDP), surpassing the prior 2007 peak (3,427). **2026 (through Dec 25)** stands at **3,336** unique programs (2,064 GS + 1,272 GDP), already the 4th-highest year since 2000.
- **Typical duration:** Median Ground Stop lasts **70 minutes** (mean 86.2 min); median Ground Delay Program lasts **319 minutes (~5.3 hours)** (mean 359.6 min), across the 63,878 programs with valid start and end timestamps.
- **Top cited cause:** `WEATHER / THUNDERSTORMS` (16,724 programs), followed by `WEATHER / LOW CEILINGS` (8,842) and `WEATHER / WIND` (6,891).

---

## Files in this release

| File | Rows | Description |
|---|---:|---|
| `faa_ground_stops_gdp_programs.csv` / `.parquet` | 70,182 | **Start here.** One row per unique Ground Stop or Ground Delay Program. |
| `faa_ground_stops_gdp_by_airport_year.csv` | 2,341 | Datawrapper-ready summary by year and US airport. |
| `faa_ground_stops_gdp_advisories.csv` / `.parquet` | 189,685 | Raw parsed US airport-level advisories (including `proposed` notices and every update/cancel). |
| `datapackage.json` | — | Frictionless Data descriptor (v1.0.0, CC BY 4.0). |
| `DATA_DICTIONARY.md` | — | Column definitions, types, units, null handling, and dedupe rule. |
| `RECONCILIATION.md` | — | Before/after coverage audit, excluded counts, and raw-HTML spot-checks. |
| `LICENSE` | — | Creative Commons Attribution 4.0 International (CC BY 4.0). |
| `CITATION.cff` | — | Citation metadata (Citation File Format 1.2.0). |
| `SHA256SUMS.txt` | — | SHA-256 checksums for every file in the release. |

---

## Caveats & methodology notes

- **Archive start date:** The public FAA ATCSCC online database returns `NO ADVISORIES MATCH` for January 1 – February 23, 2000 (54 days). The earliest published advisory in the database is **February 24, 2000**.
- **2026 partial-year note:** 2026 covers January 1 through December 25, 2026 (24–25 Dec remain open days that may still receive late-day advisories until closed).
- **FAA advisory delays vs. DOT/BTS on-time arrivals:** `avg_delay_min` and `max_delay_min` in this dataset are FAA ATCSCC program delay figures at the time of the advisory. They are distinct from the official US Department of Transportation (BTS) on-time definition of a flight arriving 15 or more minutes behind schedule.
- **US domestic scope:** Canadian (`CYYZ`, `CYUL`, `CYVR`, `CYYC`, `YYZ`), Caribbean/Mexican (`MYNN`, `MMMX`), multi-airport group, ARTCC facility, and nationwide advisories are excluded from these US airport-level tables (exact counts in `RECONCILIATION.md`).

---

## Sample citation

> DelayGuard (2026). *FAA Ground Stop & Ground Delay Program Advisory Archive (2000–2026)*, version 1.0.0. Compiled from the FAA ATCSCC Advisory Database (`fly.faa.gov/adv`). Licensed under CC BY 4.0. Available at https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.0.0. Concept DOI: https://doi.org/10.5281/zenodo.25643611.

---

## Press & data desk contact

- **Spokesperson:** Matt van Arnhem — Founder & Airline Pilot, DelayGuard
- **Email:** `info@delayguard.ai`
- **Website:** `https://www.delayguard.ai/press` | `https://www.delayguard.ai/data`
- **US Mailing Address:** DelayGuard, 500 Westover Dr #38952, Sanford, NC 27330
