# Alzheimer's-Related Healthcare Analytics & Predictive Modeling

**Gradient-boosted classification, healthcare data analytics, demographic segmentation and geospatial exploration**

Ryan Strauss | Penn State graduate Data Analytics | DAAN 871 | December 2025

## Project overview

This graduate analytics project investigates patterns in Alzheimer's-related healthcare activity using an IQVIA dataset supplied for academic coursework. It combines exploratory data analysis, demographic and geographic comparisons, and a predictive classification proof of concept. The broader research also explores whether state-level collegiate contact-sports participation is associated with geographic patterns in healthcare activity.

**Scope:** The supplied notebook predicts a record-level diagnosis-count indicator, not a verified Alzheimer's diagnosis or future disease onset. The project is exploratory and is not a clinical screening or diagnostic tool.

## Analytical objectives

- Explore differences in recorded healthcare activity by age group, gender, payment method and geography.
- Examine medication utilization and geographic patterns using data visualizations.
- Explore state-level sports participation as an ecological proxy, not a measure of individual exposure or injury.
- Develop a classification pipeline and evaluate accuracy, sensitivity, specificity, ROC AUC, and feature importance.

## Dataset

The completed model uses the course-provided IQVIA file `CLEAN_BY_STATE.csv`. The saved run includes **496,792 records**, with 61,985 positive proxy labels and 434,807 zero labels after missing values are filled.

The data include medication, brand/generic classification, gender, age group, payment method, state, and visit-related counts. The report also describes aggregate sports participation data and U.S. Census population estimates.

The raw clinical and commercial source files are not distributed in this repository. See [data notes](data/README.md).

## Predictive modeling pipeline

1. Convert the recorded diagnosis count to numeric and replace missing or nonnumeric values with zero, following the original exploratory workflow.
2. Create a binary outcome: 0 for zero recorded diagnoses and 1 for at least one recorded diagnosis. The notebook includes a fallback threshold for single-class data; the saved successful run used the original threshold.
3. Select six categorical predictor fields: medication, brand/generic, gender, age group, payment method, and state.
4. Split records into 70% training and 30% held-out testing sets using stratification and a fixed random seed.
5. Encode categorical predictors with scikit-learn's OneHotEncoder and fit a GradientBoostingClassifier in a preprocessing/model pipeline.
6. Evaluate predictions with the confusion matrix and classification metrics; plot ROC and estimate an AUC interval from 2,000 bootstrap resamples.
7. Examine tree-based feature importance for the one-hot encoded categories.

The original project calls its boosted-tree approach “C5.0-style.” The actual implementation uses scikit-learn gradient boosting, not a literal C5.0 algorithm.

## Recorded results

| Held-out metric | Value |
|---|---:|
| Test records | 149,038 |
| Accuracy | 89.5% |
| Sensitivity | 16.8% |
| Specificity | 99.8% |
| Positive-class precision | 92.4% |
| Positive-class F1 | 0.285 |
| ROC AUC | 0.887 |
| 95% bootstrap AUC interval | 0.884–0.889 |

These are the historical metrics saved in the submitted notebook, not a new or independently validated model run.

![Saved ROC curve](figures/roc-curve.png)

*ROC curve based on the original held-out predictions.*

The classifier shows rank discrimination for the defined proxy, but low sensitivity at the default decision threshold. The majority-class accuracy baseline is about 87.5%, so overall accuracy alone is not informative.

![Saved feature importance plot](figures/feature-importance.png)

*The strongest individual encoded features included Donepezil HCL, Memantine HCL, managed Medicaid, and Florida. Importance is model-specific and does not establish causal effects or indicate individual disease risk.*

## Broader research and visualization

The original report also describes geographic choropleth and cartogram comparisons, medication distributions by demographic groups, and an exploratory state-level contact-sports index derived from collegiate participation. Those analyses are summarized in [docs/report-summary.md](docs/report-summary.md); the separate notebooks used to create those analyses were not supplied.

## Limitations

- **Target definition:** The target is a diagnosis-count proxy, not a confirmed Alzheimer's case label.
- **Missingness:** The report identifies 434,807 missing diagnosis-count entries; the saved run has the same number of zero-class records after imputation. This may cause the model to learn documentation or missingness patterns rather than disease presence.
- **Imbalance:** Sensitivity is only 16.8% at the recorded operating point.
- **Predictor leakage:** Medication may reflect a diagnosis or treatment decision that has already occurred. Its predictive importance does not establish early detection ability.
- **Validation:** A random record-level split does not establish independent patient-level, temporal, or external clinical validity.
- **Ecological inference:** State-level sports participation cannot establish individual participation, concussion history, or a causal relationship with disease.
- **Clinical use:** This is a retrospective academic analysis and must not be used for medical decisions.

## Repository contents

| File or folder | Purpose |
|---|---|
| [notebooks/alzheimers_predictive_model.ipynb](notebooks/alzheimers_predictive_model.ipynb) | Completed predictive model and original aggregate results |
| [docs/report-summary.md](docs/report-summary.md) | Summary of research report, exploratory findings and limitations |
| [figures/](figures/) | Original ROC, bootstrap AUC, and feature-importance plots |
| [data/README.md](data/README.md) | Source, schema and access notes |
| [requirements.txt](requirements.txt) | Python dependencies |

## Getting started

The notebook can be reviewed directly on GitHub without downloading any clinical data. To reproduce the workflow with authorized access to the original course data:

1. Place the appropriate `CLEAN_BY_STATE.csv` file in `data/`.
2. From the repository root, install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   jupyter lab
   ```

3. Open `notebooks/alzheimers_predictive_model.ipynb` and run its completed pipeline.

The notebook is adapted from the original Colab workflow. It has not been rerun; package versions have not been pinned to the historical Colab environment.

## Technologies

Python · pandas · NumPy · scikit-learn · matplotlib · Jupyter · Gradient Boosting · Classification · Bootstrap Resampling · Feature Importance · Healthcare Analytics

## Attribution

Research by Ryan Strauss, December 2025, as part of Penn State DAAN 871. IQVIA data were supplied through academic coursework. Public contextual data sources cited in the report include the [US Collegiate Sports Dataset](https://www.kaggle.com/datasets/umerhaddii/us-collegiate-sports-dataset) and [2019 National and State Population Estimates](https://www.census.gov/newsroom/press-kits/2019/national-state-estimates.html). No redistribution of original IQVIA data is authorized by this repository.
