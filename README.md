# 🌧️ From Rain to Harvest 🌾

![Project](https://img.shields.io/badge/PROJECT-AGRICULTURE%20ANALYTICS-2D6A4F?style=flat-square)
![Power BI](https://img.shields.io/badge/POWER%20BI-DASHBOARD-E9C46A?style=flat-square)
![Python](https://img.shields.io/badge/PYTHON-PANDAS%20%7C%20MATPLOTLIB-1B4332?style=flat-square)
![Excel](https://img.shields.io/badge/EXCEL-DASHBOARD-2D6A4F?style=flat-square)

---

## 📌 Project Name

**From Rain to Harvest**

---

## 💡 Project Idea

An interactive Power BI dashboard analyzing how **rainfall, temperature, and pesticide use** relate to **crop yields** across **168 countries** and **10 crops** (1990–2016; temperature data covers 1990–2013), to support insights on food security and climate adaptation.

The four source datasets (yield, pesticides, rainfall, temperature) have different coverage, so we cleaned and combined them into one consistent model and built a dashboard that helps users understand:

- How pesticide use and temperature changed over time
- Which crops lose or gain yield as temperature, rainfall and pesticide use change
- Whether more pesticide use is associated with higher yield
- Which countries raised yield without a large increase in pesticide use

---

## 🎯 Project Goal

Analyze how pesticide use, temperature, and rainfall relate to crop yield across countries from 1990 to 2016, and turn the findings into an interactive dashboard that supports decisions about sustainable agriculture.

---

## 👥 Team Members

1. Bassant Ehab Hassan Elsamad (Team Leader)
2. Amal Ebrahim Mostafa Mohammed
3. Habib Gamal Farouk Hassan Khalil Alsharkawy
4. Arwa Saleh Admyen Shouab

---

## 🗓️ Work Plan

| Step | Phase | Description |
|------|-------|-------------|
| 1 | Data Collection | Gathering the four datasets: yield, pesticides, rainfall and temperature |
| 2 | Data Cleaning | Cleaning in Power Query with staging queries (standard country names, types, duplicates, missing values) |
| 3 | Data Modeling | Galaxy schema: 4 fact tables and 3 dimension tables with numeric keys and 9 one-to-many relationships |
| 4 | DAX Measures | Measures for yield, pesticide and temperature change, and band columns for temperature, rainfall and pesticide use |
| 5 | Dashboard Development | Six-page Power BI dashboard with drill through, plus an Excel dashboard |
| 6 | Python Check | Data quality checks and key charts with pandas and matplotlib |
| 7 | Insights & Presentation | Writing insights and recommendations, and presenting the final results |

---

## 🎯 Roles & Responsibilities

| Team Member | Role & Responsibilities |
|-------------|-------------------------|
| All team members | Data cleaning and preprocessing, with one final agreed version of the dataset |
| All team members | Propose analysis questions (Bassant Elsamad compiles and finalizes them) |
| All team members | Build the dashboard, review results and rehearse the final presentation |
| Bassant Elsamad | Python data exploration and analysis, data modeling for the Power BI dashboard (galaxy schema) |
| Arwa Saleh | Dashboard design |
| Habib Gamal and Amal Ebrahim | Excel dashboard |
| Amal Ebrahim | Final report and presentation, including documenting the cleaning steps and writing insights |

---

## 📈 Dashboard Pages

1. Introduction
2. Global Overview
3. Temperature and Yield
4. Pesticides and Yield
5. Climate and Crops
6. Sustainable Agriculture and Conclusion
7. Crop Details (opens by drill through from any crop)

Each page starts with a question and ends with a short answer. Users can filter by **crop**, **year** and **country**.

---

## 📊 Key Numbers and Findings

- **168** countries, **10** crops, **27** years, **4** datasets
- Total pesticide use rose about **79%** between 1990 and 2016
- Average temperature rose about **0.5°C** between 1990 and 2013
- Hotter countries tend to have lower yields for most crops (cassava is an exception)
- More pesticide use goes with higher yield, but the link is moderate
- Rainfall shows little relationship with yield
- The crop itself matters most: potatoes about **17 t/ha** against soybeans about **1.6 t/ha**
- Results show **association, not cause**

---

## ✅ Success Indicators (KPIs)

1. **Data quality and reliability.** The four data sources (pesticides, yield, rainfall, and temperature) are cleaned, standardized, and combined into one consistent dataset, with unified country names, handled missing values, and no broken links between tables.
2. **Analytical objectives achieved.** The project clearly answers its research questions: how pesticide use and temperature changed over time, whether they are associated with crop yield, and which countries improved yield without a large increase in pesticide use.
3. **Sound data model.** A well-structured galaxy schema with fact tables, dimension tables, and numeric keys that produces accurate and consistent results across all visuals.
4. **Clear, actionable insights.** Findings are easy for a non-technical audience to understand and lead to practical recommendations, while being honest about limits, such as that correlation does not prove causation.
5. **Dashboard usability.** The dashboard is interactive, readable, and consistent in design, so users can filter by year, crop, and country and reach insights quickly.

---

## 🛠️ Tools

Power Query · Power BI (DAX) · Excel · Python (pandas, matplotlib)


---

## 👨‍🏫 Instructor

Eng. Kareem Bakli

---

## 🔗 Project Files (Google Drive)

All project files are available here:
[Open the Google Drive folder](https://drive.google.com/drive/folders/1Yije4wspA4qgcdc8Rwaweas5HUkJFVWy?usp=drive_link)

---

## 📂 Repository Structure

```
From_Rain_To_Harvest/
│
├── 📁 Raw_Data/              # Original data files
├── 📁 Cleaned_Data/          # Cleaned datasets
├── 📁 Python/                # Jupyter notebook (data check and charts)
├── 📁 Excel_Dashboard/       # Excel dashboard
├── 📁 images/                # Infographic and dashboard screenshots
├── 📊 Power BI dashboard (.pbix)
├── 📑 Presentation (.pptx)
└── 📄 README.md
```

---

## ✨ Thank you for visiting ✨



