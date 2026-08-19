# 🏠 House Price Prediction

A Machine Learning project that explores housing data and builds models to predict house prices based on features such as living area, bedrooms, location, waterfront availability, floors, condition, and zipcode.

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on housing data and applies regression algorithms to predict house prices.

The notebook explores relationships between different housing features and their impact on house prices. It then trains and evaluates regression models, including **Linear Regression** and **Gradient Boosting Regressor**.

## 📊 Dataset

The project uses a housing dataset loaded from `dataset.csv`.

The dataset contains features related to:

* Number of bedrooms
* Living area (`sqft_living`)
* Basement area (`sqft_basement`)
* Latitude and longitude
* Waterfront availability
* Number of floors
* House condition
* Zipcode
* Date
* House price

## 🔍 Exploratory Data Analysis

The notebook analyzes the relationships between house prices and different features using visualizations such as:

* Bedroom distribution
* Latitude vs Longitude
* Price vs Living Area
* Price vs Location
* Price vs Latitude
* Bedrooms vs Price
* Total living/basement area vs Price
* Waterfront vs Price
* Floors vs Price
* Condition vs Price
* Zipcode vs Price

These visualizations help understand which housing characteristics are associated with variations in house prices.

## 🤖 Machine Learning Models

### 1. Linear Regression

A Linear Regression model is trained using the housing features.

The data is divided into training and testing sets using:

* **Training data:** 90%
* **Testing data:** 10%
* **Random state:** 2

The model is evaluated using its `.score()` method.

### 2. Gradient Boosting Regressor

A Gradient Boosting Regressor is also implemented with the following parameters:

```python
GradientBoostingRegressor(
    n_estimators=100,
    max_depth=3,
    learning_rate=0.1,
    loss='squared_error'
)
```

The model is trained on the same training data and evaluated on the test set.

Mean Squared Error is also calculated using staged predictions to analyze model performance across boosting iterations.

## 🧪 Additional Analysis

The notebook also explores **Principal Component Analysis (PCA)** after scaling the features using `scale()` from Scikit-learn.

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## 📁 Project Structure

```text
House-price-prediction/
│
├── dataset.csv
├── House_Price_Prediction.ipynb
└── README.md
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Piyush700gitt/House-price-prediction.git
```

### 2. Navigate to the project directory

```bash
cd House-price-prediction
```

### 3. Install the required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run the cells sequentially.

## 📈 Models Implemented

| Model                       | Purpose                                                |
| --------------------------- | ------------------------------------------------------ |
| Linear Regression           | Baseline house price prediction                        |
| Gradient Boosting Regressor | Non-linear regression and improved predictive modeling |
| PCA                         | Dimensionality analysis after feature scaling          |

## 🎯 Learning Outcomes

Through this project, I practiced:

* Exploratory Data Analysis
* Data visualization
* Feature preparation
* Train-test splitting
* Linear Regression
* Gradient Boosting
* Model evaluation
* Mean Squared Error
* Staged model prediction
* Feature scaling
* Principal Component Analysis

## 👨‍💻 Author

**Piyush Shrivastava**

GitHub: [Piyush700gitt](https://github.com/Piyush700gitt)
