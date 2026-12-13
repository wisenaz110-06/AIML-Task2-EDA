# Task 2: Exploratory Data Analysis (EDA) - Titanic Dataset

## Objective
Understand the Titanic dataset using statistics and visualizations.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Jupyter Notebook (VS Code)

## Dataset
`Titanic-Dataset.csv` - 891 passengers and 12 columns (Survived, Pclass, Sex, Age, SibSp, Parch, Fare, Cabin, Embarked, etc.)

## What I Did
1. Loaded the data and checked its shape, data types and missing values.
2. Generated summary statistics (mean, median, standard deviation).
3. Created histograms and checked skewness of numeric features.
4. Created boxplots to find outliers.
5. Studied survival by gender, ticket class, boarding port and age.
6. Made a correlation matrix and a pairplot to see how features relate.
7. Made an interactive Plotly chart.
8. Looked for anomalies (zero fares, very high fares, missing data).

## Key Findings
- Only about 38% of passengers survived.
- Women survived far more than men (about 74% vs 19%).
- First class passengers survived more (about 63%) than third class (about 24%).
- Fare is heavily right-skewed with many outliers. Age is fairly symmetrical.
- Cabin is about 77% missing and Age is about 20% missing.
- Pclass and Fare have the strongest correlation (about -0.55). No serious multicollinearity.

## Files
- `eda_titanic.ipynb` - notebook with all the code
- `Titanic-Dataset.csv` - dataset
- `interview_answers.md` - answers to the interview questions
- `requirements.txt` - libraries used

## How to Run
```
pip install -r requirements.txt
```
Open `eda_titanic.ipynb` in VS Code and click **Run All**.
