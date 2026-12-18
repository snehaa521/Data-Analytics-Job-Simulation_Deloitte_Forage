<div align="center">

# 📊 Data Analytics Job Simulation — Deloitte Forage

**Business dashboarding in Tableau and compensation fairness classification in Excel.**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white) ![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

</div>

---

## 🧠 Overview

This repository contains my work from **Deloitte's Data Analysis and Visualization Job Simulation** on the Forage platform, focused on turning business data into interactive dashboards and structured fairness classifications using **Tableau** and **Excel**.

---

## 🧩 Tasks Completed

| Task | Description | Tools |
|---|---|---|
| **Task 1** | Data Dashboard Analysis | Tableau |
| **Task 2** | Equality Classification | Excel |

---

## 📈 Task 1: Dashboard & Data Analysis (Tableau)

- **Objective:** Analyze the simulation dataset and build interactive dashboards to highlight key trends for decision-making.
- **Approach:** Imported the data into Tableau, added calculated fields, and wired up interactive filters.
- **Highlights:** Visualized core KPIs, surfaced anomalies/patterns, and kept views clean for stakeholders.
- **Dataset:** Omitted from this repository due to file size (provided inside the Forage simulation).

---

## 📊 Task 2: Equality Analysis (Excel)

- **Objective:** Classify employee compensation fairness scores into clear tiers.
- **Classification Logic:**
  - **Fair:** `|Score| <= 10` (note: your original notes listed `-10` or `10`, while the formula below uses `<= 10`)
  - **Unfair:** `10 < |Score| <= 20`
  - **Highly Discriminative:** `|Score| >= 21`

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
```

---

## 🛠️ Tools & Skills

| Layer | Tools & Focus |
|---|---|
| 📊 Visualization | Tableau (calculated fields, filters, interactive dashboards) |
| 📑 Spreadsheets | Microsoft Excel (logical classification, formula audits) |

---

## 💡 Key Learnings

- Translating raw operational data into filterable executive views
- Auditing formula boundaries so spreadsheet logic matches business rules
- Framing analytical findings for client-ready decision-making

---

## 📌 Disclaimer

Completed as part of a simulated Forage business scenario for educational purposes.
