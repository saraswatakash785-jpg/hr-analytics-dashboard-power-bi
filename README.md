# HR Analytics Dashboard (Power BI)

![Dashboard Preview](Dashboard_Preview.png)

An interactive one-page Power BI dashboard that analyses workforce structure, hiring trends and diversity across 22,214 employee records (hired between 2000 and 2020).

## Dataset

- **Source:** [Human Resources.csv on Figshare](https://figshare.com/articles/dataset/Human_Resources_csv/28780886) (published April 2025)
- **Records:** The source file has 22,438 rows, of which 224 are completely blank. The dashboard uses the remaining **22,214 employee records**.
- **Period:** Hire dates from January 2000 to December 2020.
- **Columns used:** id, name, birthdate, gender, race, department, job title, location (Headquarters or Remote), hire date, city and state.

## Data preparation (Power Query)

- Promoted the first row to headers and set the correct data types.
- Removed the `termdate` column: only 3,929 of 22,214 records have a termination date, and more than half of those fall after 2020, so it could not support a reliable attrition analysis.
- Removed blank rows (rows with no employee id): 22,438 source rows became 22,214 employee records.

## Dashboard

- **6 KPI cards:** Total Employees, Remote Workforce %, HQ Workforce %, Avg Employee Age, Hires 2019-2020, Avg Service
- **Year slicer** and cross-filtering between all charts
- **Employee Geographic Distribution** (map)
- **Year-wise Hiring and Cumulative Hires** (table) and **Annual Hiring Trends** (line)
- **Female Representation by Department**
- **Department-wise Workforce Distribution**
- **Average Age by Department (Top 5)**
- **Workforce Distribution by Race**
- **Gender Distribution**
- **Top 5 Job Titles by Employee Count**

## Questions answered

**Workforce overview**

1. How many employees are there in total?
2. What percentage work remotely, and what percentage at Headquarters?
3. What is the average age and average service duration?
4. How many employees joined in the latest two years of the data (2019-2020)?

**Recruitment and hiring trends**

5. How many employees were hired each year, and how has hiring changed?
6. What is the cumulative number of hires over time?

**Departments**

7. Which department has the most employees, and what share of the workforce is each department?
8. What is the average employee age in each department?
9. Which departments have the highest female representation?

**Demographics, job titles and location**

10. What are the gender and racial compositions of the workforce?
11. Which are the top five job titles by employee count?
12. How is the workforce distributed across cities and states, and between Remote and Headquarters?

## Key findings

- 24.75% of employees work remotely and 75.25% at Headquarters.
- Engineering is the largest department (30.1% of employees), followed by Accounting (15.0%).
- Female representation by department ranges from about 43% (Product Management) to about 48% (Human Resources).
- The workforce has 11,288 male employees, 10,321 female employees and 605 non-conforming.
- Research Assistant II is the most common job title (754 employees).
- Yearly hiring stayed between about 1,000 and 1,150 from 2001 to 2020 (2019-2020 together: 2,095 hires).

## Tools and techniques

- **Power BI:** report design, slicers, cross-filtering, tooltips
- **Power Query:** data cleaning and transformation
- **DAX:** measures such as Total Employees, Remote and HQ Workforce %, Female Representation %, Department Workforce %, Cumulative Hires and Employees Joined Last 2 Years
- **Calendar table** built from the hire dates for the year-wise analysis

## Notes and limitations

- The dataset ends in December 2020, so **age and years of service are calculated as of 31 December 2020**, not today's date.
- "Total Employees" counts all employee records in the file. The `termdate` column has many unrealistic dates (some after 2020), so it was removed and no attrition analysis was done.
- The dataset looks synthetic, so the findings show how the dashboard works and are not real-world HR trends.
- "Total Employees" counts all employee records in the file. The `termdate` column was removed (see Data preparation), so no attrition analysis was done.

## Files

- `README.md`: project overview
- `Dashboard_Preview.png`: screenshot of the dashboard
- `Human_Resource.pbix`: the Power BI report file (open it in Power BI Desktop)
- `Human Resources.xlsx`: the dataset used, downloaded from Figshare
 
## Author

**Akash Saraswat**, B.Com (Hons), University of Delhi (2026)
[LinkedIn](https://www.linkedin.com/in/akash-saraswat-085533273/) | [GitHub](https://github.com/saraswatakash785-jpg)
