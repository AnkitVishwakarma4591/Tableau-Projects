# 🌍 US Air Pollution: Interactive Dashboard & Analysis

An interactive data visualization and analysis project built with **Tableau** to monitor, compare, and analyze air quality patterns and pollutant levels across the United States. This project focuses on key pollutants including Nitrogen Dioxide ($\text{NO}_2$), Carbon Monoxide ($\text{CO}$), Ozone ($\text{O}_3$), and Sulfur Dioxide ($\text{SO}_2$), evaluating their Air Quality Index (AQI) scores across various states, cities, and time periods.

---

## 🔗 Live Access

You can interact with the live and fully interactive dashboard directly on Tableau Public:

👉 **[View Live Tableau Dashboard](https://public.tableau.com/app/profile/ankit.vishwakarma2340)** *(Update this link with the specific dashboard URL once published)*

---

## 📊 Project Overview

This project analyzes spatial and temporal trends of US air pollution to identify historical hot spots, seasonal fluctuations, and the effectiveness of local emission controls. The analysis addresses several key analytical tasks:
- **State-wise Pollutant Density**: Mapping average pollutant concentrations across the US.
- **Top Polluted States & Cities**: Ranking states and identifying cities with the highest numbers of polluted municipal areas.
- **Local Hotspots**: Deep-dive comparisons of localized pollution levels (e.g., Bakersfield vs. Burbank in California).
- **Temporal Trends**: Tracking long-term changes in AQI measures between 2000 and 2010.
- **Seasonal/Monthly Fluctuations**: Comparing monthly trends and correlations between $\text{NO}_2$ and $\text{CO}$ in major urban centers.

---

## 📂 Repository Structure & Files

This directory contains the following analysis files and resources:

### 1. Tableau Packaged Workbook
- **[Us_Pollution_Assignment.twbx](file:///c:/Users/ankit/OneDrive/Documents/Our Passion/Tableau/Us Pollution/Us_Pollution_Assignment.twbx)**: The primary Tableau packaged workbook containing the dataset extracts, custom sheets, calculated fields, dashboard layouts, and map visualizations.

### 2. Project Report
- **[Tableau_Project.pdf](file:///c:/Users/ankit/OneDrive/Documents/Our Passion/Tableau/Us Pollution/Tableau_Project.pdf)**: A comprehensive PDF report outlining the visual findings, charts, and answers to the project's analytical tasks.

---

## 💡 Key Tasks & Insights

The workbook is structured into worksheets answering specific analytical questions:

### 1. State-Wise Pollutant Analysis (Jan – Mar 2010)
* **Goal**: Identify states where $\text{NO}_2$ pollution is consistently high for three consecutive months.
* **Key Findings**: **New York**, **Massachusetts**, and the **District of Columbia** exhibit elevated average $\text{NO}_2$ levels consistently throughout January, February, and March 2010.

### 2. High-Density Pollution Hubs
* **Goal**: Determine which US state contains the highest number of highly polluted cities.
* **Key Findings**: **California** leads the nation in the number of highly polluted cities, with notable hotspots including Burbank, Bakersfield, Los Angeles, Hawthorne, Long Beach, and West Los Angeles.

### 3. California Hotspot Breakdown
* **Goal**: Pinpoint and compare the top two cities in California with the highest overall pollution levels.
* **Key Findings**:
  * **Bakersfield**: Avg. $\text{CO}$ Mean of **0.826 ppm** | Avg. $\text{NO}_2$ Mean of **32.559 ppb**.
  * **Burbank**: Avg. $\text{CO}$ Mean of **0.816 ppm** | Avg. $\text{NO}_2$ Mean of **28.988 ppb**.

### 4. Yearly AQI Trends (2000 – 2010)
* **Goal**: Trace the historical trajectory of AQI metrics ($\text{CO}$, $\text{NO}_2$, $\text{O}_3$, and $\text{SO}_2$).
* **Key Findings**:
  * Analyzes historical trends in **California** (2000–2010) and **New Jersey** (2000–2008), visualizing how regulatory updates and emission changes impacted local AQI levels.

### 5. Urban Monthly Fluctuations (2001 & 2003)
* **Goal**: Visualize the monthly co-movements and seasonal patterns of $\text{NO}_2$ and $\text{CO}$.
* **Key Findings**: Focuses on comparing seasonal fluctuations in major industrial/metropolitan zones: **Los Angeles, CA** vs. **Newark, NJ**, illustrating peaks during winter months due to thermal inversions and heating requirements.

---

## 🛠️ How to Run Locally

To explore or modify the visualizations in Tableau:

1. **Prerequisites**:
   - Install **Tableau Desktop** (or **Tableau Public** / **Tableau Reader** to view).
2. **Steps**:
   - Clone or download this repository.
   - Open [Us_Pollution_Assignment.twbx](file:///c:/Users/ankit/OneDrive/Documents/Our Passion/Tableau/Us Pollution/Us_Pollution_Assignment.twbx) directly in Tableau. Since it is a packaged workbook (`.twbx`), the data extracts are bundled inside and will load automatically.
