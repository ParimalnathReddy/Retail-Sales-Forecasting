# Retail Sales Forecasting using Time Series & Machine Learning

## Overview
This project focuses on predicting daily sales for multiple product families across thousands of retail stores operated by Corporación Favorita in Ecuador. The objective is to build accurate time-series forecasting models that help optimize inventory management, promotions, and operational planning.

The project follows a complete data science pipeline including exploratory data analysis, feature engineering, model development, and prediction evaluation.

## Business Problem
Retailers must balance inventory levels to avoid overstocking and stockouts. Sales demand is influenced by promotions, holidays, economic factors, and unexpected external events.

The goal of this project is to forecast daily sales at the store–product level using historical data and external variables.

## Dataset Description
The dataset consists of time-series retail data enriched with external economic and calendar-based information.

### Key Features
- date: Daily timestamp of sales
- store_nbr: Store identifier
- family: Product family/category
- sales: Daily sales (target variable)
- onpromotion: Number of items under promotion

### External Factors
- Oil prices affecting consumer behavior
- National and local holidays
- Impact of the 2016 Ecuador earthquake on purchasing patterns

## Project Structure


- final_project_eda.html # Exploratory Data Analysis
- final_project_ml.html # Feature engineering and ML models
- ITM 885 Final.pptx # Final business presentation
- ITM885_project_proposal.docx # Project proposal
- README.md # Project documentation




## Exploratory Data Analysis
Exploratory analysis was performed to understand:
- Sales trends and seasonality
- Store-level and product-family-level patterns
- Impact of promotions and holidays
- Demand anomalies caused by external shocks

EDA insights guided feature creation and model selection.

## Feature Engineering
The raw dataset was transformed into model-ready features, including:
- Lagged sales values
- Calendar-based features (day, week, month)
- Promotion indicators
- Holiday flags
- Oil price signals

These features enable models to learn temporal patterns and demand variability.

## Modeling Approach
Multiple models were trained and compared:
- Linear regression models as baselines
- Tree-based models (XGBoost) for non-linear patterns
- LSTM neural networks for sequential time-series learning

Model performance was evaluated across different forecast horizons.

## Model Evaluation
Models were assessed using error metrics and prediction diagnostics:
- Forecast accuracy across product families
- Performance during promotions and holidays
- Sales-over-expected analysis to detect under- and over-prediction

## Key Insights
- Promotions significantly increase short-term demand
- Some product families are more predictable than others
- External economic and social events strongly influence sales
- Advanced models outperform simple baselines in volatile periods

## Business Impact
Accurate forecasting supports:
- Improved inventory planning
- Better promotion strategies
- Reduced waste and lost sales
- More informed operational decisions

## Tools and Technologies
- Python
- Pandas, NumPy
- Time-Series Analysis
- Feature Engineering
- Machine Learning (XGBoost, LSTM)
- Data Visualization

## Conclusion
This project demonstrates a real-world retail sales forecasting pipeline, combining data analysis, machine learning, and business interpretation to generate actionable insights for decision-making.
