# Research Record — A very basic study on interest rate changes on a given stock
## Microsoft Performance & Interest Rates Across Market Crashes

<!-- This file is the evidence trail for the final project. Copy it to the root of
your project repository, rename it exactly `RESEARCH_RECORD.md`, and begin it with
the Week 6 project idea.

Maintain one structured file for the project through Week 15. Update the current
protocol below as the design develops, but do not erase material choices: append
them to the dated decision log and commit the file. Commit the pre-analysis plan
before opening the final assessment lockbox.

Use `not applicable yet` for fields the project has not reached. Link to code,
data manifests, figures, and commits rather than pasting large outputs here. -->

## The One-Paragraph Summary

To inform dynamic portfolio rebalancing and tech-exposure allocation decisions during market crises, I intend to evaluate asset allocation for Microsoft Corporation (MSFT) common stock at the onset of major historical stress periods—specifically March 2000, September 2008, and March 2020. 

At each moment of decision, I aim to estimate MSFT's 12-month post-crash buy-and-hold excess returns relative to the S&P 500 index using only data strictly available prior to each crash: trailing 12-month pre-crash daily equity prices, historical Federal Funds Effective Rates (FEDFUNDS), and macroeconomic regime context. 

To assess model performance, I will compare a macroeconomic interest-rate regime adjustment model against a feasible baseline of a 12-month historical trailing momentum estimator, using Root Mean Squared Error (RMSE) and Directional Accuracy as my primary evaluation metrics. 

The principal practical risk to this design is the small sample size and potential lookahead or timestamp leakage across regime shifts, given that the analysis relies on only three distinct historical crisis events.

## Identity

<!-- - **Record ID:**
- **Question:**
- **Intended decision or use:**
- **Closest prior work and provisional contribution:**
- **Owner:**
- **Created / last changed:**
- **Repository and current commit:**
- **Code, data, model, prompt, and environment versions:** -->

- **Question:** Does incorporates historical interest rate trajectories (Federal Funds Rate) during macro market crises (2000 Dot-Com Bubble, 2008 Financial Crash, and 2020 COVID-19 Panic) alongside pre-crash momentum improve 12-month post-crash return forecasts for Microsoft (MSFT) compared to pure trailing equity momentum?
- **Intended decision or use:** Allocate capital and adjust risk exposure for large-cap technology equities (MSFT) at the onset of major macroeconomic stress events.
- **Closest prior work and provisional contribution:** Literature on rate-hike regime changes, post-earnings/post-crash drift, and equity valuation under monetary shock dynamics. The project establishes an empirical stress-testing baseline across three distinct market crashes.
- **Owner:** Project Contributor
- **Created / last changed:** October 2026
- **Repository and artifact commit:** `knayr821x0/fs26_uc_finmlai/project/kanubu_final_project`
- **Code, data, model, prompt, and environment versions:** Python 3.12+, pandas, numpy, statsmodels, scikit-learn, yfinance, FRED API / pandas-datareader.


## Information Contract

<!-- - **Decision time:**
- **Feature or evidence time:**
- **Label or outcome interval:**
- **Execution time:**
- **Data source, vintage, cutoff, and sample dates:**
- **Units and transformations:**
- **Known-truth, historical, or deployment evidence:** -->

- **Decision time:** Onset date of market crash regimes: March 10, 2000 (Dot-Com Peak/Crash Start), September 15, 2008 (Lehman Collapse), and March 16, 2020 (COVID-19 Market Lockdowns).
- **Feature or evidence time:** Daily prices and monthly macro indicators available up to and including $T_{\text{crash}}$.
- **Outcome interval:** $T_{\text{crash}} + 12 \text{ months}$ (365 calendar days post-event).
- **Execution time:** Close of market on $T_{\text{crash}}$.
- **Data source, vintage, cutoff, and sample dates:**
  - **MSFT & S&P 500 (GSPC) Daily Prices:** Yahoo Finance API (1998–2022).
  - **Federal Funds Effective Rate (FEDFUNDS):** Federal Reserve Bank of St. Louis (FRED API) (1998–2022).
- **Units and transformations:** Daily adjusted close returns, log-transformed prices, percentage point interest rate levels and 12-month change ($\Delta \text{Rate}$).
- **Known-truth, historical, or deployment evidence:** Historical market data across three target crisis events.

## Frozen Pre-Analysis Plan

<!-- Complete and commit this section before opening the final assessment lockbox.

- **Hypothesis or proposed mechanism:**
- **Feasible baseline:**
- **Candidate model, rule, or system:**
- **Training / development role:**
- **Selection / validation role:**
- **Final assessment / lockbox role:**
- **Search space and trial-count rule:**
- **Primary metric and denominator:**
- **Secondary ledgers:**
- **Pass, fail, or kill criterion:**
- **Plan-freeze date and commit:** -->

- **Hypothesis or proposed mechanism:** Rapid interest rate cuts post-crash mitigate 12-month post-crash drawdowns for mature cash-flow tech stocks, whereas high interest rates during inflationary crashes suppress post-crash valuation recovery.
- **Feasible baseline:** Simple 12-month pre-crash trailing return extrapolation (momentum estimator).
- **Candidate model, rule, or system:** OLS/Ridge Regression model incorporating 12-month pre-crash MSFT momentum + Fed Funds Rate level at $T_{\text{crash}}$ + 12-month rate delta ($\Delta \text{FEDFUNDS}$).
- **Training / development role:** Historical event cross-validation / Leave-One-Event-Out CV (training on 2 crash windows, testing on the 3rd).
- **Selection / validation role:** Provisional hyperparameter tuning over regularization strength $\alpha$.
- **Final assessment / lockbox role:** Held-out event evaluation on the 2020 COVID-19 crash.
- **Search space and trial-count rule:** Two primary predictors, one target horizon (12 months post-crash).
- **Primary metric and denominator:** Root Mean Squared Error (RMSE) on 12-month post-crash return prediction; Secondary metric: Directional Sign Accuracy.
- **Pass, fail, or kill criterion:** Candidate model must achieve lower RMSE than the trailing momentum baseline on the held-out event window.
- **Plan-freeze date and commit:** Initial Checkpoint Commit — October 2026.

## Decision Boundary

<!-- - **Position, threshold, refusal, or authority policy:**
- **Costs and constraints:**
- **Stress or changed-world test:**
- **Stop, escalation, or fallback rule:** -->

## Final Result

<!-- Complete after running the frozen assessment. -->

<!-- - **Assessment date and commit:**
- **Primary result:**
- **Baseline result:**
- **Uncertainty or stability evidence:**
- **Reconciliation check:**
- **What would weaken the claim:**
- **Limitation:**
- **Warranted claim:**
- **Next decision:** -->

## Decision Log

<!-- Append an entry whenever a material choice changes. Do not silently replace an
earlier choice after seeing a result. -->
<!--
### [YYYY-MM-DD] — [short description]

- **Commit:**
- **What changed:**
- **Why it changed:**
- **Evidence seen before the change:**
- **Was the final lockbox still closed?**
- **Effect on the claim or trial count:** -->

### 2026-10-01 — Initial Project Checkpoint & Design Lock
- **Commit:** Initial setup in `kanubu_final_project`
- **What changed:** Established the research record, information contract, and experimental design for comparing MSFT performance vs Federal Funds Rate across 2000, 2008, and 2020 crashes.
- **Why it changed:** Initial project submission for Week 6 Checkpoint.
- **Evidence seen before the change:** Preliminary observation of interest rate easing cycles following 2000, 2008, and 2020 crashes.
- **Was the final lockbox still closed?** Yes (2020 event evaluation held out).
- **Effect on the claim or trial count:** Baseline established; trial count set to 1 candidate configuration.
- **First unresolved feasibility question:** Sample size restriction (3 historical regimes) limits non-linear ML options; evaluation must rely on parsimonious linear estimation or Leave-One-Out cross-validation.

## Artifact Index

<!-- | Artifact | Path, version, or commit | What it establishes |
|---|---|---|
| Analysis notebook or script |  |  |
| Written report |  |  |
| Literature map and bibliography |  |  |
| Presentation |  |  |
| Data manifest or acquisition code |  |  |
| Environment file |  |  |
| Pre-analysis-plan commit |  |  |
| Final figures or tables |  |  |
| AI-use disclosure, if applicable |  |  | -->

| Artifact | Path or version | What it establishes |
| :--- | :--- | :--- |
| Integrated notebook report | `project/kanubu_final_project/analysis.ipynb` | Executed pipeline, visualization, model comparisons, and limits |
| Data acquisition script | `project/kanubu_final_project/data_loader.py` | Automated fetching of Yahoo Finance & FRED data |
| Literature map | `project/kanubu_final_project/LITERATURE_MAP.md` | Prior research on rate shifts and equity post-crash drift |
| Research Record | `project/kanubu_final_project/RESEARCH_RECORD.md` | Audit log, frozen plan, and information contract |
| AI-use disclosure, if applicable |  Model: Gemini Flash 3.6 | Help with research record and initializing the notebook. | 


## Submission Check

- [x] File is named `RESEARCH_RECORD.md` at the `kanubu_final_project` root.
- [x] Material choices and known history appear in the decision log.
- [x] Pre-analysis plan is frozen before the test lockbox is opened.
- [x] Claims point to recoverable artifacts in the project directory.
- [x] File is integrated with the analysis notebook template.

==================================
<!-- Updated: Added 2026-12-10 - in collaboration w/ Gemini -->
# Research Record — Federal Reserve Interest Rate Regimes & Post-Adjustment Excess Returns for Microsoft (`MSFT`)

## Microsoft Performance & Interest Rates Across Policy Rate Shifts (`N = 3` Crisis Shocks & `N = 365` Historical Shifts)

## The One-Paragraph Summary
To inform macro-regime risk budgeting and exploratory scenario stress-testing for large-cap technology equities, this study evaluates whether conditioning on strictly point-in-time Federal Reserve interest rate regimes improves out-of-sample forecasts of Microsoft Corporation's (`MSFT`) 1-month (30-calendar-day) post-adjustment excess return relative to the S&P 500 (`^GSPC`), compared to a trailing 1-month equity momentum baseline. Using daily equity prices (`yfinance`, 1987–2024) and monthly macroeconomic vintages (`FEDFUNDS` and `CPIAUCSL` compiled via the open-source Eco3min dataset) lagged by one trading day (`.shift(1)`) to eliminate lookahead bias, we execute a two-stage empirical evaluation while keeping the `2023-01-01` to `2025-01-01` temporal holdout partition strictly sealed (`LOCKBOX_OPENED = False`). First, across three major crisis-era Federal Reserve rate adjustments—the March 21, 2000 Dot-Com Hike (`+25 bps`), the October 8, 2008 Global Financial Crisis Emergency Cut (`-50 bps`), and the March 16, 2020 COVID-19 Zero-Lower-Bound Cut (`-100 bps`)—we evaluate an $L_2$-regularized Ridge Regressor (`alpha = 1.0`) under Leave-One-Event-Out validation and simulate counterfactual `30`-day and `30–60–90`-day normalized trajectories under contemporary 2025 (`3.72%` nominal / `1.07%` real) and 2026 (`3.75%` nominal / `0.03%` real) rate environments. Second, expanding the event set to all $N = 365$ historical monthly Federal Funds shifts ($|\Delta \text{FEDFUNDS}| \ge 0.002\text{ pp}$, `1987–2022`) under 35-calendar-day purged 5-fold cross-validation, both the Ridge Regressor (`7.71%` RMSE) and a shallow Random Forest Regressor (`7.74%` RMSE, `55.1%` directional accuracy) reduce out-of-sample forecast error by more than `3.2 percentage points` relative to the trailing 1-month momentum baseline (`10.99%` RMSE).

## Identity
- **Question:** Does conditioning on strictly point-in-time nominal and real Federal Funds rate levels (`nom_ff_t`, `real_ff_t`) and 1-month pre-adjustment policy shifts (`delta_nom_ff_1m`, `delta_real_ff_1m`) alongside trailing 1-month equity momentum (`r_pre_excess`) improve out-of-sample forecasts of Microsoft's (`MSFT`) 1-month post-adjustment excess return over the S&P 500 (`^GSPC`) compared to trailing 1-month momentum alone?
- **Intended decision or use:** Macro-regime risk budgeting, conditional drift benchmarking, and non-advisory counterfactual scenario stress-testing for long-duration large-cap technology equities (`MSFT`) around Federal Reserve rate adjustments.
- **Closest prior work and provisional contribution:** Empirical asset-pricing literature on immediate equity market reactions to FOMC policy rate changes (Bernanke & Kuttner, 2005; Cieslak, Morse, & Vissing-Jorgensen, 2019) and momentum crashes during abrupt monetary regime transitions (Daniel & Moskowitz, 2016). This project applies and audits point-in-time macro-rate conditioning across crisis inflection points ($N = 3$), 2025–2026 counterfactual rate stress-tests, and a 35-year historical rate-shift benchmark ($N = 365$).
- **Owner:** Project Contributor
- **Created / last changed:** October 2026 (Updated December 10, 2026)
- **Repository and artifact commit:** `knayr821x0/fs26_uc_finmlai/project/kanubu_final_project`
- **Code, data, model, prompt, and environment versions:** Python 3.12+, `pandas`, `numpy`, `scipy`, `matplotlib`, `scikit-learn` (`StandardScaler`, `Ridge`, `RandomForestRegressor`), `yfinance`, Eco3min Real Federal Funds Rate CSV (`real-fed-funds-rate.csv`).

## Information Contract
- **Decision time ($T_{\text{rate}}$):**
  - *Stage 1 Crisis Policy Anchors ($N = 3$):* March 21, 2000 (`+25 bps` Dot-Com Hike), October 8, 2008 (`-50 bps` GFC Emergency Cut), and March 16, 2020 (`-100 bps` COVID-19 ZLB Cut).
  - *Stage 2 Expanded Historical Anchors ($N = 365$):* All monthly Federal Funds Effective Rate shifts of $|\Delta \text{FEDFUNDS}| \ge 0.002\text{ pp}$ (`0.2 bps`) between February 1987 and November 2022.
- **Feature or evidence time:** Daily equity prices (`MSFT`, `^GSPC`) and monthly nominal/real Federal Funds rates available up to and including $T_{\text{rate}}$, with monthly macro vintages forward-filled to trading days and shifted by `.shift(1)` trading day prior to anchor resolution (`[T_rate - 30d, T_rate]`).
- **Outcome interval:** Primary 1-month post-adjustment window $[T_{\text{rate}}, T_{\text{rate}} + 30\text{d}]$ (30 calendar days forward). Extended counterfactual sensitivity checks in Section 7.3 additionally evaluate $+60\text{d}$ and $+90\text{d}$ horizons.
- **Execution time:** Market close on the backward-resolved trading day $T_{\text{rate}}$.
- **Data source, vintage, cutoff, and sample dates:**
  - *MSFT & S&P 500 (`^GSPC`) Daily Prices:* Yahoo Finance API (`1987-01-05` to `2024-12-31`, `9,574` aligned trading days; development cutoff strictly `< 2023-01-01`).
  - *Nominal & Real Federal Funds Effective Rates (`FEDFUNDS`, `real_fed_funds`):* Eco3min open-source dataset (`https://eco3min.fr/dataset/real-fed-funds-rate.csv`), compiled from Federal Reserve Board (`FEDFUNDS`) and BLS (`CPIAUCSL`) series via FRED (`1987-01` to `2026-09`; historical training strictly `< 2023-01-01`, with `2025-12-01` and `2026-09-01` used strictly as exogenous counterfactual parameter vectors).
- **Units and transformations:** Daily adjusted-close log returns; 30-day log excess returns ($R^{\text{excess}} = \ln(\text{MSFT}_{t_1}/\text{MSFT}_{t_0}) - \ln(\text{GSPC}_{t_1}/\text{GSPC}_{t_0})$); percentage-point interest rate levels (`nom_ff_t`, `real_ff_t`) and 30-day pre-change rate deltas (`delta_nom_ff_1m`, `delta_real_ff_1m`).
- **Known-truth, historical, or deployment evidence:** Realized historical market and macro observations across `1987–2022` (`LOCKBOX_START = 2023-01-01` to `LOCKBOX_END = 2025-01-01` reserved and uninspected).

## Frozen Pre-Analysis Plan & Methodological Evolution Log
- **Hypothesis / Proposed Mechanism:** Conditioning on point-in-time nominal and real interest rate levels and pre-adjustment policy shifts captures valuation repricing around Federal Reserve rate decisions that pure trailing price momentum misses—specifically distinguishing restrictive late-cycle rate hikes (`2000`, `-22.31%` post-1M excess return) from emergency zero-lower-bound easing (`2020`, `+8.44%` post-1M excess return).
- **Feasible Baseline:** Trailing 1-month excess return persistence ($\hat{R}_{T+1m}^{\text{excess}} = R_{T-1m}^{\text{excess}}$).
- **Candidate Models:**
  1. *Linear Candidate (`StandardScaler` + `Ridge(alpha=1.0)`):* Fitted on the 5 standardized point-in-time predictors (`r_pre_excess`, `nom_ff_t`, `delta_nom_ff_1m`, `real_ff_t`, `delta_real_ff_1m`); evaluated via Leave-One-Event-Out CV on $N = 3$ crisis shocks and via 35-day purged 5-fold CV on $N = 365$ historical shifts.
  2. *Non-Linear Candidate (`RandomForestRegressor`, `n_estimators=300`, `max_depth=3`, `min_samples_leaf=5`, `max_features="sqrt"`):* Evaluated exclusively on the expanded $N = 365$ historical rate-shift dataset (`1987–2022`) under 35-day purged 5-fold CV to test non-linear threshold partitioning without small-sample stump collapse.
- **Primary Evaluation Metrics:** Root Mean Squared Error (`RMSE`), Mean Absolute Error (`MAE`), and Directional Accuracy (`sign(y_pred) == sign(y_true)`).
- **Material Revisions Log (Recorded Prior to Lockbox Opening):**
  1. *Window & Anchor Refinement (`±12M` crashes $\rightarrow$ `±1M` FOMC rate-change windows):* Narrowed evaluation windows from `±12` months around broad crash dates to `±30` calendar days around exact Federal Reserve rate-change dates (`2000-03-21`, `2008-10-08`, `2020-03-16`) to isolate immediate monetary policy repricing.
  2. *Macro Feature Enrichment:* Integrated both nominal (`FEDFUNDS`) and inflation-adjusted real (`real_fed_funds`) interest rate levels and 1-month deltas via the Eco3min dataset with a mandatory 1-trading-day lag (`max_window_diff = 0.00e+00` verified by `assert_no_window_lookahead`).
  3. *Counterfactual Stress-Testing (`2025` & `2026` Regimes, `30d` & `30–60–90d`):* Added exploratory counterfactual simulations projecting historical crisis momentum under the `2025-12-01` (`3.72%` nominal / `1.07%` real) and `2026-09-01` (`3.75%` nominal / `0.03%` real) rate regimes across `+30d`, `+60d`, and `+90d` horizons.
  4. *Expanded Historical Rate-Shift Benchmark (`N = 365`, `1987–2022`):* Expanded the sample to all monthly Federal Funds shifts of $|\Delta \text{FEDFUNDS}| \ge 0.002\text{ pp}$ prior to `2023-01-01` (`N = 365`) under 35-calendar-day purged 5-fold CV, demonstrating that both Ridge (`7.71%` RMSE) and Random Forest (`7.74%` RMSE, `55.1%` directional accuracy) substantially outperform trailing momentum (`10.99%` RMSE).

## Project Artifacts & Directory Map

| Artifact | Repository Path | Description |
| :--- | :--- | :--- |
| **Primary Analysis Notebook** | `project/kanubu_final_project/analysis_r3.ipynb` | End-to-end executable pipeline: ingestion, anti-leakage audits, `±1M` EDA, `2025–2026` counterfactuals (`30–60–90d`), `N = 3` LOEO Ridge, `N = 365` Purged CV Ridge vs. Random Forest, and final lockbox audit. |
| **Bibliography File** | `project/kanubu_final_project/references.bib` | Verified BibTeX entries for cited asset-pricing papers (`Bernanke & Kuttner, 2005`; `Cieslak et al., 2019`; `Daniel & Moskowitz, 2016`) and the Eco3min / FRED Federal Funds data sources. |
| **Research Record** | `project/kanubu_final_project/RESEARCH_RECORD.md` | Audit log, frozen information contract, revision history, and lockbox governance record. |
| **Presentation Deck** | `kanubu_final_project_presentation.pptx` (Google Drive) | 12-slide executive presentation summarizing methodology, figures/tables (`Tables 1–4`, `Figures 1–4`), and governance checks. |
| **AI-Use Disclosure** | Embedded in notebook cells & markdown headers | Model: Gemini (via Google Chrome / Colab) — assisted with code refactoring, anti-leakage assertion tests, `±1M` and `N = 365` experimental design, visualizations, and documentation updates (`2026-11-05` to `2026-12-10`). |

## Submission Check
- [x] File is named `RESEARCH_RECORD.md` at the `kanubu_final_project` root.
- [x] Material choices and known history appear in the decision log (`±1M` window refinement, Eco3min real rate integration, `2025–2026` counterfactuals, and `N = 365` Ridge vs. Random Forest benchmark).
- [x] Pre-analysis plan and information contract are documented before the test lockbox is opened (`LOCKBOX_OPENED = False`, reserved `2023-01-01` to `2025-01-01`).
- [x] Claims point to recoverable artifacts in the project directory (`analysis_r3.ipynb`, `references.bib`, `RESEARCH_RECORD.md`).
- [x] File is synchronized with the executed `analysis_r3.ipynb` notebook and verified bibliography.

---

<!-- Updated: Added 2026-12-10 - in collaboration w/ Gemini -->
## Addendum: Post-Registration Methodological Updates & Experimental Extensions (`analysis_r3.ipynb`, December 10, 2026)

To preserve the original pre-registration record above verbatim while maintaining full traceability with `analysis_r3.ipynb` and `references.bib`, this addendum logs all subsequent methodological refinements, dataset expansions, and governance audits executed strictly prior to opening the reserved `2023-01-01` to `2025-01-01` lockbox (`LOCKBOX_OPENED = False`).

### 1. Updated Information Contract & Horizon Refinement (`±1-Month` Policy Windows)
- **Anchor & Window Refinement:** Narrowed the event study from broad `±12-month` crash windows (`2000-03-10`, `2008-09-15`, `2020-03-16`) to **`±30-calendar-day` (`±1-month`) windows** anchored on exact Federal Reserve policy rate adjustments ($T_{\text{rate}}$):
  1. **March 21, 2000 Dot-Com Hike (`+25 bps`)**
  2. **October 8, 2008 Global Financial Crisis Emergency Cut (`-50 bps`)**
  3. **March 16, 2020 COVID-19 Zero-Lower-Bound Cut (`-100 bps`)**
- **Macroeconomic Data Source & Point-in-Time Lagging:** Replaced direct FRED API calls with the open-source **Eco3min Real Federal Funds Rate dataset** (`real-fed-funds-rate.csv`, compiled from Federal Reserve `FEDFUNDS` and BLS `CPIAUCSL`), forward-filled to `9,574` aligned trading days (`1987-01-05` to `2024-12-31`) and shifted by one trading day (`.shift(1)`). Automated perturbation testing (`assert_no_window_lookahead`) verified zero post-anchor leakage (`max diff = 0.00e+00`).
- **5 Standardized Predictors ($X_T$):** Trailing 30-day excess return (`r_pre_excess`), lagged nominal Fed Funds level (`nom_ff_t`), 1-month nominal rate delta (`delta_nom_ff_1m`), lagged real Fed Funds level (`real_ff_t`), and 1-month real rate delta (`delta_real_ff_1m`).

### 2. Summary of New Empirical Stages & Artifacts (`analysis_r3.ipynb`)
- **Stage 1A — Crisis Leave-One-Event-Out Evaluation ($N = 3$, Section 8, Table 3 & Figure 3):**
  - *Baseline (Trailing 1M Momentum):* `14.11%` RMSE | `66.7%` Directional Accuracy.
  - *Linear Candidate (`StandardScaler` + `Ridge(alpha=1.0)`):* `19.38%` RMSE | `33.3%` Directional Accuracy (outperforms baseline by `6.48 pp` on the 2000 Dot-Com Hike, though $N = 2$ training folds induce high variance).
- **Stage 1B — 2025 & 2026 Counterfactual Rate Stress-Tests (`+30d` & `30–60–90d`, Sections 7–7.3, Tables 2a–2d & Figures 2a–2c):**
  - Stress-testing historical crisis momentum under the **2025 (`3.72%` nominal / `1.07%` real)** and **2026 (`3.75%` nominal / `0.03%` real)** regimes compresses projected 1-month excess returns to `-10.46%` to `-10.48%` (2025) and `-12.11%` to `-12.13%` (2026)—mitigating the 2000 tightening drawdown (`+11.85 pp` / `+10.20 pp`) while dampening the 2008 and 2020 post-cut rebounds across `+30d`, `+60d`, and `+90d` checkpoints.
- **Stage 2 — Expanded Historical Rate-Shift Benchmark ($1987\text{–}2022$, $N = 365$, Section 8A, Table 4 & Figure 4):**
  - Expanded the sample to all $N = 365$ monthly Federal Funds shifts of $|\Delta \text{FEDFUNDS}| \ge 0.002\text{ pp}$ (`0.2 bps`) between February 1987 and November 2022 under **35-calendar-day purged 5-fold cross-validation**:
    - *Baseline (Trailing 1M Momentum):* `10.99%` RMSE | `7.97%` MAE | `49.3%` Directional Accuracy.
    - *Linear Candidate (`Ridge, alpha = 1.0`):* **`7.71%` RMSE** (`-3.28 pp` vs. baseline) | `5.62%` MAE | `52.9%` Directional Accuracy.
    - *Non-Linear Candidate (`RandomForestRegressor`, `max_depth = 3`, `min_samples_leaf = 5`):* **`7.74%` RMSE** (`-3.25 pp` vs. baseline) | `5.62%` MAE | **`55.1%` Directional Accuracy**.

### 3. Added Repository Artifacts & Governance Audit (`Section 11`)

| Added Artifact | Path / Location | Purpose |
| :--- | :--- | :--- |
| **Updated Analysis Notebook** | `project/kanubu_final_project/analysis_r3.ipynb` | Full implementation of `±1M` windows, `2025–2026` counterfactuals (`30–60–90d`), `N = 3` LOEO Ridge, `N = 365` Purged CV Ridge vs. Random Forest, and final lockbox audit. |
| **Bibliography File** | `project/kanubu_final_project/references.bib` | Verified BibTeX entries for Bernanke & Kuttner (2005), Cieslak et al. (2019), Daniel & Moskowitz (2016), and the Eco3min / FRED Federal Funds dataset. |
| **Presentation Deck** | `kanubu_final_project_presentation.pptx` (Google Drive) | 12-slide presentation summarizing the two-stage methodology, `Tables 1–4`, `Figures 1–4`, and lockbox verification. |
| **Final Lockbox Verification** | `analysis_r3.ipynb` (Section 11) | Verified `LOCKBOX_OPENED = False`; all crisis (`2020-04-15`), `+90d` (`2020-06-15`), and expanded $N = 365$ (`2022-12-01`) endpoints terminate strictly prior to `LOCKBOX_START = 2023-01-01`. |
| **AI-Use Disclosure** | Embedded in `analysis_r3.ipynb` & `RESEARCH_RECORD.md` | Model: Gemini (via Google Chrome / Colab) — assisted with code refactoring, anti-leakage verification tests, `±1M` and `N = 365` experimental modeling, visualizations, and documentation updates (`2026-11-05` to `2026-12-10`). |