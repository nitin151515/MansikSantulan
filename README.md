# MansikSantulan
# Student Mental Health Prediction System

An end-to-end Machine Learning application that predicts student mental health scores based on lifestyle patterns, social media usage, sleep habits, academic activities and stress levels.

The project combines a Scikit-learn regression pipeline with a Python REST API and a web-based frontend to provide predictions through an interactive application.

## Live Demo

- **Live Application:** https://mansiksantulanscore-4lmv.onrender.com

---

## Project Overview

Students' mental well-being can be influenced by several lifestyle and behavioral factors, including sleep duration, academic workload, physical activity, stress and social media usage.

This project uses Machine Learning regression techniques to estimate a student's mental health score based on these factors.

The application follows an end-to-end ML workflow:

1. Data exploration and preprocessing.
2. Feature engineering and transformation.
3. Machine Learning model development.
4. Model optimization and evaluation.
5. Backend API integration.
6. Frontend development and cloud deployment.

**Note:** This application is an educational prediction system, not a medical diagnostic tool. Its predictions should not be used as a substitute for professional mental health assessment.

## Key Features

- **Machine Learning Prediction:** Estimates mental health scores using a trained regression model.
- **Data Preprocessing:** Handles numerical and categorical features using Scikit-learn pipelines.
- **Feature Engineering:** Includes log transformation and country grouping.
- **Model Comparison:** Implements Linear Regression and Random Forest Regression.
- **Hyperparameter Optimization:** Uses RandomizedSearchCV with 5-fold cross-validation.
- **REST API Integration:** Connects the frontend with the trained Python ML model.
- **Interactive Frontend:** Accepts user inputs and displays prediction results.
- **Cloud Deployment:** Application hosted on Render.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Serialization | Joblib |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| API Communication | REST API |
| Deployment | Render |
| Version Control | Git, GitHub |

## Machine Learning Workflow

### 1. Data Exploration and Analysis

Performed Exploratory Data Analysis (EDA) to understand the dataset, identify patterns and examine relationships between different lifestyle factors and mental health scores.

Activities include:

- Dataset inspection and statistical analysis.
- Missing-value and duplicate checks.
- Distribution analysis using histograms.
- Correlation analysis using heatmaps.
- Outlier detection using the IQR method.
- Visualization of relationships between lifestyle features and the target variable.

### 2. Data Preprocessing and Feature Engineering

Applied preprocessing techniques to prepare the dataset for Machine Learning.

- Removed duplicate records.
- Applied appropriate transformations to skewed numerical features.
- Used `StandardScaler` for numerical feature scaling.
- Used `OneHotEncoder` for nominal categorical features.
- Used `OrdinalEncoder` for stress-level categories.
- Applied `ColumnTransformer` to manage multiple preprocessing operations.
- Grouped less frequent countries into an `Other` category.

### 3. Model Development

Implemented and compared two regression algorithms:

**Linear Regression**
- Used as a baseline regression model.
- Helps understand linear relationships between input features and the target score.

**Random Forest Regression**
- Uses multiple decision trees to generate predictions.
- Captures more complex relationships between input variables.

### 4. Hyperparameter Optimization

Used `RandomizedSearchCV` to optimize the Random Forest model.

Parameters explored:

- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`

Applied 5-fold cross-validation to evaluate parameter combinations and identify a suitable model configuration.

### 5. Model Evaluation

Evaluated regression performance using:

| Metric | Purpose |
|---|---|
| R² Score | Measures the proportion of variance explained by the model |
| MAE | Measures average absolute prediction error |
| RMSE | Measures the square root of average squared prediction error |

**Model Performance:**

Add your actual test-set evaluation results here.

| Metric | Result |
|---|---|
| R² Score | Add result |
| MAE | Add result |
| RMSE | Add result |

## Application Architecture

The application uses a frontend-backend-machine learning architecture.

```text
             USER
               |
               v
      HTML / CSS / JavaScript
               |
               v
          REST API
               |
               v
        Python Backend
               |
               v
      Load Saved ML Pipeline
      Mental_Health_Model.pkl
               |
               v
       Input Preprocessing
               |
               v
       Random Forest Model
               |
               v
        Predicted Score
               |
               v
       API JSON Response
               |
               v
       Frontend Result UI
```

The frontend collects user information and sends it to the Python backend through an API request.

The backend validates the request, loads the serialized Machine Learning pipeline, generates a prediction and returns the result as a JSON response.

## Input Features

The model uses the following input features:

| Feature | Description |
|---|---|
| Age | Student's age |
| Gender | Gender category |
| Academic Level | Student's academic level |
| Avg Daily Usage Hours | Average daily social media usage |
| Daily Unlocks | Number of daily device unlocks |
| Study Hours | Daily study duration |
| Physical Activity Hours | Physical activity duration |
| Sleep Hours Per Night | Average nightly sleep |
| Stress Level | Reported stress category |
| Most Used Platform | Most frequently used social media platform |
| Purpose of Use | Primary purpose of social media usage |
| Country | Student's country |

**Target Variable:** `Mental_Health_Score`

## Project Structure

```text
Student-Mental-Health-Prediction/
│
├── backend/
│   ├── main.py
│   ├── Mental_Health_Model.pkl
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── notebooks/
│   └── model_training.ipynb
│
├── README.md
└── .gitignore
```

Adjust the structure above to match your actual repository folders and filenames.

## Deployment

The application is deployed using Render.

Deployment involves:

1. Preparing the trained ML pipeline.
2. Configuring the Python backend and dependencies.
3. Deploying the REST API on Render.
4. Connecting the frontend to the deployed API.
5. Testing the complete prediction workflow.

**Deployment Platform:** Render

**Application URL:** https://mansiksantulanscore-4lmv.onrender.com

## Future Improvements

- Implement Explainable AI using SHAP to understand feature contributions.
- Add automated model evaluation and experiment tracking using MLflow.
- Implement automated testing using Pytest.
- Add CI/CD using GitHub Actions.
- Improve API validation, logging and error handling.
- Monitor prediction performance and model drift.
- Improve data privacy and responsible-use safeguards.

## Limitations and Responsible Use

- Predictions depend on the quality and representativeness of the training dataset.
- Model predictions may contain errors and should not be interpreted as clinical assessments.
- Feature relationships do not establish causation.
- The model may not generalize equally across all student populations.
