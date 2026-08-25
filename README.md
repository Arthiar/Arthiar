<div align="center">

# Hi, I'm Arthi 👋

### Data Engineering · Azure Databricks · PySpark · Privacy-Aware Analytics

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthisree%20Rajamanickam-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arthisree-saraswathi-rajamanickam-b38678191/)
[![Email](https://img.shields.io/badge/Email-arthisararaj%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:arthisararaj@gmail.com)

</div>

---

## 👩‍💻 About Me

I'm finishing my **M.Sc. in Digital Transformation at FH Dortmund**, with expected graduation in September 2026. Alongside my studies, I work as a **Werkstudentin at Bosch Digital**, building PySpark data pipelines on Azure Databricks using Medallion architecture, Delta Lake, and Unity Catalog.

My Master's thesis focuses on **privacy-aware learning analytics**, combining Python-based data processing, pseudonymization, cross-source analysis, and reporting while keeping personally identifiable student data out of analysis outputs.

Most of my production work is on internal Bosch systems and isn't public. I'm currently looking for **junior data engineering opportunities in Germany**.

---

## 🧰 Tech Stack

### Data Engineering & Cloud

![Azure Databricks](https://img.shields.io/badge/Azure%20Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8?style=for-the-badge)
![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-6C5CE7?style=for-the-badge)
![Lakeflow Jobs](https://img.shields.io/badge/Lakeflow%20Jobs-1B3139?style=for-the-badge)
![Auto Loader](https://img.shields.io/badge/Auto%20Loader-FF3621?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Testing, CI/CD & Dev Tools

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Databricks Asset Bundles](https://img.shields.io/badge/Databricks%20Asset%20Bundles-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Analytics & Development

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Databricks SQL](https://img.shields.io/badge/Databricks%20SQL-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F28E2B?style=for-the-badge)
![REST APIs](https://img.shields.io/badge/REST%20APIs-009688?style=for-the-badge)

---

## 🔐📌 Featured Projects

### [Smart Factory Data Platform on Azure Databricks](https://github.com/Arthiar/databricks-smart-factory-data-platform)
Production-grade, end-to-end lakehouse portfolio project. Ingests AdventureWorks manufacturing and sales data through Auto Loader into 17 Bronze tables and 17 Silver transformations, then a Gold star schema (5 dimensions, 4 facts, 5 KPI tables) with SCD Type 2 history. Orchestrated by a Lakeflow Job with file-arrival triggers, validated by a Pytest data-quality suite, monitored through a Delta audit table, and deployed via a Databricks Asset Bundle with GitHub Actions CI/CD. Ships a five-page Databricks SQL dashboard.
**Built with:** PySpark · Delta Lake · Unity Catalog · Lakeflow Jobs · Auto Loader · Pytest · Databricks SQL · GitHub Actions

### [Azure Databricks Formula 1 Lakehouse](https://github.com/Arthiar/Azure_Databricks_Formula1)
End-to-end lakehouse on Azure Databricks. Raw CSVs from Azure Data Lake move through Bronze, Silver and Gold into a star schema of dimension and fact tables. The full pipeline runs as an orchestrated Databricks job with 17 tasks and defined task dependencies.
**Built with:** PySpark · Delta Lake · Unity Catalog · ADLS Gen2 · Databricks SQL

<details>
<summary><strong>More projects</strong></summary>

### [Gizmobox Data Pipeline](https://github.com/Arthiar/gizmobox)
Medallion-architecture pipeline for a fictional e-commerce dataset (customers, orders, addresses, payments, refunds, memberships). Covers Unity Catalog setup, cloud storage access, Spark UDFs and higher-order functions, and Bronze → Silver → Gold ETL with Spark SQL.
**Built with:** PySpark · Delta Lake · Unity Catalog · Spark SQL

### [German Energy Transition Incremental Lakehouse](https://github.com/Arthiar/German_Energy_Transition_Incremental_Lakehouse_Project)
Incremental pipeline for German electricity data. Hourly CSV files are processed month by month, so a failed run can be restarted without reprocessing everything. Produces three gold tables: daily load actual vs forecast, daily solar and wind generation, and renewable share.
**Built with:** PySpark · Delta Lake · Unity Catalog · Databricks

### [Data Mining with GDPR Compliance in E-Learning](https://github.com/Arthiar/Data_mining_with_GDPR_compliance_in_E_learning)
Privacy-aware learning analytics on Moodle data using REST API export, salted SHA-256 pseudonymization, anonymised analysis, and reporting. Built as the foundation for my Master's thesis.
**Built with:** Python · pandas · NumPy · Matplotlib · Moodle REST API

</details>

---

## 🎯 Currently

- Built a production-grade Smart Factory lakehouse demonstrating Lakeflow orchestration, testing, and CI/CD end to end
- Preparing for the **Databricks Certified Data Engineer Associate** exam
- Completing my Master's thesis in privacy-aware learning analytics
- Exploring junior data engineering opportunities in Germany
