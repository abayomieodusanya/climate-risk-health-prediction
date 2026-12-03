# Climate Risk and Health Prediction

An end-to-end data analysis and machine learning project exploring historical mortality records in Uganda (2007–2022) and predicting climate-sensitive mortality (`is_climate_sensitive`) across unseen communities.

## Project Highlights
* **Dataset:** 3,146 training records and 1,030 held-out test records spanning 2007–2022.
* **Validation Strategy:** 5-fold **StratifiedGroupKFold** grouped by `location` to ensure true spatial generalization to unseen villages.
* **Best Model:** Tuned **Random Forest** (`max_depth=5`, `n_estimators=300`, `max_features=0.5`, `min_samples_leaf=3`) achieving **0.8213 ROC-AUC**, **0.81 F1-Score**, and **84% Recall** on unseen locations.

## Key Findings & Recommendations
* **Early Childhood Vulnerability:** Children aged **1–5** experienced a **91.9%** climate-sensitive mortality rate and infants (**<1 year**) experienced **78.8%**, compared to **50.5%** for adults (18–59) and **30.0%** for older adults (60+).
* **Weather-Age Interactions:** Engineered interaction features combining early childhood with local temperature (`under5_x_temp`) and rainfall (`under5_x_precip`) ranked among the top five predictors.
* **Public Health Action:** Target malaria prevention, clean water access, and pre-seasonal early warnings toward rural households with children under 5 ahead of peak wet months.

## How to Contribute
1. Switch to the **`dev`** branch (where active notebook development lives).
2. Fork the repository or create a feature branch off **`dev`** (e.g., `feature/satellite-climate-features`).
3. Submit a **Pull Request (PR)** targeting **`dev`** for review before merging into `main`.
