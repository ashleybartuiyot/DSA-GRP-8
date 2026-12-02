# Week 5 Final Checklist – Group 8

## 1. Reproducibility (do this first)
- [ ] Fresh clone or fresh folder: `pip install -r requirements.txt` works
- [ ] Run notebooks 01 → 02 → 03 → 04, each with **Restart Kernel and Run All**: no errors, no missing-file errors
- [ ] `data/processed/ttc_bus_delays_2022_clean.csv` and the five PNGs in `visuals/` are created
- [ ] Notebooks saved **with outputs**

## 2. Files in the repo
- [ ] README.md – fill in team table and download date
- [ ] requirements.txt, .gitignore (excludes virtual environments, keys, large temp files)
- [ ] data/raw, data/processed, notebooks/01–04, visuals/, docs/ (data_dictionary, quality_audit, cleaning_log, findings_summary)
- [ ] report/final_report.pdf (5–7 pages)
- [ ] presentation/final_slides.pptx (8 slides)

## 3. Quality checks from the brief
- [ ] Original and cleaned data each have at least 15,000 rows and 10 columns
- [ ] All six questions are answered with computed results
- [ ] Five charts have labels, interpretation and PNG files
- [ ] README has source and usage rights
- [ ] No personal identifiers or secret tokens in the repo
- [ ] Every member has substantive commits across the five weeks

## 4. Presentation (10 minutes + up to 5 minutes of questions)
Suggested split – edit to match your team:
| Slides | Topic | Speaker | Code section they must be able to explain |
|---|---|---|---|
| 1–2 | Problem and data | | `df.shape` proof, loading with `pd.read_csv()` |
| 3 | Cleaning | | duplicates, `fillna`, flag columns |
| 4–5 | Incident types, time of day | | `groupby()`, `value_counts()`, hour feature |
| 6–7 | Routes/places, distribution | | top routes table, histogram code |
| 8 | Recommendations + live demo | | Restart and Run All, commit history |

Every member must explain **one code section, one result and their own contribution**. Practise the live demo once beforehand.

## 5. Submit
- [ ] Final commit pushed; tag **v1.0** created
- [ ] Repository public, or lecturer given access
- [ ] Blackboard: group name, student names/IDs, project number (08), repository URL, final commit hash, contributions table
- [ ] Submit before the lecturer's deadline – **only the repository URL**
