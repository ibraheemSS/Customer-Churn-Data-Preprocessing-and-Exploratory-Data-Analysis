# Customer Churn Data Preprocessing and Exploratory Data Analysis

This repository contains **Assignment 1** for the **Machine Learning and Data Science (ENCS5341)** course. The project performs data preprocessing and exploratory data analysis on a synthetic customer dataset to study patterns related to customer churn.

## Authors

- **Ibraheem Sleet** — 1220200
- **Noureddin Etkaidek** — 1220162

**Instructor:** Dr. Yazan Abu Farha  
**Course:** Machine Learning and Data Science — ENCS5341  
**Assignment:** Data Preprocessing and Exploratory Data Analysis  
**Section:** 1 & 2

## Project Overview

The project analyses customer demographic, behavioural, and service-related information, including:

- Age
- Gender
- Income
- Tenure
- Product type
- Number of support calls
- Churn status

The goal is to clean and prepare the dataset, explore its main characteristics, and identify features and customer groups associated with churn.

## Project Workflow

The notebook follows these main stages:

1. **Data loading and initial inspection**
   - Load the CSV dataset using Pandas.
   - Inspect the first rows, data types, dimensions, and summary statistics.

2. **Missing-value handling**
   - Detect missing values.
   - Examine feature skewness.
   - Fill missing `Age` and `Tenure` values using the mean.
   - Fill missing `Income` and `SupportCalls` values using the median.

3. **Outlier detection and handling**
   - Detect numerical outliers using box plots and Z-scores.
   - Apply equal-frequency binning to `Income` and `SupportCalls`.
   - Replace values in each bin with the bin median.

4. **Feature scaling**
   - Apply Min-Max scaling to numerical features.
   - Transform values into the range `[0, 1]`.

5. **Exploratory data analysis**
   - Univariate analysis using histograms and count plots.
   - Bivariate analysis using box plots and bar plots.
   - Correlation analysis using a heatmap.

6. **Data visualisation**
   - Customer churn by income and tenure.
   - Tenure distribution by gender and churn status.
   - Churn rate by product type and gender.
   - Churn-rate heatmap by product type and gender.

## Main Findings

- `Tenure` and `Income` showed the strongest negative relationships with churn.
- Customers with shorter tenure and lower income were more concentrated among churned customers.
- `Age` and `SupportCalls` showed weaker individual correlations with churn.
- Premium customers had a slightly higher churn rate than Basic customers.
- Premium male customers appeared to be the highest-risk interaction group.
- The target variable was imbalanced because most customers stayed and only a small proportion churned.
- The analysed features showed limited multicollinearity, which is useful for future predictive modelling.

## Repository Structure

```text
.
├── ML-Assignment-1.ipynb
├── customer_data.csv
├── report/
│   └── Assignment1_Report.pdf
└── README.md
```

> Rename the uploaded notebook from `ML-Assigment_1.ipynb` to `ML-Assignment-1.ipynb` to correct the spelling and keep the repository professional.

## Dataset Columns

| Column | Description |
|---|---|
| `CustomerID` | Unique identifier for each customer |
| `Age` | Customer age |
| `Gender` | Encoded customer gender |
| `Income` | Customer income |
| `Tenure` | Length of time the customer has used the service |
| `ProductType` | Basic or Premium product |
| `SupportCalls` | Number of customer-support calls |
| `ChurnStatus` | Whether the customer stayed or churned |

## Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
cd YOUR-REPOSITORY-NAME
```

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

## Running the Notebook

Make sure `customer_data.csv` is in the same directory as the notebook, then run:

```bash
jupyter notebook
```

Open `ML-Assignment-1.ipynb` and run the cells in order.

The project can also be opened and executed using Google Colab.

## Notes

- The visualisations use the processed data before normalisation so the original value ranges remain easy to interpret.
- This assignment focuses on preprocessing and EDA. It does not train a churn-prediction model.
- The findings provide a foundation for future classification and customer-retention analysis.
