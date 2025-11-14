# 📊 TCS Stock Market Analysis  
### End-to-End Technical Analysis & Feature Engineering  
**Project Lead:** Mohd Isaar  
**Organization:** Unified Mentor Pvt. Ltd. (Internship Project)  
**Analysis Period:** 2002–2021  

---

## 📌 Project Overview  
This project delivers a full-cycle technical analysis of **19 years of TCS stock data**, engineered for trend assessment, volatility insights, and predictive model readiness.  
The solution integrates **robust preprocessing, technical indicators, and analytics workflows** to support decision-driven financial insights.

---

## 📂 Folder Structure  
```
1. Data
   ├── tcs_stock_history.csv
   ├── tcs_stock_info.csv
   └── tcs_stock_action.csv

2. Note Book
   └── TCS_Stock_Analysis.ipynb  (main analysis notebook)

3. Documentation
   ├── Report.docx
   └── Visualizations/
```

---

## 📑 Dataset Summary  
- **tcs_stock_history.csv:** 4,463 daily records (OHLC, Volume, Dividends, Splits)  
- **tcs_stock_info.csv:** Company-level metadata  
- **tcs_stock_action.csv:** Dividend & split history  

Time Span: *Aug 12, 2002 – Sept 30, 2021*

---

## 🔧 Technical Implementation  
### Data Preprocessing
- Date-time standardization  
- Missing value handling (forward fill)  
- Chronological ordering  
- Data quality checks  

### Feature Engineering  
Includes 10+ technical indicators:  
- Moving Averages: MA7, MA21, MA50  
- Volatility Metrics: 21-day standard deviation  
- RSI (Momentum Indicator)  
- Volume Metrics: Volume_MA10, Volume Ratio  
- Price-Based Features: Daily Return, High-Low Spread, Price Change  

Final Dataset:
- **Original Columns:** 8  
- **Engineered Columns:** 18  
- **Missing Values:** 0  

---

## 📊 Analytical Capabilities  
- Multi-window trend analysis  
- Volatility and risk assessment  
- Volume-driven market behavior insights  
- Corporate action impact study  
- Long-term sector performance interpretation  

---

## 🛠️ Tech Stack  
- **Python**  
- **Pandas, NumPy**  
- **Matplotlib, Seaborn**  
- **Scikit-learn**  
- **Joblib**  

---

## 📦 Deliverables  
**Completed:**  
- Data ingestion & validation  
- Data cleaning  
- Technical indicator engineering  
- Quality assurance  

**Next Steps:**  
- Visualization dashboards  
- Correlation and statistical analysis  
- ML-based stock direction prediction  
- Backtesting & risk modeling  

---

## 🚀 Scalability  
This architecture supports:  
- Additional indicators (MACD, Bollinger Bands)  
- Multi-stock comparison  
- ML forecasting models (RF, XGBoost, LSTM)  
- Fundamental analysis integration  

---

## 📝 Credits  
Developed by **Mohd Isaar**  
As part of the **Unified Mentor Pvt. Ltd.** Internship Program  

---

## 📎 License  
This project is developed for educational and analytical purposes as part of an internship initiative.
