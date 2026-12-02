# Electric-Vehicle-Data-Analysis-Dashboard
Interactive Excel dashboard analyzing 300K+ electric vehicle registrations by type, manufacturer, model, model year, county and CAFV eligibility.
# ⚡ Electric Vehicle Data Analysis Dashboard (Excel)

An interactive Excel dashboard that analyses electric vehicle (EV) registrations, covering vehicle types, manufacturers, models, model years, counties and Clean Alternative Fuel Vehicle (CAFV) eligibility.

---

## 📌 Project Overview

Electric vehicle adoption is growing fast, but raw registration data is hard to read. This project turns an EV registration dataset of more than 300,000 vehicles into a one-page dashboard that answers questions such as:

- How many EVs are registered, and what share are battery electric (BEV) versus plug-in hybrid (PHEV)?
- Which manufacturers, models and counties have the most EVs?
- How has EV registration changed by model year?
- How many vehicles are eligible for Clean Alternative Fuel Vehicle benefits?
- What is the average electric range of the vehicles?

## 📊 Key Metrics (KPI Cards)

| KPI | Value |
|---|---|
| **Total EVs** | 300,142 |
| **BEVs (Battery Electric Vehicles)** | 80.58% |
| **PHEVs (Plug-in Hybrid Electric Vehicles)** | 19.42% |
| **Average Electric Range** | 105.30 |
| **Total Vehicle Makes** | 52 |
| **Total Vehicle Models** | 205 |

## 📈 Visualizations

- **Donut chart:** EVs by vehicle type (BEV: 241,840 and PHEV: 58,302)
- **Line chart:** EVs by model year, with registrations peaking around 2023
- **Bar chart:** Top 10 manufacturers
- **Bar chart:** Top 10 vehicle models
- **Bar chart:** Top 10 counties
- **Pie chart:** CAFV eligibility analysis
  - Clean Alternative Fuel Vehicle eligible: 78,933
  - Eligibility unknown as battery range has not been researched: 197,085
  - Not eligible due to low battery range: 24,124

## 🎛️ Interactive Filters (Slicers)

- State
- Make
- Model Year
- Electric Vehicle Type
- Clean Alternative Fuel Vehicle (CAFV) Eligibility

All KPI cards and charts update when a slicer is selected.

## 🔍 Key Insights

- Battery electric vehicles make up about **81%** of all registered EVs, while plug-in hybrids make up about **19%**.
- EV registrations grew steadily from the early 2010s and peaked around **model year 2023**.
- Most vehicles fall under "eligibility unknown as battery range has not been researched" for CAFV, so the eligibility data is incomplete for many records.
- King County has the highest number of EVs among the top 10 counties.

## 🛠️ Tools & Skills Used

- **Microsoft Excel**
- **Pivot Tables and Pivot Charts**
- **Slicers** for interactive filtering
- **Data cleaning and preparation**
- **Dashboard design and KPI cards**

## 📁 Repository Contents

```
├── Electric_Vehicle_Dashboard.xlsx   # Excel dashboard file
└── README.md
```

## ▶️ How to Use

1. Download the Excel file from this repository.
2. Open it in **Microsoft Excel**.
3. Use the slicers on the left side to filter by State, Make, Model Year, Vehicle Type and CAFV eligibility.

> Slicers and pivot charts work best in desktop Excel.

## 💡 What I Learned

- Building an interactive dashboard with pivot tables and slicers
- Creating KPI cards and combining several chart types on one page
- Cleaning and preparing a large dataset (300,000+ records) for analysis
- Presenting data so that insights are clear at a glance

## 👩‍💻 Author

**Iram**
- GitHub: [github.com/iram88266](https://github.com/iram88266)
- LinkedIn: [Iram Shaikh](https://www.linkedin.com/in/iram-shaikh-04b472443)
- Email: iram.s88266@gmail.com

---
⭐ If you found this project useful, please give it a star!
