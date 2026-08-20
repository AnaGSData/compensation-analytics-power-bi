# Compensation Analytics | Power BI Case Study

A Power BI case study designed to explore salary structure, internal pay positioning, pay equity, performance and reward alignment, market competitiveness, and salary review impact.

The project simulates a compensation analytics engagement using a synthetic employee-level dataset and focuses on transforming compensation data into clear business insights and decision-support tools.

---

## Project Overview

The objective of this project is to answer several key compensation questions:

- How are employees positioned within internal salary ranges?
- Are there specific employee populations with potential pay-positioning issues?
- Are there relevant pay differences across comparable employee groups?
- Is reward aligned with employee performance?
- How competitive is internal pay against external market benchmarks?
- What is the potential cost and impact of a salary review?
- How closely do proposed salary increases follow compensation guidelines?

The analysis covers:

- **1,500 employees**
- **6 locations**
- **5 job levels**
- Multiple departments and job families
- Salary bands and simulated external market benchmarks
- Performance ratings
- Variable compensation
- Salary review guidelines and proposed increases

> **Note:** All employee and market data used in this project are synthetic and were created exclusively for analytical and portfolio purposes.

---

## Dashboard Structure

The Power BI report contains six analytical sections.

### 1. Compensation Overview

Provides an executive view of the current compensation structure.

Key metrics include:

- Total Base Salary Cost
- Average Base Salary
- Average Variable Pay
- Average Compa-Ratio
- Employees Below Salary Range

The page also analyzes salary positioning, payroll distribution by department, and Compa-Ratio differences across departments and job levels.

---

### 2. Salary Structure & Positioning

Analyzes how employees are positioned within internal salary bands.

The analysis includes:

- Salary range positioning by job level
- Compa-Ratio distribution
- Out-of-range salary hotspots by department and job level

This allows specific employee populations with unusually high levels of out-of-range salaries to be identified rather than relying only on company-wide averages.

---

### 3. Internal Pay Equity Diagnostics

Provides a descriptive analysis of pay positioning across gender groups.

The analysis includes:

- Salary range positioning by gender
- Female–Male Median Pay Gap
- Female–Male Compa-Ratio Gap by department and job level

Cells are suppressed where either gender group contains fewer than five employees to avoid drawing conclusions from very small samples.

> This is a descriptive, unadjusted analysis and should not be interpreted as evidence of unexplained or discriminatory pay differences.

---

### 4. Performance & Reward Alignment

Explores whether compensation outcomes are aligned with employee performance.

The analysis includes:

- Performance vs. pay positioning at employee level
- High performers with low pay positioning
- Variable pay percentage by performance rating

A scatter plot is used to identify employees combining strong performance with relatively low internal salary positioning.

---

### 5. Market Competitiveness

Compares internal base salaries with simulated external market medians.

Key metrics include:

- Average Market Ratio
- Employees Below Market
- Employees More Than 10% Below Market

The analysis also compares market positioning across locations and job levels to identify areas with greater potential market exposure.

> External market medians are simulated for this case study. In a real compensation engagement, market benchmarks would typically be based on salary survey data following job matching and peer-group selection.

---

### 6. Salary Review Insights

Analyzes proposed salary increases and their financial impact.

Key metrics include:

- Total Salary Review Cost
- Payroll Uplift
- Guideline Alignment

The analysis evaluates how proposed increases vary according to:

- Performance rating
- Compa-Ratio
- Department

It also compares proposed increases with guideline-based recommendations to identify aligned and exceptional cases.

---

## Key Insights

Some of the main findings from the analysis include:

- The overall internal salary structure appears relatively stable, although specific department and job-level combinations show higher levels of out-of-range positioning.
- The average Compa-Ratio is **0.96**, indicating that employees are positioned slightly below the internal salary band midpoint on average.
- The aggregate Female–Male Median Pay Gap is relatively limited, but larger differences appear within some comparable employee populations.
- **13.1% of high performers** are flagged for relatively low pay positioning, representing a population that may deserve additional compensation review.
- The average Market Ratio is **0.96**, while **65.7% of employees are below the simulated market median**.
- **28.8% of employees are more than 10% below the simulated market median**, suggesting that external competitiveness may represent a more significant structural pressure point.
- The proposed salary review represents approximately **€1.85M in additional annual base salary cost**, equivalent to a **2.9% payroll uplift**.
- **60.3% of proposed salary increases are aligned with the defined salary review guidelines**.

---

## Business Interpretation

The analysis suggests that compensation actions should be targeted rather than applied uniformly across the workforce.

Potential priorities include:

1. Reviewing employee populations with the highest levels of out-of-range salary positioning.
2. Investigating high performers with relatively low internal pay positioning.
3. Validating external competitiveness using real market salary data.
4. Prioritizing populations where strong performance, low internal positioning, and market exposure overlap.
5. Reviewing salary guideline exceptions before final salary review approval.

---

## Key Metrics

### Compa-Ratio

Measures internal salary positioning relative to the midpoint of the employee's salary band.

**Compa-Ratio = Base Salary / Salary Band Midpoint**

A value of:

- **1.00** = salary at the band midpoint
- **Below 1.00** = salary below midpoint
- **Above 1.00** = salary above midpoint

For this analysis:

- Below Target: `< 0.90`
- Around Midpoint: `0.90 – 1.10`
- Above Target: `> 1.10`

---

### Market Ratio

Measures salary positioning against the simulated external market median.

**Market Ratio = Base Salary / Market Median**

A Market Ratio below 1.00 indicates that the employee's base salary is below the simulated market median.

---

### Salary Range Status

Employees are classified as:

- **Below Range** – Base Salary below Band Minimum
- **Within Range** – Base Salary between Band Minimum and Band Maximum
- **Above Range** – Base Salary above Band Maximum

---

### Guideline Alignment

Measures the percentage of employees whose proposed salary increase matches the guideline-based recommended increase.

Proposals are classified as:

- Aligned
- Above Guideline
- Below Guideline

---

## Technical Implementation

The project was developed in **Power BI Desktop**.

### Power Query

Power Query was used for:

- Data ingestion from CSV files
- Data type validation
- Decimal and regional-format handling
- Data quality checks
- Column standardization
- Supporting documentation queries

Particular attention was given to decimal values such as Compa-Ratio and salary increase percentages to ensure correct interpretation across regional settings.

---

### Data Model

The final semantic model uses a central compensation fact table supported by several analytical dimensions.

Key model components include:

- Fact Compensation
- Dim Salary Band
- Dim Job Level
- Dim Performance
- Dim Compa-Ratio
- Dim Range Status

Technical fields were hidden where appropriate and measures were organized into display folders to improve model usability.

---

### DAX

DAX was used to create:

- Compensation KPIs
- Compa-Ratio analysis
- Market positioning measures
- Pay equity measures
- High performer analysis
- Salary review cost calculations
- Guideline alignment measures
- Conditional logic for analytical classifications
- Display measures for consistent K / M formatting

Additional logic was also used to support small-sample suppression in the pay equity analysis and improve point visibility in the employee-level performance scatter plot.

---

### Report UX

The report includes:

- Home navigation page
- Methodology & Metric Definitions page
- Page navigation controls
- Methodology access from analytical pages
- Reset Filters bookmarks
- Consistent slicers across analytical pages
- Conditional formatting
- Interactive filtering
- Tooltips
- Standardized number formatting

---

## Data Files

The `/data` folder contains the synthetic datasets used in the project.

### `employees_compensation.csv`

Main employee-level compensation dataset.

Includes:

- Employee characteristics
- Base salary
- Variable compensation
- Salary bands
- Performance ratings
- Compa-Ratio
- Salary review proposals
- Compensation costs

### `salary_bands.csv`

Salary band information by location and job level.

Includes:

- Band minimum
- Band midpoint
- Band maximum
- Simulated market median
- Target variable percentage

### `salary_review_guidelines.csv`

Reference salary increase guidelines based on performance and Compa-Ratio positioning.

This dataset is retained as a reference source but is not loaded into the final Power BI semantic model.

### `data_dictionary.csv`

Field definitions and dataset documentation.

This file is retained for documentation purposes and is not loaded into the final Power BI semantic model.

---

## Tools & Skills Demonstrated

- Power BI
- Power Query
- DAX
- Data modeling
- Data quality validation
- HR Analytics
- Compensation Analytics
- Data visualization
- Business-oriented dashboard design
- Analytical storytelling
- Insight generation
- Decision-support reporting

---

## Limitations

This project is a simulated case study and should not be interpreted as a real compensation assessment.

Key limitations include:

- Synthetic employee data
- Simulated market salary benchmarks
- Descriptive rather than adjusted pay equity analysis
- No external salary survey data
- No employee retention, engagement, or critical-role data
- Market benchmarking based primarily on location and job level

In a real compensation engagement, additional analysis would typically include job matching, peer-group selection, salary survey benchmarks, role-specific market analysis, and further investigation of pay equity drivers.

---

## Repository Structure

```text
compensation-analytics-power-bi/
│
├── data/
│   ├── employees_compensation.csv
│   ├── salary_bands.csv
│   ├── salary_review_guidelines.csv
│   └── data_dictionary.csv
│
├── Compensation_Analytics_Case_Study.pbix
│
└── README.md
