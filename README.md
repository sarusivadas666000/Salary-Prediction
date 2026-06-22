# Salary Prediction using Linear Regression

## Project Overview
This project aims to predict an individual's salary based on their years of experience using a simple linear regression model. The dataset contains pairs of 'YearsExperience' and 'Salary' data points, which are used to train and evaluate the model.

## Dataset
The dataset used is `salary_data.csv`, which includes two main features:
- `YearsExperience`: The number of years of professional experience.
- `Salary`: The corresponding salary.

## Methodology
The project follows a standard machine learning workflow:

1.  **Loading Dependencies**: Essential libraries such as `pandas` for data manipulation, `sklearn.model_selection` for data splitting, `sklearn.linear_model` for the regression model, and `sklearn.metrics` for model evaluation were imported.

2.  **Data Loading and Inspection**: The `salary_data.csv` file was loaded into a pandas DataFrame. Basic data exploration, including `head()`, `tail()`, `describe()`, `shape`, `isnull().sum()`, and `info()`, was performed to understand the data's structure, identify missing values, and check data types.

3.  **Feature Selection**: 'YearsExperience' was selected as the independent variable (X) and 'Salary' as the dependent variable (y).

4.  **Data Splitting**: The dataset was split into training and testing sets using `train_test_split` with a test size of 20% and `random_state=42` for reproducibility. This ensures the model is evaluated on unseen data.

5.  **Model Training**: A `LinearRegression` model from `sklearn.linear_model` was initialized and trained using the training data (`X_train`, `y_train`).

6.  **Prediction**: The trained model was used to make predictions on the test set (`X_test`), resulting in `y_pred`.

7.  **Model Evaluation**: The model's performance was assessed using several metrics:
    *   **Mean Squared Error (MSE)**: Measures the average squared difference between the actual and predicted values.
    *   **R-squared (R2) Score**: Indicates the proportion of the variance in the dependent variable that is predictable from the independent variable(s).
    *   **Mean Absolute Error (MAE)**: Measures the average absolute difference between the actual and predicted values.

8.  **Visualization**: A scatter plot was generated to visualize the actual data points and the regression line fitted by the model, illustrating the relationship between years of experience and salary.

9.  **Live Prediction**: A simple interface for live prediction was implemented, allowing users to input years of experience and get an estimated salary from the trained model.

## Results

The model achieved the following evaluation metrics:
- **Mean Squared Error (MSE):** `49830096.86`
- **R-squared (R2) Score:** `0.902`
- **Mean Absolute Error (MAE):** `6286.45`

The R2 score of approximately 0.90 indicates that the model explains about 90% of the variance in salary based on years of experience, suggesting a strong linear relationship and a well-performing model for this dataset. The plot visually confirms that the regression line closely follows the trend of the actual data points.

## Usage
To use this project:
1.  Run all the code cells in the notebook.
2.  You can interact with the "live prediction" cell by entering an experience value to get a predicted salary.
