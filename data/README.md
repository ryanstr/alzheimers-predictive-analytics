# Data access and input schema

The original model uses the IQVIA course dataset `CLEAN_BY_STATE.csv`. It is not provided in this public-facing repository. Access to the original data must be obtained through the appropriate academic or licensed channel. Do not upload patient-level, licensed or otherwise restricted healthcare data to a public GitHub repository.

With authorized access, place the data at `data/CLEAN_BY_STATE.csv`.

The predictive notebook requires the following column names:

| Field | Role |
|---|---|
| Product Sum | Medication category |
| Brand/Generic | Product classification |
| Patient Gender | Gender category |
| Patient Age Range | Age-band category |
| Method Of Payment | Payment method |
| State | Geographic category |
| Diagnoses Assoc w/ Visit | Numeric diagnosis-count field used to define proxy target |

The report also describes another IQVIA file. It is not required for the completed predictive classifier presented here. No raw data, row-level previews, private course links or fitted model artifacts are included.

Important: missing or nonnumeric diagnosis counts are treated as zero in the original code. This is retained to document the historical workflow, not recommended as a clinically valid approach.
