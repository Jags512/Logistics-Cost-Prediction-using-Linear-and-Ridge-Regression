# Logistics-Cost-Prediction-using-Linear-and-Ridge-Regression
project focuses on predicting shipping costs in a logistics dataset using Linear Regression and Ridge Regression. The dataset includes shipment details such as origin, destination, carrier, shipment date, delivery date, weight, distance, and transit days. By applying regression models, the project aims to estimate the shipping cost.
⚙️ Key Features

Data Cleaning & Preprocessing (handling missing values, encoding categorical variables, scaling numerical features).

Feature Engineering (extracting insights from shipment and delivery dates).

Implementation of Linear Regression and Ridge Regression.

Model Evaluation using R² Score and Error Metrics.

Comparison of baseline vs. regularized regression performance.

📂 Dataset

Rows: 2000 shipments

Features: Shipment details (origin, destination, carrier, dates, weight, distance, transit days, status)

Target: Cost

🛠️ Tech Stack

Python

Pandas, NumPy (Data Processing)

Scikit-learn (Regression Models, Preprocessing, Evaluation)

Matplotlib/Seaborn (Visualization)




Run the notebook/script to train and evaluate models

📊 Results

Linear Regression provides baseline cost predictions.

Ridge Regression reduces overfitting and improves generalization.

Insights highlight how distance, weight, and carrier significantly influence cost.

🔮 Future Improvements

Include advanced models (Random Forest, XGBoost).

Deploy model as a web API for real-time cost prediction.

Optimize hyperparameters with GridSearchCV.
