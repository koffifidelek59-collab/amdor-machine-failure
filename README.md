<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Machine Failure Prediction for Proactive Maintenance

### Sensor-Based Risk Scoring and Tool Replacement Optimisation

<br>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-3.2-EC4E20?style=for-the-badge)
![Survival analysis](https://img.shields.io/badge/Kaplan--Meier-survival-6A4C93?style=for-the-badge)
![Report](https://img.shields.io/badge/Report-18%20pages-B51963?style=for-the-badge&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

**Data quality &nbsp;·&nbsp; Physical features &nbsp;·&nbsp; Leakage control &nbsp;·&nbsp; Model comparison &nbsp;·&nbsp; Cost-based threshold &nbsp;·&nbsp; Calibration &nbsp;·&nbsp; Reliability &nbsp;·&nbsp; Maintenance plan**

<sub>

[**Question**](#-the-maintenance-question) &nbsp;•&nbsp; [**Results**](#-seven-questions-seven-answers) &nbsp;•&nbsp; [**Plan**](#-the-maintenance-plan) &nbsp;•&nbsp; [**Evidence**](#-the-evidence) &nbsp;•&nbsp; [**Method**](#-method) &nbsp;•&nbsp; [**Model**](#-the-model) &nbsp;•&nbsp; [**Run it**](#-run-it)

</sub>

**AMDOR Analytics Data Science Internship 2026 &nbsp;·&nbsp; Programme 02, Manufacturing &nbsp;·&nbsp; Week 1 project**

</div>

<br>

## 🎯 The maintenance question

An unplanned stop is the most expensive form of maintenance. Production stops, technicians and spare parts are mobilised at short notice, parts are scrapped and orders are late. The maintenance team can inspect only a small share of the operations, so the question is where to spend that attention:

<table>
<tr>
<td>

**Which machines and operations should the team inspect first, and when should the tool be replaced?**

</td>
</tr>
</table>

This project answers both questions on **the 10,000 records of the AI4I 2020 dataset**, through one reproducible pipeline: **one supplied file → a quality audit → physical features → a leakage-free chronological test → a cost-based alert threshold → a replacement rule → a maintenance plan.**

> [!NOTE]
> The five failure-mode flags are filled **after** a failure has been examined. The rule "any mode equals 1" alone reaches a recall of 0.973, so the flags are excluded from the inputs and kept only for the error analysis.

<br>

## ❓ Seven questions, seven answers

| | Question | Answer | |
|:---:|---|---|:---:|
| **Q1** | **What is in the data?** | **10,000 operations, 339 failures (3.39 %)**, one failure for 28.5 normal records. No missing value, no duplicate, no impossible reading. The label and the modes disagree on 27 records, all documented and kept. | <sub>Fig. 1</sub> |
| **Q2** | **Which variables carry the signal?** | Three **physical features** built from the readings: temperature difference, mechanical power, tool load. Failures shift most in torque (**+1.06 sd**), tool load (+1.05) and power (+0.97). | <sub>Fig. 2</sub> |
| **Q3** | **Do the failure modes have limits?** | Yes, and they are sharp. All **115 heat dissipation** failures sit at ΔT ≤ 8.6 K and speed ≤ 1,379 rpm; the **95 power** failures are exactly the records outside 3.5 to 9.0 kW; **overstrain** starts at a tool load of 11,003 min N m for L products. | <sub>Fig. 3</sub> |
| **Q4** | **Are the records in time order?** | Tool wear resets **119 times**, which gives **120 tool cycles** of about 84 operations on one machine (lag-one autocorrelation of the air temperature 0.999). The validation respects that order. | <sub>Fig. 4</sub> |
| **Q5** | **Which model, and how good?** | **XGBoost**, CV PR-AUC **0.90** against 0.80 on raw readings only: the features matter more than the algorithm. A readable **depth-5 tree (20 rules) reaches 0.84**. On the future records: PR-AUC 0.78, **28 of 39 failures detected, 4 false alarms** at the cost-based threshold 0.51. | <sub>Fig. 5-7</sub> |
| **Q6** | **Where does the model fail?** | **Overstrain 21/21 and power 10/10**, but **tool wear only 1/10**. The missed records have ordinary torque and power, so the sensors carry no information about them. Risk scores are close to probabilities: Brier skill score **0.60**, raised to **0.68** by an isotonic mapping. | <sub>Fig. 10</sub> |
| **Q7** | **What about the invisible failures?** | A reliability answer. **No tool failed before 198 min**, then survival drops fast (66 % at 220 min). Replacing at **197 min costs 57 to 87 % less** than current practice, where tools run to a median of 215 min and 46 of 120 fail first. | <sub>Fig. 8</sub> |

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ Physics beats the algorithm
The temperature difference, the mechanical power and the tool load raise the PR-AUC from **0.80 to 0.90**. Random Forest and XGBoost then differ by less than one fold standard deviation.

</td>
<td width="50%" valign="top">

### 🔧 Two tools for two problems
A classifier cannot see tool wear failures, so they are prevented instead of predicted. Model plus replacement rule cover **37 of the 39 test failures**.

</td>
</tr>
</table>

<br>

## 🧰 The maintenance plan

| | Action | Evidence |
|:---:|---|---|
| **1** | 🔍 **Inspect the riskiest 2 % of operations each day** | That slice holds **72 %** of the failures; the riskiest 1 % already holds 51 %. The ranked list is in [`results/inspection_list_test_period.csv`](results/inspection_list_test_period.csv). |
| **2** | 🚨 **Alert at a risk score of 0.51** | The threshold that minimises cost when a missed failure costs ten false alarms. The cost curve is almost flat between 0.2 and 0.8, so the rule is not fragile. |
| **3** | 🛠 **Replace every tool at 197 min of wear** | The first observed tool wear failure is at 198 min. This single rule prevents **9 of the 10** failures the model misses. |
| **4** | 🧯 **Keep a safety margin, for example 190 min** | The optimum sits at the edge of the observed data, with 46 failures. The survival curve must be updated as new tool lifetimes are recorded. |
| **5** | 📏 **Run the physical limits as simple alarms** | ΔT ≤ 8.6 K with speed ≤ 1,379 rpm, power outside 3.5 to 9.0 kW, tool load above the limit of the product quality. No model is needed for these. |
| **6** | 🌡 **Watch the ambient temperature** | A warm period between records 4,000 and 6,000 raises the failure rate to **7.7 % against 2.3 %** elsewhere, and holds 108 of the 115 heat dissipation failures. |
| **7** | 💰 **Replace the assumed costs by the plant costs** | The 10 to 1 ratio sets the alert threshold and the replacement age. Both move when the real costs are known. |
| **8** | 📡 **Add vibration and timestamps to the next dataset** | Vibration is the classic early signal of tool wear, and timestamps allow a target such as "failure within the next *h* hours". |

<br>

## 📈 The evidence

<p align="center"><img src="figures/fig09_inspection.png" alt="Failures caught when the riskiest records are inspected first" width="70%"><br><b>The capture curve</b> · <sub>the riskiest 2 % of the operations hold 72 % of the failures</sub></p>

<table>
<tr>
<td width="50%" align="center"><img src="figures/fig03_boundaries.png" alt="Failure modes in the space of the physical features"><br><b>Physical limits</b><br><sub>Q3 · heat dissipation, power, overstrain</sub></td>
<td width="50%" align="center"><img src="figures/fig05_models.png" alt="Model comparison"><br><b>Model comparison</b><br><sub>Q5 · PR-AUC and precision-recall curves</sub></td>
</tr>
<tr>
<td align="center"><img src="figures/fig06_threshold.png" alt="Expected cost against the alert threshold"><br><b>Cost of the threshold</b><br><sub>Q5 · the alert rule</sub></td>
<td align="center"><img src="figures/fig07_explanations.png" alt="Feature contributions with TreeSHAP"><br><b>Why an alert fires</b><br><sub>Q5 · exact TreeSHAP contributions</sub></td>
</tr>
<tr>
<td align="center"><img src="figures/fig08_tool_replacement.png" alt="Tool survival and replacement cost"><br><b>Tool reliability</b><br><sub>Q7 · Kaplan-Meier and replacement cost</sub></td>
<td align="center"><img src="figures/fig10_calibration.png" alt="Reliability diagram"><br><b>Calibration</b><br><sub>Q6 · observed rate against predicted risk</sub></td>
</tr>
</table>

<sub>All ten figures are in [`figures/`](figures) at 300 dpi, in the colour-blind-safe palette of the report.</sub>

<br>

## 📄 The report and the presentation

An 18-page report, [`report/AMDOR_Machine_Failure_Report.pdf`](report/AMDOR_Machine_Failure_Report.pdf), with its LaTeX source in [`report/latex/`](report/latex): the brief, the data, the features, the validation design, the model comparison, the threshold, the error analysis, the calibration, the reliability study, the maintenance plan and the limits.

The Friday presentation is [`slides/AMDOR_Machine_Failure_Presentation.pptx`](slides/AMDOR_Machine_Failure_Presentation.pptx).

<br>

## 🧪 Method

```mermaid
flowchart LR
    A[(ai4i2020.csv<br/>10,000 records)] --> B[Quality audit<br/>labels and modes]
    B --> C[Physical features<br/>delta T, power, tool load]
    C --> D[Leakage control<br/>chronological split 80/20]
    D --> E[Five models<br/>baseline to XGBoost]
    E --> F[Cost-based threshold<br/>errors, SHAP, calibration]
    D --> G[Kaplan-Meier<br/>120 tool cycles]
    G --> H[Age-replacement<br/>optimisation]
    F --> I{{Maintenance plan<br/>37 of 39 failures covered}}
    H --> I
```

<details>
<summary><b>🧹 Data quality: what was checked and found</b> <sub>(click to expand)</sub></summary>
<br>

The dataset is technically clean, and the problems that remain are in the labels, not the readings. Every check is in Section 6 of the notebook and in [`docs/datasheet.md`](docs/datasheet.md).

| Check | Result |
|---|---|
| Missing values, duplicated operations | None |
| Negative speed, torque or wear; process colder than the air | None |
| Product IDs | 10,000 distinct values, so the column identifies products, not machines |
| Failures | 339 of 10,000 (3.39 %), one for 28.5 normal records |
| Failures with no recorded mode | 9, kept and documented |
| Random failures (RNF) not labelled as a machine failure | 18, kept and documented |
| Failures with two or more modes | 24 |
| Modes | heat dissipation 115, overstrain 98, power 95, tool wear 46 |
| Failure rate by product quality | 3.9 % for L, 2.1 % for H, so quality is a predictor known before processing |

Extreme but plausible operating points (speed up to 2,886 rpm, torque down to 3.8 N m) are kept, because they carry information about failures. No record is excluded.

</details>

<details>
<summary><b>🔒 Validation design: how leakage is avoided</b> <sub>(click to expand)</sub></summary>
<br>

- **The mode flags are post-event information.** The rule "any mode equals 1" alone gives a recall of 0.973 and a precision of 0.948. The flags and the identifiers never enter the inputs.
- **The records are consecutive operations**, so a random split would train on the future. The models learn on records **1 to 8,000** (300 failures) and are tested once on records **8,001 to 10,000** (39 failures: 21 overstrain, 10 power, 10 tool wear, no heat dissipation).
- **Five-fold stratified cross-validation on the training period only** compares the models and selects the alert threshold, on out-of-fold predictions.
- **Accuracy is not used.** A model that never alerts is right 98.1 % of the time.

</details>

<details>
<summary><b>📐 Models and scores</b> <sub>(click to expand)</sub></summary>
<br>

Five-fold cross-validation on the training period, then one test on the future records. Missed failures and false alarms at the threshold 0.5, out of 39 test failures.

| Model | CV PR-AUC | Test PR-AUC | Missed | False alarms | Training time |
|---|:---:|:---:|:---:|:---:|:---:|
| Majority class | 0.038 | 0.020 | 39 | 0 | 0.1 s |
| Logistic Regression | 0.465 | 0.389 | 13 | 97 | 0.3 s |
| Decision tree, depth 5 | 0.842 | 0.738 | 5 | 89 | 0.2 s |
| Random Forest | 0.903 | 0.783 | 11 | 4 | 14.6 s |
| XGBoost, raw readings | 0.804 | 0.717 | 10 | 32 | 2.1 s |
| **XGBoost, with the physical features** | **0.900** | **0.781** | **11** | **4** | **2.5 s** |

XGBoost is selected: as good as Random Forest, about ten times faster to train, and exactly explainable with TreeSHAP. The depth-5 tree is kept as the readable reference: 20 rules that recover the physics of the machine on their own.

</details>

<details>
<summary><b>📊 Statistical approach</b> <sub>(click to expand)</sub></summary>
<br>

- **Precision-recall curves and PR-AUC**, more informative than ROC on rare events, with recall and missed failures reported at the operating point.
- **A decision-theoretic threshold**: the value that minimises the expected cost of errors, for a missed failure that costs ten false alarms.
- **95 % bootstrap confidence intervals** on recall and precision, because 39 test failures are few.
- **Brier score and skill score**, with an **isotonic recalibration** fitted on the training period.
- **Kaplan-Meier survival estimation** of the 120 tool cycles, then an **age-replacement optimisation** of the long-run cost per 1,000 minutes of tool use.
- **Exact feature contributions (TreeSHAP)**, read as the behaviour of the model and not as physical causes.

</details>

<details>
<summary><b>📁 Repository structure</b> <sub>(click to expand)</sub></summary>
<br>

```
amdor-machine-failure/
├── machine_failure_prediction.ipynb   # Full analysis, 19 sections, executed
├── environment.yml                    # Conda environment with pinned versions
├── data/
│   └── ai4i2020.csv                   # Dataset supplied with the brief
├── figures/                           # fig01 to fig10, 300 dpi
├── results/
│   ├── model_scores.csv               # Cross-validation and test scores
│   ├── inspection_list_test_period.csv# Operations ranked by risk
│   └── summary.json                   # Headline numbers of the run
├── models/
│   ├── xgboost_failure_model.joblib   # Selected model
│   └── model_metadata.json            # Features and alert threshold
├── docs/
│   ├── model_card.md                  # Intended use, performance, limits
│   └── datasheet.md                   # Origin and content of the data
├── report/
│   ├── AMDOR_Machine_Failure_Report.pdf   # Project report, 18 pages
│   └── latex/                             # LaTeX source and figures
├── slides/
│   └── AMDOR_Machine_Failure_Presentation.pptx
├── assets/amdor_logo.png
├── LICENSE
└── .gitignore
```

</details>

<br>

## 🤖 The model

| Field | Value |
|---|---|
| **Model** | XGBoost classifier, 400 trees of depth 4, learning rate 0.05, failures weighted by the class ratio |
| **Inputs** | product quality, five readings, temperature difference, mechanical power, tool load |
| **Output** | risk score from 0 to 1, alert at **0.51**, isotonic mapping for calibrated probabilities |
| **Training data** | AI4I 2020, records 1 to 8,000, in time order |
| **Test results** | PR-AUC 0.78, ROC-AUC 0.96, recall 0.72, precision 0.88, Brier skill score 0.60 |
| **By failure mode** | overstrain 21/21, power 10/10, tool wear 1/10, no mode 0/2 |
| **Intended use** | rank operations for inspection, next to a tool replacement rule |
| **Out of scope** | automatic shutdown, causal claims, another plant without retraining |

Full card: [`docs/model_card.md`](docs/model_card.md).

### Scoring one operation

```python
import json, joblib, numpy as np, pandas as pd

model = joblib.load("models/xgboost_failure_model.joblib")
meta = json.load(open("models/model_metadata.json"))

r = pd.DataFrame([{"air_K": 298.9, "process_K": 309.8, "speed_rpm": 1287,
                   "torque_Nm": 61.9, "wear_min": 216,
                   "quality": 0}])                 # quality: L = 0, M = 1, H = 2
r["delta_T_K"] = r.process_K - r.air_K
r["power_kW"] = r.torque_Nm * r.speed_rpm * 2 * np.pi / 60 / 1000
r["strain_kminNm"] = r.wear_min * r.torque_Nm / 1000

risk = model.predict_proba(r[meta["features"]])[:, 1]
print(risk, risk >= meta["threshold"])             # score, and whether to inspect
```

<br>

## 🚀 Run it

**🐍 Anaconda and JupyterLab (recommended)**

The conda environment `amdor-machine-failure` (Python 3.12, conda-forge) is described in [`environment.yml`](environment.yml). Open **Anaconda Prompt**, go to the project folder and create it once:

```bash
git clone https://github.com/koffifidelek59-collab/amdor-machine-failure.git
cd amdor-machine-failure
conda env create -f environment.yml
```

Then, at each working session:

```bash
conda activate amdor-machine-failure
jupyter lab
```

Open `machine_failure_prediction.ipynb` and choose *Run > Run All Cells*. A full run takes under a minute on a laptop CPU, and every random step uses the seed 42.

| Task | Command in Anaconda Prompt |
|---|---|
| Update the environment after a change of `environment.yml` | `conda env update -f environment.yml --prune` |
| Show the installed versions | `conda list -n amdor-machine-failure` |
| Use the environment from another Jupyter | `python -m ipykernel install --user --name amdor-machine-failure --display-name "Python (amdor-machine-failure)"` |
| Remove the environment | `conda env remove -n amdor-machine-failure` |

**☁️ Google Colab**

Upload the notebook and the `data/` folder, then run all cells. The notebook reads `data/ai4i2020.csv` with a relative path, so keep that folder next to it.

> [!IMPORTANT]
> The numbers above hold with the versions pinned in `environment.yml`. With a newer XGBoost, the selected alert threshold and the number of false alarms change. Use the conda environment to reproduce the published results.

<br>

## 📚 Data source and limits

- **`data/ai4i2020.csv`**, the AI4I 2020 predictive maintenance dataset supplied with the brief ([Matzka, 2020](https://doi.org/10.1109/AI4I49448.2020.00023); [UCI repository](https://doi.org/10.24432/C5HS5C)): 10,000 operations, 14 columns, 339 failures. No other data is used. Origin and content are documented in [`docs/datasheet.md`](docs/datasheet.md).

> [!IMPORTANT]
> The data are **synthetic**, with sharp failure boundaries, so the scores here are an upper bound for plant data · **no vibration, timestamp or machine identifier** · the model **detects, it does not forecast**: it scores the operation being processed, with no warning horizon · the test period holds **39 failures and no heat dissipation failure**, so the confidence intervals are wide · the **cost ratios are assumptions** · feature contributions describe the model, not the physical causes.

The model ranks operations for inspection and supports the maintenance team. It does not control equipment, does not prove causes and does not catch every failure.

<br>

## 🛠 Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EC4E20?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![JupyterLab](https://img.shields.io/badge/JupyterLab-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=flat-square&logo=anaconda&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

</div>

<br>

## 👤 Author

<table>
<tr>
<td>

**KOUAME Koffi Fidèle**<br>
Data Science Intern, AMDOR Analytics (ID AMD-2026-47791) · 28 November to 20 December 2026<br>
MSc Energy and Green Hydrogen (System Analysis), WASCAL IMP-EGH

[![Email](https://img.shields.io/badge/Email-koffifidelek59%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:koffifidelek59@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Koffi%20Fidèle%20Kouame-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/koffi-fidele-kouame/)
[![GitHub](https://img.shields.io/badge/GitHub-koffifidelek59--collab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/koffifidelek59-collab)

</td>
</tr>
</table>

<div align="center">

<sub>Code and documentation under the [MIT License](LICENSE) · data under the terms of their original source</sub>

⭐ **If this project is useful to you, consider giving it a star.**

</div>
