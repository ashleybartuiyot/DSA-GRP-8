# Dataset Source Citation

| Field | Detail |
|---|---|
| Title | TTC Bus Delay Data (2022) |
| File used | `ttc-bus-delay-data-2022.csv` |
| Owner / creator | Toronto Transit Commission (TTC), published by the City of Toronto Open Data portal |
| Official page | https://open.toronto.ca/dataset/ttc-bus-delay-data/ |
| Where our team obtained the file | TODO: state exactly (e.g., Toronto Open Data portal or Kaggle, with link) |
| License | Open Government Licence – Toronto (https://www.toronto.ca/city-government/accountability-operations-customer-service/access-city-information/open-data/open-data-licence/). The licence allows users to copy, modify, publish, translate, adapt, distribute or otherwise use the Information in any medium, mode or format for any lawful purpose. |
| Attribution statement | Contains information licensed under the Open Government Licence – Toronto. |
| Download date | TODO: enter the date the file was downloaded |
| Collection period | 1 Jan 2022 – 30 Jun 2022 (checked in the data) |

## Columns (10)
Date, Route, Time, Day, Location, Incident, Min Delay, Min Gap, Direction, Vehicle

## Size check
27,351 rows × 10 columns, confirmed with Python (`df.shape`).

## Known limitations
- Records are reported delay incidents only. Trips that ran on time are not included, so we cannot compute the share of trips that were delayed.
- The file covers only the first six months of 2022.
- Data are from Toronto, so findings should not be generalised to other cities without caution.
- Some fields are inconsistent: missing Route and Direction values, unusual Route codes, duplicate rows, placeholder-looking values (e.g., Min Delay of 999, Vehicle = 0). These are handled in Weeks 2–3 and documented in the cleaning log.
- No personal information is included.
