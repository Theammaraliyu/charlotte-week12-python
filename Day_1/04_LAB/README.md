# Week 12 Class 1 — Wine Chemistry EDA

## Question and context

This investigation explores chemical measurements from 178 wine samples in the public UCI Wine dataset.

The analysis addresses three questions:

1. What is the distribution of alcohol content across the 178 wine samples? (Field: `alcohol`)
2. How does colour intensity vary across the three wine classes? (Fields: `color_intensity`, `target`)
3. Is there an observable relationship between flavanoids and total phenols in the wine samples? (Fields: `flavanoids`, `total_phenols`)

The investigation is exploratory. It does not involve predictive modelling or make causal claims.

## Run

1. Create and activate a Python virtual environment.
2. Install the required dependencies:

   `pip install -r 04_LAB/requirements.txt`

3. Open `04_LAB/eda_investigation_STARTER.ipynb` from the `STUDENT_RELEASE` folder.
4. Select the project's Python environment.
5. Run all notebook cells from top to bottom.

Dataset: `03_DATA/uci_wine_public.csv`

Source: Public UCI Wine dataset. The `sample_id` field was generated for traceability; the chemical measurements are public-derived.

## Evidence-based findings

- **Finding 1 — Alcohol distribution:** The mean alcohol content is 13.00 and the median is 13.05. Most measurements are concentrated between approximately 12 and 14. **Limitation:** These observations describe only the available samples and do not establish the alcohol content or quality of all wines.

- **Finding 2 — Colour intensity:** Class 2 has the highest mean colour intensity (7.40), followed by class 0 (5.53) and class 1 (3.09). Class 2 also has the greatest standard deviation (2.31). **Limitation:** These are descriptive differences and do not establish causation or explain why the groups differ.

- **Finding 3 — Phenols and flavanoids:** The Pearson correlation is 0.865, indicating a strong positive linear association between total phenols and flavanoids. **Limitation:** Correlation does not establish causation, and other chemical characteristics may influence this relationship.

## GitHub PR

- Branch: `feature/week12-class01-eda`
- PR URL: [Insert your GitHub pull request URL after creating it]
- Changes: Added an exploratory analysis of the UCI Wine dataset, including analytical questions, data quality checks, descriptive statistics, visualisations and evidence-based findings with limitations.
- Reviewer focus: Check the reproducibility of the notebook, the interpretation of the statistical results, the chart labels and the limitations.