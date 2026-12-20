# ARTI-308 Machine Learning: Lab Solutions

This repository contains my own solutions to the labs of the **ARTI-308 Machine Learning** course. Each lab sits in its own folder with a Jupyter notebook and the dataset it uses. The labs start with data exploration and preprocessing, move on to supervised learning (regression and classification), and end with unsupervised clustering.

## Contents

| Lab | Topic | Task | Dataset | Notebook |
|-----|-------|------|---------|----------|
| [Lab 2](Lab2) | Linear Regression | Predict house prices from features such as square footage, bedrooms, year built and neighborhood quality (R² ≈ 0.998) | Housing data (1,000 records) | [Lab2.ipynb](Lab2/Lab2.ipynb) |
| [Lab 3](lab3) | Exploratory Data Analysis | Explore what affects student exam scores using distributions, a correlation heatmap, scatter plots and box plots | Student Performance Factors | [Lab3Student_Academic_Performance.ipynb](lab3/Lab3Student_Academic_Performance.ipynb) |
| [Lab 4](Lab4) | Data Preprocessing & PCA | Handle missing values, remove outliers with IQR, scale with Min-Max and Z-score, reduce dimensions with PCA | Student Performance Factors | [Lab4.ipynb](Lab4/Lab4.ipynb) |
| [Lab 6](Lab6) | Linear Regression | Predict customers' yearly spending, with engineered features (total time, app/web ratio) | Ecommerce Customers | [Lab6.ipynb](Lab6/Lab6.ipynb) |
| [Lab 7](Lab7) | Logistic Regression | Predict whether an internet user clicks on an advertisement | Advertising | [Lab7.ipynb](Lab7/Lab7.ipynb) |
| [Lab 8](Lab8) | K-Nearest Neighbors | Classify the target class after standardizing features, and choose K with the elbow method | KNN Project Data | [K_Nearest_Neighbors_Assignment.ipynb](Lab8/K_Nearest_Neighbors_Assignment.ipynb) |
| [Lab 9](Lab9) | Decision Trees & Random Forest | Predict whether a LendingClub borrower fully paid back their loan | LendingClub loan data | [Decision_Trees_and_Random_Forest_Project.ipynb](Lab9/Decision_Trees_and_Random_Forest_Project.ipynb) |
| [Lab 10](Lab10) | Support Vector Machines | Classify iris flower species, and tune the model with grid search | Iris (loaded with seaborn) | [SVM_Assignment.ipynb](Lab10/SVM_Assignment.ipynb) |
| [Lab 11](Lab11) | K-Means Clustering | Group credit card customers by usage behavior, evaluated with the elbow method and silhouette score, and visualized with PCA | Credit Card (CC GENERAL) | [Credit_Card_Customer_Segmentation.ipynb](Lab11/Credit_Card_Customer_Segmentation.ipynb) |

## Tools & Libraries

- Python and Jupyter Notebook (Google Colab)
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn

## Running the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/BatoolAshour/ARTI-308-ML.git
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open a lab's notebook in Jupyter or Google Colab. Most datasets are in the lab's folder. Labs 3 and 4 download theirs from Kaggle with `kagglehub`.

## Note

These are my personal solutions, written while I learned the material. If you are taking the same course, use them as a reference and not as a copy.
