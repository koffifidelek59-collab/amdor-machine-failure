# Datasheet: AI4I 2020 Predictive Maintenance Dataset

The file `data/ai4i2020.csv` is the **AI4I 2020 Predictive Maintenance Dataset** ([UCI Machine Learning Repository](https://doi.org/10.24432/C5HS5C)), described by its author as *"a realistic, yet synthetic, predictive maintenance dataset"* ([Matzka, 2020](https://doi.org/10.1109/AI4I49448.2020.00023)).

| Column | Unit | Meaning | Used to predict? |
|---|---|---|---|
| `UDI`, `Product ID` | | record number, product code | no: identifiers |
| `Type` | | product quality L (60 %), M (30 %), H (10 %) | yes |
| `Air temperature`, `Process temperature` | K | temperature around the machine and of the process | yes |
| `Rotational speed` | rpm | speed of the spindle | yes |
| `Torque` | N m | twisting force: how hard the machine works | yes |
| `Tool wear` | min | minutes of use of the current tool | yes |
| `Machine failure` | 0/1 | the **target** | target |
| `TWF`, `HDF`, `PWF`, `OSF`, `RNF` | 0/1 | tool wear, heat dissipation, power, overstrain, random failure | **no** (see section 5) |

The brief also lists vibration, timestamps, machine identifiers and maintenance history: **they are not in this dataset**, and you will see how much can still be done without them.
