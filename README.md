 Meta Ad Performance Dashboard – Power BI Analysis

 Project Overview
An interactive Business Intelligence dashboard built in **Microsoft Power BI** to evaluate Meta advertising and sales performance. The report tracks the complete marketing funnel—from ad impressions and user engagement to clicks and final conversion rates—helping optimize campaign ROI and audience targeting.

 Key Metrics & Funnel Analyzed
- **Reach & Awareness:** Total Impressions and Campaign Reach across ad sets
- **Engagement:** Total Clicks, Click-Through Rate (CTR), and User Interactions
- **Conversions & Sales:** Total Conversions, Conversion Rate (CVR), and Campaign Performance

 Data Model & Schema
The dashboard integrates four relational tables modeled in Power BI:
- **`campaigns.csv`** – Campaign metadata, objectives, budgets, and timelines
- **`ads.csv`** – Individual ad creatives, formats, and ad-level attributes
- **`ad_events.csv`** – Granular user interaction logs (impressions, clicks, conversions)
- **`users.csv`** – Audience demographics and user profile attributes

 Repository Files
- `powerbi1.pbix` – Main Power BI Desktop report file
- `ad_events.csv`, `ads.csv`, `campaigns.csv`, `users.csv` – Relational datasets used for data modeling and DAX calculations

 Tools & Technical Skills Used
- **Microsoft Power BI Desktop:** Interactive KPI cards, funnel visuals, trend charts, and dynamic slicers
- **DAX (Data Analysis Expressions):** Calculated measures for CTR, conversion rates, and campaign performance ratios
- **Power Query & Data Modeling:** Star-schema relationship mapping across campaign, ad, user, and event tables
