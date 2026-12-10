# 🚲 Bike Rental Demand Prediction Using K-Nearest Neighbors (KNN) Regression

### Machine Learning Regression Project | Predicting Bike Rental Demand

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge)
![KNN](https://img.shields.io/badge/K--Nearest%20Neighbors-8A2BE2?style=for-the-badge)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📌 1. Project Overview

Bike Rental Demand Prediction is a supervised Machine Learning project that implements the **K-Nearest Neighbors (KNN) Regression algorithm** to predict the total number of rented bicycles based on environmental, seasonal, and time-related factors.

The project uses the **Bike Sharing Dataset**, which contains historical bike rental information along with weather conditions, temperature, humidity, wind speed, and calendar-related attributes.

The primary objective is to develop a regression model that learns relationships between these input features and the total bike rental count.

This project demonstrates the practical implementation of KNN Regression, data preprocessing, feature scaling, model training, regression evaluation, and prediction using unseen data.

**Project Goal:** Build a machine learning model that estimates bike rental demand using historical rental and environmental information.

## 🎯 2. Project Objectives

- Understand and explore the Bike Sharing Dataset.
- Perform data loading and exploratory data analysis.
- Analyze daily and hourly bike rental patterns.
- Identify relationships between weather conditions and rental demand.
- Perform data cleaning and preprocessing.
- Separate independent and dependent variables.
- Split data into training and testing datasets.
- Apply feature scaling using StandardScaler.
- Implement K-Nearest Neighbors Regression.
- Evaluate model performance using regression metrics.
- Visualize actual and predicted rental counts.
- Test the trained model using new, unseen input data.

---

## 🛠️ 3. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning Type | Supervised Learning |
| Problem Type | Regression |
| Algorithm | K-Nearest Neighbors Regressor |
| Dataset | Bike Sharing Dataset |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning Library | Scikit-learn |
| Feature Scaling | StandardScaler |
| Model Evaluation | MAE, MSE, RMSE, R² |
| Development Environment | Jupyter Notebook |
| Version Control | Git & GitHub |

## 💻 4. Programming Language

**Python**

Python is used for data loading, exploratory analysis, preprocessing, feature scaling, regression model development, evaluation, visualization, and prediction.

## 🧠 5. Machine Learning Algorithm: K-Nearest Neighbors Regression

K-Nearest Neighbors (KNN) is a supervised Machine Learning algorithm used for both classification and regression problems.

In KNN Regression, the algorithm identifies the K nearest data points to a new input based on a selected distance metric.

The predicted continuous numerical value is calculated using the target values of the neighboring data points.

### How KNN Regression Works

1. Select the number of neighbors (K).
2. Calculate distances between the new input and training samples.
3. Identify the K nearest neighbors.
4. Collect the target values of those neighbors.
5. Calculate their average to generate the predicted value.

### KNN Regression Characteristics

- Instance-based learning algorithm.
- Distance-based prediction.
- No traditional parametric training equation.
- Supports continuous numerical prediction.
- Sensitive to feature scaling.
- Performance depends on the selected K value and distance metric.

---

## 📂 6. Dataset Information

**Dataset Name:** Bike Sharing Dataset

**Dataset Source:** UCI Machine Learning Repository

The dataset contains historical bike rental records collected from the Capital Bikeshare system in Washington, D.C.

The data includes daily and hourly rental information, along with weather, seasonal, and time-related attributes.

### Dataset Files

| File | Description |
|---|---|
| `day.xls` | Daily bike rental information |
| `hour.xls` | Hourly bike rental information |
| `Readme.txt` | Original dataset documentation |

### Important Dataset Features

| Feature | Description |
|---|---|
| season | Season of the year |
| yr | Year |
| mnth | Month |
| hr | Hour of the day (hourly dataset) |
| holiday | Indicates whether the day is a holiday |
| weekday | Day of the week |
| workingday | Indicates a working day |
| weathersit | Weather condition |
| temp | Normalized temperature |
| atemp | Normalized feeling temperature |
| hum | Normalized humidity |
| windspeed | Normalized wind speed |
| casual | Number of casual users |
| registered | Number of registered users |
| cnt | Total number of rented bikes |

### Target Variable

**`cnt` – Total Bike Rental Count**

The target variable represents the total number of rented bicycles.

**Problem Type:** Regression

**Prediction Output:** Continuous numerical rental demand.

---

## ⚙️ 7. Data Preprocessing & Feature Engineering

Data preprocessing prepares the dataset for machine learning model development.

The workflow includes the following activities:

### 7.1 Data Loading
Load the Bike Sharing Dataset into the Python environment using Pandas.

### 7.2 Data Understanding
Examine dataset dimensions, columns, data types, and statistical summaries.

### 7.3 Data Cleaning
Inspect missing values, duplicate records, and unnecessary columns.

### 7.4 Exploratory Data Analysis (EDA)
Analyze rental patterns and understand the relationships between input variables and rental demand.

### 7.5 Feature and Target Separation
Separate independent variables (X) from the dependent variable (y).

### 7.6 Train-Test Split
Divide the dataset into training and testing subsets to evaluate model performance on unseen records.

### 7.7 Feature Scaling
Apply StandardScaler to numerical features so that differences in feature magnitudes do not disproportionately influence distance calculations.

---

## 🔄 8. Complete Machine Learning Workflow

The project follows a structured regression workflow.

| Phase | Implementation |
|---|---|
| 01 | Problem Definition |
| 02 | Dataset Collection |
| 03 | Data Loading |
| 04 | Data Understanding |
| 05 | Exploratory Data Analysis |
| 06 | Data Cleaning |
| 07 | Feature and Target Separation |
| 08 | Train-Test Split |
| 09 | Feature Scaling using StandardScaler |
| 10 | KNN Regression Model Development |
| 11 | Model Training |
| 12 | Prediction on Test Data |
| 13 | Regression Model Evaluation |
| 14 | Actual vs Predicted Visualization |
| 15 | Unseen Data Prediction |

---

## 📊 9. Model Evaluation Metrics

The model is evaluated using four important regression performance metrics.

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error measures the average absolute difference between actual and predicted values. |
| MSE | Mean Squared Error calculates the average squared prediction error. |
| RMSE | Root Mean Squared Error measures prediction error in the target variable's original units. |
| R² Score | Measures how much variation in the target variable is explained by the model. |

### Evaluation Objective

- Understand prediction accuracy.
- Measure the difference between actual and predicted rental counts.
- Identify the overall prediction error.
- Evaluate how effectively the model explains bike rental demand.

*Actual metric values should be taken from the executed notebook.*

## 📈 10. Data Visualization

Data visualization helps understand the model's prediction performance.

The project includes an actual-versus-predicted comparison to examine how closely the model's predictions match the real rental counts.

This visualization helps identify prediction errors and understand model behavior.

---

## 🔍 11. Unseen Data Prediction

After training and evaluating the KNN Regression model, it can be tested with a new input data point.

The model processes the input features using the same preprocessing steps and predicts the estimated number of rented bicycles.

**Expected output format:**

```text
Input: New bike rental conditions

Predicted Bike Rental Count: Numerical Value
```

This demonstrates how the trained regression model can be applied to new rental-demand scenarios.

---

## 📁 12. Repository Structure

```text
ALGORITHM-BASED-DAILY-TASK-2-KNN-REGRESSION/
│
├── Bike Rental Demand Prediction Using KNN Regression project.ipynb
│
├── Bike Rental Demand Prediction Using KNN Regression project.zip
│
├── day.xls
│
├── hour.xls
│
├── Readme.txt
│
└── README.md
```

---

## 🚀 13. Installation & Execution

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/kommusony/ALGORITHM-BASED-DAILY-TASK-2-KNN-REGRESSION.git
```

### Step 2: Navigate to the Project Directory

```bash
cd ALGORITHM-BASED-DAILY-TASK-2-KNN-REGRESSION
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xlrd jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Project Notebook

Open:

`Bike Rental Demand Prediction Using KNN Regression project.ipynb`

### Step 6: Execute the Notebook

Run the notebook cells sequentially to perform data analysis, preprocessing, model training, evaluation, visualization, and prediction.

**Note:** Ensure the dataset file paths match the repository structure.

---

## 💡 14. Key Learning Outcomes

Through this project, the following technical skills and concepts were practiced:

- Understanding supervised machine learning.
- Implementing KNN Regression.
- Working with real-world bike-sharing data.
- Performing exploratory data analysis.
- Understanding regression problems.
- Separating features and target variables.
- Applying train-test splitting.
- Understanding the importance of feature scaling.
- Implementing StandardScaler.
- Evaluating regression models using MAE, MSE, RMSE, and R².
- Visualizing actual and predicted values.
- Making predictions using unseen data.
- Understanding distance-based machine learning algorithms.

---

## 🔮 15. Future Enhancements

- Experiment with different K values.
- Compare different distance metrics.
- Perform hyperparameter tuning using GridSearchCV.
- Implement cross-validation.
- Compare KNN Regression with Linear Regression and Random Forest Regression.
- Explore feature engineering techniques.
- Develop an interactive prediction application using Gradio or Streamlit.
- Deploy the model as a web application.

---

## 👩‍💻 16. Author

### Sony Kommu

**Artificial Intelligence & Machine Learning | Python | Data Science | Machine Learning**

[![GitHub](https://img.shields.io/badge/GitHub-kommusony-181717?style=for-the-badge&logo=github)](https://github.com/kommusony)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sony%20Kommu-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/kommu-sony-b02544335/)

**Project:** Bike Rental Demand Prediction Using KNN Regression

**Assignment:** Algorithm-Based Daily Task – KNN Regression

**Learning Organization:** Innomatics Research Labs

---

## 🙏 17. Acknowledgements

- UCI Machine Learning Repository for the Bike Sharing Dataset.
- Scikit-learn for machine learning tools and algorithms.
- Python open-source community.
- Innomatics Research Labs for practical Machine Learning learning opportunities.

---

<p align="center">

**Turning Real-World Data into Predictions Through Machine Learning.**

⭐ If you find this project useful, consider giving this repository a star!

</p>
