# Data Dictionary – TTC Bus Delay Data 2022

**Source:** Toronto Transit Commission (TTC) via City of Toronto Open Data. *(Add exact URL, licence and download date here – same as README.)*
**Shape:** 27,351 rows × 10 columns | **Period:** 1 Jan 2022 – 30 Jun 2022 | **Unit of observation:** one reported bus delay incident.

| # | Column | Type (as loaded) | Meaning | Units / categories | Expected missing values |
|---|--------|------------------|---------|--------------------|-------------------------|
| 1 | `Date` | text (`d-Mon-yy`, e.g. `1-Jan-22`) | Date the delay incident was reported | Calendar date; 181 distinct days | None (0 missing) |
| 2 | `Route` | text | TTC bus route number the vehicle was serving | Mostly numeric (e.g. 36, 32); a few text labels (OTC, RAD, "927 HIGHWAY 27") ; 223 distinct | Some (164, ≈0.6%) – incident not tied to a route |
| 3 | `Time` | text (`HH:MM`, 24-hour) | Time of day the incident was reported | 00:00–23:59 | None (0 missing) |
| 4 | `Day` | text | Day of week of the incident | Monday–Sunday (7 categories) | None (0 missing) |
| 5 | `Location` | text | Street intersection, station or garage where the incident occurred | Free text, upper case, truncated at 22 characters; 5,942 distinct | None (0 missing) |
| 6 | `Incident` | text (category) | Reason / category of the delay | 15 categories, e.g. Operations - Operator, Mechanical, Collision - TTC, Security, Diversion | None (0 missing) |
| 7 | `Min Delay` | integer | Delay caused to the service by the incident | Minutes; 0–999 (999 looks like a placeholder) | None (0 missing); 0 is legitimate |
| 8 | `Min Gap` | integer | Time gap between the delayed bus and the next bus | Minutes; 0–999 | None (0 missing); 0 is legitimate |
| 9 | `Direction` | text (category) | Direction of travel of the bus | N, S, E, W, B (both); a handful of invalid codes | Yes (5,577, ≈20.4%) – direction not always applicable |
| 10 | `Vehicle` | integer | Vehicle (bus) ID number | ID number; 0 = no vehicle recorded (3,366 rows) | None blank, but 0 acts as "unknown" |

*Values above come from the Week 2 notebook (`02_exploration.ipynb`). Meanings of `Min Gap` and `Direction = B` follow the TTC data description – check them against the dataset page on the portal and edit if the wording differs.*
