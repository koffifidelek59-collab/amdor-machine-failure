# Model card: AMDOR machine failure risk model

A model card ([Mitchell et al., 2019](https://doi.org/10.1145/3287560.3287596)) documents what a model is for and where it fails; a datasheet does the same for the data ([Gebru et al., 2021](https://doi.org/10.1145/3458723)).

| Field | Value |
|---|---|
| **Model** | XGBoost classifier, 400 trees of depth 4, failures weighted by the class ratio |
| **Inputs** | quality, 5 readings, temperature difference, mechanical power, tool load |
| **Output** | risk score from 0 to 1; alert at **0.51** (missed failure = 10 false alarms) |
| **Training data** | AI4I 2020, records 1 to 8,000 (first 80 %, in time order) |
| **Test results** | 2,000 future records, 39 failures: PR-AUC 0.781, recall 0.72, precision 0.88; Brier skill score 0.60 (0.68 after isotonic recalibration) |
| **By mode** | overstrain 21/21, power 10/10, tool wear 1/10, no mode 0/2 |
| **Intended use** | rank records for inspection, together with a tool replacement rule |
| **Out of scope** | automatic shutdown; causal claims; another plant without retraining |
| **Artefacts** | `models/xgboost_failure_model.joblib`, `models/model_metadata.json` |

**Limitations.**

* **Synthetic data** with sharp boundaries: real scores will be lower and must be measured on plant data.
* **No vibration, timestamp or machine identifier**: vibration is the classic early signal of mechanical wear.
* **Detection, not forecasting**: the model scores the product being processed, without a warning horizon.
* **Small test period**: 39 failures and no heat dissipation failure; HDF detection rests on cross-validation.
* **Assumed costs**: the 10 to 1 ratio and the costs of the replacement policy must come from the plant.
