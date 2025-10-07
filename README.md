# Plant Growth Milestone: Factors and Insights 🌿

## Overview
This project presents a data-driven analysis of various environmental factors and agricultural practices that influence plant growth milestones. The goal is to identify **key soil types, humidity levels, water frequencies, and fertilizer types** that correlate with successful plant growth outcomes, providing actionable insights for optimal cultivation strategies.

---

## Key Insights & Findings

The analysis reveals several critical factors for maximizing plant growth milestones:

### 1. Water Frequency & Growth
* **Daily watering** accounts for the highest number of growth milestones (97), followed by **weekly** (65) and **bi-weekly** (30).
    * *Insight:* Frequent, daily watering is the strongest positive correlator with achieving plant growth milestones.

### 2. Humidity & Temperature Influence
* **Humid** conditions have the highest **Average Humidity** at **74.02**, while **Dry** conditions have the lowest at **41.23**.
* **Moderate** humidity is recorded at **60.10**.
* The **Temperature_range_Description** is a major contributor to temperature decrease, with the average temperature decreasing by **9.70** when the temperature level is **Cold**.
    * *Insight:* Maintaining high humidity levels is associated with the highest average humidity metric. Low temperatures (Cold) significantly decrease the average temperature, which could negatively impact growth.

### 3. Soil Type Analysis
| Soil Type | Average Sunlighthours | Average Humidity | Total Milestones Achieved |
| :--- | :---: | :---: | :---: |
| **Clay** | **7.28 hours** (Highest) | 41.23 (Lowest) | 30 |
| **Loam** | 6.41 hours | 74.02 (Highest) | 35 (Highest) |
| **Sandy** | 6.76 hours | 60.10 | 31 |

* **Loam** soil achieved the highest number of growth milestones (35), despite having fewer average sunlighthours than Clay.
* **Clay** soil recorded the highest average sunlighthours (7.28).
    * *Insight:* **Loam soil** appears to be the most effective for achieving growth milestones, possibly due to its combination of high average humidity (Humid conditions at 74.02) and sufficient sunlight.

### 4. Fertilizer Type Impact
* **Organic** fertilizer accounts for the largest share of growth milestones at **39.58%** (38 milestones).
* **Chemical** fertilizer is close behind at **37.5%** (36 milestones).
* The remaining milestones are attributed to **None** (22.92%, 22 milestones).
    * *Insight:* Both **Organic** and **Chemical** fertilizers are highly effective, with Organic having a slight edge in total count.

---

## Data and Visualization

This analysis was performed using a dataset tracking various parameters against plant growth success.

### Parameters Tracked:
* **Environmental Factors:** Average Sunlighthours, Average Humidity, Average Temperature.
* **Soil:** Soil\_Type (Clay, Loam, Sandy).
* **Practices:** Water\_Frequency (Daily, Weekly, Bi-weekly), Fertilizer\_Type (Organic, Chemical, None).
* **Outcome:** Growth\_milestone\_count.

### Tools
* **Primary Tool:** Power BI (or equivalent BI tool used for dashboard creation)
* **Data Source:** Placeholder for your specific data source (e.g., CSV, SQL database).

---

## Project Structure (Example)
Dashboard:<img width="1347" height="746" alt="Screenshot 2025-10-06 221900" src="https://github.com/user-attachments/assets/30df4af7-8978-4369-b054-b25bd365fe42" />
Report:<img width="1328" height="743" alt="Screenshot 2025-10-07 195927" src="https://github.com/user-attachments/assets/3d37e50a-cb4b-4720-a939-a462982eb01f" />

