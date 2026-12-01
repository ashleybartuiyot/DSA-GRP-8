# Future Data Lab – Project 08: Smart Public Transport and Urban Commutes

**Course:** DSA 1080A Programming for Data Science (USIU-Africa)
**Group:** 8
**Status:** Week 1 – problem definition, data acquisition, repository setup

## Team and roles

| Member | Student ID | Role | Week 1 contribution |
|---|---|---|---|
| Ashley Chepkoech | 202613852| Group leader| 
| Maya Ashok | 202611582| Data lead (dataset sourcing and validation)
| Andrew Mbogo  | 20260766| Notebook lead (foundations notebook)
| Victor Kiprotich| 202612066 | Documentation lead (proposal and README)
| Ethan Ledama| TODO | Visualization lead |

## Project description
We investigate bus delays on the Toronto Transit Commission (TTC) network using public incident-level delay records for January–June 2022. We look at what causes delays, which routes and locations are affected most, and when delays happen, then recommend realistic improvements. This is a data analysis project using Python, Pandas and Matplotlib only.

**Overall objective:** Identify what causes TTC bus delays, and where and when they are worst, and recommend realistic improvements based on the evidence.

**Specific objectives**
1. Validate and profile the dataset (at least 15,000 rows × 10 meaningful columns) with Python and Pandas.
2. Compare delay incidents by cause, route, location, day of week and time of day.
3. Present findings through Matplotlib visuals and a final report with two practical recommendations.

## Dataset provenance
- **Title:** TTC Bus Delay Data (2022 file: `ttc-bus-delay-data-2022.csv`)
- **Owner:** Toronto Transit Commission, published by the City of Toronto Open Data portal
- **Official page:** https://open.toronto.ca/dataset/ttc-bus-delay-data/
- **Coverage in our file:** 1 Jan 2022 – 30 Jun 2022
- **Size in our file:** 27,351 rows × 10 columns
- **License:** Open Government Licence – Toronto. Contains information licensed under the Open Government Licence – Toronto.
- **Download date and limitations:** see `docs/dataset_source.md`

## Installation
```bash
git clone <REPO-URL>
cd <REPO-FOLDER>
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Getting the data
The CSV is stored in `data/raw/ttc-bus-delay-data-2022.csv`. If it is missing, download the 2022 bus delay file from the official page above and save it with that name.

## Folder structure
```
data/raw/            original CSV
data/processed/      cleaned data (Week 3)
notebooks/           01_foundations ... 04_visualization
visuals/             exported PNG charts (Week 4)
report/              final_report.pdf (Week 5)
presentation/        final_slides (Week 5)
docs/                proposal, dataset_source, data_dictionary, cleaning_log
```

## Execution order
1. `notebooks/01_foundations.ipynb` (Week 1)
2. `notebooks/02_exploration.ipynb` (Week 2)
3. `notebooks/03_cleaning_analysis.ipynb` (Week 3)
4. `notebooks/04_visualization.ipynb` (Week 4)

## Key findings
To be added in Week 4/5.
