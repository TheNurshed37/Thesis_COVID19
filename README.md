# Harmonized multi-country dataset of COVID-19 vaccine adverse events

Data and code for the paper *A Harmonized Multi-Country Dataset for Organ-System Level Analysis of COVID-19 Vaccine Adverse Events: A Machine Learning Validation Approach* (revised version, December 2026).

## Repository layout

| Path | Content |
|---|---|
| `revision/data/dataset_clean_v2_traced.csv` | **Main dataset**: 670 harmonized records from 7 peer-reviewed studies, each traced to its source and coded to MedDRA |
| `revision/data/meddra_crosswalk.csv` | Every AE term coded once to a MedDRA Preferred Term, primary SOC and analysis class (Appendix B of the paper) |
| `revision/data/dataset_clean_v2_all.csv` | 713 records, also including the 43 Saudi Arabia and Canada rows that could not be traced (excluded from all analyses) |
| `revision/data/dataset_raw.csv` | The 935 rows as originally extracted |
| `revision/data/provenance_table.csv` | Source check for every country block in the raw extraction, with the decision taken |
| `revision/data/cleaning_log_v2.csv` | Rows removed at each cleaning step and why |
| `revision/data/country_region_table.csv` | Country-to-region mapping with record counts |
| `revision/data/summary_v2.json` | Summary counts used in the paper |
| `revision/COVID19_AE_revision.ipynb` | Single notebook that rebuilds the dataset and produces every result, figure and table |
| `revision/COVID19_AE_revision_executed.ipynb` | The same notebook with the outputs of the run reported in the paper |
| `revision/results/` | Result files (CSV) written by the notebook |
| `revision/figures/`, `revision/tables/` | Figures (PDF and 300 dpi PNG) and LaTeX tables used in the paper. `table_crosswalk_short.tex` (one row per Preferred Term) is the version printed in Appendix B; `table_crosswalk.tex` lists every source term |
| `Thesis_Code.ipynb`, `Thesis_dataset_clean.csv` | Code and 877-record dataset of the originally submitted version, kept for reference. They are superseded by `revision/` |

## Analysis classes

Each AE term is coded once to a MedDRA Preferred Term and its primary System Organ Class. The SOCs are rolled up into eight classes:

| Class | MedDRA SOC(s) | Records |
|---|---|---|
| General (systemic) | General disorders, excluding vaccination-site PTs | 105 |
| Cardio-respiratory and vascular | Respiratory, Cardiac, Vascular | 99 |
| Gastrointestinal | Gastrointestinal disorders | 96 |
| Vaccination site | General disorders, PTs starting "Vaccination site" | 91 |
| Nervous system | Nervous system disorders | 78 |
| Musculoskeletal | Musculoskeletal and connective tissue disorders | 72 |
| Other SOCs | The remaining 12 SOCs | 72 |
| Skin | Skin and subcutaneous tissue disorders | 57 |

## Main results

10 stratified 80/20 splits (seeds 0 to 9), hyperparameters tuned by 3-fold CV inside each training set:

| Model | Accuracy | Macro-F1 | Macro AUC |
|---|---|---|---|
| XGBoost | 0.330 ± 0.058 | 0.319 ± 0.056 | 0.749 |
| SVM (RBF) | 0.313 | 0.302 | 0.755 |
| Random Forest | 0.305 | 0.292 | 0.756 |
| Majority baseline | 0.157 | 0.034 | – |

XGBoost beats the majority baseline (Wilcoxon p = 0.002; McNemar p = 0.019) but not the other models (p ≥ 0.10). In leave-one-source-out testing it beats the baseline on 5 of 7 studies. Full results are in `revision/results/meddra_*.csv`.

## Columns of the main dataset

| Column | Meaning |
|---|---|
| `country`, `region` | Country (or "Multinational (6 Arab countries)") and the author-defined region |
| `source_study`, `source_doi`, `provenance` | Source publication, its DOI and the provenance status (`TRACED`, `TRACED_COMBINED`) |
| `vaccine_name_original`, `vaccine_platform` | Vaccine name as published and the platform (mRNA, Viral Vector, Inactivated, Mixed) |
| `dose_number` | Dose 1, 2 or 3 |
| `adverse_effect`, `frequency_pct` | AE description as published and its reported frequency (%) |
| `onset_after_6_months` | True for Bangladeshi skin events that the source reports with onset after more than 6 months |
| `adverse_effect` → `meddra_pt`, `meddra_soc` | MedDRA Preferred Term and primary System Organ Class of the AE term (from the crosswalk) |
| `organ_system_meddra` | Analysis class (8 classes): roll-up of the SOC; General disorders is split into Vaccination site and General (systemic) |
| `source_grouping`, `organ_system_original` | Organ-system heading under which the source listed the event |
| `organ_system_v1` | Class from the earlier heading-based mapping, kept for comparison only |
| `severity_original`, `severity_standardized` | Severity label in the source and the harmonized level (Mild, Moderate, Severe) |

## Reproducing the results

The notebook runs on Kaggle (CPU) or locally with Python 3.10+ and `pandas numpy scipy scikit-learn xgboost lightgbm statsmodels matplotlib`.

1. Make `revision/data/dataset_raw.csv` and `revision/data/Thesis_dataset_clean_submitted.csv` available as input (on Kaggle: upload them as a dataset and add it to the notebook).
2. Run all cells of `revision/COVID19_AE_revision.ipynb`. Outputs are written to `data/`, `results/`, `figures/` and `tables/` in the working folder.

The reported run used Python 3.13.18, scikit-learn 1.6.1, XGBoost 3.4.1, LightGBM 4.6.0, NumPy 2.1.3 and SciPy 1.16.3 on a 4-core Kaggle CPU instance, with seeds 0 to 9 (`revision/results/environment.json`). The main experiment takes about 7 minutes. Result files are written with the prefix `meddra_`.

## Note on the submitted version

The submitted version reported about 96% accuracy. That figure came from resampling the data before the train/test split, which placed copies of the same records in both sets. The revised notebook splits first, uses no resampling or synthetic records, and tunes hyperparameters inside the training part only. See Section 5.2 of the revised paper.
