# Technical Support & Service Quality Analysis

**Tools:** Microsoft Excel, Power BI, Power Query, DAX  
**Project Type:** Data Analytics | Business Intelligence | Service Operations Analytics

## Project Overview

This project focuses on analyzing IT support operations and service quality within a fictional retail store network.

The objective was to transform raw technical support ticket data into meaningful business insights, identify recurring operational issues, evaluate service performance, and highlight opportunities for improving support efficiency and service quality.

The analysis was conducted using a synthetic dataset containing **2,000 support tickets across 100 retail stores over a six-month period**.

The project was developed in two stages: exploratory data analysis and dashboard development in Excel, followed by data modeling, DAX calculations, and interactive reporting in Power BI.

## Business Objectives

The analysis aimed to answer the following business questions:

- Which technical issues generate the highest number of support tickets?
- Which devices and issue categories require the most support?
- How efficiently are support teams resolving incidents?
- Are support tickets being resolved within defined SLA targets?
- What are the First Contact Resolution (FCR) and ticket reopening rates?
- Which issue categories are more likely to generate recurring problems?
- Where are the main opportunities to improve service operations?

## Tools & Methodology

**1. Data Preparation & Quality Assessment — Excel and Power Query**

- Explored the dataset structure and assessed data completeness.
- Checked missing values, duplicate identifiers, data types, and date consistency.
- Validated SLA-related fields and resolution time values.
- Prepared the dataset for further analysis.

**2. Exploratory Data Analysis — Excel**

- Created PivotTables to analyze ticket volume by status, priority, issue category, device type, and support team.
- Analyzed average, median, and maximum resolution times.
- Evaluated SLA compliance and service quality metrics.
- Created an interactive Excel dashboard with KPIs, charts, and slicers.
- Identified key operational patterns and potential areas for improvement.

**3. Data Modeling & DAX — Power BI**

- Designed a star-schema data model with a central fact table and supporting dimension tables.
- Created a date dimension and established relationships between tables.
- Developed DAX measures for ticket volume, resolution time, SLA compliance, FCR, reopened tickets, and recurring issues.
- Built interactive dashboards with slicers for teams, priorities, issue categories, devices, and dates.

**4. Reporting & Business Insights — Power BI**

Developed three interactive report pages:

- **Service Overview** — overall ticket volume, service KPIs, SLA performance, and operational trends.
- **Resolution & Efficiency** — resolution time analysis across support teams, priorities, and issue categories.
- **SLA & Service Quality** — SLA compliance, First Contact Resolution, reopened tickets, and recurring issues.

## Key Findings

**Ticket Volume & Issue Distribution**

- 2,000 support tickets were analyzed, covering 100 retail stores.
- Hardware / Peripheral Devices represented the largest issue category, with 583 tickets (29.15%).
- The three largest issue categories accounted for approximately 59.4% of all tickets.

**SLA Performance**

- Overall SLA compliance among closed tickets was **83.82%**.
- 274 closed tickets breached their SLA targets.
- Hardware / Peripheral Devices had the lowest SLA compliance among issue categories (77.33%).
- Field Service had the lowest team-level SLA compliance (61.11%).

**Resolution Efficiency**

- Average resolution time was **18.19 hours**, compared with a median of 10.52 hours.
- Field Service had the highest average resolution time (34.72 hours).
- Hardware-related incidents also had the longest average resolution time among issue categories (21.12 hours).

**Service Quality**

- First Contact Resolution (FCR) rate was 25.69%.
- The ticket reopening rate was 4.55%.
- Server / Infrastructure and Data / Synchronization had the highest reopening rates among issue categories.
- Recurring issues represented 1.45% of all tickets.

## Business Recommendations

Based on the analysis, the following recommendations were identified:

1. **Prioritize hardware-related incidents** by reviewing diagnostic procedures and identifying opportunities to reduce resolution time and SLA breaches.
2. **Investigate Field Service performance** to identify potential operational bottlenecks and opportunities to improve resolution efficiency.
3. **Analyze recurring issues in infrastructure and data synchronization** to identify potential root causes and reduce repeated support work.
4. **Improve First Contact Resolution** through knowledge base development, troubleshooting standardization, and support team training.
5. **Strengthen service quality monitoring** by regularly tracking SLA compliance, reopened tickets, and recurring incidents.

## Data Limitations

The project uses synthetic data created for analytical and portfolio purposes. The findings demonstrate an analytical approach rather than actual business performance.

Several limitations should be considered:

- The number of tickets per device does not represent a device failure rate, as the total number of deployed devices is not available.
- The number of recurring issue tickets is relatively small, so related comparisons should be interpreted cautiously.
- All successful FCR records were assigned to Technical Support L1, which limits the reliability of team-level FCR comparisons.

## Project Outcome

The project demonstrates the end-to-end analytical process, from data quality assessment and exploratory analysis to data modeling, DAX measure development, interactive dashboard creation, and business recommendations.

It showcases practical skills in **Excel, Power BI, Power Query, DAX, data visualization, KPI development, and operational performance analysis**.

The final deliverable consists of an Excel analytical workbook and a three-page interactive Power BI report.