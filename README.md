# Blinkit Sales & Outlet Analytics Dashboard (Power BI)

An interactive Power BI dashboard analyzing Blinkit retail sales, item categories, outlet establishment trends, and store performance across outlet sizes, tiers, and types[cite: 2].

## Dashboard Preview

![Blinkit Dashboard](blinkit_dashboard.png)

*(Tip: Save your dashboard image as `blinkit_dashboard.png` in the root of this repository so the preview above renders automatically.)*

## Dataset Used

* Source File: `BlinkIT Grocery Data.xlsx` (8,523 grocery item/outlet records across 12 columns)
* Key Fields: `Item Fat Content`, `Item Identifier`, `Item Type`, `Outlet Establishment Year`, `Outlet Identifier`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`, `Item Visibility`, `Item Weight`, `Sales`, and `Rating`[cite: 2]

## Key KPIs Overview

* Total Sales: 1.20M
* Average Sales: 141
* Number of Items: 8,523
* Average Rating: 3.9[cite: 2]

## Key Insights from the Dashboard

* Top Item Categories: Fruits and Vegetables (0.18M) and Snack Foods (0.18M) lead sales volume, followed by Household (0.14M) and Frozen Foods (0.12M)
* Fat Content Breakdown: Low Fat items account for the majority of total sales (776K across the main view), with Regular items making up the remaining share
* Outlet Establishment Trend: Sales/establishment volume peaked around 2018 (205K) before stabilizing near 129K–133K between 2020 and 2022
* Outlet Location & Size: Tier 3 locations generate the highest sales ($472.13K), followed by Tier 2 ($393.15K) and Tier 1 ($336.40K), while Medium outlets contribute the largest share (508K) compared to Small (445K) and High (249K)
* Outlet Type Performance: Supermarket Type1 drives the largest share of total sales ($787,549.89) and item count (5,577), with average ratings staying consistent around 3.91–3.93 across all outlet types[cite: 2]

## Interactive Features & Filters

* Filter Panel: Slice data dynamically by Outlet Location Type, Outlet Size, and Item Type
* Metric Switcher Tabs: Switch across Total Sales, Avg Sales, No of Items, and Avg Rating for category and fat-content breakdowns
* Outlet Type Summary Table: Compare Total Sales, Number of Items, Average Sales, Average Rating, and Item Visibility side by side[cite: 2]

## Repository Contents

* `README.md` — Project overview, dataset summary, KPIs, and key findings
* `blinkit_dashboard.png` — Full dashboard screenshot
* `*.pbix` — Power BI report file (open in Power BI Desktop to explore data model, measures, and interactive filters)[cite: 2]

## Tools Used

* Microsoft Power BI Desktop (Data modeling, DAX measures/calculations, interactive report design)[cite: 2]
