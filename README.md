# 📈 Stock Price Prediction — AI/ML Internship Task 2  
DevelopersHub Corporation — AI/ML Engineering Internship

## 📘 Overview  
This project is part of **Task 2** of the DevelopersHub AI/ML Engineering Internship.  
The objective is to predict the **next day’s closing price** of a stock using historical market data retrieved from **Yahoo Finance** via the `yfinance` library.

The task demonstrates skills in:
- Time-series data handling  
- Regression modeling  
- Data visualization  
- API-based data fetching  
- Model evaluation  

---

## 🗂 Dataset  
The dataset is downloaded automatically using the `yfinance` Python library.

Example Stock Used: **Apple (AAPL)**  
Data Columns:
- Open  
- High  
- Low  
- Close  
- Volume  

Target Column:
- **Next day’s Close price** (`Target_Close`)

---

## 🛠 Technologies & Libraries  
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-Learn  
- yfinance  
- Jupyter Notebook  

---

## 📌 Project Workflow  

### **1. Data Loading**  
Historical stock data is downloaded using:

```python
import yfinance as yf
data = yf.download("AAPL", start="2020-01-01", end="2024-12-31")
