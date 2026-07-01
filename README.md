# Elevate Labs AI & ML Internship - Task 1: Data Cleaning & Preprocessing

## 📌 Project Overview
[cite_start]This repository contains the implementation of **Task 1: Data Cleaning & Preprocessing** for the Elevate Labs AI & ML Internship program[cite: 2, 3]. [cite_start]The objective of this project is to successfully clean, transform, and prepare a raw dataset to make it fully optimized for down-stream Machine Learning modeling[cite: 4]. 

[cite_start]The classic **Titanic Dataset** (`Titanic-Dataset.csv`) was utilized to build and showcase this end-to-end data preparation lifecycle[cite: 12].

## 🛠️ Tools & Technologies Used
- [cite_start]**Programming Language:** Python 3.13 [cite: 5]
- **IDE:** PyCharm (with Jupyter Notebook workspace)
- **Core Libraries:**
  - [cite_start]`Pandas` (Data exploration and tabular manipulation) [cite: 5]
  - [cite_start]`NumPy` (Numerical and mathematical computations) [cite: 5]
  - [cite_start]`Matplotlib` & `Seaborn` (Data visualization and statistical plotting) [cite: 5]
  - `Scikit-Learn` (Feature scaling and categorical encoding modules)

## 🔄 Data Preprocessing Workflow
The cleaning process is systematically executed in the following 5 phases:

1. **Exploratory Data Analysis (EDA):**
   - [cite_start]Imported the raw CSV data into a Pandas DataFrame[cite: 7].
   - [cite_start]Investigated structural shapes, identified active data types, and mapped missing data constraints[cite: 7].

2. **Handling Missing Values:**
   - [cite_start]**Age (Numerical):** Imputed the structural missing records using the column's **median** to prevent vulnerability to skewed tracking metrics[cite: 8].
   - [cite_start]**Embarked (Categorical):** Imputed null values using the column's **mode** (the most frequent port of embarkation)[cite: 8].
   - [cite_start]**Cabin (High-Null Attribute):** Completely dropped the feature column due to an excess percentage of missing inputs[cite: 8].

3. **Categorical Feature Encoding:**
   - Dropped non-predictive administrative text columns (`PassengerId`, `Name`, `Ticket`) to simplify training features.
   - [cite_start]Applied a `LabelEncoder` to the binary categorical attribute `Sex` to map male and female designations directly into structured numerical outputs (`0` and `1`)[cite: 9].
   - [cite_start]Implemented One-Hot Encoding via `pd.get_dummies` on the multi-class feature `Embarked`, ensuring categorical partitions are cleanly split into binary columns without data coercion errors[cite: 9].

4. **Outlier Detection & Removal:**
   - [cite_start]Constructed statistical visualizations to examine variance boundaries across numerical variables[cite: 11].
   - [cite_start]Utilized the mathematical **Interquartile Range (IQR)** technique to pinpoint out-of-bounds variations in passenger ticket costs (`Fare`)[cite: 11].
   - [cite_start]Filtered out anomalous records resting beyond $1.5 \times \text{IQR}$ to protect future models from biased variance weights[cite: 11].

5. **Feature Scaling (Standardization):**
   - [cite_start]Deployed the `StandardScaler` module onto both the preprocessed `Age` and `Fare` features[cite: 10].
   - [cite_start]Normalized feature variances to map across a mean of `0` and a standard deviation of `1`, minimizing sizing discrepancies between divergent analytical features[cite: 10].

---

## 📊 Visualizations
### Ticket Fare Distribution (Before Cleaning)
*The box plot below showcases the visual distribution of passenger fares and flags the extreme outlier values present within the raw dataset before the mathematical IQR filtering process:*

![Fare Outliers Boxplot](Fare_Outliers_Before.png) 
*(Note: To complete your submission, export your notebook-generated box plot window, save the file as 'Fare_Outliers_Before.png' in your repository, and it will render perfectly right here!)*

---

## 🏁 Conclusion
Following structural scaling and type normalization, the sanitized data array was compiled and exported cleanly as `cleaned_titanic.csv`. The target matrix is entirely clear of structural null values, properly encoded into consistent numerical structures, and standardized to permit robust implementation across mathematical, distance-based, or tree-based machine learning estimators.