# 💄Nykaa Marketing Campaign Performance Dashboard

A two-page Power BI dashboard analyzing digital marketing campaign performance for Nykaa, India's leading beauty and personal care e-commerce platform. Built to answer practical marketing questions: which channels and segments drive the best returns, and where budget might be better allocated.

> **Note on the data:** This dashboard is built on a **simulated** dataset sourced from Kaggle (Nykaa isn't the publisher). It's a stand-in for real campaign data, used here purely to demonstrate data cleaning, modeling, and dashboarding skills in Power BI. See [Dataset](#dataset) below.

---

## 📄Dashboard Pages

### 1. Overview
KPI cards for Total Revenue, Total Spend, Overall ROI, and CTR, followed by:
- Total Spend, ROI, and Revenue by Channel
- Total Spend and ROI trend by Channel
- Revenue share by Campaign Type
- Revenue by Channel

### 2. Customer Insights
KPI cards for Avg Engagement Score, Avg Campaign Duration, and Total Leads, followed by:
- Overall ROI by Customer Segment
- Avg Engagement Score by Language
- Avg ROI by Campaign Duration
- Revenue: Customer Segment vs Target Audience (heatmap matrix)
- Leads vs Conversions by Campaign Type

---

## 📈 Key Insights

- **Campaign duration doesn't move ROI.** The Avg ROI by Duration line is flat and noisy across the full 1–30 day range — no upward or downward trend. Shorter campaigns perform just as well as longer ones, suggesting spend is better optimized on channel/segment mix than campaign length.
- **Customer Segment and Target Audience are independent dimensions, not proxies for each other.** They only match on the same value in ~20% of campaigns, and the revenue heatmap confirms it — high-revenue cells are scattered, not concentrated on a clean diagonal. Both fields carry distinct signal and are worth targeting separately.
- **Working Women and Tier 2 City Customers segments post the highest ROI** among the five customer segments tracked.
- Engagement Score holds fairly steady (~13–14) across all four languages (Hindi, English, Bengali, Tamil), suggesting content performs consistently regardless of language — a useful baseline before testing language-specific creative.

---

## 📊 Dataset

- **Source:** [Nykaa Marketing Campaign Performance Dataset, Kaggle](https://www.kaggle.com/datasets/nalisha/nykaa-marketing-campaign-performance-dataset) (CC0, simulated data)
- **Size:** 55,555 campaigns, 16 columns — Campaign_ID, Campaign_Type, Target_Audience, Duration, Channel_Used, Impressions, Clicks, Leads, Conversions, Revenue, Acquisition_Cost, ROI, Language, Engagement_Score, Customer_Segment, Date

### Data modeling notes
- `Channel_Used` originally held multiple comma-separated channels per campaign (e.g. `"WhatsApp, YouTube"`). This was split and **unpivoted** in Power Query so each campaign-channel pair became its own row, enabling per-channel analysis.
- Because this duplicates campaign-level totals (Revenue, Leads, Conversions, etc.) across each channel row, a `Channel_Count` calculated column tracks how many rows each campaign spans, and DAX measures divide by it (`SUMX(... / Channel_Count)`) to avoid double-counting in aggregate totals.
- Dates were parsed with explicit UK locale (DD/MM/YYYY) to avoid Power BI's default US-locale misread.
- A standalone `DateTable` (via `CALENDAR()`) powers time-based fields, related to the Campaigns table on Date.

---

## 🛠️ Tools Used
Power BI Desktop — Power Query (data cleaning, splitting, unpivoting), Data Modeling (star-schema relationships), DAX (measures, calculated columns).

---

## 📁 Files
- `Nykaa_Dashboard.pbix` — the Power BI file
- `data/nykaa_campaign_data.csv` — source dataset
- `images/` — dashboard page screenshots

---

## Author
Jasmeet — [GitHub](https://github.com/jasmeetkaur1409)
