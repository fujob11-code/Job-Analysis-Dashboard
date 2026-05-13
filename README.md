# 📊 Data Jobs Salary Dashboard
<img width="800" height="290" alt="dashboard_gif" src="https://github.com/user-attachments/assets/f8dfa1e7-aaa5-4ee9-926c-3d14746aff9a" />


An interactive data analytics project exploring salary trends, job demand, remote work opportunities, and skill requirements across data-related careers in the United States.

This project combines:

The following Excel skills were utilized for analysis:

- **📉 Charts**  
- **🧮 Formulas and Functions**
- **❎ Data Validation**

# Dashboard File
My final dashboard is in [salary_dashboard.xlsx](Salary_Dashboard_Project\salary_dashboard.xlsx).

# 🚀 Project Overview

The goal of this project is to analyze data job postings and uncover insights such as:

* 💰 Highest-paying countries for data jobs
* 🏠 Remote vs non-remote opportunities
* 📍 Geographic distribution of job postings
* 🛠️ Most in-demand skills
* 📊 Median salary comparisons across job types
* 📈 Trends in data analyst, data scientist, and related roles

---

# 📂 Dataset

The dataset contains job posting information including:

* Job title
* Company name
* Salary information
* Job location
* Work-from-home status
* Skills required
* Job type
* Posting platform


---


# 📊 Dashboard Features

## Salary Analysis
## 📊Data Related Job Salaries - Bar chart 

<img width="604" height="528" alt="job_title_gif" src="https://github.com/user-attachments/assets/12272574-585e-4d3f-ad13-c5ebcf096a71" />


* Median hourly salary
* Average yearly salary
* Salary comparison by role

## Geographic Insights
## 🗺️ Country Median Salaries - Map Chart

<img width="506" height="532" alt="country_chart_gif" src="https://github.com/user-attachments/assets/6e39c433-934b-4acf-adf7-6184c595c776" />


* World job distribution map
* Country-level opportunity analysis
* Remote job concentration

# 🧮 Formulas and Functions  
## 💰 Median Salary by Job Titles  
```dax
=MEDIAN(
IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
    )
)
```

- **🔍 Multi-Criteria Filtering:** Filters data by job title, country, and schedule type while ignoring empty salary values. 
- **📊 Array Formula:** Uses the MEDIAN() function combined with nested IF() logic to evaluate arrays dynamically.
- **🎯 Tailored Insights:** Delivers targeted salary metrics for specific roles, locations, and employment types.
- **🔢 Formula Purpose:** Powers the table below by calculating the median salary according to the selected job title, country, and schedule category.

## 🍽️ Background Table

<img width="342" height="275" alt="bg_table" src="https://github.com/user-attachments/assets/9862e872-d240-4940-9532-ea032cb5dae0" />


## 📉 Dashboard Implementation

<img width="608" height="519" alt="job_title_shot" src="https://github.com/user-attachments/assets/2b1c22a1-8b42-43d7-a412-ed2ef67e314d" />


## Job Schedule Type Count

```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```
- **🔍 Dynamic Filtering:** Uses the FILTER() function to remove entries containing “and” or commas while excluding zero values.
- **🔢 Formula Functionality:** Generates the table below by creating a clean list of unique job schedule types.

## 📉 Dashboard Implementation:

<img width="621" height="536" alt="job_type_shot" src="https://github.com/user-attachments/assets/35ccaddd-76d2-4131-99f7-15d2b40f3025" />



# ❎ Data Validation
- **🔍 Filtered List**
- **🔒 Enhanced Data Validation:** Implementing the filtered list as a data validation rule under the Job Title, Country, and Type option in the Data tab ensures:
- 🎯 User input is restricted to predefined, validated schedule types
- 🚫 Incorrect or inconsistent entries are prevented
- 👥 Overall usability of the dashboard is enhanced

<img width="402" height="212" alt="data_validation_gif" src="https://github.com/user-attachments/assets/1121eaec-a246-436e-9b81-3070a6019033" />





# 🧠 Key Insights

* 📍 United Stated had the highest number of job postings.
* 💻 Remote roles showed strong demand in data-related careers.
* 🛠️ SQL, Python, and cloud technologies appeared frequently across high-paying jobs.
* 📈 Specialized roles generally offered higher median salaries.

---

# 🤝 Connect With Me

If you enjoyed this project or have suggestions, feel free to connect or reach out.

⭐ Don’t forget to star the repository if you found it useful!
