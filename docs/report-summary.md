# Research report summary

## Analysis of Alzheimer's and primary factors of local sport preference, gender and Medicare status

**Author:** Ryan Strauss  
**Course:** DAAN 871, Penn State graduate Data Analytics  
**Date:** December 2025

## Research objective

The original course report examines demographic, payment, medication and regional patterns in Alzheimer's-related healthcare data. It was designed as an exploration of visualization and predictive analytics, with questions about healthcare utilization, age and gender, payment method, geographic variation, and sports participation.

## Exploratory data analysis

The report describes two IQVIA files, including a state-level visit dataset with fields describing age bands, gender, medication, payment, geographic location and visit-related counts. It identifies a substantial number of missing observations and notes that the count of 434,807 missing values represents approximately 87.52% of 496,792 records. This missingness is a central analytical limitation.

Age and gender distributions vary across medication classes. The report describes higher recorded prescription activity among older age groups for several common medications and higher female than male prescription counts, while some less frequently recorded medications show more even distributions. These are observed aggregate counts, not population-normalized incidence or sex-specific risk estimates.

## Geographic and sports participation analysis

The broader report introduces collegiate sports participation and Census population estimates as regional contextual measures. It groups 2019 collegiate participation by sport and state, ranks states, and calculates a custom weighted index of participation, including a separate index for football, ice hockey, soccer, wrestling and lacrosse. Choropleth maps, cartograms and scatterplots were used to compare the regional indicators.

The report describes geographic variation, including patterns in parts of the Northeast and Midwest. It also reports that the visual relationship between Medicare prevalence and the Alzheimer's-related measure was not strong. These results are exploratory: differences in age structure, healthcare access, reporting, population composition and other unmeasured factors could explain regional patterns. A contemporary state-level sports activity index cannot establish historical exposure for an individual or causation.

## Predictive model

The submitted notebook fits a one-hot encoded gradient-boosted tree classifier with a stratified 70/30 record-level train/test split. The six input fields are medication, brand/generic, gender, age range, payment method and state. The modeled target is an indicator of at least one recorded diagnosis associated with the visit, after filling missing or nonnumeric diagnosis counts with zero.

The successful saved model produced the following confusion matrix:

| Actual / predicted | 0 | 1 |
|---|---:|---:|
| 0 | 130,186 | 256 |
| 1 | 15,463 | 3,133 |

AUC was 0.887; the bootstrap interval was 0.884–0.889. Accuracy, sensitivity and specificity were 0.895, 0.168 and 0.998 respectively. The low sensitivity illustrates why evaluation on imbalanced data requires more than overall accuracy.

![Bootstrap AUC distribution](../figures/bootstrap-auc.png)

*Original saved bootstrap AUC distribution from the completed notebook.*

The original report highlights Donepezil and Memantine and notes the contribution of payment, age and geographic variables. The notebook's individual encoded feature importance ranks are consistent with the medication-related findings. They should not be treated as causal evidence or health recommendations.

## Portfolio interpretation and limitations

The original report broadly discusses predicting Alzheimer's risk, but the supplied implementation predicts a record-level diagnosis-count indicator; it does not establish a clinically verified case/control outcome. Given the equality between the reported missing-count total and the modeled zero-label count, the ability to classify missingness is a major concern. A random record-level split and use of treatment-related features may further overstate applicability to a distinct clinical prediction task.

The missing-value treatment, response definition, class imbalance, potential treatment-related leakage and ecological nature of the sports comparisons are all significant limitations. The study is an educational proof of concept; no clinical application or patient-level causal inference is warranted.

## Future research directions

The report suggests richer diagnosis definitions, geographic and temporal data, socioeconomic and lifestyle features, and deeper investigation of participation and injury history. A future clinical prediction study would first require an independently verified label, explicit treatment of missingness, appropriate patient/group or temporal splitting, and independent validation, followed by rigorous assessment of calibration and clinically relevant operating thresholds.

## References and scope

- IQVIA data supplied in the Penn State course materials (restricted source).
- [US Collegiate Sports Dataset](https://www.kaggle.com/datasets/umerhaddii/us-collegiate-sports-dataset).
- U.S. Census Bureau, [2019 National and State Population Estimates](https://www.census.gov/newsroom/press-kits/2019/national-state-estimates.html).

This Markdown document summarizes the original report for portfolio use. The original Word report and separate visualization notebooks are not distributed, and the completed predictive model has not been rerun.
