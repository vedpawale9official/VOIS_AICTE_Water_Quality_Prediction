# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) — Major Project**  
**Author:** Vedant Hanumant Pawale  
**Institution:** Siddhant College of Engineering, Sudumbare (SPPU)

---

## Project Overview
This project builds a reproducible, leak-free machine learning classification pipeline on `water_potability.csv` to predict whether water samples are **Potable (`1`)** or **Non-Potable (`0`)** from nine physicochemical water measurements: `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, and `Turbidity`.

---

## Repository Contents
* `water_quality_prediction.ipynb` — Complete Jupyter Notebook with data inspection, EDA visualizations, leak-free preprocessing pipelines, model training, confusion matrices, feature importance analysis, and sample water reading predictions.
* `water_potability.csv` — Official dataset (`3,276` samples, `10` columns, `0` duplicate rows).
* `random_forest_water_potability.joblib` — Trained `scikit-learn` Random Forest pipeline saved via `joblib`.

---

## Dataset Summary & Preprocessing
* **Dimensions:** `3,276` rows × `10` columns (`0` duplicates).
* **Missing Values:** `Sulfate` (`781` missing / `23.84%`), `ph` (`491` missing / `14.99%`), and `Trihalomethanes` (`162` missing / `4.95%`).
* **Class Distribution:** `1,998` Non-Potable (`60.99%`) vs. `1,278` Potable (`39.01%`).
* **Data Leakage Prevention:** Data is split first using an `80/20` stratified `train_test_split` (`random_state=42`), and `SimpleImputer(strategy="median")` is fitted strictly inside `scikit-learn` `Pipeline` objects on training folds only.

---

## Model Evaluation Results (Test Set: 656 Samples)

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 60.98% | 0.0000 | 0.0000 | 0.0000 |
| **Decision Tree** | 59.60% | 0.4813 | 0.4531 | 0.4668 |
| **Random Forest (200 Trees)** | **66.77%** | **0.6484** | 0.3242 | 0.4323 |

* **Top Predictive Features (Random Forest):** `ph` (`0.1293`), `Sulfate` (`0.1276`), `Hardness` (`0.1231`), `Chloramines` (`0.1157`), and `Solids` (`0.1125`).

---

## Real-World Safety Disclaimer
This dataset evaluates only physicochemical properties and excludes microbiological pathogens (such as *E. coli*, coliform bacteria, and viruses) as well as toxic heavy metals (lead, arsenic, mercury). Predictions from this model serve strictly as a preliminary data-screening aid and cannot replace certified laboratory water testing.
