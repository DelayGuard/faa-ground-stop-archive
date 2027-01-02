# FAA Ground Stop & Ground Delay Program Advisory Archive (2000–2026)

**Version:** 1.1.0 (2 January 2027). Release: https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.1.0  
**This version completes 2026 and replaces 1.0.1, which ran to December 28, 2026.** Please do not use figures from 1.0.0, which was incomplete.  
**Concept DOI (always points to the newest version):** [10.5281/zenodo.25643611](https://doi.org/10.5281/zenodo.25643611)  
**Version DOI (v1.1.0):** [10.5281/zenodo.25894891](https://doi.org/10.5281/zenodo.25894891)  
**Also available at:** [Zenodo](https://zenodo.org/records/25894891) · [GitHub release](https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.1.0) · [Kaggle](https://www.kaggle.com/datasets/delayguard/faa-ground-stop-and-gdp-archive-2000-present) · [Hugging Face](https://huggingface.co/datasets/delayguard/faa-ground-stop-archive)  
**Coverage:** February 24, 2000 through December 31, 2026. The FAA's daily list was read for every day in this period.  
**Scope:** US airports only (295 airports in the advisories table; 293 in the program tables)  
**Source:** FAA Air Traffic Control System Command Center (ATCSCC) Advisory Database (`https://www.fly.faa.gov/adv/adv_list`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Prepared by:** Matt van Arnhem, airline pilot and founder, DelayGuard (`https://www.delayguard.ai`)

---

## Why this dataset exists

The FAA publishes Ground Stop (GS) and Ground Delay Program (GDP) advisories one day at a time as web pages on `fly.faa.gov/adv`, with no bulk CSV download and no grouping by program. When a single storm hits Newark or LaGuardia, the FAA often issues five to ten advisories in a row (first notice, revisions, extensions, cancellation) for the same disruption.

DelayGuard collected the public ATCSCC advisories from 2000 through December 31, 2026, kept the US airports, and grouped consecutive advisories into **unique Ground Stops and Ground Delay Programs**, so journalists, researchers and aviation analysts can cite event counts, durations, reasons and delay figures. Every advisory links back to its original FAA page.

---

## What changed in 1.1.0

- **The year 2026 is now complete.** Added: 52 US advisories from December 29 to 31, 2026, plus one cancellation notice of January 1, 2027 that ends a Las Vegas program of December 31. That gives 19 new programs.
- **Three programs of December 28 got their real end time.** Version 1.0.1 stopped while they were still running: `SFO-GDP-2026-12-28-072` (899 to 908 minutes), `EWR-GDP-2026-12-28-105` (614 to 486) and `SAN-GDP-2026-12-28-126` (359 to 260).
- **Nothing else changed.** Every advisory of version 1.0.1 is still there, unaltered, and every other program is the same. The columns and file names are the same too. No new test notices were found in the added days.

| | 1.0.1 | 1.1.0 |
|---|---:|---:|
| Unique programs | 80,957 | 80,976 |
| Ground Stops | 53,821 | 53,830 |
| Ground Delay Programs | 27,136 | 27,146 |
| US advisories | 223,729 | 223,782 |

## What changed in 1.0.1 (29 December 2026)

- **Missing advisories added.** Version 1.0.0 missed 35,087 US advisories on 3,227 days. On 1,272 of those days it had no rows at all, although the FAA lists US ground stops or delay programs.
- **FAA test notices removed.** 976 advisories that belong to FAA test or training programs are out.
- **Non-airport entries removed.** Airline-wide stops that were filed under an airline code, a few non-US airports, and entries that were not an airport. Nine airport codes with a typing error in the FAA notice are corrected.
- **Wrong reasons cleared.** 4,304 cancellation notices carried a sentence fragment ("AN ACTIVE AFP COMMENTS") as the reason. That field is now empty.
- **Three days added:** December 26 to 28, 2026.
- **The claim that 2025 set the record was wrong and is withdrawn.** 2025 ranks fifth.
- **Files have clearer names.** The columns are the same as in 1.0.0.

| | 1.0.0 | 1.0.1 |
|---|---:|---:|
| Unique programs | 70,182 | 80,957 |
| Ground Stops | 46,372 | 53,821 |
| Ground Delay Programs | 23,810 | 27,136 |
| US advisories | 189,685 | 223,729 |

Details are in `RECONCILIATION.md`. Every removed or corrected notice is listed in `removed_test_notices_and_corrected_airport_codes.csv`.

---

## Headline findings (2000 to 2026)

- **80,976 unique programs** at 293 US airports: **53,830 Ground Stops** and **27,146 Ground Delay Programs**, from 223,782 US airport advisories.
- **Airports with the most Ground Stops:**
  1. **Newark (EWR):** 4,867 (8,526 including Ground Delay Programs, the most of any airport)
  2. **LaGuardia (LGA):** 4,209 (6,972)
  3. **Chicago O'Hare (ORD):** 3,537 (5,754)
  4. **Philadelphia (PHL):** 3,285 (5,115)
  5. **Atlanta (ATL):** 2,943 (4,027)
- **Airport with the most Ground Delay Programs:** **San Francisco (SFO)** with **4,166**, ahead of EWR (3,659) and LGA (2,763). The most common stated reason at SFO is low ceilings.
- **Busiest years:** 2008 (4,013), 2007 (4,006), 2004 (3,884), 2005 (3,840), **2025 (3,776)** and **2026 (3,705)**. 2025 and 2026 are the two busiest years since 2008.
- **Ground Delay Programs:** 2025 (1,440) and 2026 (1,420) have the most of any year since 2000.
- **Typical duration:** the median Ground Stop lasts **70 minutes** (mean 85.8) and the median Ground Delay Program **324 minutes, about 5.4 hours** (mean 363.1), across the 73,422 programs with a usable start and end time.
- **Most common stated reasons:** `WEATHER / THUNDERSTORMS` (18,962 programs), `WEATHER / LOW CEILINGS` (10,289) and `WEATHER / WIND` (8,023).

| Year | Ground Stops | Ground Delay Programs | Total |
| --- | ---: | ---: | ---: |
| 2000 (from 24 Feb) | 2,360 | 940 | 3,300 |
| 2001 | 2,097 | 876 | 2,973 |
| 2002 | 1,925 | 615 | 2,540 |
| 2003 | 2,146 | 808 | 2,954 |
| 2004 | 2,767 | 1,117 | 3,884 |
| 2005 | 2,556 | 1,284 | 3,840 |
| 2006 | 2,288 | 1,228 | 3,516 |
| 2007 | 2,767 | 1,239 | 4,006 |
| 2008 | 2,719 | 1,294 | 4,013 |
| 2009 | 2,211 | 1,130 | 3,341 |
| 2010 | 1,630 | 866 | 2,496 |
| 2011 | 1,721 | 926 | 2,647 |
| 2012 | 1,468 | 818 | 2,286 |
| 2013 | 1,588 | 989 | 2,577 |
| 2014 | 1,681 | 1,007 | 2,688 |
| 2015 | 1,691 | 1,073 | 2,764 |
| 2016 | 1,624 | 1,105 | 2,729 |
| 2017 | 1,850 | 1,250 | 3,100 |
| 2018 | 2,037 | 1,243 | 3,280 |
| 2019 | 2,234 | 1,258 | 3,492 |
| 2020 | 598 | 258 | 856 |
| 2021 | 1,489 | 496 | 1,985 |
| 2022 | 1,897 | 711 | 2,608 |
| 2023 | 1,942 | 756 | 2,698 |
| 2024 | 1,923 | 999 | 2,922 |
| 2025 | 2,336 | 1,440 | 3,776 |
| 2026 | 2,285 | 1,420 | 3,705 |

---

## Files in this release

| File | Rows | What it holds |
|---|---:|---|
| `faa_ground_stops_and_ground_delay_programs_2000_2026.csv` / `.parquet` | 80,976 | **Start here.** One row per unique Ground Stop or Ground Delay Program. |
| `faa_ground_stops_and_delay_programs_by_airport_and_year_2000_2026.csv` | 2,332 | Number of programs per airport per year. |
| `faa_ground_stop_and_delay_program_advisories_2000_2026.csv` / `.parquet` | 223,782 | One row per FAA notice per US airport, including proposed programs, updates and cancellations. |
| `removed_test_notices_and_corrected_airport_codes.csv` | 1,137 | Every notice that was removed or given a corrected airport code, with the reason and the FAA link. |
| `DATA_DICTIONARY.md` | | Column definitions, units, empty values and the grouping rule. |
| `RECONCILIATION.md` | | How the data was checked, what was wrong in 1.0.0, and known limits. |
| `datapackage.json` | | Frictionless Data descriptor. |
| `CITATION.cff` | | Citation details. |
| `LICENSE` | | CC BY 4.0. |
| `SHA256SUMS.txt` | | Checksums for every file. |

---

## Caveats

- **Start of the archive:** the FAA's online database has no advisories for January 1 to February 23, 2000. The first is dated February 24, 2000.
- **Days are in UTC:** a program belongs to the UTC date of its first notice, so a program that started on the evening of December 31, 2026 in the US, but on January 1 in UTC, is not in this archive.
- **The last days of 2026** were read on January 1, 2027 and their daily lists again on January 2, 2027, without changes. The FAA can still correct a notice later.
- **Two empty days at the FAA:** the FAA's own list shows no advisories at all for August 24 and 25, 2025.
- **FAA delay figures are not airline on-time figures:** `avg_delay_min` and `max_delay_min` are the FAA's program delays when the notice was sent. The US Department of Transportation counts a flight as late when it arrives 15 or more minutes behind schedule.
- **Stops for one airline at one airport are included** when the FAA issued them for that airport. Stops of one airline's whole network are not.
- **Older years have gaps in the times:** many programs before 2017 have no usable duration, above all in 2000 to 2003 and in 2006. Durations are most reliable from 2017 on.
- **US scope:** Canadian, Mexican and Caribbean airports outside the US, multi-airport group notices, air traffic centers and nationwide notices are left out.
- Not for flight operations.

---

## Sample citation

> DelayGuard (2027). *FAA Ground Stop & Ground Delay Program Advisory Archive (2000–2026)*, version 1.1.0. Compiled from the FAA ATCSCC Advisory Database (`fly.faa.gov/adv`). Licensed under CC BY 4.0. Available at https://github.com/DelayGuard/faa-ground-stop-archive/releases/tag/v1.1.0. Concept DOI: https://doi.org/10.5281/zenodo.25643611.

---

## Press & data desk contact

- **Spokesperson:** Matt van Arnhem — Founder & Airline Pilot, DelayGuard
- **Email:** `info@delayguard.ai`
- **Website:** `https://www.delayguard.ai/press` | `https://www.delayguard.ai/data`
- **US Mailing Address:** DelayGuard, 500 Westover Dr #38952, Sanford, NC 27330
