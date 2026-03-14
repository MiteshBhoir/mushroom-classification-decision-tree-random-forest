# Mushroom Classification using Machine Learning

This project focuses on building machine learning models to classify mushrooms as **edible or poisonous** using the Mushroom dataset.

The project demonstrates a complete machine learning workflow including **data exploration, preprocessing, feature selection, model training, and evaluation**.

---

## Project Objective

The objective of this project is to build a classification model that can predict whether a mushroom is **edible or poisonous** based on its physical characteristics.

Target Variable:

class  
- e → Edible  
- p → Poisonous  

In this project the target variable was encoded as:

0 → Edible  
1 → Poisonous

---

## Dataset

The dataset used in this project is the **UCI Mushroom Dataset**, which contains descriptions of hypothetical samples corresponding to 23 species of gilled mushrooms.

Each mushroom is described by several categorical features such as:

- Cap shape
- Cap surface
- Cap color
- Bruises
- Odor
- Gill attachment
- Gill spacing
- Gill size
- Gill color
- Stalk shape
- Stalk root
- Stalk surface above ring
- Stalk surface below ring
- Stalk color above ring
- Stalk color below ring
- Veil type
- Veil color
- Ring number
- Ring type
- Spore print color
- Population
- Habitat

These features help determine whether a mushroom is edible or poisonous.

---

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to better understand the dataset and identify patterns.

The following techniques were used:

- Dataset inspection using `head()`, `info()`, and `describe()`
- Checking for missing values
- Removing duplicate records
- Visualizing categorical feature distributions
- Count plots for each feature with respect to the target variable
- Correlation analysis

Data visualization was done using **Seaborn** and **Matplotlib**.

---

## Data Preprocessing

Several preprocessing steps were performed before training the models.

### 1. Handling Duplicates

Duplicate records were removed to ensure data quality.

### 2. Encoding Categorical Variables

Since the dataset contains categorical features, **Label Encoding** was applied to convert them into numerical format.

### 3. Feature Selection using Chi-Square Test

The **Chi-Square test** was used to determine which features have a significant relationship with the target variable.

Features with very low significance were removed to improve model efficiency.

Example removed features:

- gill-attachment
- veil-type

---

## Train-Test Split

The dataset was divided into training and testing sets using an 80-20 split.

Stratified sampling was used to maintain the same class distribution in both sets.

---

## Machine Learning Models

Two tree-based machine learning algorithms were implemented.

### Decision Tree

A **Decision Tree Classifier** was trained to classify mushrooms based on feature splits.

Decision trees are interpretable and can capture nonlinear relationships in data.

### Random Forest

A **Random Forest Classifier** was also implemented.

Random Forest is an ensemble learning method that builds multiple decision trees and combines their predictions to improve accuracy and reduce overfitting.

---

## Model Evaluation

Models were evaluated using the following metrics:

- Accuracy
- F1 Score
- Confusion Matrix
- Classification Report

---

## Model Performance

| Model | Accuracy |
|------|------|
| Decision Tree | 100% |
| Random Forest | 100% |

The Mushroom dataset is highly structured and contains strong predictive features, which allows tree-based models to classify the data with perfect accuracy.

---

## Technologies Used

The following technologies and libraries were used:

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn

Development environment:

- Google Colab / Jupyter Notebook

---

## Project Workflow

The workflow followed in this project:

1. Load dataset
2. Perform Exploratory Data Analysis
3. Handle duplicates
4. Encode categorical variables
5. Perform feature selection using Chi-Square test
6. Split dataset into training and testing sets
7. Train machine learning models
8. Evaluate model performance

---

## Learning Outcomes

Through this project I learned and practiced:

- Exploratory Data Analysis
- Data preprocessing techniques
- Encoding categorical variables
- Feature selection using statistical tests
- Training tree-based machine learning models
- Evaluating classification models

---

## Author

Mitesh Bhoir  
Computer Engineering Student  
Learning Machine Learning and Data Science

---

## Future Improvements

Possible improvements to this project include:

- Hyperparameter tuning using GridSearchCV
- Cross-validation for more robust evaluation
- Feature importance analysis
- Model explainability using SHAP or LIME
