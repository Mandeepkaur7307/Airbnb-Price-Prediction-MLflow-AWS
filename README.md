
# Predicting Airbnb Listing Prices with MLflow and AWS S3

## 1. Project Overview

This project develops a machine learning solution to predict Airbnb listing prices using listing information. The workflow uses AWS S3 for dataset storage and MLflow for experiment tracking and model management.

## 2. Problem Statement

Airbnb listing prices vary depending on factors such as location, room type, availability, minimum nights, and number of reviews.

The goal is to build and compare machine learning models that can estimate listing prices based on these features.

## 3. Dataset

The project uses the AB_NYC_2019 dataset, containing Airbnb listing information from New York City.

The dataset is stored in an AWS S3 bucket and accessed using Python and the AWS SDK.

## 4. Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- AWS S3
- Boto3
- MLflow
- Jupyter Notebook

## 5. Project Workflow

1. Store the dataset in AWS S3.
2. Connect to S3 and load the dataset using Python.
3. Explore and understand the data.
4. Clean missing values and remove duplicate records.
5. Perform feature engineering.
6. Split the data into training and testing sets.
7. Train and evaluate machine learning models.
8. Track experiments and metrics using MLflow.
9. Register the best-performing model.

## 6. Data Preprocessing and Feature Engineering

Data preprocessing includes handling missing values, removing duplicate records, and removing listings with zero prices.

Feature engineering creates additional features, including:

- Availability ratio
- Log-transformed minimum nights
- Log-transformed host listing count
- Has reviews indicator

The target price is log-transformed during model training.

## 7. Machine Learning Models

Three machine learning models were trained and compared:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## 8. Model Evaluation

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 55.61 | 177.09 | 0.2167 |
| Linear Regression | 59.28 | 185.85 | 0.1373 |
| Gradient Boosting | 58.18 | 186.11 | 0.1348 |

Random Forest performed best among the three models based on the evaluation metrics.

## 9. MLflow Experiment Tracking

MLflow was used to:

- Track model training experiments.
- Record model parameters.
- Log evaluation metrics.
- Store trained model artifacts.
- Register the selected model.

The registered model is named `Airbnb_Price_Predictor`.

## 10. Key Findings

- Random Forest achieved the lowest MAE and RMSE.
- Random Forest also achieved the highest R² score.
- Listing characteristics can help explain differences in Airbnb prices.
- The model's R² indicates that there is still considerable price variation that the current features do not explain.

## 11. How to Run the Project

1. Clone the GitHub repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

   `pip install -r requirements.txt`

4. Configure AWS credentials securely on your own machine.
5. Ensure the dataset is available in the configured S3 bucket.
6. Open the Jupyter Notebook.
7. Run the notebook cells in order.

## 12. Conclusion

This project demonstrates an end-to-end machine learning workflow using AWS S3 and MLflow. Three models were trained and compared, and Random Forest was selected as the best-performing model based on the test evaluation metrics.
## 13. MLflow Screenshots

### MLflow Home
![MLflow Home](screenshots/01_mlflow_home.png)

### Experiment Overview
![Experiment Overview](screenshots/02_experiment_overview.png)

### Experiment Runs
![Experiment Runs](screenshots/03_experiment_runs.png)

### Best Model Metrics
![Best Model Metrics](screenshots/04_best_model_metrics.png)

### Random Forest Metrics
![Random Forest Metrics](screenshots/05_random_forest_metrics.png)

### Linear Regression Metrics
![Linear Regression Metrics](screenshots/06_linear_regression_metrics.png)

### Gradient Boosting Metrics
![Gradient Boosting Metrics](screenshots/07_gradient_boosting_metrics.png)

### Registered Models
![Registered Models](screenshots/08_registered_models.png)

### Model Version
![Model Version](screenshots/09_model_version.png)