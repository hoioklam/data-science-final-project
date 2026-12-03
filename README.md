# Macao Tourism Recovery: Visitor Composition, Daily Arrivals and Non-Gaming Expenditure

CISC7204 Data Science and Data Visualization · Class C – Team 05 · University of Macau

Team: HO IOK LAM, XU CHENYANG, HANG XIJI, GUO XIAOYU, SONG XUHUIYANG, WU XIAQIN (KARENDA)

**GitHub repository (public):** https://github.com/hoioklam/data-science-final-project

## What this submission contains

| Deliverable | Location |
|-------------|----------|
| README with installation and test-run guide | `README.md` (Section 6) |
| Full data sets with short descriptions | `data/` (6 CSV files; descriptions in Section 2) |
| Jupyter notebooks | `analysis.ipynb` (RQ1–RQ3), `spending_analysis.ipynb` (RQ4) |
| Codebook / data dictionary | `data/README.txt` (variables, units, keys, flags); `protocol.txt` (fixed analysis design) |
| Visuals for interpreting results | `figures/` (13 PNG figures, referenced in Section 4) |
| Visual design assessments (Alberto Cairo, points 01–05) | Markdown cells "Visual design assessment – Figure N" after the storytelling figures: Figures 2, 5, 9 and 10 in `analysis.ipynb`; Figures 11 and 13 in `spending_analysis.ipynb` |
| Result tables | `results/` (24 CSV tables + model-selection JSON), `summary.txt`, `spending_findings.txt` |
| GitHub URL | Above, and in `GitHub Link.docx` |

---

## 1. Research question

**Main question:** Did Macao tourism recover in the same way across total arrivals, daily distributions, visitor composition and non-gaming expenditure between 2019 and 2025?

| ID | Sub-question | Evidence |
|----|--------------|----------|
| RQ1 | How did total arrivals, overnight/same-day composition and source composition change between 2019 and 2025? | Annual totals, visitor-type shares, source shares and absolute changes |
| RQ2 | How did the typical level, spread and upper quantiles of daily arrivals change, and did the changes vary by month and weekday? | Mean, median, IQR, P90, ECDF, month and weekday strata |
| RQ3 | How did calendar models selected with 2024 validation perform on 2025, and how did a trend term and Ridge affect the errors? | Weekday-mean baseline, OLS and Ridge; chronological validation, test metrics, high-arrival errors |
| RQ4 | Did arrivals, nominal non-gaming expenditure and official spending per visit recover together under same-quarter and annual comparisons? | 2019 same-quarter indices; 2025 vs 2019 and 2024 annual comparisons; visitor-type shares and means |

RQ1 and RQ2 describe observed history, RQ3 evaluates estimation error in a later period, and RQ4 compares spending measures. None of them is a causal question.

## 2. Dataset source and permissions

**Provider:** Statistics and Census Service (DSEC), Government of the Macao Special Administrative Region.

| Dataset | Source | Coverage | Files in `data/` |
|---------|--------|----------|------------------|
| Visitor arrivals (daily totals, overnight / same-day, 17 source groups by place of travel-document issue) | DSEC Tourism Statistics Database: https://www.dsec.gov.mo/TourismDBWeb/ | 1 Jan 2017 – 31 Dec 2025; 3,287 dates; 55,879 date-by-source rows | `macao_daily_total_2017_2025.csv`, `macao_daily_total_overnight_sameday_2017_2025.csv`, `macao_daily_source_2017_2025.csv` |
| Visitor expenditure survey (non-gaming spending, total and by visitor type) | DSEC Visitor Expenditure Survey: https://www.dsec.gov.mo/en-US/Statistic?id=404 | 16 quarters: 2019 and 2023–2025 | `macao_quarterly_spending_2019_2023_2025.csv`, `spending_annual_controls.csv`, `spending_annual_per_capita_controls.csv` (rows keep the official source URL and table location) |

Data were retrieved on 28 October 2026. Variable definitions, source locations and the historical wording change for "overnight visitor" are documented in `data/README.txt`.

**Usage conditions:** We follow the Macao SAR Government terms of use (https://www.gov.mo/zh-hant/terms-of-use/, last updated 8 September 2011):

- **Non-commercial reproduction is allowed without written permission**, provided the source and the date obtained are stated, the copy is accurate, and it is not presented as an official or endorsed copy. Commercial reproduction requires prior written authorisation, and content may not be altered without special authorisation.
- **Derived statistics may be published** if the source is cited and the calculation or statistical method is explained.

How this project complies:

- It is non-commercial academic coursework.
- DSEC is credited as the source, with the retrieval date (28 October 2026).
- The official values in `data/` are kept unchanged. Original Chinese labels (`source_name_zh`) are kept as published, and `source_name_en` only adds English labels.
- Every derived number (shares, indices, model results) is explained in Section 3, `protocol.txt` and the code.
- This is not an official or government-endorsed product.
- No personal or respondent-level data are used.

## 3. Methods and tools

**Tools:** Python 3.12 in Jupyter notebooks and matching Python scripts. Exact versions are in `requirements.txt`.
- `analysis.py` uses pandas, NumPy, scikit-learn and Matplotlib.
- `spending_analysis.py` uses pandas, NumPy and Matplotlib.

**Methods (the fixed design is in `protocol.txt` and was recorded before any model was run):**

1. **Data wrangling and audit (pandas).** We check continuous dates, unique keys, non-negative counts, missing values and component sums. The 17 source groups sum exactly to each daily total. One missing same-day value and eight 1-person type discrepancies are flagged and kept, not removed.
2. **Descriptive statistics and distributions.** We compute the mean, median, IQR, P90 and maximum for fixed periods (2017–2019, 2020–2022, 2023–2025). We compare 2019 and 2025 using ECDFs, common-bin histograms, month and weekday strata, and a year × month heatmap.
3. **Composition.** We report annual overnight and same-day shares (ratio of sums) and source-group counts, shares and their arithmetic contribution to the net change.
4. **Calendar regression (scikit-learn).** The target is raw daily arrivals for 2023–2025, using month and weekday dummies plus a linear date trend. The four candidates are a weekday-mean baseline, OLS, OLS + trend, and Ridge + trend (alpha ∈ {0.01, 0.1, 1, 10, 100, 1000}). Preprocessing runs inside a `Pipeline`. `GridSearchCV` uses four expanding chronological folds (each 2024 quarter). Selection uses mean validation MSE only. The 2025 data are a historical holdout scored after selection, evaluated with MSE, RMSE, R² and MAE (MAE is auxiliary).
5. **Arrivals–expenditure linkage.** Daily arrivals are aggregated into complete quarters and joined one-to-one with the 16 expenditure quarters (pandas `merge`, `validate="one_to_one"`). We build recovery indices (same 2019 quarter = 100) and visitor-type arrival and spending shares. We also check official spending per visit against a derived value (published spending ÷ summed arrivals) and cross-check quarter sums against the published annual totals.

## 4. Key findings

All numbers come from `summary.txt`, `spending_findings.txt` and the tables in `results/`. Figure references point to `figures/`.

**RQ1 – Total recovery hides a change in composition**
- Total arrivals rose by **1.68%**, from 39,406,181 (2019) to 40,069,360 (2025).
- The overnight share fell from **47.28% to 41.29%** (−5.99 percentage points). Overnight arrivals dropped from 18.63 M to 16.54 M, while same-day arrivals rose from 20.77 M to 23.52 M. See `06_accommodation_shares.png`.
- Mainland China gained 1,093,945 arrivals, and its share rose from 70.86% to 72.42%. The Republic of Korea (−195,388), Japan (−136,328) and Hong Kong (−53,512) declined. See `05_source_contributions.png`.

**RQ2 – Typical days and busy days recovered differently**
- The daily mean rose slightly (107,962 → 109,779), but the **median fell slightly (104,695 → 103,252)**.
- Spread and the upper tail grew: IQR went from 27,163 to 34,032 and **P90 from 138,130 to 148,850**, while the single highest day was lower (226,326 → 221,857). See `02_ecdf_distribution_2019_2025.png`.
- Changes differ by calendar stratum. The August daily mean rose from 116,875 to 136,098, while February fell from 126,632 to 112,399. The Saturday median rose from 129,615 to 138,702. See `03_month_weekday_comparison.png` and `04_year_month_heatmap.png`.

**RQ3 – Calendar models explain only part of daily variation, and rankings depend on the period**

| Model | Validation RMSE (2024) | Test RMSE (2025) | Test MAE | Test R² |
|-------|-----------------------:|-----------------:|---------:|--------:|
| Weekday mean | 26,133 | 33,832 | 25,586 | −0.349 |
| OLS calendar | 30,876 | 33,219 | 25,113 | −0.301 |
| OLS calendar + trend | 73,753 | 23,916 | 16,728 | 0.326 |
| **Ridge calendar + trend (selected, alpha = 100)** | **24,821** | **25,819** | **18,767** | **0.214** |

- Ridge was selected on 2024 validation, but OLS + trend had lower 2025 test error. Following the protocol, we kept the validation-based selection. See `09_model_comparison.png`.
- On 2025 days above the training P90 (121,707 arrivals; 103 days), Ridge **underestimates by about 27,053 arrivals on average** (RMSE 36,510). On the other 262 days it overestimates by about 14,061 (RMSE 20,115). Calendar features alone cannot support precise peak alerts. See `07_holdout_predictions_residuals.png` and `10_high_arrival_error.png`.

**RQ4 – Spending recovered faster than arrivals, but the answer depends on the benchmark**

| 2025 quarter (2019 = 100) | Arrivals | Nominal spending | Official spending per visit |
|---------------------------|---------:|-----------------:|----------------------------:|
| Q1 | 95.2 | 115.9 | 121.7 |
| Q2 | 94.3 | 116.1 | 123.2 |
| Q3 | 105.4 | 134.1 | 127.3 |
| Q4 | 113.0 | 134.7 | 119.2 |

- Compared with 2019, 2025 arrivals were +1.68% but nominal non-gaming spending was **+25.04%** and official spending per visit **+23.00%**.
- Compared with 2024, arrivals were +14.72% and spending +6.32%, but spending per visit was **−7.28%**. So the same measure is "above the pre-pandemic level" and "below last year" at once.
- See `11_quarterly_spending_recovery.png`.
- Overnight visitors make up about 40–43% of arrivals but **76–82% of non-gaming spending** in every 2025 quarter. Official spending per overnight visit exceeds same-day spending in all 16 quarters (ratio 4.66–6.46 in 2025). See `12_spending_per_visit_by_type.png` and `13_overnight_arrival_spending_shares.png`.
- Official and derived spending per visit agree closely: the largest gap is 0.08% (same-day visitors, 2025 Q3). This supports matching units and periods, not an error-free survey.

## 5. Limitations

- **Descriptive, not causal.** The analysis describes the observed 2017–2025 history in Macao. It does not identify the effect of any policy, source market or visitor type. Source contributions are arithmetic shares of the net change.
- **Not independent samples.** Daily records are ordered in time and adjacent days may be related; residual autocorrelation was not formally tested. The 55,879 source rows share 3,287 dates. For these reasons no t-tests, iid bootstrap or confidence intervals are reported.
- **Not a fully blind test.** The 2025 data were excluded from fitting and selection but had already been viewed in the exploratory analysis. Alpha tuning and model comparison share the same 2024 folds (no nested validation). Good 2025 results do not guarantee future or real-time performance.
- **Calendar-only models.** Lunar holidays, weather, events, policy and transport capacity are not included.
- **Spending basis.** Expenditure figures are quota-survey estimates of 16 city-quarters, in nominal MOP, excluding gaming and not adjusted for prices. They do not measure real purchasing power, tourism GDP or individual spending. Arrivals count visits, not people.
- **Data quality.** Nine flagged visitor-type dates (all before 2023) and MOP 1 million rounding differences in annual spending totals are kept and documented.

## 6. Reproduction instructions

**Requirements:** Python 3.12. Internet access is needed only to install packages. All input data are included in `data/`, so no download or login is needed to rerun the analysis.

**macOS / Linux**
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python analysis.py            # daily arrivals: RQ1–RQ3
python spending_analysis.py   # quarterly expenditure: RQ4
```

**Windows PowerShell**
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe analysis.py
.\.venv\Scripts\python.exe spending_analysis.py
```

Install every package in `requirements.txt` before running anything. `analysis.py` records the installed versions at the end of the run and only refreshes `requirements.txt` when all listed packages are present.

**Notebooks:** Open `analysis.ipynb` and `spending_analysis.ipynb` in Jupyter or VS Code (Jupyter extension). Select the same environment, set the project folder as the working directory, and run all cells from the top. Saved outputs can be read without running anything.

**What a rerun produces:** The rerun overwrites the CSV tables in `results/`, the PNG figures in `figures/`, `summary.json` / `summary.txt` and `spending_summary.json` / `spending_findings.txt`. It also writes `manifest.json`, which records the run time, package versions and SHA-256 hashes of the data files. Running a script does not update notebook outputs; run the notebook for that. Written interpretations in this README do not update automatically, so recheck them if data or code change.

**To refresh the data from the source (optional):** Download the same series from the two DSEC links in Section 2 and follow the column definitions in `data/README.txt`. Newer DSEC releases may revise past values, so results may differ slightly from the fixed snapshot used here.

## 7. Project files

```
data/                       fixed input CSVs + codebook / data dictionary (README.txt)
analysis.ipynb / .py        daily arrivals, composition, distributions, calendar models
spending_analysis.ipynb / .py  quarterly expenditure and annual comparisons
protocol.txt                fixed experimental design (recorded before modelling)
requirements.txt            package versions
results/                    24 CSV result tables + model_selection_before_test.json
figures/                    13 figures
summary.json / summary.txt  daily-analysis results
spending_summary.json / spending_findings.txt  expenditure results
Proposal_Requirements_Check.txt / Project_Review.txt  team's internal proposal checks and project review
GitHub Link.docx            URL of the public GitHub repository
```

The project proposal (PDF) was submitted separately through the course proposal link and is not part of this archive.

## 8. AI acknowledgment

OpenAI Codex assisted with source checking, code, figures, translation and editing. All data values come from the cited DSEC sources, not from generated content. The team verified the calculations and interpretations and is responsible for the submitted work.
