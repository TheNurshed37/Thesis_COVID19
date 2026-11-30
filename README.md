# Harmonized multi-country dataset of COVID-19 vaccine adverse events

Data and code for the paper *A Harmonized Multi-Country Dataset for Organ-System Level Analysis of COVID-19 Vaccine Adverse Events: A Machine Learning Validation Approach* (revised version, December 2026).

## Repository layout

| Path | Content |
|---|---|
| `revision/data/dataset_clean_v2_traced.csv` | **Main dataset**: 670 harmonized records from 7 peer-reviewed studies, each traced to its source |
| `revision/data/dataset_clean_v2_all.csv` | 713 records, also including the 43 Saudi Arabia and Canada rows that could not be traced (excluded from all analyses) |
| `revision/data/dataset_raw.csv` | The 935 rows as originally extracted |
| `revision/data/provenance_table.csv` | Source check for every country block in the raw extraction, with the decision taken |
| `revision/data/cleaning_log_v2.csv` | Rows removed at each cleaning step and why |
| `revision/data/country_region_table.csv` | Country-to-region mapping with record counts |
| `revision/data/summary_v2.json` | Summary counts used in the paper |
| `revision/COVID19_AE_revision.ipynb` | Single notebook that rebuilds the dataset and produces every result, figure and table |
| `revision/COVID19_AE_revision_executed.ipynb` | The same notebook with the outputs of the run reported in the paper |
| `revision/results/` | Result files (CSV) written by the notebook |
| `revision/figures/`, `revision/tables/` | Figures (PDF and 300 dpi PNG) and LaTeX tables used in the paper |
| `Thesis_Code.ipynb`, `Thesis_dataset_clean.csv` | Code and 877-record dataset of the originally submitted version, kept for reference. They are superseded by `revision/` |

## Columns of the main dataset

| Column | Meaning |
|---|---|
| `country`, `region` | Country (or "Multinational (6 Arab countries)") and the author-defined region |
| `source_study`, `source_doi`, `provenance` | Source publication, its DOI and the provenance status (`TRACED`, `TRACED_COMBINED`) |
| `vaccine_name_original`, `vaccine_platform` | Vaccine name as published and the platform (mRNA, Viral Vector, Inactivated, Mixed) |
| `dose_number` | Dose 1, 2 or 3 |
| `adverse_effect`, `frequency_pct` | AE description as published and its reported frequency (%) |
| `onset_after_6_months` | True for Bangladeshi skin events that the source reports with onset after more than 6 months |
| `organ_system_original`, `organ_system_meddra` | Organ-system label in the source and the harmonized MedDRA-aligned class (8 classes) |
| `severity_original`, `severity_standardized` | Severity label in the source and the harmonized level (Mild, Moderate, Severe) |

## Reproducing the results

The notebook runs on Kaggle (CPU) or locally with Python 3.10+ and `pandas numpy scipy scikit-learn xgboost lightgbm statsmodels matplotlib`.

1. Make `revision/data/dataset_raw.csv` and `revision/data/Thesis_dataset_clean_submitted.csv` available as input (on Kaggle: upload them as a dataset and add it to the notebook).
2. Run all cells of `revision/COVID19_AE_revision.ipynb`. Outputs are written to `data/`, `results/`, `figures/` and `tables/` in the working folder.

The reported run used Python 3.13.18, scikit-learn 1.6.1, XGBoost 3.4.1, LightGBM 4.6.0, NumPy 2.1.3 and SciPy 1.16.3 on a 4-core Kaggle CPU instance, with seeds 0 to 9 (`revision/results/environment.json`). The main experiment takes about 6 minutes.

## Note on the submitted version

The submitted version reported about 96% accuracy. That figure came from resampling the data before the train/test split, which placed copies of the same records in both sets. The revised notebook splits first, uses no resampling or synthetic records, and tunes hyperparameters inside the training part only. See Section 5.2 of the revised paper.
