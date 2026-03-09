# ARTI308 – Lab 4: Data Quality Assessment & Preprocessing

## Dataset: Chocolate Sales

**Source:** Provided dataset (CSV format)  
**Rows:** 3,282 | **Columns:** 6  

---

## Lab Summary

This lab covers the full data preprocessing pipeline applied to the Chocolate Sales dataset before building any machine learning model.

---

## Steps Covered

| Step | Technique | Result |
|---|---|---|
| **Data Type Fix** | Convert `Date` → datetime, `Amount` → numeric | Columns ready for analysis |
| **Missing Values** | Detected 0 missing; demonstrated median imputation | Dataset complete |
| **Outliers** | IQR method detected 50 outliers in `Amount` | Removed or capped |
| **Normalization** | Min-Max scaling → [0,1] | Features on equal scale |
| **Standardization** | Z-Score (mean=0, std=1) | Centered distribution |
| **PCA** | 2 components explain ~100% variance | PC1≈50.7%, PC2≈49.3% |

---

## Assignment Tasks

- **Task 1:** Identified data quality issues (wrong types, 50 outliers)
- **Task 2:** Applied Median Imputation — chosen because `Amount` is right-skewed
- **Task 3:** Detected and removed outliers using IQR (3,282 → 3,232 rows)
- **Task 4:** Applied both Min-Max and Z-Score normalization with comparison plots
- **Task 5:** Applied PCA — both components needed as features are nearly uncorrelated (r ≈ -0.013)

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This summary file |
| `Chocolate_Sales.csv` | The dataset used |
| `4-_Data_Quality_Assessment___Preprocessing_Solved.ipynb` | Full solved notebook |
