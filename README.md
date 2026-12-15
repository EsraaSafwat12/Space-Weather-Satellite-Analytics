# Space Weather & Satellite Solar Array Telemetry Analytics

A data analysis and algorithm engineering project that studies satellite solar-array telemetry together with space-weather observations from May 2024. The project builds a time-aware analytical pipeline, investigates possible relationships between space-weather conditions and electrical output, and develops regression models to estimate total solar power.

> **Dataset note:** The original course dataset is not included in this repository. You must obtain `AD_Challenge.zip` from the course materials and upload it when running the notebook.

## Team Members

- **Esraa Safwat Mohamed** (إسراء صفوت محمد)
- **Marina Bassem Amin** (مارينا باسم أمين)
- **Arwa Mohamed Elshazly** (أروى محمد الشاذلي)

## Project Overview

Small satellites rely on photovoltaic solar arrays to generate the electrical power required by onboard systems and payloads. Monitoring solar-array output is important for understanding power availability and identifying possible environmental influences.

This project analyzes two complementary data sources covering May 2024:

1. Satellite solar-panel telemetry, including measurements from Panel 1 and Panel 2.
2. Space-weather observations sampled at five-minute intervals.

The main prediction target is **`Total_Solar_Power_W`**, measured in watts (W). In addition to prediction, the project explores whether geomagnetic and solar-wind conditions are associated with changes in panel voltage, current, and power.

## Project Objectives

- Understand the engineering problem and the structure of the available datasets.
- Inspect data types, units, sampling frequencies, timestamp consistency, and data quality.
- Identify and handle missing values, duplicate records, invalid measurements, sentinel values, and anomalies.
- Integrate satellite telemetry with space-weather observations using timestamps.
- Perform exploratory data analysis to investigate distributions, trends, and relationships.
- Engineer calendar, historical-lag, rolling-window, and space-weather features.
- Control target leakage by excluding same-timestamp panel measurements that directly determine the target.
- Apply feature selection using training data only.
- Analyze the computational complexity of feature engineering and feature selection.
- Train and compare regression models using chronological data splits.
- Evaluate model errors and investigate the reliability of model comparisons.
- Examine panel-level electrical measurements under quiet and disturbed geomagnetic-condition proxies, including selected time offsets.

## Repository Contents

| File | Description |
|---|---|
| `SpaceWeatherSatelliteAnalytics.ipynb` | Main Jupyter/Google Colab notebook. Contains data loading, preparation, integration, EDA, feature engineering, feature selection, model development, evaluation, and statistical investigations. |
| `Space_Weather_Solar_Power_Presentation.pptx` | Final project presentation summarizing the problem, workflow, technical decisions, results, and conclusions. |
| `README.md` | Project overview, dataset requirements, setup instructions, methodology, and notes for reproducing the analysis. |

## Datasets

The course-provided archive is named **`AD_Challenge.zip`**. It is intentionally not committed to this repository; obtain it from the official course materials.

The notebook expects the archive to contain the following source files:

- `RAW_Satellite_Power_Panel1_Panel2_May2024.csv`
- `All_spaceweather_5M.xlsx` — worksheet: `goess_part_flux_P5M`

The notebook includes data-loading/upload steps for the archive. When running in Google Colab, provide the ZIP file when prompted. Do not rename the expected source files unless you also update the corresponding notebook paths.

## Methodology and Workflow

### 1. Data Understanding and Preparation

The notebook examines the structure and quality of the satellite and space-weather datasets. The preparation workflow addresses timestamp validity, missing and invalid readings, sentinel-coded values, and measurement consistency. It documents the effect of cleaning decisions before the datasets are integrated.

### 2. Data Integration

Satellite telemetry and space-weather observations have different sampling frequencies. The notebook aligns them by timestamp using a backward as-of join with a five-minute tolerance. This approach uses the most recent available weather observation without matching a satellite record to a future weather observation.

### 3. Exploratory Data Analysis

Exploratory analysis is used to inspect the behavior and distributions of the electrical measurements and space-weather variables, and to investigate possible associations between environmental conditions and solar-array output.

### 4. Feature Engineering and Leakage Control

The engineered features include:

- Calendar and time-based features.
- Historical power lags.
- Rolling-window statistics calculated from historical measurements.
- Integrated space-weather measurements.

The target is `Total_Solar_Power_W`. Same-timestamp panel voltage, current, and power measurements that directly determine the target are excluded from the predictive feature set. Historical measurements are used instead, reducing the risk of target leakage.

### 5. Feature Selection and Complexity

Feature selection is fitted on the training split only. The notebook compares a univariate F-test (`f_regression`) and mutual information (`mutual_info_regression`) and retains a reduced set of features for model development. It also discusses the time and space complexity of feature engineering and feature-selection procedures.

### 6. Model Development and Evaluation

The notebook evaluates three regression approaches:

- **Median `DummyRegressor`:** a simple reference baseline.
- **`RandomForestRegressor`:** a tree-ensemble regression model.
- **`HistGradientBoostingRegressor`:** a histogram-based gradient boosting model.

A chronological train/validation/test split is used to respect the time order of observations. The validation set is used for model selection, while the held-out test set is used for final evaluation.

### 7. Statistical Validation of Model Differences

The notebook includes a direct comparison of Random Forest and HistGradientBoosting on the same held-out test timestamps. Their absolute errors are paired by observation, and the difference is defined as:

`Random Forest absolute error − HistGradientBoosting absolute error`

A positive difference means HistGradientBoosting has the smaller absolute error. A paired moving-block bootstrap is used with multiple block lengths to account more appropriately for possible serial dependence between adjacent observations. A paired Wilcoxon test is also reported as supplementary evidence and is interpreted cautiously because the observations may not be independent.

### 8. Space-Weather and Panel-Level Investigation

The notebook investigates contemporaneous and lagged relationships between space-weather conditions and panel electrical measurements. The lagged analysis compares the SYM-H condition at time *t* with Panel 1 and Panel 2 voltage, current, and power at *t*, *t + 5*, *t + 10*, and *t + 30* minutes.

Only exact elapsed-time matches are retained for each offset. Quiet and disturbed conditions are compared using the operational threshold **SYM-H ≤ -50 nT** for the disturbed proxy. The analysis reports group means, differences, percentage changes, and moving-block bootstrap intervals.

These are observational comparisons, not causal estimates. The threshold is an operational proxy and should not be interpreted as a definitive classification of every geomagnetic storm phase.

## Selected Results

The saved notebook reports the following held-out test results for the selected HistGradientBoosting model:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 0.2587 W |
| Root Mean Squared Error (RMSE) | 0.5938 W |
| R² | 0.9288 |

The median baseline test MAE is reported as **2.2211 W**. The notebook reports an approximately **88.4% reduction in MAE** relative to that baseline.

These values are the results saved in the notebook and should be regenerated by running the notebook from top to bottom. In particular, the additional direct model-comparison and lagged panel-analysis sections calculate their own results during execution; do not assume their outputs are current if the notebook has not been rerun.

## How to Run the Notebook

### Option A: Google Colab

1. Download or open `SpaceWeatherSatelliteAnalytics.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the `.ipynb` file, or open it from GitHub in Colab.
4. Run the initial setup and data-upload cells.
5. When prompted, upload the course-provided `AD_Challenge.zip` archive.
6. Run the notebook cells **from top to bottom** so that all intermediate variables and the supplementary statistical analyses are generated in order.
7. If Colab reports a missing Python package, install the package in a notebook cell with `%pip install package-name`, then rerun the affected cell.

### Option B: Local Jupyter Environment

1. Install Python and Jupyter Notebook or JupyterLab.
2. Install the libraries used by the notebook, including NumPy, pandas, Matplotlib, Seaborn, and scikit-learn. Excel input may also require an appropriate pandas Excel engine such as `openpyxl`.
3. Place `AD_Challenge.zip` where the notebook's upload or file-loading code can access it, and follow the notebook's data-loading instructions.
4. Open the notebook and execute all cells in order.

The notebook may rely on its included upload/setup workflow, so follow those cells rather than assuming the dataset archive is already extracted into a particular local directory.

## Important Notes and Limitations

- The analysis covers the available May 2024 observations, not all satellite operating periods.
- The model evaluation uses one chronological held-out test period; performance may differ in other periods or operating conditions.
- The model is less reliable during abrupt power transitions than during more stable intervals, as shown by the notebook's error analysis.
- Orbital position and illumination conditions are not explicitly observed in the supplied data and may influence the relationship between space weather and electrical output.
- Two electron channels were excluded because their timestamped records were entirely sentinel-coded in the analyzed data.
- SYM-H ≤ -50 nT is an operational disturbed-condition proxy, not a definitive storm-phase label.
- Serial dependence can affect conventional statistical tests. Moving-block bootstrap intervals help address this issue but still depend on the selected block lengths and available observation period.
- The observational space-weather comparisons do not establish causation.
- The dataset is not included in this repository; users must obtain it from the course materials before reproducing the analysis.

## Tools and Technologies

- **Python** — analysis and modeling.
- **Jupyter Notebook / Google Colab** — interactive workflow and execution.
- **Pandas and NumPy** — data preparation, integration, and feature engineering.
- **Matplotlib and Seaborn** — exploratory visualizations.
- **Scikit-learn** — feature selection, regression models, and evaluation metrics.

## Future Work

Potential extensions include analyzing a longer observation period, incorporating orbital-position and illumination data, validating models across multiple chronological periods, and benchmarking additional time-series or sequence-based approaches.

---

**Project:** Space Weather & Satellite Solar Array Telemetry Analytics  
**Data period:** May 2024  
**Prediction target:** `Total_Solar_Power_W` (W)
