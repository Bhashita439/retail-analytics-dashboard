# 📊 Retail Performance Analytics & Sales Forecasting Dashboard

## 📁 Project Overview
This repository hosts an enterprise-grade Retail Analytics & Forecasting solution engineered to decode sales performance, optimize category profitability, and predict future revenue trends. By combining powerful relational data structuring in **MySQL** with multi-page strategic visualization and advanced time-series forecasting in **Power BI**, this project delivers actionable business intelligence to maximize retail growth and secure thin margins.

---

## 🧭 Project Workflow & Data Engineering

### 1️⃣ Database Logic Layer (`retail_insights.sql`)
The underlying transaction logs were processed using optimized SQL querying to structure performance metrics before visualization:
*   **Data Aggregation:** Consolidating macro sales volume (₹13M) and isolating exact profit channels (₹1M) to prevent computational lag inside the BI semantic model.
*   **Customer & Product Ranking:** Dynamic SQL sorting logic applied to isolate extreme outliers—tracking high-value drivers (Top 5 Profitable Products) versus commercial leaks (Bottom 5 Products by Profit).

### 2️⃣ Multi-Page Power BI Architecture (`Dashboard/Retail_Analytics_Dashboard_forecast.pbix`)
The front-end design avoids basic template formats, deploying a custom soft-canvas design system engineered for high visual scannability.

#### 📌 Page 1: Retail Sales & Profit Analysis
A comprehensive executive cockpit evaluating structural fiscal health.
*   **Macro Key Performance Indicators:** Provides a clean look at Total Sales (**₹13M**), Total Profit (**₹1M**), Total Quantity Sold (**178K**), and an operational average shipping window of **3.97 days**.
*   **Geographic Density Mapping:** Features an advanced Treemap breaking down **Sales by Region**, proving heavy regional reliance on *Western Europe* and *Asia Pacific*.
*   **Product Performance Matrix:** Implements a direct side-by-side comparison tracking the highest-grossing products (led by *Canon imageCLASS* at ₹25K) alongside deficit metrics tracking margin-bleeding inventory (led by *Lexmark MX61...* down at -₹4.6K).

#### 📌 Page 2: Retail Sales Performance & 120-Day Forecast
A dedicated, clean workspace focused entirely on time-series forecasting.
*   **Historical Timeline Extraction:** Evaluates continuous transactional records spanning 2012 through 2016.
*   **Predictive Intelligence Modeling:** Utilizes built-in exponential smoothing algorithms to generate a precise 120-day predictive sales tail, allowing inventory managers to anticipate demand patterns and prevent out-of-stock scenarios.

---

## 📊 Dashboard Previews

## 📊 Dashboard Previews

### Page 1: Retail Sales & Profit Analysis Dashboard
![Retail Sales & Profit Analysis](Retail%20Sales%20&%20Profit%20Analysis%20Dashboard.jpeg)

### Page 2: Retail Sales Performance & 120-Day Forecast
![Retail Sales Performance & Forecast](120%20days%20Forecast%20Dashboard.jpeg)

---

## 📂 Repository Architecture
```text
Retail-Analytics-Forecasting-Dashboard/
│
├── 📁 Dashboard/
│   └── 📊 Retail_Analytics_Dashboard_forecast.pbix   # Multi-page interactive BI file
│
├── 📁 Reports/
│   └── 📋 Executive_Business_Report.md               # Deep-dive business strategic analysis
│
├── 📜 README.md                                       # Core landing page documentation
├── 📜 retail_insights.sql                             # SQL transactional analysis & extraction script
└── 📄 Resources.csv                                   # Raw transaction-level source data
