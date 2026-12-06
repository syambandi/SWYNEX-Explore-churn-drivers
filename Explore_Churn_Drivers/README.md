# Customer Churn Analysis
## Task 2: Explore Churn Drivers

### 1. Project Objective
The objective of this project is to explore customer churn patterns using customer tenure, support tickets, monthly charges, and contract type.

### 2. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### 3. Dataset Details
- Input file: `practice-data.csv`
- Records: 160
- Columns: 6
- Data dictionary: `data-dictionary.csv`

### 4. Project Steps
1. Loaded and inspected the customer dataset.
2. Checked missing values and duplicate records.
3. Examined data types and descriptive statistics.
4. Analysed churn categories based on tenure and support tickets.
5. Compared monthly charges and contract types.
6. Created and saved five visualisations.
7. Prepared an EDA summary.
8. Performed three validation tests.

### 5. Key Findings
- Category 1 had an average tenure of 25.69 months, compared with 31.62 months for Category 0.
- Category 1 had an average of 4.16 support tickets, compared with 3.68 for Category 0.
- Average monthly charges were 462.59 for Category 1 and 504.53 for Category 0.
- The highest Category 1 percentage by ticket count was 37.50% for customers with 6 tickets.
- Quarterly contracts had the highest Category 1 percentage at 21.82%.

### 6. Validation Results
Three validation tests were completed successfully:
- T01: Normal input — PASS
- T02: Missing or empty input — PASS
- T03: Constraint violation — PASS

The validation results are saved in `outputs/Validation_Results.csv`.

### 7. Output Files
- `outputs/EDA_Summary.csv`
- `outputs/Validation_Results.csv`
- `outputs/charts/Chart_1_Support_Tickets.png`
- `outputs/charts/Chart_2_Customer_Tenure.png`
- `outputs/charts/Chart_3_Monthly_Charges.png`
- `outputs/charts/Chart_4_Ticket_Percentage.png`
- `outputs/charts/Chart_5_Contract_Analysis.png`

### 8. Assumptions and Limitations
- The dataset is a fictional practice dataset.
- The data dictionary does not clearly define the meaning of churn values 0 and 1. Therefore, the analysis refers to them as Category 0 and Category 1.
- Only 8 distinct customer IDs appear across 160 records, with repeated IDs. Therefore, customer IDs were not treated as unique row identifiers.
- The analysis identifies patterns and associations; it does not establish cause and effect.
- No machine learning prediction model was developed because this task focuses on exploratory data analysis.

### 9. Conclusion
The analysis identified differences between the two churn categories in tenure, support tickets, monthly charges, and contract types. Five charts and an EDA summary were generated to communicate these findings.