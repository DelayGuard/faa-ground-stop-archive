# Reconciliation & Audit Report: FAA Ground Stop & Ground Delay Program Advisory Archive (v1.0.1)

- **Checked and built:** 29 December 2026

## 1. Correction of version 1.0.0

Version 1.0.0 (25 December 2026) said that every calendar day had been checked and that no day was incomplete. That was wrong. A comparison with the FAA's daily lists on 29 December 2026 showed:

| | |
|---|---:|
| Days with missing advisories | 3,227 |
| of which without any row in 1.0.0 | 1,272 |
| Missing US advisories (to 25 December 2026) | 35,087 |

These statements in version 1.0.0 are withdrawn:

| Statement in 1.0.0 | Correct |
|---|---|
| "9,856 / 9,856 calendar days checked; 0 incomplete days" | 3,227 days were incomplete. |
| "All 1,508 days returned valid HTTP 200 list pages with zero GS/GDP advisories" | 1,272 days without rows do have US advisories at the FAA. The FAA site can also return an error page that looks like a valid answer. |
| "2025 set the 27-year record: 3,799 unique programs, surpassing the prior 2007 peak (3,427)" | 2025 ranks fifth with 3,776, after 2008 (4,013), 2007 (4,006), 2004 (3,884) and 2005 (3,840). |
| "2026 already the 4th-highest year since 2000" | 2026 ranks sixth with 3,686 through 28 December. |

## 2. How version 1.0.1 was checked

1. The FAA's daily list was read for every day from 24 February 2000 through 28 December 2026 and compared with the archive.
2. All 43,947 missing or oddly titled notices were downloaded and read. None failed.
3. A direct count from the list pages gives the same number of advisories as the rebuilt table before test notices and non-airport entries were removed.
4. DelayGuard's separate live recordings of FAA programs from 18 November to 25 December 2026 were compared. They agree, apart from Canadian airports, which this archive leaves out, and one program around midnight UTC.
5. The original text of all but 1,873 of the notices in the final table was searched for FAA test and training remarks. Doubtful cases were read by hand.
6. Every rare airport code was read against the original notice.
7. CSV and Parquet files were compared cell by cell: no differences.

## 3. Row accounting

| Stage | Advisories |
|---|---:|
| US advisories in version 1.0.0 | 189,685 |
| Missing advisories added, to 25 December 2026, and all of 26 to 28 December | +35,172 |
| Total before cleaning | 224,857 |
| Removed: FAA test or training notices | -875 |
| Removed: other notices of the same test programs | -101 |
| Removed: stops of one airline's whole network | -59 |
| Removed: airports outside the US | -57 |
| Removed: not a US airport, or not identifiable | -36 |
| **US advisories in version 1.0.1** | **223,729** (127,442 GS and 96,287 GDP) |
| Not used for programs: proposed programs | -17,261 |
| Not used for programs: cancellations without a matching program | -4,959 |
| Grouped into programs | 201,509 |
| **Unique programs** | **80,957** (53,821 GS and 27,136 GDP; 59,407 with an explicit cancellation; 73,403 with a usable duration) |
| Rows per airport and year | 2,331; their total is 80,957, an exact match |

Nine notices kept their place but got a corrected airport code: BHN to BHM (2), CTL to CLT (2), DEV to DEN, ERW to EWR, GTJ to GJT, PHS to PHX and RID to RIC. All removed and corrected notices are listed in `removed_test_notices_and_corrected_airport_codes.csv`.

No advisory from version 1.0.0 disappeared for any other reason. 923 program ids of version 1.0.0 no longer exist, mostly because an earlier first notice was found for the same program, or because the program was a test.

## 4. Known limits

- **1,873 notices without text.** For these the original text was not available when test notices were searched, so a few test programs may remain. Of these, 1,794 are from 2019 to 2026.
- **Grouping script.** The programs were grouped again with a new copy of the published grouping rule. On the data of version 1.0.0 this copy gives 70,060 programs instead of 70,182, a difference of 0.2%.
- **Older free-text notices.** 6,524 programs have no usable start time and 6,834 no usable end time, nearly all before 2017, because the FAA wrote the times in free text. Among Ground Stops, about three quarters in 2001 and 2002, a third in 2006 and just under a quarter in 2000 and 2003 have no usable duration. From 2017 on it is 0.2% or less.
- **Partial releases and unusual titles.** A small number of old notices with unusual wording, such as a release of some centers only, are stored as `issue` or `update`.
- **Empty days at the FAA.** The FAA's list shows no advisories at all for 24 and 25 August 2025. For 1 January to 23 February 2000 it has none either.

## 5. Spot checks against the FAA pages

1. `LGA-GS-2026-12-24-047`: 7 advisories in one Ground Stop, 12:52 to 17:00 UTC, 248 minutes, maximum average delay 98 minutes, maximum delay 235 minutes, `WEATHER / WIND`.
2. `EWR-GDP-2026-12-24-076`: issue 076 and cancellation 112, 16:00 to 23:06 UTC, 426 minutes, maximum average delay 216 minutes, maximum delay 685 minutes, `WEATHER / WIND`.
3. `EWR-GDP-2026-11-29-111`: starts 21:45 UTC. The cancellation (no. 015 of 30 November, 02:19 UTC) was missing in version 1.0.0, so the duration is 274 minutes, not 374.
4. `SFO-GS-2011-01-17-023`: 7 advisories, cancelled by no. 051. Version 1.0.0 missed the first notice and started this program at no. 027.

## 6. Automatic checks

- Same columns as version 1.0.0 in all three tables.
- No empty or duplicate `record_id` or `program_id`.
- All dates within 2000-02-24 to 2026-12-28.
- Row counts and values equal in CSV and Parquet.
- `sha256sum -c SHA256SUMS.txt` passes on every file.
