# Hospital Emergency Department Analytics Dashboard

## 📌 Project Overview

The **Hospital Emergency Department Analytics Dashboard** is an end-to-end Power BI solution designed to monitor Emergency Department (ED) operations, patient flow, service efficiency, and patient demographics. The dashboard provides healthcare administrators, hospital management teams, and operational analysts with a centralized view of emergency room performance through interactive visual analytics.

The project analyzes patient admissions, wait times, satisfaction scores, referral patterns, demographic distributions, and hourly patient volumes to uncover actionable insights that improve operational efficiency, resource allocation, and patient care outcomes.

---

# 🎯 Business Problem

Emergency Departments operate in fast-paced environments where patient demand, service quality, and resource utilization must be carefully balanced.

Hospitals face several operational challenges, including:

* Reducing patient wait times
* Managing patient inflow efficiently
* Monitoring admission rates
* Improving patient satisfaction
* Identifying peak demand periods
* Optimizing staffing schedules
* Understanding patient demographics
* Tracking departmental referrals
* Improving resource allocation

This dashboard transforms emergency room data into actionable insights that support data-driven healthcare management and operational decision-making.

---

# 📊 Emergency Department Performance KPIs

| KPI                             | Value                     |
| ------------------------------- | ------------------------- |
| Total Patients                  | 9,216                     |
| Average Wait Time               | 35.3 Minutes              |
| Patient Satisfaction Score      | 4.99 / 10                 |
| Patients Referred               | 3,816                     |
| Admitted Patients               | 4,612                     |
| Non-Admitted Patients           | 4,604                     |
| Patients Seen Within 30 Minutes | 59.3%                     |
| Analysis Period                 | April 2023 – October 2024 |

---

# 🔷 1. Monthly Emergency Department View

The Monthly Dashboard provides a detailed view of Emergency Room performance for a selected month.

### Key Metrics

* Total Patients
* Average Wait Time
* Patient Satisfaction Score
* Patients Referred

### Analysis Performed

#### Patient Admission Status

Tracks:

* Admitted Patients
* Non-Admitted Patients
* Admission Percentage

#### Service Performance

Measures:

* Percentage of Patients Seen Within 30 Minutes
* Target Achievement Rate
* Service Efficiency

#### Demographic Analysis

Patient segmentation by:

* Age Group
* Gender
* Race

#### Referral Analysis

Department referrals include:

* General Practice
* Orthopedics
* Cardiology
* Neurology
* Physiotherapy
* Gastroenterology
* Renal

#### Patient Volume Analysis

Analyzes:

* Daily Patient Trends
* Hourly Patient Distribution
* Peak Demand Periods

### Business Value

* Supports daily operational monitoring
* Identifies service bottlenecks
* Improves staffing decisions
* Enhances patient experience management

---

# 🔷 2. Consolidated Emergency Department View

The Consolidated Dashboard provides an organization-wide view of Emergency Department performance across the selected reporting period.

### Business Questions Answered

* How many patients visited the Emergency Department?
* What is the average wait time?
* What percentage of patients are seen within target time?
* Which demographics account for the highest patient volumes?
* Which departments receive the highest referrals?
* When do peak patient demand periods occur?

### Operational KPIs

* Total Patients: 9,216
* Average Wait Time: 35.3 Minutes
* Patient Satisfaction Score: 4.99
* Patients Referred: 3,816

### Admission Analysis

* Admitted Patients: 4,612
* Not Admitted Patients: 4,604

### Demographic Analysis

Patient segmentation by:

* Age Groups
* Gender
* Race

### Referral Analysis

Department-wise referral volume tracking.

### Demand Analysis

Tracks:

* Patients by Day of Week
* Patients by Hour
* High-Traffic Time Windows

### Business Value

* Enables executive-level monitoring
* Improves capacity planning
* Supports strategic healthcare decisions
* Enhances Emergency Department efficiency

---

# 🔷 3. Patient Details Analysis

The Patient Details Dashboard provides granular patient-level information for operational review and analysis.

### Available Patient Information

* Patient ID
* Patient Name
* Gender
* Age
* Admission Date
* Race
* Wait Time
* Department Referral
* Admission Status

### Business Use Cases

* Patient tracking
* Operational audits
* Service quality reviews
* Data validation
* Case-level analysis

### Business Value

* Provides complete patient visibility
* Supports operational investigations
* Enables detailed healthcare analytics

---

# 🔷 4. Key Takeaways & Descriptive Analysis

## Analysis Period

**April 2023 – October 2024 (19 Months)**

The Emergency Department dataset contains information for **9,216 unique patient visits**, providing insights into patient flow, service efficiency, demographic trends, and operational performance.

---

## Patient Wait Time & Satisfaction

### Key Findings

* Average Wait Time: **35.3 Minutes**
* Average Patient Satisfaction Score: **4.99 / 10**

### Insights

The average wait time indicates opportunities to improve patient throughput and reduce delays within the Emergency Department.

Patient satisfaction levels are moderate, suggesting potential improvements in service delivery, communication, and overall patient experience.

### Business Value

* Supports patient experience initiatives
* Identifies operational improvement opportunities
* Helps monitor service quality performance

---

## Departmental Referrals

### Referral Distribution

| Department       | Patients |
| ---------------- | -------- |
| None             | 5,400    |
| General Practice | 1,840    |
| Orthopedics      | 995      |
| Physiotherapy    | 276      |
| Cardiology       | 248      |
| Neurology        | 193      |
| Gastroenterology | 178      |
| Renal            | 86       |

### Insights

* Most patients did not require specialist referrals.
* General Practice received the highest referral volume.
* Orthopedics was the second most common referral destination.
* Specialized departments handled a smaller but important share of cases.

### Business Value

* Supports specialist resource planning
* Improves referral management
* Identifies service demand across departments

---

## Peak Busy Periods

### Busiest Days

| Day      | Patients |
| -------- | -------- |
| Saturday | 1,377    |
| Thursday | 1,332    |
| Sunday   | 1,318    |

### Peak Demand Hours

Highest patient volumes occurred during:

* 11:00 AM
* 01:00 PM
* 07:00 PM
* 11:00 PM

### Insights

Patient arrivals are concentrated during specific periods, creating predictable demand spikes.

### Business Value

* Supports workforce scheduling
* Improves staffing optimization
* Reduces patient wait times during peak hours

---

## Patient Demographics

### Age Group Distribution

| Age Group | Patients |
| --------- | -------- |
| 0–9       | 1,056    |
| 10–19     | 1,179    |
| 20–29     | 1,188    |
| 30–39     | 1,200    |
| 40–49     | 1,135    |
| 50–59     | 1,151    |
| 60–69     | 1,154    |
| 70–79     | 1,153    |

### Insights

* Adults aged **30–39 years** represented the largest patient group.
* Young adults aged **20–29 years** closely followed.
* Patient volumes remain relatively balanced across age groups.

### Business Value

* Supports demographic-based healthcare planning
* Helps forecast service demand
* Enables targeted patient care strategies

---

## Race Distribution

### Patient Breakdown

| Race                            | Patients |
| ------------------------------- | -------- |
| White                           | 2,571    |
| African American                | 1,951    |
| Two or More Races               | 1,557    |
| Asian                           | 1,060    |
| Declined to Identify            | 1,030    |
| Pacific Islander                | 549      |
| Native American / Alaska Native | 498      |

### Insights

* White patients represented the largest racial group.
* African American and Multiracial populations accounted for a significant share of visits.
* A notable number of patients declined to identify their race.

### Business Value

* Supports diversity and inclusion initiatives
* Enables population health analysis
* Assists healthcare equity assessments

---

## Admission Patterns

### Patient Outcomes

| Status       | Patients |
| ------------ | -------- |
| Admitted     | 4,612    |
| Not Admitted | 4,604    |

### Insights

Admissions and non-admissions are almost evenly distributed, indicating a balanced mix of patients requiring hospitalization and outpatient treatment.

### Business Value

* Supports bed capacity planning
* Improves patient flow management
* Helps forecast inpatient demand

---

## Executive Summary

The Emergency Department handled more than **9,200 patient visits** during the reporting period.

Key findings include:

* High patient volumes throughout the analysis period.
* Average wait times of approximately 35 minutes.
* Moderate patient satisfaction levels.
* General Practice and Orthopedics as the primary referral destinations.
* Significant demand during peak days and hours.
* A diverse patient population across age and racial groups.
* Nearly equal proportions of admitted and non-admitted patients.

These insights provide actionable recommendations for improving staffing strategies, resource allocation, patient flow management, and overall quality of care.

---

# 📈 Key Business Insights

## Operational Insights

* Emergency Departments experienced consistently high patient volumes.
* Peak demand periods can be predicted and managed through staffing optimization.
* Service efficiency remains an important improvement area.

## Patient Experience Insights

* Average satisfaction scores indicate opportunities for enhancing patient care.
* Wait time reduction initiatives could positively impact patient experiences.

## Demographic Insights

* Adults aged 20–39 account for a substantial proportion of visits.
* The patient population reflects diverse racial demographics.

## Referral Insights

* General Practice and Orthopedics receive the largest referral volumes.
* Referral trends can support specialist workforce planning.

## Capacity Planning Insights

* Admission and discharge rates remain balanced.
* Demand forecasting can improve resource utilization and reduce operational strain.

---

# 🛠️ Technical Implementation

## Data Modeling

A star schema data model was implemented to optimize analytical performance.

### Fact Table

* Fact Emergency Visits

### Dimension Tables

* Dim Patient
* Dim Date
* Dim Age Group
* Dim Gender
* Dim Race
* Dim Referral Department
* Dim Admission Status

---

## Power Query Transformations

The ETL process included:

* Data Cleaning
* Missing Value Handling
* Data Type Conversion
* Data Validation
* Relationship Creation
* Data Standardization
* Derived Column Generation

---

## DAX Measures

### Operational KPIs

* Total Patients
* Average Wait Time
* Patient Satisfaction Score
* Patients Referred
* Admitted Patients
* Non-Admitted Patients

### Performance Measures

* Patients Seen Within 30 Minutes
* Admission Rate
* Referral Rate
* Daily Patient Volume
* Hourly Patient Volume

### Demographic Measures

* Patients by Age Group
* Patients by Gender
* Patients by Race

---

# 🎨 Dashboard Features

## Interactive Navigation

* Monthly View
* Consolidated View
* Patient Details
* Key Takeaways

## Dynamic Filters

* Month & Year Selection
* Date Range Selection

## User Experience

* KPI Cards
* Interactive Visualizations
* Drill-Down Analysis
* Cross Filtering
* Responsive Dashboard Design
* Detailed Patient Records Table

---

# 🧰 Tools & Technologies

| Tool             | Purpose                |
| ---------------- | ---------------------- |
| Power BI Desktop | Dashboard Development  |
| Power Query      | Data Transformation    |
| DAX              | KPI & Measure Creation |
| Excel / CSV      | Data Source            |
| Data Modeling    | Star Schema Design     |

---

# 📷 Dashboard Screenshots

### Monthly View

<img width="1207" height="725" alt="image" src="https://github.com/user-attachments/assets/baff2825-99f6-4d13-94ab-bce966bc176c" />

### Consolidated View

<img width="1215" height="728" alt="image" src="https://github.com/user-attachments/assets/5f9dc67c-1310-4eb0-97cf-1d1e35c5c3f5" />

### Patient Details View

<img width="1208" height="733" alt="image" src="https://github.com/user-attachments/assets/15599f82-4f73-4f86-8c75-cdbb4464e13b" />

### Key Takeaways View

<img width="1218" height="742" alt="image" src="https://github.com/user-attachments/assets/dec8daf3-cf7e-4e1b-91e0-01a1aafb4913" />


---

# 📂 Project Structure

```text
Hospital-Emergency-Department-Analytics/
│
├── Dataset/
│   └── hospital_emergency_data.csv
│
├── Dashboard/
│   └── Hospital_Emergency_Department_Analytics.pbix
│
├── Images/
│   ├── monthly-view.png
│   ├── consolidated-view.png
│   ├── patient-details.png
│   └── key-takeaways.png
│
└── README.md
```

---

# 📌 Conclusion

The Hospital Emergency Department Analytics Dashboard provides a comprehensive healthcare intelligence platform that enables hospital administrators, healthcare managers, and operational teams to monitor patient flow, evaluate service performance, analyze demographic trends, optimize staffing decisions, and improve patient outcomes through data-driven decision-making.

---

# ⭐ Project Summary

An interactive Power BI dashboard that analyzes Emergency Department operations, patient admissions, wait times, satisfaction scores, referral patterns, demographic distributions, and service efficiency metrics to support smarter healthcare management and improved patient care.
