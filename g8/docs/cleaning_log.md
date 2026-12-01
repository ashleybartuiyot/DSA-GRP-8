# Cleaning Log – TTC Bus Delay Data 2022

Raw file: `data/raw/ttc-bus-delay-data-2022.csv` (27,351 rows × 10 columns, never edited).
Cleaned file: `data/processed/ttc_bus_delays_2022_clean.csv` (27,197 rows × 20 columns, 99.44% of rows retained).
Code: `notebooks/03_cleaning_analysis.ipynb`

| # | Issue found (Week 2 audit) | Rows affected | Decision | Reason |
|---|---|---|---|---|
| 1 | Column names contain spaces and capitals (`Min Delay`) | 10 columns | Renamed to snake_case (`min_delay`) | Safer, consistent code |
| 2 | Possible stray spaces / inconsistent case in text columns | all text columns | Trimmed spaces; `location` upper-cased; `day` title-cased | Prevents one category being split into several; no distinct locations were merged (5,942 before and after) |
| 3 | Exact duplicate rows | 154 | **Dropped** (first copy kept) | Identical in every column, so almost certainly double entry; would inflate counts |
| 4 | `date` and `time` stored as text | all rows | Combined into `datetime`; added `month`, `hour`, `is_weekend` | Needed for time-based questions; 0 values failed to parse |
| 5 | Missing `route` | 164 | **Retained**, labelled `UNKNOWN` | Still valid delay events; excluded only from route-level questions |
| 6 | Text route labels (OTC, RAD, "927 HIGHWAY 27", etc.) | 48 | **Retained**, flagged in `route_is_numeric` | Real service labels, not errors |
| 7 | Missing `direction` | 5,577 | **Retained**, set to `Unknown` | About 20% of rows; direction is often not applicable; dropping would lose too much data |
| 8 | Invalid `direction` codes (J, Q, /, D, I, 2, 6) | 9 | **Retained**, set to `Unknown` | Cannot be recovered; not valid N/S/E/W/B |
| 9 | `vehicle` = 0 (not a real ID) | 3,366 raw (3,318 after duplicates removed) | Set to missing and flagged in `vehicle_missing` | 0 means "not recorded"; vehicle not needed for our questions |
| 10 | `min_delay` ≥ 480 minutes (max 999) | 82 | **Flagged** (`delay_extreme`), not deleted | Could be real long diversions or entry errors; sensitivity check in notebook section 5 |
| 11 | `min_gap` ≥ 480 minutes | 83 | **Flagged** (`gap_extreme`), not deleted | Same reasoning |
| 12 | Statistical outliers in `min_delay` (above Q3 + 1.5 × IQR = 36.5 min) | 1,407 | **Flagged** (`delay_iqr_outlier`), not deleted | Skewed data has many legitimate long delays; median used for typical delay |
| 13 | `min_gap` < `min_delay` | 254 | **Flagged** (`gap_lt_delay`), not deleted | Logically inconsistent; kept but should not be used for gap-based conclusions |
| 14 | `min_delay` = 0 and `min_gap` = 0 | 1,300 / 1,456 (raw) | **Retained** | A recorded incident with no measurable delay is a legitimate value |
| 15 | `location` names truncated at 22 characters | up to 5,587 rows have exactly 22 characters | **Retained as recorded** | Cannot be reliably restored; affects display only |

## Before / after summary

| Measure | Before | After |
|---|---|---|
| Rows | 27,351 | 27,197 |
| Columns | 10 | 20 (10 original + 10 added) |
| Duplicate rows | 154 | 0 |
| Missing `route` | 164 | 0 (labelled UNKNOWN) |
| Missing `direction` | 5,577 | 0 (labelled Unknown) |
| Invalid `direction` codes | 9 | 0 |
| `vehicle` = 0 | 3,366 | 0 (converted to missing) |
| Total null cells | 5,741 | 3,318 (all `vehicle`, deliberately set to missing) |
| Rows retained | – | 99.44% |

The cleaned dataset still meets the minimum (27,197 ≥ 15,000 rows; 20 ≥ 10 columns). The notebook prints this check.
