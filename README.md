# Data Jobs Dashboard (Power BI)

![Data Jobs Dashboard Overview](images/dashboard1.jpeg)
![Data Analyst Drill-Through View](images/dashboard2.jpeg)

An interactive two-page **Power BI** report analyzing **479K** data job postings across **2024**. The dashboard combines a high-level market overview with interactive filtering, drill-through navigation, compensation benchmarks, hiring trends, job board breakdowns, and a dedicated **Data Analyst** view.

---

## Project Summary & Key Metrics

### Page 1: Executive Summary (`Data Jobs Dashboard`)
* **Global & Overall KPIs**
  * **Job Count:** **479K** total job postings
  * **Salary Rating:** **3 out of 5 stars** (3 filled stars, 2 unfilled stars)
  * **Median Yearly Salary:** **$113.25K** ($USD)
  * **Median Hourly Salary:** **$47.6** ($USD)
* **Interactive Controls & Navigation**
  * **Select Job Title Filter:** Dropdown filter currently set to **All**
  * **Drill Through To Job Title:** Navigation action button leading to the role-specific drill-through report page
  * **Home / Overview Icon:** Top-right navigation button
* **Monthly Hiring Trend (`WHAT IS TREND OF JOBS IN 2024?`)**
  * Tracks monthly job count from **Jan 2024** to **Nov 2024** with data labels shown across the timeline: **53K** (Jan 2024), **55K** (Feb 2024), **48K** (Mar 2024), **44K** (Apr 2024), **46K** (May 2024), **42K** (Jun 2024), **51K** (Jul 2024), **47K** (Aug 2024), **30K** (Sep 2024), **19K** (Oct 2024), **14K** (Nov 2024), and **31K** at the end of the line
* **Hourly vs. Yearly Salary Scatter (`HOURLY VS YEARLY SALARY OF DATA JOBS?`)**
  * Plots median hourly salary ($30 to $60+) against median yearly salary ($90K to $160K+) across key data roles: **Data Analyst**, **Business Analyst**, **Senior Data Analyst**, **Cloud Engineer**, **Data Scientist**, **Data Engineer**, **Senior Data Engineer**, **Senior Data Scientist**, and **Machine Learning Engineer**
* **Job Volume by Role (`Job Counts`)**
  * Horizontal bar chart comparing job posting volume across major roles:
    * **Data Engineer:** **129K**
    * **Data Analyst:** **113K**
    * **Data Scientist:** **98K**
    * **Senior Data Engineer:** **31K**
    * **Senior Data Scientist:** **22K**
    * **Senior Data Analyst:** **15K**
* **Detailed Role Comparison (`MATRIX TABLE`)**
  * Displays **Job Title**, **Job Count**, **Yearly Salary**, **Hourly Salary**, and **Job Trends** sparklines across roles:
    * **Business Analyst:** 28.58K jobs | $95K yearly | $43 hourly
    * **Cloud Engineer:** 6.84K jobs | $114K yearly | $50 hourly
    * **Data Analyst:** 112.87K jobs | $90K yearly | $33 hourly
    * **Data Engineer:** 128.99K jobs | $126K yearly | $59 hourly
    * **Data Scientist:** 97.66K jobs | $125K yearly | $43 hourly
    * **Machine Learning Engineer:** 12.86K jobs | $155K yearly | $61 hourly
    * **Senior Data Analyst:** 15.35K jobs | $107K yearly | $39 hourly
    * **Senior Data Engineer:** 30.61K jobs | $147K yearly | $59 hourly
    * **Total:** **478.90K** jobs | **$113K** yearly | **$48** hourly

---

### Page 2: Role Drill-Through (`Job Title Drill Through - Data Analyst`)
* **Navigation**
  * Back arrow button in the top-left corner to return to the main overview
* **Salary Range Gauges**
  * **Yearly Salary ($USD):** **$90K** median within a **$18K** to **$445K** gauge range
  * **Hourly Salary ($USD):** **$32.5** median within an **$8.0** to **$140.0** gauge range
* **Workplace, Degree & Benefits Donut Indicators**
  * **WFH %:** **True 10%** | **False 90%**
  * **No Degree Mention %:** **True 39%** | **False 61%**
  * **Health Insurance %:** **True 15%** | **False 85%**
* **Geographic & Job Board Insights**
  * **Where Are Jobs Globally?:** World map visual showing global job distribution with **False** and **True** legend markers
  * **What Platform Has Most Jobs?:** Ranked horizontal bar chart of job sources for Data Analyst roles, led by **via LinkedIn** (**30.2K**), **via BeBee** (**10.1K**), **via Indeed** (**8.2K**), **LinkedIn** (**5.2K**), **BeBee** (**3.8K**), **via ZipRecruiter** (**3.3K**), **via Jooble** (**2.4K**), **Indeed** (**1.6K**), **via GrabJobs** (**1.6K**), **ZipRecruiter** (**1.1K**), **via Recruit.net** (**1.1K**), and additional boards down to **0.5K**
* **Employment Type Breakdown (`WHAT ARE THE TYPES OF DATA JOBS?`)**
  * Treemap breakdown showing **Full-time** (**88%**), alongside **Internship** (**7%**), **Part-time** (**2%**), and **Temp work** (**2%**) (plus **Contractor** / **Part-time** labels in the legend)

---

## Key Insights & Takeaways
* **Highest Demand vs. Highest Pay:** **Data Engineer** (129K), **Data Analyst** (113K), and **Data Scientist** (98K) drive the largest volume of openings, whereas **Machine Learning Engineer** ($155K yearly / $61 hourly) and **Senior Data Engineer** ($147K yearly / $59 hourly) lead top-end compensation[cite: 1].
* **Seasonal Fluctuations:** Monthly postings in 2024 reached highs early in the year (55K in February and 51K in July) before dropping to 14K in November and rebounding to 31K[cite: 1].
* **Data Analyst Market Profile:** Analysts see a **$90K** median salary and **$32.5** median hourly rate, with **88%** of roles being full-time, **10%** offering WFH, **15%** noting health insurance, and **39%** not explicitly mentioning a degree requirement[cite: 2].
* **Source Concentration:** LinkedIn-related listings (**30.2K** via LinkedIn plus **5.2K** LinkedIn) account for the largest share of Data Analyst postings among tracked platforms[cite: 2].

---

## Repository Structure
```text
Data jobs powerbi/
├── images/
│   ├── dashboard1.jpeg
│   └── dashboard2.jpeg
├── README.md
└── *.pbix                  # Power BI report file