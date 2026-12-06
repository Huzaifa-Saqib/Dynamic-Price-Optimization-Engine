# Dynamic Price Optimization Engine

An intelligent, data-driven pricing engine that helps businesses identify optimal product prices using machine learning, statistical modeling, and revenue optimization.

## 🎯 Project Objectives

- Optimize product prices using historical sales data.
- Predict customer purchase probability.
- Forecast expected product demand.
- Maximize revenue and gross profit.
- Estimate price elasticity of demand.
- Incorporate competitor pricing.
- Quantify prediction uncertainty using bootstrap confidence intervals.
- Apply business constraints to pricing recommendations.

## ⚙️ Key Features

- **Demand Prediction:** Logistic Regression estimates customer purchase probability.
- **Quantity Forecasting:** Linear Regression predicts expected purchase quantity.
- **Price Elasticity:** OLS regression estimates price sensitivity.
- **Revenue Optimization:** Evaluates candidate prices based on expected revenue, demand, and profit.
- **Bootstrap Analysis:** Uses 500 iterations to estimate 95% confidence intervals.
- **Business Guardrails:** Applies minimum margin, price ceiling, competitor price, and other constraints.
- **Pricing Recommendations:** Classifies prices as ADOPT, REVIEW, or REJECT.
- **Interactive Dashboard:** Streamlit and Plotly provide pricing simulations and visualizations.

## 🧠 Methodology

1. Data cleaning and preprocessing.
2. Feature engineering and seasonal indicators.
3. Logistic Regression for purchase probability.
4. Linear Regression for expected quantity.
5. OLS regression for price elasticity estimation.
6. Candidate price simulation within ±15% of the current price.
7. Revenue, demand, and profit estimation.
8. Bootstrap confidence interval estimation.
9. Business guardrail evaluation.
10. Final optimal pricing recommendation.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning |
| Statsmodels | Statistical modeling |
| Streamlit | Interactive dashboard |
| Plotly | Data visualization |
| OpenPyXL | Excel file handling |
