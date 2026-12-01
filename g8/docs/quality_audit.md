# Quality Audit – TTC Bus Delay Data 2022 (raw data, nothing modified)

| Issue type | Column | Rows affected | % of rows | Evidence / comment |
|---|---|---|---|---|
| Missing values | Direction | 5,577 | 20.4 | `summarize_missingness(df)` |
| Missing values | Route | 164 | 0.60 | `summarize_missingness(df)` |
| Duplicate rows | All columns | 154 | 0.56 | `df.duplicated().sum()` |
| Invalid category | Direction | 9 | 0.03 | Codes J, Q, /, D, I, 2, 6 |
| Non-numeric route | Route | 48 | 0.18 | OTC, RAD, "927 HIGHWAY 27", etc. |
| Extreme values | Min Delay | 82 | 0.30 | ≥ 480 min; max 999 |
| Extreme values | Min Gap | ≥ 76 | ≈ 0.28 | ≥ 500 min; run the notebook for the ≥ 480 count |
| Placeholder value | Vehicle | 3,366 | 12.31 | Vehicle = 0 |
| Logical inconsistency | Min Gap | 255 | 0.93 | Gap < Delay |
| Truncated text | Location | see notebook | – | Max length 22 (e.g. "PIONEER VILLAGE STATIO") |
| Date parsing failures | Date | 0 | 0.00 | `check_date_parsing` |


