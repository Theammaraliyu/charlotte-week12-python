# Week 12 – Class 2: Exploratory Data Analysis

## Project Overview
This project applies Exploratory Data Analysis (EDA) to the Diabetes dataset to understand the distribution of selected variables and examine relationships between predictors and the target variable.

## Dataset
- **Dataset:** Diabetes dataset
- **Observations:** 442
- **Columns:** 11
- **Predictors examined:** BMI and age
- **Target:** Quantitative diabetes disease-progression measure

The predictor variables are standardised. The target represents disease progression and should not be interpreted as a diagnosis or blood glucose reading.

## Analysis Performed
1. Dataset inspection and data quality checks.
2. Descriptive statistics for BMI and the target.
3. Histograms to examine univariate distributions.
4. Scatterplots to examine relationships between BMI, age, and the target.
5. Pearson correlation analysis.
6. Summary of findings and limitations.

## Key Results
- BMI and target correlation: **0.586**.
- Age and target correlation: **0.188**.
- No missing values were identified.
- No duplicate rows were identified.

## How to Run
1. Clone the repository.
2. Open the `Day_2/04_LAB` folder.
3. Install the required packages using:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `student_eda_STARTER.ipynb` in Jupyter Notebook or VS Code.
5. Select the appropriate Python environment and run all cells.

## Limitations
- Predictor variables are standardised, so they are not expressed in their original measurement units.
- Pearson correlation measures linear association and does not establish causation.
- The analysis does not establish clinical conclusions.

## Submission
Week 12 – Class 2 Independent EDA Lab.