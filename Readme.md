# California Housing Price Prediction

## Overview

This project predicts California housing prices using Machine Learning techniques and the California Housing Dataset.

The project demonstrates a complete end-to-end machine learning workflow, including:

* Data Exploration and Visualization
* Stratified Train-Test Splitting
* Data Cleaning and Preprocessing
* Missing Value Handling
* Feature Scaling
* Categorical Encoding
* Pipeline Construction
* Model Training
* Cross Validation
* Model Evaluation
* Model Persistence using Joblib

---

## Dataset

The California Housing Dataset contains information about housing districts in California.

### Features

* Longitude
* Latitude
* Housing Median Age
* Total Rooms
* Total Bedrooms
* Population
* Households
* Median Income
* Ocean Proximity

### Target Variable

* Median House Value

---

## Data Preprocessing

### Numerical Features

* Missing Value Imputation using Median Strategy
* Feature Scaling using StandardScaler

### Categorical Features

* One-Hot Encoding for Ocean Proximity Categories

### Pipeline Components

The preprocessing workflow was implemented using:

* Scikit-Learn Pipeline
* ColumnTransformer

This ensures consistent preprocessing during both training and inference.

---

## Models Evaluated

| Model                   | Test RMSE  |
| ----------------------- | ---------- |
| Linear Regression       | ~69,000    |
| Decision Tree Regressor | ~65,000    |
| Random Forest Regressor | **47,470** |

---

## Model Comparison

The project compares three different regression approaches:

### Linear Regression

* Baseline model
* Simple and interpretable
* Limited ability to capture complex non-linear relationships

### Decision Tree Regressor

* Captures non-linear relationships
* More flexible than Linear Regression
* Tends to overfit the training data

### Random Forest Regressor

* Ensemble learning technique
* Combines multiple decision trees
* Better generalization and predictive performance

The Random Forest model achieved the lowest prediction error and was selected as the final model.

---

## Results

### Final Test RMSE

**47,470**

This indicates that the model's predictions differ from actual house prices by approximately $47,470 on average.

---

## Visualization

### Actual vs Predicted House Prices

![Actual vs Predicted](actual_vs_predicted.png)

The scatter plot compares actual housing prices against predicted housing prices. Points closer to the diagonal indicate more accurate predictions.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Joblib

---

## Repository Structure

```text
.
├── housing.csv
├── Housing_Pred.ipynb
├── random_forest_model.pkl
├── actual_vs_predicted.png
└── README.md
```

---

## Saved Model

The trained Random Forest model has been serialized using Joblib and can be loaded for future predictions.

```python
import joblib

model = joblib.load("random_forest_model.pkl")
```

---

## Key Learnings

* Exploratory Data Analysis (EDA)
* Stratified Sampling
* Data Preprocessing Pipelines
* Missing Value Imputation
* Feature Scaling
* One-Hot Encoding
* Linear Regression
* Decision Tree Regression
* Random Forest Regression
* Cross Validation
* Model Evaluation using RMSE
* Model Serialization using Joblib

---

## Future Improvements

* Feature Engineering
* XGBoost
* LightGBM
* Hyperparameter Optimization
* Model Deployment using Flask/FastAPI
* Streamlit Web Application

---

## Author

**Abdul Rasul**

B.Tech Electrical Engineering
Indian Institute of Technology (IIT) Mandi

---

