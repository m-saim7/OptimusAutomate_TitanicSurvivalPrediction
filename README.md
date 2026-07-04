# Titanic Survival Prediction

A machine learning classification project that predicts whether a passenger survived the Titanic disaster using the Titanic dataset.

## Project Objective

The objective of this project is to build and compare machine learning models that predict passenger survival based on various features such as age, gender, passenger class, fare, and family information.

## Dataset

This project uses the standard Titanic training dataset containing 891 passenger records.

### Features

- PassengerId
- Survived (Target Variable)
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

## Project Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Handling Missing Values
- Feature Engineering
- Encoding Categorical Features
- Train-Test Split
- Model Training
- Model Evaluation
- Model Comparison

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```
OptimusAutomate_TitanicSurvivalPrediction/
│
├── Titanic_Survival_Prediction_Task.ipynb
├── TitanicDataset.csv
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/m-saim7/OptimusAutomate_TitanicSurvivalPrediction.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run all cells in `Titanic_Survival_Prediction_Assignment.ipynb`.

## Results

The performance of Logistic Regression and Random Forest is compared using multiple evaluation metrics. The model with the better overall performance is selected as the final model.

## Author

**Muhammad Saim**

Computer Science Student

GitHub: https://github.com/m-saim7
