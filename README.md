# Data Job Market Analysis in Excel

An end-to-end Excel project analyzing a full year of data-related job postings (salary, skills, location, and hiring trends) using **Power Query, Power Pivot, DAX, PivotTables, and advanced formulas**.

## Project Objective

This project addresses the following questions for aspiring data professionals:

- Which data roles offer the highest salaries, and how do yearly and hourly pay compare?
- How does hiring demand change from month to month?
- Which skills are most in demand, and does a higher number of required skills lead to a higher salary?
- What are the lowest, highest, and median salaries in the market, and where do they occur?
- How many postings are remote?

## Dataset

| Item | Detail |
|---|---|
| Period | January to December [2023] |
| Size | Approximately 32,700 job postings after combining all months |
| Currency | USD |
| Raw files | 12 monthly files |

**Tables**

- **job_data_monthly**: job title, job ID, short job title, location, job platform (job via), schedule type, job location, posted date, month, degree mentioned, health insurance, country, salary rate, average salary, and company name.
- **job_data_skills**: job ID, short job title, and job skill.

> Note: salary statistics are based only on postings that include salary information ([add number] of the approximately 32,700 rows).

## Methodology

1. **ETL with Power Query:** combined twelve monthly files into a single `job_data_monthly` table and cleaned the data (data types, missing values, formatting).
2. **Feature engineering:** created additional columns to support the analysis.
3. **Data modeling with Power Pivot:** related `job_data_monthly` and `job_data_skills` through **Job ID**.
4. **Analysis:** used formulas, DAX measures, PivotTables, and PivotCharts.
5. **Reporting:** built KPI cards, charts, and slicers for interactive exploration.

## Key Findings

### 1. Salary extremes (XLOOKUP)

| Metric | Salary (USD) | Country | Job Title |
|---|---|---|---|
| Minimum | 15,000 | Brazil | Data Engineer |
| Maximum | 960,000 | USA | Data Scientist |
| Median | 115,000 | USA | Data Scientist |

- XLOOKUP was used to retrieve the country and job title associated with each value.
- **5,960** postings are remote.

### 2. Salary benchmarking by job title (AVERAGEIF and IFS)

- Built a summary table of average salary per job title (Business Analyst, Data Analyst, Data Scientist, and others).
- Classified each title into **Low, Medium, High, or Premium** salary bands using quartile thresholds and nested IFS.
- [Add finding: which titles fall into the Premium and Low bands.]

![Data Model](screenshots/Excel_1.png)

### 3. Monthly hiring trend

- Postings begin the year at a moderate level, decline slightly until May, rise sharply in June and July, and **peak in August**.
- Demand then declines gradually, with **November the quietest month**.

![Monthly Hiring Trend](screenshots/Excel_Months.png)

### 4. Yearly versus hourly salary (Power Pivot)

- Compared average yearly salary with hourly salary converted to a yearly basis, for every job title.
- A KPI card shows that yearly-rate salaries exceed hourly-rate salaries (annualized) by approximately **USD 24,000**.

![Monthly Hiring Trend](screenshots/Excel_YH.png)

### 5. Skills versus salary (DAX)

- Created DAX measures comparing each job title's median salary with the number of skills required.
- Overall, **salary tends to increase as the number of required skills increases**.
- **Exception:** Data Scientist and Senior Data Scientist roles command higher salaries with fewer required skills (about 5 on average), whereas Data Engineer roles require about 7 to 8 skills on average.

![Skills versus salary (DAX)](screenshots/Excel_SJR.png)

### 6. Top skills

- Ranked skills by number of postings, with slicers for job title and country.
- The leading skills change considerably by role and country, but **SQL, Python, and Excel consistently appear in the top 10**.

![Top skills](screenshots/Excel_skill_count.png)

## Workbook Structure

| Sheet | Contents |
|---|---|
| `job_data_monthly` | Combined and cleaned monthly job postings |
| `job_data_skills` | Job-to-skill mapping |
| `job_count_monthly` | Monthly postings PivotTable and PivotChart |
| `yearly_vs_hourly` | Yearly versus hourly salary comparison and KPI cards |
| `skills_per_job` | Top skills PivotTable, slicers, skill-to-job ratio, and PivotChart |

## Skills Demonstrated

`Power Query (ETL)` · `Power Pivot` · `Data Modeling` · `DAX Measures` · `PivotTables and PivotCharts` · `Slicers` · `KPI Cards` · `XLOOKUP` · `AVERAGEIF` · `COUNTIF` · `IFS` · `Quartile and Median Analysis` · `Data Cleaning` · `Dashboard Design`

## Repository Structure

```
├── README.md
├── Job_Market_Analysis.xlsx
├── data/
└── screenshots/
    ├── Excel_1.png
    ├── Excel_Months.png
    ├── Excel_YH.png
    ├── Excel_SJR.png
    └── Excel_skill_count.png
```

## Usage

1. Download `Job_Market_Analysis.xlsx`.
2. Open it in **Excel 2021 or Microsoft 365**, since Power Pivot and dynamic arrays require a recent version.
3. Use the slicers to filter by job title and country.
4. To refresh the data, select **Data > Refresh All**. Power Query may need to be re-pointed to the local data folder.

## Acknowledgments

Dataset provided by [Luke Barousse].

## Author

**Samrile**
GitHub: [github.com/Samrile](https://github.com/Samrile)

LinkedIn: [(https://www.linkedin.com/in/sam-khair/)]
