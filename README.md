# 📈 Retail Sales Forecasting with Meta Prophet

An end-to-end time-series forecasting pipeline built using **Meta Prophet** and **Python** to predict weekly store sales for retail operations. Tested on historical Walmart store data, incorporating trend decomposition, weekly/yearly seasonality, and holiday promo effects.

---

## 🎯 Key Project Highlights
* **Model Accuracy:** Achieved a **3.57% MAPE** (Mean Absolute Percentage Error) on unseen test data.
* **Architecture:** Multiplicative seasonality model enhanced with external binary holiday regressors.
* **Deployment Platform:** Google Colab / Python 3.10+

---

## 📊 Forecast Results

![Actual vs Forecasted Sales](forecast_plot.png)

### Model Accuracy Metrics
| Metric | Value |
| :--- | :--- |
| **MAPE (Mean Absolute Percentage Error)** | **3.57%** |
| **Model** | Meta Prophet (Multiplicative Seasonality) |
| **Evaluation Strategy** | 85% Train / 15% Test Chronological Split |

---

## 📁 Repository Structure
├── Sales_Forecasting_Project.ipynb   # Complete Google Colab Jupyter Notebook
├── Walmart_Sales.csv                 # Raw historical sales dataset
├── forecast_plot.png                 # Generated forecast comparison plot
└── README.md                         # Project documentation

## 🚀 How to Run
1. Open Google Colab at [colab.research.google.com](https://colab.research.google.com).
2. Upload `Sales_Forecasting_Project.ipynb` and `Walmart_Sales.csv`.
3. Run all cells sequentially to train the model and generate metrics and plots.
