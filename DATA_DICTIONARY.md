# Data Dictionary: FAA Ground Stop & Ground Delay Program Advisory Archive (v1.1.0)

- **Coverage:** 2000-02-24 through 2026-12-31 (US airports only; 295 unique 3-character FAA/IATA airport codes in the advisories table; 293 in the program tables)
- **Source:** Public FAA Air Traffic Control System Command Center (ATCSCC) Advisory Database (`https://www.fly.faa.gov/adv/adv_list`)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Creator:** Matt van Arnhem, DelayGuard (`info@delayguard.ai`)
- **Checked / Built:** 2 January 2027

---

## 1. `faa_ground_stop_and_delay_program_advisories_2000_2026.csv` / `.parquet`

One row per parsed US domestic airport-level Ground Stop (`GS`) or Ground Delay Program (`GDP`) advisory (223,782 rows). Includes `proposed` planning advisories as well as `issue`, `update`, `extension`, and `cancel` advisories. **Do not count rows in this table as unique events** — use `faa_ground_stops_and_ground_delay_programs_2000_2026` for event counts.

| Column | Type | Unit / Format | Null handling & notes |
|---|---|---|---|
| `record_id` | string | `atcscc-adv\|YYYY-MM-DD\|NNN\|APT\|TYPE\|KIND` | Primary key; never null, unique. |
| `advisory_date` | date | `YYYY-MM-DD` (UTC) | Database listing date on `fly.faa.gov/adv`. Never null. One row is dated 2027-01-01: the cancellation that ends `LAS-GDP-2026-12-31-100`. |
| `advisory_number` | string | 3-digit zero-padded (`001`–`999`) | Daily sequence number assigned by ATCSCC. |
| `advisory_ref` | string | Free text | Header reference, e.g. `ATCSCC ADVZY 076 EWR/ZNY 12/24/2026`. |
| `airport` | string | 3-char US FAA/IATA code | Uppercase US airport code (e.g. `EWR`, `LGA`, `ORD`, `SFO`, `TEB`). Never null. |
| `program_type` | string | Enum: `GS`, `GDP` | `GS` = Ground Stop; `GDP` = Ground Delay Program. Never null. |
| `event_kind` | string | Enum: `issue`, `update`, `extension`, `cancel`, `proposed` | Lifecycle stage parsed from advisory title and body fields. Never null. |
| `reason` | string | Uppercase text | Impacting condition / reason (e.g. `WEATHER / THUNDERSTORMS`, `WEATHER / WIND`, `VOLUME / VOLUME`). Null when omitted (common on cancel advisories). |
| `sent_utc` | datetime | ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`) | Advisory signature timestamp. Null on legacy advisories without a `SIGNATURE` trailer. |
| `start_utc` | datetime | ISO-8601 UTC | Planned program start time (or cancellation effective time on `cancel` advisories). Null when omitted. |
| `end_utc` | datetime | ISO-8601 UTC | Planned program end time. Null when omitted or `UNTIL FURTHER NOTICE`. |
| `effective_start_utc` | datetime | ISO-8601 UTC | Advisory validity window start (`EFFECTIVE TIME`). Null on legacy advisories without trailer. |
| `effective_end_utc` | datetime | ISO-8601 UTC | Advisory validity window end (`EFFECTIVE TIME`). Null on legacy advisories without trailer. |
| `avg_delay_min` | integer (Int64) | Minutes | FAA-reported average delay in minutes. Null when not reported (e.g. cancels or older advisories). |
| `max_delay_min` | integer (Int64) | Minutes | FAA-reported maximum delay in minutes. Null when not reported. |
| `rate` | string | Arrivals/hour (or schedule string) | Program arrival rate (`PROGRAM RATE` / `PROGRAM AAR`) when reported, mainly on GDPs. Null otherwise. |
| `until_further_notice` | boolean | `true` / `false` | `true` if advisory body states `UNTIL FURTHER NOTICE`. |
| `ga_only` | boolean | `true` / `false` | `true` if advisory restricts general aviation only. |
| `source_url` | string (URI) | HTTPS URL | Direct link to the original FAA ATCSCC advisory detail page on `fly.faa.gov/adv`. |

---

## 2. `faa_ground_stops_and_ground_delay_programs_2000_2026.csv` / `.parquet`

One row per deduplicated unique Ground Stop or Ground Delay Program at a US domestic airport (80,976 rows: 53,830 GS, 27,146 GDP).

| Column | Type | Unit / Format | Null handling & notes |
|---|---|---|---|
| `program_id` | string | `{APT}-{TYPE}-{YYYY-MM-DD}-{FIRST_ADVN}` | Primary key; never null, unique (e.g. `EWR-GDP-2026-12-24-076`). |
| `airport` | string | 3-char US FAA/IATA code | Uppercase US airport code. Never null. |
| `program_type` | string | Enum: `GS`, `GDP` | `GS` = Ground Stop; `GDP` = Ground Delay Program. Never null. |
| `advisory_date` | date | `YYYY-MM-DD` (UTC) | UTC date of the first operational advisory in the program. Never null. |
| `first_advisory_num` | string | 3-digit zero-padded | ATCSCC advisory number that opened the program. |
| `cancel_advisory_num` | string | 3-digit zero-padded | ATCSCC advisory number that cancelled the program, or null if it expired naturally without an explicit cancel advisory. |
| `reason` | string | Uppercase text | First non-null impacting condition reported for the program. Null if none of the advisories in the program stated a reason. |
| `start_utc` | datetime | ISO-8601 UTC | Program start time: first advisory's `start_utc`, else `effective_start_utc`, else `sent_utc`. Null if none of those three timestamps existed on the raw advisory. |
| `end_utc` | datetime | ISO-8601 UTC | Actual cancellation time (`cancel.start_utc`, else `cancel.sent_utc`, else `cancel.effective_start_utc`) if cancelled; otherwise latest planned `end_utc` across the program's advisories. Null if no end timestamp existed. When the parser stored no timestamp for a legacy cancel advisory, `end_utc` is the latest planned end if one was stored on the program's advisories; otherwise `end_utc` is null. It is never filled with midnight UTC on the advisory date. In 6,834 mostly older programs no end time could be read, so `end_utc` and `duration_min` are null. |
| `duration_min` | integer (Int64) | Minutes | `round((end_utc - start_utc) / 60)`. Null if either timestamp is missing or if the raw interval exceeds 48 hours (2,880 min; 30 anomalous raw intervals nulled). If a program was cancelled before its planned start, `end_utc` is clamped to `start_utc` (`duration_min = 0`). |
| `max_avg_delay_min` | integer (Int64) | Minutes | Peak FAA-reported `avg_delay_min` across all advisories in the program. Null if never reported. |
| `max_delay_min` | integer (Int64) | Minutes | Peak FAA-reported `max_delay_min` across all advisories in the program. Null if never reported. |
| `advisory_count` | integer (Int64) | Count | Number of operational advisories (`issue`, `update`, `extension`, `cancel`) collapsed into this program. Minimum 1. |

---

## 3. `faa_ground_stops_and_delay_programs_by_airport_and_year_2000_2026.csv`

Summary table (2,332 rows) aggregating unique programs from `faa_ground_stops_and_ground_delay_programs_2000_2026` by calendar year and US airport.

| Column | Type | Unit / Format | Null handling & notes |
|---|---|---|---|
| `year` | integer (Int64) | 4-digit year (`2000`–`2026`) | UTC calendar year of `advisory_date`. |
| `airport` | string | 3-char US FAA/IATA code | Uppercase US airport code. |
| `gs_programs` | integer (Int64) | Count | Unique Ground Stop programs at this airport in this year. |
| `gdp_programs` | integer (Int64) | Count | Unique Ground Delay Programs at this airport in this year. |
| `total_programs` | integer (Int64) | Count | `gs_programs + gdp_programs`. Sums across all rows to 80,976 (exact match to the programs table). |
| `top_reason` | string | Uppercase text | Most frequently cited non-null `reason` for programs at this airport in this year (null if no program had a reason). |

---

## Deduplication & Scope Rules

1. **US domestic airports only:** Retains `scope == "airport"` rows whose `airport` is a 3-character US FAA/IATA code (`^[A-Z0-9]{3}$`), excluding non-US airports (e.g. `CYYZ`, `CYUL`, `CYVR`, `CYYC`, `YYZ`, `MYNN`) and non-airport facility/group/nationwide rows.
2. **Proposed advisories kept separate:** `event_kind == "proposed"` advisories (17,273 rows) are preserved in `advisories` for transparency but excluded from `programs`, because a proposed GDP/GS may never be activated.
3. **Chronological program grouping per `(airport, program_type)`:**
   - Operational advisories (`issue`, `update`, `extension`, `cancel`) are ordered chronologically by `sent_utc` (falling back to `effective_start_utc`, `start_utc`, then `advisory_date`).
   - An `issue`, `update`, or `extension` **continues** the active program if its timestamp is `<= active.planned_end_utc + 30 minutes` (or, if `planned_end_utc` is null, within 4 hours for `GS` / 8 hours for `GDP` of the previous advisory). Otherwise it closes the prior program and starts a new one.
   - A `cancel` advisory closes the active program if it arrives within 4 hours of the active program's `planned_end_utc` (or last advisory timestamp), setting `end_utc` to the cancellation effective time (`cancel.start_utc`, else `cancel.sent_utc`). Unmatched orphan cancels (4,959 rows) are counted in `RECONCILIATION.md` and do not fabricate synthetic programs.
4. **FAA test and training notices are left out** (since 1.0.1), together with the other notices of the same test program. Stops of one airline's whole network and entries that are not a US airport are left out too.

---

## 4. `removed_test_notices_and_corrected_airport_codes.csv`

| Column | Type | Notes |
|---|---|---|
| `record_id` | string | The id the notice had before cleaning. |
| `action` | string | `removed`, or `airport code corrected to XXX`. |
| `why` | string | Plain reason. |
| `source_url` | string (URI) | The original FAA page. |
