<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="220"/>

# Machine Failure Prediction for Proactive Maintenance: Sensor-Based Risk Scoring and Tool Replacement Optimisation

**AMDOR Analytics Data Science Internship 2026, Programme 02 (Manufacturing), week 1.**
Author: KOUAME Koffi Fidèle, Data Science Intern (ID AMD-2026-47791), 28 November to 20 December 2026.

## The question

Which machines should the maintenance team inspect first, and when should the tool be replaced? The project uses the
10,000 records of the AI4I 2020 dataset ([Matzka, 2020](https://doi.org/10.1109/AI4I49448.2020.00023);
[UCI repository](https://doi.org/10.24432/C5HS5C)).

## Main results

| Result | Value |
|---|---|
| Data | 10,000 records, 339 failures (3.39 %), no missing value, records in time order (120 tools) |
| Physical features | temperature difference, mechanical power, tool wear x torque: XGBoost PR-AUC 0.80 to 0.90 |
| Readable model | a decision tree of depth 5 (20 rules) reaches a CV PR-AUC of 0.84 |
| Selected model | XGBoost, alert threshold 0.51 (missed failure = 10 false alarms) |
| Future records (last 20 %, 39 failures) | 28 detected, 4 false alarms; overstrain 21/21, power 10/10, tool wear 1/10 |
| Calibration | Brier skill score 0.60, 0.68 after isotonic recalibration fitted on training data |
| Inspection list | the riskiest 2 % of records contain 72 % of the failures |
| Tool replacement (Kaplan-Meier + age-replacement optimisation) | replace at 197 min: 57 to 87 % cheaper than today |
| Maintenance plan (model + replacement rule) | 37 of the 39 test failures covered |

## Folder

```
amdor-machine-failure/
├── machine_failure_prediction.ipynb   the project notebook (executed)
├── data/ai4i2020.csv                  dataset supplied with the brief
├── figures/                           the 10 figures of the notebook, 300 dpi
├── results/                           model_scores.csv, inspection_list_test_period.csv, summary.json
├── models/                            xgboost_failure_model.joblib, model_metadata.json
├── docs/                              model_card.md, datasheet.md
├── report/                            AMDOR_Machine_Failure_Report.pdf, the project report (18 pages)
├── slides/                            AMDOR_Machine_Failure_Presentation.pdf, the Friday presentation
├── assets/amdor_logo.png
└── environment.yml                    conda environment with the pinned package versions
```

## Run it with Anaconda and JupyterLab

The conda environment `amdor-machine-failure` (Python 3.12, conda-forge packages) is described in `environment.yml`.
Open **Anaconda Prompt**, go to the project folder and create it once:

```
cd path\to\amdor-machine-failure
conda env create -f environment.yml
```

Then, at each working session:

```
conda activate amdor-machine-failure
jupyter lab
```

Open `machine_failure_prediction.ipynb` and choose *Run > Run All Cells*.

| Task | Command in Anaconda Prompt |
|---|---|
| Update the environment after a change of `environment.yml` | `conda env update -f environment.yml --prune` |
| Show the installed versions | `conda list -n amdor-machine-failure` |
| Use the environment from another Jupyter (optional) | `python -m ipykernel install --user --name amdor-machine-failure --display-name "Python (amdor-machine-failure)"` |
| Remove the environment | `conda env remove -n amdor-machine-failure` |

The notebook reads `data/ai4i2020.csv` with a relative path, so keep it next to the `data/` folder. A full run takes
under a minute on a laptop CPU; every random step uses the seed 42, so the numbers are identical at each run.
The numbers are identical only with the package versions pinned in `environment.yml`: with a newer XGBoost, the
selected alert threshold and the number of false alarms change. Use the conda environment to reproduce the results.

## Using the saved model

```python
import json, joblib, numpy as np, pandas as pd

model = joblib.load("models/xgboost_failure_model.joblib")
meta = json.load(open("models/model_metadata.json"))
r = pd.DataFrame([{"air_K": 298.9, "process_K": 309.8, "speed_rpm": 1287, "torque_Nm": 61.9, "wear_min": 216,
                   "quality": 0}])                                  # quality: L = 0, M = 1, H = 2
r["delta_T_K"] = r.process_K - r.air_K
r["power_kW"] = r.torque_Nm * r.speed_rpm * 2 * np.pi / 60 / 1000
r["strain_kminNm"] = r.wear_min * r.torque_Nm / 1000
risk = model.predict_proba(r[meta["features"]])[:, 1]
print(risk, risk >= meta["threshold"])
```

## Intended use and limits

The model ranks records for inspection and supports the maintenance team; it does not control equipment, does not
prove causes and cannot catch every failure. The data are synthetic, so performance on plant data must be measured
first. See `docs/model_card.md`.

## License

MIT, Copyright (c) 2026 KOUAME Koffi Fidèle.
