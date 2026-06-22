# 🦠 COVID-19 in India: Interactive Dashboard & Analysis

An interactive data visualization and analysis project built with **Tableau** to explore, monitor, and visualize the impact, testing infrastructure, and vaccination progress of COVID-19 across various states and union territories in India.

---

## 🔗 Live Access

You can interact with the live and fully interactive dashboard directly on Tableau Public:

👉 **[View Live Tableau Dashboard](https://public.tableau.com/app/profile/ankit.vishwakarma2340/viz/Covid-19inIndiaDashboardAnalysis_17394817238010/Dashboard1)**

---

## 📊 Project Overview

This project provides a comprehensive view of the pandemic's trajectory in India. By analyzing key datasets, the dashboard offers insights into:
- The spread of COVID-19 cases state-by-state over time.
- State-wise testing capacity and positivity rates.
- COVID-19 vaccination distribution and progress.
- Demographic insights such as age-group vulnerability.
- Location and density of ICMR-approved testing laboratories.

---

## 📂 Repository Structure & Datasets

This repository contains the following datasets used to build the visualizations, along with the source Tableau workbook file:

### 1. Tableau Workbook
- **[Covid-19 in India Dashboard Analysis.twb](file:///c:/Users/ankit/OneDrive/Documents/Our Passion/Tableau/Covid-19 in India Dashboard/Covid-19 in India Dashboard Analysis.twb)**: The primary Tableau workbook file containing the sheet designs, calculated fields, dashboard layouts, and map visualizations.

### 2. Dataset Files (CSV)
- **`covid_19_india.csv`**: Contains daily reporting data for COVID-19 cases (Confirmed, Cured, Deaths) across all states and UTs.
- **`covid_vaccine_statewise.csv`**: Contains state-level daily vaccination statistics (Dose 1, Dose 2, total doses administered, and gender/age-specific vaccination data).
- **`StatewiseTestingDetails.csv`**: State-wise daily breakdown of total samples tested and positive cases.
- **`ICMRTestingLabs.csv`**: Details of ICMR-approved testing labs across states, including lab type (government vs. private) and addresses.
- **`AgeGroupDetails.csv`**: Distribution and classification of COVID-19 cases across different age demographics.
- **`IndividualDetails.csv`**: De-identified individual patient details including citizenship, current status, and transmission history (where available).

---

## 💡 Key Visualizations & Insights

The dashboard is structured into several visual reports:
* **Trend Analysis**: Visualizes the growth of confirmed, cured, and active cases over time using dual-axis charts.
* **Geographical Distribution**: Uses choropleth maps to show the concentration of active cases, vaccine doses administered, and testing labs per state.
* **Vaccination Progress**: Displays percentage coverage of first and second doses across different states, highlighting leadership in vaccination drives.
* **Testing Density**: Compares testing rate vs. positive rate to evaluate state-level containment and diagnostic strategies.

---

## 🛠️ How to Run Locally

If you wish to modify the dashboard or run it locally:

1. **Prerequisites**:
   - Install **Tableau Desktop** (or **Tableau Public Edition** / **Tableau Reader** to view only).
2. **Steps**:
   - Clone or download this repository.
   - Open [Covid-19 in India Dashboard Analysis.twb](file:///c:/Users/ankit/OneDrive/Documents/Our Passion/Tableau/Covid-19 in India Dashboard/Covid-19 in India Dashboard Analysis.twb) in Tableau.
   - If prompted for data sources, reconnect the CSV files from the repository directory.
