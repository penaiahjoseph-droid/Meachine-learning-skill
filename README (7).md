# Electric Vehicle Price Prediction Using Ridge Regression

## Project Overview
This project predicts the price of Electric Vehicles (EVs) in India using the Ridge Regression machine learning algorithm. The model uses vehicle specifications such as brand, model, driving range, power, and battery capacity to estimate the vehicle price.

## Dataset Description
The project uses the `ev_car_India_dataset.csv` dataset.

- **Total Records:** 26
- **Total Columns:** 6

### Dataset Columns

| Column | Description |
|---|---|
| Brand | Manufacturer of the electric vehicle |
| Model | Name of the electric vehicle model |
| Price | Price of the electric vehicle (target variable) |
| Range | Driving range of the vehicle |
| Power | Power of the vehicle |
| Battery | Battery capacity of the vehicle |

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Machine Learning Algorithm
**Ridge Regression**

Ridge Regression is a supervised machine learning algorithm used for predicting continuous numerical values. It is a type of linear regression that adds L2 regularization to reduce the effect of large coefficients and help prevent overfitting.

## Project Workflow

1. Import the required Python libraries.
2. Load the EV car dataset using Pandas.
3. Display the first five records.
4. Check the dataset shape and information.
5. Generate descriptive statistics.
6. Check missing values and duplicate records.
7. Convert categorical columns into numerical values using `pd.get_dummies()`.
8. Separate the input features (X) and target variable (y).
9. Split the dataset into training and testing sets using an 80:20 ratio.
10. Apply StandardScaler to standardize the input features.
11. Train the Ridge Regression model.
12. Predict EV prices using the trained model.
13. Evaluate the model using MAE, RMSE, and R² score.
14. Compare different alpha values.
15. Visualize model performance using graphs.

## Model Evaluation Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices.
- **RMSE (Root Mean Squared Error):** Measures prediction error by giving greater weight to larger errors.
- **R² Score:** Measures how well the model explains variations in the target variable.

## Alpha Parameter
The project tests the following alpha values:

`0.01, 0.1, 1, 10, 100`

Alpha controls the strength of regularization in Ridge Regression. The project compares the evaluation scores to identify a suitable alpha value.

## Visualizations
The notebook includes the following graphs:

- Alpha vs R² Score
- Alpha vs RMSE
- Alpha vs MAE
- Actual Price vs Predicted Price

## Files in This Project

- `ev_car_India_dataset.csv` – Dataset containing electric vehicle details.
- `Ridge-regression.ipynb` – Jupyter Notebook containing data preprocessing, model training, prediction, evaluation, and visualization.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates how Ridge Regression can be used to predict electric vehicle prices based on vehicle specifications. It also shows the importance of data preprocessing, feature scaling, model evaluation, and selecting an appropriate regularization parameter.

## How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. Keep the dataset and notebook in the same folder.
4. Open `Ridge-regression.ipynb` in Jupyter Notebook.
5. Run all cells to perform the analysis and train the model.
