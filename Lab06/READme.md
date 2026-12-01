# Used Car Price Prediction with Multiple Linear Regression

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

**Machine Learning Lab 06 (CS-3105)** · Syeda Khadija Hassan · Roll No. 2024-SE-09  
Department of Software Engineering, University of Azad Jammu & Kashmir, Muzaffarabad

This lab extends simple regression into multiple linear regression. It compares age and mileage for Toyota Corolla GLI cars, implements the normal equation, and builds a model that combines numeric and categorical features to predict used-car prices.

## At a glance

| Model | Test MAE | Test RMSE | Test R² |
|:---|---:|---:|---:|
| Age only | 3.081 lakh | 3.878 lakh | 0.539 |
| Multiple regression with all features | **1.243 lakh** | **1.831 lakh** | **0.897** |

The strongest simple two-feature GLI model achieved **1.033 lakh MAE** and **0.876 R²** on the test set.

## Contents

- [Dataset](#dataset)
- [Tasks](#tasks)
- [Results](#results)
- [Project structure](#project-structure)
- [How to run](#how-to-run)

## Dataset

The dataset contains cleaned OLX Pakistan used-car listings. The same `pakistan_used_cars_clean.csv` file used in Lab 05 is included in this folder.

### Corolla GLI subset

| Filter | Value |
|---|---|
| Model | Corolla GLI |
| Transaction Type | Cash |
| Year | 2005–2018 |
| Price | 5–40 lakh |
| KMs Driven | 1,000–300,000 |

The subset contains **719 rows**. `Age` is derived from the listing year, and `KM_k` represents kilometres driven in thousands.

### Popular-car subset

Six models were retained: Mehran VXR, Alto, Cultus VXR, City IVTEC, Civic, and Corolla GLI. After filtering, the subset contains **3,828 rows**.

## Tasks

1. Filter Corolla GLI listings and examine correlations and scatter plots.
2. Fit a two-feature model using the normal equation.
3. Compare age-only, mileage-only, and age-plus-mileage models.
4. Filter six popular car models and summarize prices.
5. One-hot encode the model category and split the data.
6. Compare simple and multiple regression fairly on the same test set.
7. Inspect residuals and largest prediction errors.
8. Reflect on coefficients and evaluation metrics.

## Results

### Two-feature Corolla GLI model

The normal-equation coefficients were:

```text
Intercept (b0): 23.6805
Age coefficient: -0.9899 lakh per year
KM_k coefficient: -0.0115 lakh per thousand km
```

The manually calculated coefficients match `LinearRegression` from scikit-learn.

### One-hot encoded full model

The full model uses eight features: age, mileage, CNG, and five model indicator columns. Alto is the baseline category.

```text
Test MAE:  1.243 lakh
Test RMSE: 1.831 lakh
Test R²:   0.897
```

The multiple model substantially improves over an age-only model, which had MAE **3.081 lakh**, RMSE **3.878 lakh**, and R² **0.539**.

### Example predictions

| Car | Predicted price |
|---|---:|
| 2016 Civic, 60,000 km, petrol | 20.01 lakh |
| 2012 Mehran VXR, 90,000 km, CNG | 4.93 lakh |
| 2017 Cultus VXR, 30,000 km, petrol | 12.37 lakh |

## Project structure

```text
Lab06/
├── Lab06.ipynb
├── READme.md
└── pakistan_used_cars_clean.csv
```

## How to run

1. Install Python 3.9 or newer.
2. Create an environment and install the required packages:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   python -m pip install numpy pandas matplotlib scikit-learn ipykernel
   ```

   On macOS/Linux, activate the environment with:

   ```bash
   source .venv/bin/activate
   ```

3. Keep `pakistan_used_cars_clean.csv` in the same folder as `Lab06.ipynb`.
4. Open the notebook in VS Code or Jupyter and select **Restart and Run All**.
