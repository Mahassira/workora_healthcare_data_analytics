# Mahassira – Task 5
## Adverse Drug Reaction Data Analysis

### About this project

This project explores a set of adverse drug reaction (ADR) reports. I used Python to review the reports, look at the medicines and reactions that appear most often, and check which drug–reaction pairs may need a closer look.

The work includes basic data cleaning, summary statistics, charts, and signal screening with PRR and ROR.

### What I looked at

- The number of reports and the number of reports marked serious.
- Missing values and possible duplicate reports.
- The most frequently reported medicines and reactions.
- Serious reports and patient age groups.
- Drug–reaction pairs with at least three reports.
- PRR, ROR, the 95% confidence interval, and Yates' chi-square.
- Pairs with a higher share of serious reports.

### Tools

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook / Google Colab

### Files

- `Mahassira_Task_5_ADR_Data_Analysis.ipynb` – the analysis notebook.
- `adr_reports_jan2025_oct2026.csv` – the dataset used in the notebook.
- `Mahassira_task5_signal_results.csv` – drug–reaction signal calculations.
- `Mahassira_task5_high_risk_pairs.csv` – pairs flagged for a higher serious-report share.
- `Mahassira_task5_age_reaction_counts.csv` – reaction counts by age group.

### Run the notebook

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and select the notebook in this folder.
3. In the Colab Files panel, upload `adr_reports_jan2025_oct2026.csv`.
4. Check that the CSV is in the notebook's working folder.
5. Run the cells from top to bottom using **Runtime → Run all**.

The notebook expects the CSV filename to be exactly `adr_reports_jan2025_oct2026.csv`.

### Note about the data

This is a simulated practice dataset supplied for the Workora task. It is not real-world FDA FAERS data and must not be used to make medical or treatment decisions. A reporting signal does not prove that a medicine caused a reaction. The dataset also does not provide the number of people who took each medicine, so it cannot be used to calculate the real-world incidence of a reaction.

### Author

Mahassira
