# 🇯🇵 AI & Data Talent Landscape: Global Demand with Japan Workforce Context

> An end-to-end data analytics project analyzing **800,000+ AI & data job postings** across **160 countries**, with a deep dive into Japan's workforce ecosystem, skill demand-supply gaps, and university talent pipeline.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-15%20Queries-4479A1?logo=sqlite&logoColor=white)
![Data](https://img.shields.io/badge/Records-800K%2B-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📸 Dashboard Screenshots

<!-- Add your Power BI dashboard screenshots below. Replace the placeholder paths with your actual screenshot paths. -->

### Page 1 — Global Overview
<img width="1207" height="702" alt="image" src="https://github.com/user-attachments/assets/1667ae7b-d043-4c30-a2e8-829fcc708013" />


### Page 2 — Skills Analysis
<img width="1233" height="697" alt="image" src="https://github.com/user-attachments/assets/73eec20c-3678-48f6-adb4-7b393b9511ff" />


### Page 3 — Salary Insights
<img width="1234" height="707" alt="image" src="https://github.com/user-attachments/assets/d2e313aa-9dd5-4cd9-b563-4571d81956bf" />


### Page 4 — Japan Focus
<img width="1231" height="702" alt="image" src="https://github.com/user-attachments/assets/8206d6b6-c7fe-4bbf-a8f1-4250c58f86c7" />


### Page 5 — University Pipeline
<img width="1230" height="703" alt="image" src="https://github.com/user-attachments/assets/bfd911f3-3993-46f5-9de5-daaa652b6a2f" />


---

## 🎯 Project Overview

**The Question:** What does the AI & data job market really look like — globally and specifically in Japan? Which skills command premium salaries? Where are the supply-demand gaps? And how well are Japanese universities preparing graduates for industry needs?

**The Approach:** Built a complete analytics pipeline — from raw data ingestion through cleaning, transformation, SQL analysis, and interactive dashboard visualization — to answer these questions with data.

### Key Findings

| Insight | Detail |
|---------|--------|
| 🌏 Global jobs analyzed | **800,741** across 160 countries |
| 🇯🇵 Japan job postings | **2,812** (0.35% of global) |
| 💰 Japan vs Global salary | **$87,907** vs **$119,965** avg |
| 🏠 Japan remote adoption | **15.1%** (vs 9.3% global) |
| 🔝 Top skills everywhere | Python, SQL, AWS, Azure, Tableau |
| 🎓 Universities analyzed | **52** top Japanese institutions |
| 📊 Unique skills tracked | **257** across all roles |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      RAW DATA SOURCES                       │
├──────────────────┬──────────────────┬───────────────────────┤
│  data_jobs.csv   │ global_ai_salary │ japan_universities    │
│  785,741 rows    │   _2025.csv      │   _2026.csv           │
│  17 columns      │  15,000 rows     │  52 rows              │
│  (2023 postings) │  (2024-25)       │  (8 columns)          │
└────────┬─────────┴────────┬─────────┴───────────┬───────────┘
         │                  │                     │
         ▼                  ▼                     ▼
┌─────────────────────────────────────────────────────────────┐
│              PYTHON ETL PIPELINE (1,730 lines)              │
│                     pipeline_full.py                        │
│                                                             │
│  • Date parsing & validation    • Salary bound cleaning     │
│  • Role standardization (8 cat) • 200+ skill synonyms       │
│  • Skills parsing & bridging    • Country normalization     │
│  • Star-schema modeling         • Calculated columns        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   STAR-SCHEMA DATA MODEL                    │
│                                                             │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐               │
│  │ dim_date │──│  fact_jobs   │──│dim_roles │               │
│  └──────────┘  │  (800K rows) │  └──────────┘               │
│                └──────┬───────┘                             │
│  ┌──────────────┐     │     ┌───────────────┐               │
│  │dim_countries │     │     │  dim_skills   │               │
│  └──────────────┘     │     └───────────────┘               │
│                ┌──────┴───────┐                             │
│                │bridge_skills │                             │
│                │  (3.7M rows) │                             │
│                └──────────────┘                             │
│         + 6 standalone analytical tables                    │
└────────────────────────┬────────────────────────────────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
┌──────────────────┐  ┌──────────────────────┐
│  15 SQL Queries  │  │  Power BI Dashboard  │
│  (SQLite-based)  │  │  (5 pages + DAX)     │
└──────────────────┘  └──────────────────────┘
```
---

## 🔧 Pipeline Deep Dive

The ETL pipeline (`pipeline_full.py`) runs in **9 sequential steps**:

| Step | What It Does |
|------|-------------|
| **1** | Clean Japan Universities — deduplicate, validate ranges, add `tier` and `research_category` |
| **2** | Clean data_jobs — parse dates, bound salaries ($15K–$500K), standardize roles to 8 categories |
| **3** | Clean global_ai_salary — map coded fields (EN→Entry Level, S→Small, 0→Onsite), standardize roles |
| **4** | Parse & normalize skills — `ast.literal_eval` parsing, 200+ synonym mappings, bridge table creation |
| **5** | Build skill dimension with categories from `job_type_skills` column |
| **6** | Unify fact tables — merge both sources with consistent column names and sequential IDs |
| **7** | Generate dimension tables — dim_date, dim_roles, dim_countries, dim_skills |
| **8** | Run 15 SQL queries via in-memory SQLite, export results |
| **9** | Export all dashboard-ready CSVs + supporting files (DAX, theme, relationships) |

---

## 📈 Dashboard Pages

| # | Page | Highlights |
|---|------|-----------|
| 1 | **Global Overview** | KPI cards (total jobs, avg salary, countries), donut chart by role, top 10 countries bar chart, geographic map |
| 2 | **Skills Analysis** | Top 20 skills bar chart, skill premium scatter plot, role × skill heatmap |
| 3 | **Salary Insights** | Salary by role/experience/company size, industry salary table |
| 4 | **Japan Focus** | Japan vs Global comparison table, skill demand-supply gap, salary gap by role, Japan jobs KPI |
| 5 | **University Pipeline** | Research impact vs employment scatter, top 10 universities, institution type donut, full data table |

**Custom DAX Measures:** Total Jobs, Avg/Median Salary, Japan Jobs, Remote %, Salary Gap, YoY Job Growth %, and more.

---

## 🛠️ Tech Stack

| Technology | Usage |
|-----------|-------|
| **Python 3** | ETL pipeline (pandas, numpy, ast, sqlite3) |
| **SQL (SQLite)** | Analytical queries (in-memory) |
| **Power BI** | Interactive dashboard (5 pages) |
| **DAX** | Custom calculated measures |
| **Star-Schema** | Data modeling pattern |

---

## 🔑 Key Insights at a Glance

- 🐍 **Python & SQL** are the #1 and #2 skills globally and in Japan — non-negotiable for any data role
- ☁️ **Cloud skills (AWS, Azure)** show a clear supply-demand gap in Japan — universities haven't caught up
- 💴 Japan's data salaries average **27% below global** — but remote work adoption is **63% higher**
- 🎯 Niche skills like Debian, Lua, and MongoDB command **40-60%+ salary premiums**
- 🎓 Top research universities (UTokyo, Kyoto) score 95+/100 on research impact but employment leaders are different institutions entirely (Shibaura IT, Hitotsubashi)

---

## 📝 Assumptions & Limitations

- ~97% of data_jobs rows lack salary data — salary analysis leans on the global_ai dataset
- Japan represents 0.35% of total postings — small sample for Japan-specific breakdowns
- Datasets cover different time periods (2023 vs 2024-25)
- University supply indicators are qualitative proxies, not actual graduate counts
- Skills are as listed in job postings and may not reflect true requirements
  
---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

*Built with ☕ and a genuine curiosity about Japan's data ecosystem.*
