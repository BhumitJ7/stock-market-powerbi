# 📊 Indian Stock Market — Power BI Dashboard

![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 🎯 Project Overview

An interactive 3-page Power BI dashboard analyzing NSE India stock market data.
Built to demonstrate end-to-end data analyst skills: data modeling, DAX, and business storytelling.

---

## 📂 Project Structure

```
stock-market-powerbi/
├── 📊 StockMarket_Dashboard.pbix     ← Main Power BI file
├── 📁 dax/
│   └── all_measures.dax              ← All 20+ DAX measures
├── 📁 theme/
│   └── stock_dark_theme.json         ← Custom dark theme
├── 📁 outputs/
│   ├── page1_executive_summary.png
│   ├── page2_stock_performance.png
│   └── page3_market_trends.png
├── 📄 DASHBOARD_BUILD_GUIDE.md       ← Step-by-step build instructions
└── README.md
```

---

## 📋 Dashboard Pages

### Page 1: Executive Summary
- 5 KPI Cards (Trading Days, Stocks, Avg Return, Bullish %, Volume)
- Top 10 Stocks by Average Price
- Bullish vs Bearish Donut Chart
- Daily Return Distribution
- Stock Performance Summary Table

### Page 2: Stock Deep Dive
- Interactive Stock Selector (Slicer)
- Price Trend with Volume (Combo Chart)
- 30-Day & 90-Day Moving Averages
- Monthly Returns Heatmap
- Top 10 Best Trading Days

### Page 3: Market Trends
- Yearly Volume Trend (Area Chart)
- Volume Distribution Treemap
- Return by Day of Week
- Monthly Seasonality Pattern
- High vs Normal Volume Comparison
- Market Breadth Over Time

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development |
| DAX | Calculated measures & KPIs |
| Power Query (M) | Data transformation |
| JSON Theme | Custom dark visual styling |

---

## 💡 Key DAX Measures (20+)

- `Avg Daily Return %` — Average return across all stocks/days
- `Bullish Day %` — % of days stocks closed higher than open
- `Total Return %` — First-to-last price performance
- `MA 30 Day / MA 90 Day` — Rolling moving averages
- `Stock Volatility` — Std deviation of daily returns
- `YoY Volume Change %` — Year-over-year volume growth
- `Price Momentum` — Above/Below MA signal

---

## 📊 Dataset

- **Source:** Kaggle — NIFTY50 Stock Market Data
- **Records:** ~50,000+ rows
- **Period:** 2000–2021
- **Stocks:** NSE NIFTY 50 companies

---

## 🔗 Related Projects (Full Analytics Pipeline)

| Step | Project | Skills |
|---|---|---|
| 1️⃣ Extract | [SQL Analysis](https://github.com/BhumitJ7/-stock-market-sql-analysis) | SQL, Window Functions, CTEs |
| 2️⃣ Analyze | [Python EDA](https://github.com/BhumitJ7/stock-market-python-eda) | Pandas, NumPy, Seaborn |
| 3️⃣ Visualize | **This Project** | Power BI, DAX, Dashboards |

---

## 👤 Author

**Bhumit Vasava**
MSc Mathematics & Computing — IIT Bhilai
[LinkedIn](https://linkedin.com/in/bhumit-vasava-420102301) | [GitHub](https://github.com/BhumitJ7)

---

## 📝 License

This project is open source. Feel free to use, modify, and learn from it!
