# Healthcare-Operation-Analytics
---

## A Power BI project analyzing hospital services, patient admissions, staff schedules, and workforce performance. The project features an interactive dashboard, dataset, and actionable KPIs to support data-driven hospital operations.

---
## 🏥 Overview

This project leverages hospital operational data to uncover insights on patient admissions, service performance, staff availability, and overall efficiency. By transforming raw data into interactive Power BI dashboards, it empowers healthcare administrators to make informed decisions, optimize workforce management, and improve service delivery.

---

## ❗ Problem Statement

-Hospitals face challenges such as:

-Identifying high-demand services and potential capacity constraints

-Tracking patient admissions vs refusals to manage service strain

-Monitoring staff attendance, workload, and productivity

-Maintaining quality care and patient satisfaction under operational pressures

-Without clear metrics, decisions are often reactive, leading to inefficiencies and potential patient care issues.

---

## 🎯 Objectives

-Analyze patient admissions, refusals, and service demand across weeks and departments

-Monitor staff availability, attendance, and productivity for operational planning

-Identify high-performing services and operational bottlenecks

-Build an interactive Power BI dashboard to deliver actionable insights

---
## 📌 Focus Areas

-Patient Admissions & Demand: Weekly admissions, refusals, and trends

-Service Performance: Admission and refusal rates, satisfaction trends

-Workforce Management: Attendance, absenteeism, and productivity metrics

-Operational Efficiency: Bed utilization, patient-per-staff ratio, high-stress services

-Quality & Satisfaction: Patient satisfaction trends linked to staff performance

---

## 🌐 Data Sources

| Dataset               | Columns                                                                 | Description                                                                 |
|-----------------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| services_weekly.csv   | Service, Week, Patients_Requested, Patients_Admitted, Patients_Refused, Beds_Available, Satisfaction_Score | Weekly summary of service demand, admissions, refusals, capacity, and patient satisfaction |
| staff.csv             | Staff_ID, Name, Role, Department, Employment_Status                     | Staff demographic and role information                                      |
| staff_schedule.csv    | Staff_ID, Date, Scheduled, Present                                      | Daily staff schedule and attendance tracking                                |
| patients.csv          | Patient_ID, Age, Gender, Service_Received, Admission_Date, Discharge_Date, Satisfaction_Score | Patient-level data for service usage and satisfaction tracking              |


---
## 🛠 Tools Used

Power BI: Data modeling, visualization, and dashboards

Excel / CSV: Data preprocessing and storage

DAX: Custom calculations and KPIs

## 🔧 Methodology

-Data Cleaning: Standardized categories, handled missing values, verified patient records

-Data Transformation: Created calculated columns and measures: Admission Rate, Refusal Rate, Bed Utilization, Patients per Staff, etc.

-Data Modeling: Established relationships between services, staff, and patients for multi-dimensional analysis

-Visualization: Built interactive dashboards highlighting service performance, workforce metrics, and operational efficiency

-Insight Extraction: Identified bottlenecks, high-demand services, staffing gaps, and quality improvement opportunities

---
## 📊 Key KPIs & Insights

Patient & Service Metrics

Admission Rate = Patients Admitted ÷ Patients Requested

Refusal Rate = Patients Refused ÷ Patients Requested

Bed Utilization = Patients Admitted ÷ Beds Available

High-Demand Services: Services with consistently high admission requests

Workforce Metrics

Staff Attendance Rate = Staff Present ÷ Staff Scheduled

Absenteeism Rate = 1 – Attendance Rate

Patients per Staff = Patients Admitted ÷ Staff Present

Role Efficiency: Admissions handled per doctor/nurse

Service Quality & Satisfaction

Average Patient Satisfaction per Service

Satisfaction Trends over Weeks

High-Stress Services: Low satisfaction combined with high refusal rates

Operational Risk Indicators

ICU Utilization Rate = ICU Admissions ÷ ICU Beds

Emergency Service Surge = Week-over-week increase in patient requests

Bottleneck Services: High demand, high refusal, low staff coverage

---
## 🔎 Example Insights

Peak weeks lead to higher refusal rates in certain services

Staff absenteeism correlates with reduced patient throughput in specialized services

Higher patient satisfaction occurs in departments with optimal staff coverage

ICU and Emergency require dynamic staffing to manage sudden surges

---

## 🖼 Dashboard Features

Overview cards: Admissions, refusals, bed utilization, satisfaction

Line charts: Weekly trends in admissions and refusals

Bar charts: Service-level performance comparisons

Heatmaps: Staff attendance and workload per department

Interactive slicers: Filter by week, service, department, and staff role

---


<img width="1223" height="675" alt="Screenshot (386)" src="https://github.com/user-attachments/assets/8db1f822-07a6-4967-aa27-5be3b0b96aa3" />

<img width="1253" height="688" alt="Screenshot (387)" src="https://github.com/user-attachments/assets/bea1bed8-143f-4331-a763-94634510c0d6" />


## 🚀 Conclusion

This project demonstrates how Power BI can transform hospital operations data into actionable insights, enabling administrators to:

Optimize bed and staff allocation

Identify service bottlenecks and high-demand areas

Improve patient satisfaction through better staff deployment

Make proactive, data-driven operational decisions
