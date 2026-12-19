<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,60:0E3A5C,100:00D4FF&height=190&section=header&text=Property%20Price%20Prediction&fontSize=42&fontColor=E6EDF7&fontAlignY=38&desc=California%20Housing%20%C2%B7%20Linear%20Regression%20%26%20XGBoost&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Property Price Prediction"/>

</div>

# Property Price Prediction

Predicts California housing prices using machine learning models — **Simple Linear Regression**, **Multiple Linear Regression**, and **XGBoost** — including end-to-end exploratory data analysis, preprocessing, visualization, and model evaluation with RMSE and R².

![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/ML-XGBoost-189AB4?style=flat-square)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Dataset

- **File:** `datafile.csv` (California Housing Dataset)
- **Features:**
  - `longitude`, `latitude`
  - `housing_median_age`
  - `total_rooms`, `total_bedrooms`
  - `population`, `households`
  - `median_income`
  - `ocean_proximity` (categorical)
- **Target:** `median_house_value`

---

## Tech Stack

- **Language:** Python
- **Data Handling:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn`, `xgboost`

---

## Workflow

1. **Data Loading & Exploration** — Inspected schema, missing values, data types, distributions, and correlations using heatmaps and scatter plots.
2. **Data Cleaning** — Imputed missing `total_bedrooms` values with the median and one-hot encoded `ocean_proximity`.
3. **Feature Engineering** — Selected numerical and categorical features and split into training and test sets.
4. **Model Building** — Trained Simple Linear Regression, Multiple Linear Regression, and XGBoost Regressor.
5. **Model Evaluation** — Compared models using **RMSE** and **R² Score**.

---

## Results

| Model | RMSE | R² Score |
| :--- | :---: | :---: |
| Simple Linear Regression | 84,209.01 | 0.46 |
| Multiple Linear Regression | 70,060.52 | 0.63 |
| XGBoost Regressor | Best Performance *(see notebook output)* | — |

---

## Visualizations

<div align="center">

| Correlation Heatmap | Target Price Distribution |
| :---: | :---: |
| <img src="docs/correlation_heatmap.png" width="420" alt="Correlation Heatmap"/> | <img src="docs/price_distribution.png" width="420" alt="Price Distribution"/> |

<br/>

**XGBoost — Actual vs. Predicted House Values**

<img src="docs/xgboost_predictions.png" width="620" alt="XGBoost Actual vs Predicted"/>

</div>

---

## Getting Started

```bash
git clone https://github.com/Methun-21/property-price-prediction.git
cd property-price-prediction
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook Property_price_prediction.ipynb
```

---

## Future Work

- Add hyperparameter tuning (`GridSearchCV` / `RandomizedSearchCV`)
- Benchmark Random Forest and SVR
- Deploy as a web app with Flask or Streamlit

---

## Author

**Methunraj A** — B.Tech CSE, SRM Institute of Science and Technology  
[GitHub](https://github.com/Methun-21) · [LinkedIn](https://www.linkedin.com/in/methunraj-a-6a5aa932a/) · [Email](mailto:methunraja7393@gmail.com)
