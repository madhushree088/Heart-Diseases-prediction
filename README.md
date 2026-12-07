
# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting heart disease risk using Machine Learning techniques. It generates synthetic patient healthcare data, trains a Gradient Boosting Classifier, and predicts the probability of heart disease.

The prediction results, patient risk levels, and important health factors are exported to Google Sheets for further analysis and visualization.

## 🎯 Objectives

- Generate synthetic patient health data.
- Analyze important health-related factors.
- Build a Machine Learning model to predict heart disease.
- Calculate patient risk percentages.
- Classify patients into Low, Medium, and High risk levels.
- Export prediction reports to Google Sheets.

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- Gradient Boosting Classifier
- Google Sheets
- gspread

## 📊 Dataset Description

The project generates synthetic data for **600 patients** using NumPy and Pandas.

The dataset includes the following attributes:

| Feature | Description |
|---|---|
| Age | Patient's age |
| BP | Blood pressure |
| Cholesterol | Cholesterol level |
| Max Heart Rate | Maximum heart rate |
| BMI | Body Mass Index |
| Smoker | Smoking status |
| Diabetic | Diabetes status |
| Exercise Hours | Daily exercise hours |
| Heart Disease | Target variable (0 or 1) |

## ⚙️ Project Workflow

1. **Data Generation:** Generate synthetic healthcare data for 600 patients.
2. **Risk Calculation:** Calculate risk points using patient health attributes.
3. **Data Preprocessing:** Separate features and target variables.
4. **Model Training:** Train the Gradient Boosting Classifier.
5. **Model Evaluation:** Evaluate the model using accuracy score.
6. **Risk Prediction:** Calculate risk percentages using `predict_proba()`.
7. **Risk Classification:** Categorize patients into Low, Medium, and High risk.
8. **Feature Importance:** Identify the most influential health factors.
9. **Google Sheets Integration:** Export patient reports and feature importance.

## 🤖 Machine Learning Model

**Algorithm:** Gradient Boosting Classifier

Model Parameters:
- Number of Estimators: 120
- Learning Rate: 0.1
- Random State: 7
- Test Size: 20%

**Evaluation Metric:** Accuracy Score

## 📈 Risk Classification

Patients are categorized based on their predicted risk percentage:

| Risk Percentage | Risk Level |
|---|---|
| 0% – 33% | Low |
| 34% – 66% | Medium |
| 67% – 100% | High |

## 📑 Google Sheets Integration

The project automatically creates or updates a Google Spreadsheet named:

`heart_disease_dashboard_data`

It contains two worksheets:

**1. Report**
- Patient ID
- Patient health details
- Heart disease prediction
- Risk percentage
- Risk level
- Age group

**2. Importance**
- Health factors
- Feature importance scores

The generated Google Sheets data can also be connected to Power BI for dashboard creation.

## 🚀 How to Run the Project

1. Open Google Colab.
2. Copy the project Python code into a notebook.
3. Install the required libraries if necessary.
4. Run the code cells.
5. Authenticate your Google account when prompted.
6. Allow access to Google Sheets.
7. View the generated spreadsheet links.

## 📌 Key Features

- Synthetic patient data generation (600 records).
- Machine Learning-based risk prediction.
- Patient risk percentage calculation.
- Low, Medium, and High risk classification.
- Age group classification.
- Feature importance analysis.
- Automatic Google Sheets integration.
- CSV export links for reports.

## ⚠️ Disclaimer

This project uses synthetic data and is developed for educational and demonstration purposes only. It is not intended for real-world medical diagnosis or clinical decision-making.

## 👩‍💻 Author

**Madhu Shree Manoharan**

B.Tech – Artificial Intelligence and Data Science

---

⭐ If you find this project useful, consider giving the repository a star!
