# Sales & Demand Forecasting using Machine Learning

## Project Overview

This project develops a Sales & Demand Forecasting system using Machine Learning to predict future product sales based on historical retail data. Accurate demand forecasting helps businesses optimize inventory, reduce stock shortages, minimize overstocking, and improve operational planning.

The project uses the Kaggle **Store Item Demand Forecasting** dataset and follows a complete data science workflow from data preprocessing to model evaluation and business insights.

---

## Objectives

- Analyze historical sales data.
- Perform data cleaning and preprocessing.
- Engineer time-based features.
- Explore sales trends using visualizations.
- Build a machine learning model for sales forecasting.
- Evaluate the model using standard regression metrics.
- Generate business-ready insights.

---

## Dataset

- **Source:** Kaggle - Store Item Demand Forecasting Challenge
- **Records:** 913,000
- **Features:**
  - Date
  - Store
  - Item
  - Sales

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook (VS Code)

---

## ⚙️ Project Workflow

### 1. Data Loading
- Imported the training dataset.

### 2. Data Cleaning
- Checked missing values.
- Verified duplicate records.
- Converted the `date` column to datetime format.

### 3. Feature Engineering
Created new features including:
- Year
- Month
- Day
- Day of Week
- Week of Year
- Quarter
- Weekend Indicator

### 4. Exploratory Data Analysis (EDA)
Performed visual analysis including:
- Daily Sales Trend
- Monthly Sales Trend
- Sales by Store
- Top Selling Items
- Sales Distribution
- Feature Importance

### 5. Model Building
- Algorithm: **Random Forest Regressor**
- Time-based train/test split
- Training period: **2013–2016**
- Testing period: **2017**

### 6. Model Evaluation

| Metric | Score |
|---------|------:|
| MAE | 7.07 |
| RMSE | 9.26 |
| R² Score | 0.9139 |

---

## Results

The Random Forest model achieved strong predictive performance and successfully forecasted future sales using historical data.

Key observations:
- Sales exhibit seasonal patterns.
- Calendar-related features significantly influence sales.
- The forecasting model can assist with inventory planning and demand estimation.

---

## Business Impact

This forecasting solution can help businesses:

- Improve inventory management.
- Reduce stock shortages.
- Avoid overstocking.
- Support demand planning.
- Enable data-driven business decisions.

---

## Project Structure

```
Sales-Demand-Forecasting/
│
├── train.csv
├── test.csv
├── Sales_Demand_Forecasting.ipynb
├── Sales_Forecast_Results.csv
├── requirements.txt
└── README.md
```

---

## Future Improvements

- Compare multiple forecasting models (XGBoost, Prophet, ARIMA).
- Deploy the model using Streamlit or Flask.
- Build an interactive dashboard for real-time forecasting.
- Automate model retraining with new sales data.

---

## Author

**Reshma Appala**

B.Tech Computer Science (AI & ML)

---

## Acknowledgements

Dataset provided by Kaggle's Store Item Demand Forecasting Challenge.