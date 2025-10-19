# Sales Forecasting Project

A machine learning project that predicts weekly sales for retail stores using historical sales data, store information, and external features like temperature, fuel prices, and economic indicators.

## Project Overview

This project implements and compares two different machine learning approaches:
- **Linear Regression**: A baseline model for sales prediction
- **XGBoost**: An advanced gradient boosting model for improved accuracy

The models predict weekly sales based on store characteristics, temporal features, and economic indicators.

## Dataset

The project uses four CSV files:

- `train.csv`: Historical sales data with store, department, date, and weekly sales
- `test.csv`: Test dataset for predictions (without sales values)
- `features.csv`: External features like temperature, fuel price, CPI, unemployment rate
- `stores.csv`: Store metadata including type and size

## Features Engineering

### Time-based Features
- **Year, Month, Week**: Extracted from date columns
- **Day of Week**: Numerical representation of weekdays
- **Lag Features**: Previous 1, 2, and 3 weeks' sales values
- **Rolling Statistics**: Moving averages and standard deviations over 4 and 12-week windows

### Data Processing
- Merged datasets on Store, Date, and Department
- Handled missing values by filling with zeros
- One-hot encoded categorical variables (store types, holiday indicators)
- Created lag and rolling window features for time series analysis

## Models Performance

### Linear Regression
- Simple baseline model
- Uses standard least squares regression
- Good for understanding linear relationships

### XGBoost Regressor
- Advanced gradient boosting algorithm
- Parameters:
  - `n_estimators=400`
  - `learning_rate=0.1`
  - `max_depth=8`
  - `subsample=0.8`
  - `colsample_bytree=0.8`


## Key Results

- **Data Visualization**: Time series plot showing weekly sales trends over time
- **Model Comparison**: Side-by-side comparison of Linear Regression vs XGBoost predictions
- **Performance Metrics**: RMSE (Root Mean Square Error) for model evaluation
- **Prediction Plots**: Actual vs predicted values visualization for first 150 test samples

## File Structure

```
├── Sales_Forecasting.ipynb    # Main analysis notebook
├── features.csv               # External features dataset
├── stores.csv                 # Store information dataset
├── train.csv                  # Training dataset
├── test.csv                   # Test dataset
└── README.md                  # Project documentation
```

## Dependencies

- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `matplotlib` - Plotting and visualization
- `seaborn` - Statistical data visualization
- `scikit-learn` - Machine learning algorithms and metrics
- `xgboost` - Gradient boosting framework

## Features

### Data Exploration
- Dataset shape and structure analysis
- Missing value detection and handling
- Duplicate record identification
- Data type conversions

### Visualization
- Weekly sales trends over time
- Actual vs predicted scatter plots
- Model comparison line plots

### Machine Learning
- Train/test split (80/20)
- Feature engineering with lag and rolling statistics
- Model training and evaluation
- Performance comparison between models


## Author

Created as part of the Elevvo Pathways internship program - Task 4.