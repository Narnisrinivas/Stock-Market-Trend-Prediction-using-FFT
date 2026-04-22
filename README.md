Stock Market Trend Prediction using FFT
Project Description
This project predicts stock market trends using Machine Learning algorithms combined with Fast Fourier Transform (FFT) feature extraction.
Historical stock data from the NIFTY dataset is analyzed to identify hidden patterns in stock prices. The system extracts statistical and frequency-based features and applies multiple regression models to predict future stock closing prices.

Machine learning models used:

Random Forest Regressor
XGBoost Regressor
Support Vector Regression (SVR)
FFT helps detect hidden cycles in stock price movements and improves prediction performance.

Objectives:

Main objectives of this project:
Analyze historical stock price data
Extract useful statistical features
Apply FFT to detect hidden periodic trends
Train machine learning regression models
Compare model performance
Predict future stock closing prices

Dataset Description:

Dataset used:
TCS.csv
Dataset contains daily stock market data with columns such as:
Date
Open
High
Low
Close
Volume
The Close price is used as the prediction target variable.

Technologies Used:

Programming Language:
Python
Libraries Used:
pandas
numpy
matplotlib
scikit-learn
xgboost
scipy (FFT processing)

Data Preprocessing Steps:

Before training the models, the dataset undergoes preprocessing:
Load dataset using pandas
Convert Date column to datetime format
Sort data chronologically
Handle missing values
Prepare dataset for feature extraction
These steps ensure clean and structured data for training.

Feature Engineering:

Additional features are created from stock closing price to improve prediction accuracy.
Lag Features
Examples:
Lag1, Lag2, Lag3, Lag5, Lag7
Represent previous day closing prices.
Simple Moving Average (SMA)
Used values:
SMA(5), SMA(10), SMA(20)
Smooth short-term price fluctuations.
Exponential Moving Average (EMA)
EMA gives higher importance to recent prices and captures short-term trends quickly.
Return Feature
Measures percentage change in stock price:
Return = (Current Price − Previous Price) / Previous Price
Volatility Feature
Measures price fluctuation intensity over time.
Higher volatility indicates larger price movement risk.

FFT Features:

Fast Fourier Transform converts time-series stock data into frequency components.

It helps detect:

hidden cycles
repeating patterns
seasonal behavior
These improve prediction performance significantly.

Feature Scaling:

Standardization is applied:
z = (x − mean) / standard deviation
This improves machine learning model performance.
Machine Learning Models Used

Random Forest Regressor:

Ensemble learning technique
Uses multiple decision trees
Final output = average prediction of trees
Handles nonlinear relationships effectively

XGBoost Regressor:

Gradient boosting algorithm
Builds trees sequentially
Each tree corrects previous errors
Provides high prediction accuracy

Support Vector Regression (SVR):

Based on Support Vector Machine principles
Uses kernel functions (RBF kernel)
Works well for nonlinear datasets

Evaluation Metrics:

Models are evaluated using:
Mean Absolute Error (MAE)
Measures average prediction error.
Root Mean Square Error (RMSE)
Penalizes larger prediction errors more strongly.
R² Score
Measures model accuracy:
Higher R² → Better prediction performance
These metrics help compare model efficiency.

Results:

Experimental results show:
FFT improves feature representation
Feature engineering increases prediction accuracy
Random Forest performs well for nonlinear patterns
XGBoost achieves high prediction accuracy
SVR handles complex regression boundaries effectively
Performance comparison between models is included in the results section of the notebook.

Advantages:

Detects hidden stock price patterns
Uses advanced feature engineering
Supports multiple regression models
Improves prediction accuracy using FFT
Useful for investors and analysts

Limitations:

Depends on historical data quality
Market volatility may affect predictions
Not guaranteed for real-time trading decisions
Requires parameter tuning for best performance

Applications:

This system can be used in:
Stock market trend analysis
Financial forecasting
Algorithmic trading research
Investment strategy planning
Economic data modeling

Conclusion:

This project demonstrates how FFT combined with Machine Learning models can effectively analyze historical stock price trends and predict future movements. Feature engineering techniques such as SMA, EMA, lag values, return, volatility, and frequency components significantly improve prediction accuracy and model performance.
