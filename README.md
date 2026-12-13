# Data Professional Survey Breakdown — Power BI Dashboard

![Dashboard Preview](dashboard.png)

## Project Overview
An interactive Power BI dashboard analyzing responses from **630 data professionals** across global markets. The report explores compensation benchmarks by job title, preferred programming languages, career entry difficulty, respondent demographics, and overall job satisfaction.

## Key Insights
* **Compensation by Role:** **Data Scientists** lead all surveyed roles with an average salary of **$93.78K**, followed by **Data Engineers** (**$65.09K**), **Data Architects** (**$63.67K**), and **Data Analysts** (**$55.29K**).
* **Programming Language Dominance:** **Python** is the overwhelming favorite programming language across nearly every job title, followed at a distance by **R** and **Other** languages.
* **Work-Life Balance vs. Salary Satisfaction:** Respondents reported noticeably higher satisfaction with their **work-life balance (5.74 / 10)** than with their **salary (4.27 / 10)**.
* **Breaking Into the Field:** Nearly half of respondents (**42.7%**) described breaking into the data industry as **Neither** easy nor difficult, while **24.76%** found it **Easy** and **21.27%** found it **Difficult**.
* **Respondent Demographics:** Survey participants had an average age of **29.87 years**, with the largest share based in the **United States**, followed by **India**, the **United Kingdom**, and **Canada**.

## Data Preparation & Modeling (Power Query)
* **Salary Normalization:** Parsed and standardized raw salary ranges into numeric average salary values (in USD thousands) to enable cross-role comparisons.
* **Categorical Grouping & Cleanup:** Standardized free-text job titles, programming languages, and country entries into clean categories (`Other` for low-frequency responses) and shortened `"Neither easy nor difficult"` to `"Neither"` for cleaner visual legibility.
* **Data Quality Filtering:** Removed irrelevant survey metadata columns (`Browser`, `OS`, `City`, `Referrer`) to keep the data model lightweight.

## Tools & Features Used
* **Power BI Desktop** (Power Query Editor, Cards, Gauges, Treemap, Clustered Bar Chart, Stacked Column Chart, Donut Chart)
* **Microsoft Excel / CSV** (Source survey dataset)

## Repository Structure
```text
├── data/
│   └── Data_Professional_Survey.xlsx   # Raw survey dataset
├── dashboard.png                       # High-resolution report preview
├── Data_Professional_Survey.pbix       # Interactive Power BI report file
└── README.md                           # Project documentation