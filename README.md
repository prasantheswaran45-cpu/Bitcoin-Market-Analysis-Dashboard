# Bitcoin-Market-Analysis-Dashboard
Interactive Power BI dashboard analyzing Bitcoin historical data (2014–2026) using OHLCV metrics, DAX measures, volatility heat maps, and investment insights.
## 🌟 Project Highlights

An interactive **Power BI dashboard** designed to analyze Bitcoin's historical performance using OHLCV data. This project transforms raw cryptocurrency data into meaningful insights through advanced visualizations, DAX measures, and investment-focused analytics.

### 🎯 What This Dashboard Helps Answer

* Is Bitcoin currently near its historical peak?
* Which years experienced the highest volatility?
* How have Bitcoin's highs and lows evolved over time?
* What trends can investors identify from historical price behavior?
* Which periods reflected significant market corrections?

## 📊 Dashboard Features

### 💰 Executive KPI Cards

Track the most important Bitcoin metrics instantly:

* 📌 Current BTC Price
* 📈 Highest Bitcoin Price
* 📉 Lowest Bitcoin Price
* 🏆 All-Time High (ATH)

---

### 📈 Historical Price Trend Analysis

Analyze Bitcoin's journey from early adoption to becoming a globally recognized digital asset.

**Business Value:**

* Understand long-term growth patterns.
* Identify major bull and bear cycles.
* Detect market turning points.

---

### 🎯 ATH Performance Gauge

Visual representation of how close Bitcoin is to its historical peak.

**Insight:**

> Helps investors understand whether Bitcoin is trading near its all-time high or still below previous market peaks.

---

### 🔥 Volatility Heat Map

Discover periods of heightened market uncertainty.

**Insight:**

* 🟢 Green → Lower volatility
* 🟡 Yellow → Moderate volatility
* 🔴 Red → Higher volatility

This enables investors to recognize historically risky periods.

---

### 📅 Interactive Filtering

Users can dynamically explore data through:

* Year Slicer
* Time-based analysis
* Interactive cross-filtering across visuals

---

## 🗂 Dataset Overview

### Source

Historical Bitcoin OHLCV Dataset

### Dataset Fields

| Column    | Description            |
| --------- | ---------------------- |
| Date      | Trading Date           |
| Open      | Opening Price          |
| High      | Highest Price          |
| Low       | Lowest Price           |
| Close     | Closing Price          |
| Adj Close | Adjusted Closing Price |
| Volume    | Trading Volume         |

---

## 🛠 Technology Stack

| Tool             | Purpose                |
| ---------------- | ---------------------- |
| Power BI Desktop | Dashboard Development  |
| DAX              | Calculated Measures    |
| Power Query      | Data Preparation       |
| GitHub           | Portfolio Showcase     |
| CSV Dataset      | Historical Data Source |

---

## 📐 DAX Measures

### Current BTC Price

```DAX
Current BTC Price =
MAX(bitcoin_dataset[Close])
```

### All-Time High

```DAX
All Time High =
CALCULATE(
    MAX(bitcoin_dataset[High]),
    ALL(bitcoin_dataset)
)
```

### Volatility %

```DAX
Volatility % =
AVERAGEX(
    bitcoin_dataset,
    DIVIDE(
        bitcoin_dataset[High]-bitcoin_dataset[Low],
        bitcoin_dataset[Open]
    ) * 100
)
```

---

## 🔍 Key Insights

### 📌 Bitcoin Demonstrated Strong Long-Term Growth

Despite significant market corrections, Bitcoin's price trajectory has consistently moved upward over time.

### 📌 Volatility Is a Core Characteristic

Periods of exceptional returns were often accompanied by increased market risk.

### 📌 Market Cycles Are Clearly Visible

The dashboard captures major phases of expansion and correction, helping users understand investor sentiment shifts.

### 📌 Data-Driven Decisions Matter

Interactive analysis enables users to move beyond speculation and interpret market behavior through evidence.

---

## 🚀 Future Enhancements

Planned improvements include:

* Candlestick Pattern Detection
* Average Monthly Return Heat Maps
* Bitcoin Forecasting Models
* Live API Integration
* BTC vs Gold Comparative Analysis
* Risk and Return Analytics

---

## 📁 Repository Structure

```text
Bitcoin-Market-Analysis-PowerBI/
│
├── Bitcoin_Market_Analysis.pbix
├── bitcoin_dataset.csv
├── dashboard_preview.png
├── README.md
├── LICENSE
│
└── assets/
```

---

## 👨‍💻 About the Author

### Prasanth E

Aspiring Data Analyst passionate about transforming raw data into meaningful business insights through visualization and analytics.

### Skills Demonstrated

* Power BI Development
* DAX Calculations
* Data Storytelling
* Financial Analytics
* Dashboard Design
* GitHub Documentation

---

### ⭐ If you found this project interesting, consider giving this repository a star.
