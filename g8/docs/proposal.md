# Project Proposal – Group 8, Project 08: Smart Public Transport and Urban Commutes
DSA 1080A Programming for Data Science | Week 1 checkpoint

## 1. Problem statement
Reliable buses make public transport usable. When buses are delayed by breakdowns, collisions, operator issues or road blockages, passengers lose time and trust in the service. Cities planning future transport systems need to know what causes delays and where and when they are worst. We will analyse public bus delay records from the Toronto Transit Commission (TTC) to answer these questions and recommend realistic improvements.

## 2. Target users
- Transit planners and operations managers deciding where to focus service improvements.
- City policy makers monitoring service quality.
- Commuters who want to understand delay patterns on their routes.

## 3. Objectives
**Overall objective:** Identify what causes TTC bus delays, and where and when they are worst, and recommend realistic improvements based on the evidence.

**Specific objectives**
1. Validate and profile the dataset (at least 15,000 rows × 10 meaningful columns) using Python and Pandas.
2. Compare delay incidents by cause, route, location, day of week and time of day.
3. Present findings through Matplotlib visuals and a final report with two practical recommendations.

## 4. Research questions
1. Which incident types cause the most delay incidents, and which cause the most total delay minutes?
2. Which routes have the highest average and total delay minutes (among routes with enough incidents)?
3. Which days of the week and hours of the day have the most or longest delays?
4. How do the number and length of delays change month by month from January to June 2022?
5. Which locations record the most delay incidents?
6. How does the gap between buses (Min Gap) relate to the delay length (Min Delay)?

## 5. Dataset
- **Title:** TTC Bus Delay Data (2022)
- **Owner:** Toronto Transit Commission, via City of Toronto Open Data
- **URL:** https://open.toronto.ca/dataset/ttc-bus-delay-data/
- **Coverage:** 1 Jan 2022 – 30 Jun 2022
- **Size:** 27,351 rows × 10 columns (Date, Route, Time, Day, Location, Incident, Min Delay, Min Gap, Direction, Vehicle)
- **License / download date:** recorded in `docs/dataset_source.md`

## 6. Limitations and ethics
- Only reported delay incidents are included, so we cannot calculate what share of all trips were delayed.
- The file covers six months, so seasonal conclusions are limited.
- The data describe Toronto and should not be assumed to apply elsewhere.
- Some values look like placeholders or errors (e.g., Min Delay of 999, missing routes). We will flag these, not silently delete them, and document every cleaning decision.
- The data contain no personal information. No rows are copied or invented.

## 7. Plan and roles
| Week | Focus |
|---|---|
| 1 | Proposal, dataset, repository, foundations notebook, shape proof |
| 2 | Profiling, data dictionary, quality audit |
| 3 | Cleaning and five analytical questions |
| 4 | Matplotlib visuals and findings summary |
| 5 | Final report, slides, reproducibility, defense |

