# Pwede pa yan, 'Wag mo itapon!
## Analyzing Fruit and Vegetable Food Loss Across Supply-Chain Stages

A final project for **BUSANALY: Business Analytics** (Section B2)


- **Group:** FRUTEGABLES Saviour
- **Partner organization:** Department of Agriculture
- **Submitted to:** Prof. Jefferson A. Costales
- **Date:** November 26, 2026

## Team

| Member | Role |
|---|---|
| Carmona, Zeus Justin E. | Engagement Lead |
| Sabar, Genesis P. | Data Analyst |
| Alvarez, Kurt Russel L. | Insights / Modeling Analyst |
| Ferrer, Edelmerck B. | Visualization & Strategy Lead |

## Overview

Fruits and vegetables are lost along the Philippine fresh produce supply chain. This lowers farmers' income and raises prices for buyers. Without knowing which produce, stages, and causes lose the most, it is hard to decide where to act first. This project analyzes 1,019 loss records (1,000 with a usable loss percentage) covering 34 commodities from 2016 to 2026.

## Key Findings

- **Produce type:** Vegetables lose more (8.26%) than fruits (7.03%).
- **Stage:** Retail (11.34%) and pre-harvest/farm (10.88%) have the highest loss. Transportation is lowest (3.30%, but only 21 usable records).
- **Commodity:** Bell peppers (10.43%), carrots (10.40%), onions (9.40%), and tomatoes (9.03%) lose the most.
- **Cause:** Rotten (14.5%) and spoilage (14.4%) cause the highest average loss. Bruised and damaged are the most frequent causes.
- **Year:** Loss reached 12.16% in 2026, but the 2026 data is partial and its median is only 6.3%, so this is probably not a true trend.

## Recommendations

1. Replace sacks and bulk containers with ventilated crates, and cap stack heights (estimated gain: 0.9 percentage points).
2. Sell or process soft produce early at retail and post-harvest (estimated gain: 0.4 percentage points).
3. Protect crops at the farm with better drainage, rain-aware planting dates, and on-time harvest (estimated gain: 0.3 percentage points).
4. Set a simple loss target for each stage and build direct farm-to-market links (no gain estimated).

Together, the first three actions are estimated to cut the overall average loss from 7.7% to about 6.1%, assuming a 30% reduction in the records they target. Costs are not estimated.

## Data

- **Primary data:** A structured survey of 32 vendors, farmers, collectors, transporters, and wholesalers. 29 respondents were surveyed face to face and 3 online through Messenger on November 19-20, 2026. Some respondents also shared handwritten notebooks of past loss records dating from 2016, which were encoded into the dataset.
- **Secondary sources:** Baticados (2022) and the FAO Food Loss and Waste Database.
- **Privacy:** All participants gave consent. No participant names appear in the dataset or the report. Signed consent forms are kept by the research group and are available to the instructor on request.

## Methods

- Descriptive and diagnostic analysis (averages, medians, record counts, rankings)
- Scenario analysis (what-if estimate of loss reduction)
- Forecasting (3-year moving average)
- Excel (pivot tables, AVERAGEIFS, COUNTIFS, SUMIFS) and Power BI

## Dashboard

An interactive Power BI dashboard with five pages: Home, Commodity, Trends, Location, and Insights.

## Files in this repository

| File | Description |
|---|---|
| `Final_Report.pdf` | The full written report |
| `fruitandvegetables.xlsx` | The Excel workbook with the dataset and analysis |
| `BUSIANALY_DASHBOARD_FINAL.pbix` | The Power BI dashboard file |
| `README.md` | This file |

## Limitations

- Small and uneven sample (32 respondents), with some groups having few records
- Self-reported and approximate data, with loss ranges converted to midpoint values
- Uneven coverage across years, and partial 2026 data
- Averages affected by extreme values
- Impact estimates are assumptions and should be tested in a pilot
- Costs are not included
- Limited geographic coverage, mainly Nueva Ecija, Quezon City, and Pampanga

## References

- Baticados, G. N. (2022, November 23-24). *Opportunities and strategies to reduce postharvest losses of horticultural crops: The case of the Philippines* [Conference presentation]. Seoul, Republic of Korea.
- Food and Agriculture Organization of the United Nations. (n.d.). *Food Loss and Waste Database.* https://www.fao.org/platform-food-loss-waste/flw-data/en/
