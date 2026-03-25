

# Project Overview
This project is an end-to-end data analysis solution built entirely in **Power BI** to explore the factors affecting bike-sharing demand in London. By analyzing over $17,000$ records of hourly trip data, this dashboard identifies how weather conditions, seasons, and time-of-day influence rider behavior.

The goal was to provide actionable insights for urban mobility planners to optimize bike distributions and predict demand spikes based on environmental forecasts.

## Dashboard Previews

### 1. Executive Overview
![Overview Dashboard](image1.png)
*The main landing page featuring high-level KPIs, total shares over time, and a 7-day moving average to smooth out daily fluctuations.*

### 2. Weather & Behavioral Analysis
![Weather Analysis](image2.png)
*A deep-dive page using a heatmap to visualize "rush hour" patterns and a scatter plot to prove the correlation between temperature ($t1$) and ridership.*

## Key Features & Insights
* **Commuter Heatmap:** Identified distinct "Twin Peaks" in ridership during weekday rush hours ($08:00$ and $17:00$), contrasting with more distributed leisure patterns on weekends.
* **Weather Sensitivity:** Quantified the correlation between temperature and total shares, showing a steady increase in demand as temperatures rise.
* **Rain Impact Assessment:** Developed custom DAX measures to calculate the percentage drop in ridership during adverse weather conditions.
* **Interactive UX:** Built a custom navigation panel for seamless switching between analytical views.

## Technical Milestones
1.  **Data ETL:** Performed in Power Query to transform raw weather and season codes into readable categorical labels.
2.  **Data Modeling:** Established a robust Star Schema with a dedicated DAX-calculated Calendar table.
3.  **Advanced DAX:** Created complex measures including 7-day moving averages, total shares, and conditional impact ratios.
4.  **UI/UX Design:** Applied a professional "White Canvas" aesthetic with rounded containers and a high-contrast color palette.

## Dataset
The analysis uses the **London Bike Sharing Dataset** (sourced from Kaggle).
* **Size:** $17,414$ rows.
* **Timeframe:** $2015$ – $2017$.
* **Variables:** Timestamp, bike counts, real/feel temperature ($t1$/$t2$), humidity, wind speed, weather code, and holiday/weekend indicators.

## Tools Used
* **Power BI Desktop:** Data transformation (Power Query), Modeling, and Visualization.
* **DAX (Data Analysis Expressions):** Used for advanced analytical calculations.

## How to View
1.  Download the `.pbix` file from this repository.
2.  Open using **Power BI Desktop**.
3.  Use **Ctrl + Click** on the navigation buttons to explore the report.

---
**Author:** [Mohamed Taha]  
**Role:** Junior Data Analyst