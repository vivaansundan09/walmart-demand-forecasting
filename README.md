# Walmart Demand Forecasting & Stock-out Analysis   
A complete end-to-end data analysis project using real Walmart retail data to forecast weekly sales, detect stock out risk, quantify revenue loss,and generate store-level reorder recommendations.   
---  
##  Project Overview   
Retail stock outs are a silent revenue killer. This project simulates the work of a retail data analyst tasked with identifying which Walmart stores are most vulnerable to stock outs, how much revenue is at risk,and what inventory thresholds should trigger restocking.   
**Dataset ** Walmart Store Sales Forecasting – Kaggle   **Records** 6,435 weekly sales observations across 45 stores 2010–2012   
---  
##   Key Findings   
* **Store 23** had the highest stock-out risk with  **6 stock-out events** and **3.85M in estimated lost revenue**   
* **Holiday weeks ** consistently drove sales spikes of 15–30%,increasing stock-out probability   
* **Top 10 at-risk stores collectively**  faced over **18M in potential lost revenue**   
* Rolling average stock-out detection flagged stores where weekly sales dropped 20%below their 4-week average   
* Safety stock and reorder points were calculated per store using demand variability and a 95% service level   
  
---  
##  🛠️ Tools & Libraries   
|  Tool <br>|  Purpose <br>|
|----------|----------|
|  Python <br>|  Core language <br>|
|  Pandas <br>|  Data wrangling & aggregation <br>|
|  NumPy <br>|  Statistical calculations <br>|
|  Matplotlib <br>|  Custom visualizations <br>|
|  Seaborn <br>|  Heatmaps & distribution plots <br>|
|  Prophet <br>|  Time-series demand forecasting <br>|
|  Jupyter Notebook <br>|  Analysis environment <br>|
  
  
  
---  
## Project Structure   
walmart-demand-forecasting/   
│   
├── Walmart\_Data\_Analysis.ipynb   \# Full analysis notebook   
├── Walmart.csv                   \# Dataset \(or download from Kaggle link above\)   
├── requirements.txt              \# Python dependencies   
└── README.md                     \# Project documentation   
  
---  
##  Analysis Sections   
1. **Exploratory Data Analysis EDA** —Sales distribution,store comparisons,holiday vs non-holiday patterns   
2. **Time-Series Forecasting** — Prophet model with custom holiday effects to predict future demand   
3. **Stockout Detection** — Rolling average method to flag weeks where sales fell dangerously low   
4. **Revenue Loss Quantification** — Estimated lost revenue per store during stockout periods   
5. **Safety Stock** **&** **Reorder Engine** — Per-store safety stock and reorder point calculations using demand std deviation   
  
---  
##  ▶️ How to Run   
\# 1\. Clone the repository   
git clone https://github.com/vivaansundan09/walmart-demand-forecasting.git   
cd walmart-demand-forecasting   
  
\# 2\. Install dependencies   
pip install -r requirements.txt   
  
\# 3\. Add the dataset   
\# Download Walmart\.csv from Kaggle and place it in the project folder   
  
\# 4\. Launch the notebook   
jupyter notebook Walmart\_Data\_Analysis.ipynb   
  
---  
##  💡 Business Recommendations   
* Stores 23, 10, and 18 should be prioritized for inventory review before peak seasons   
* Implement automated reorder triggers at the calculated reorder points to prevent future stock outs   
* Holiday demand surges should be incorporated into procurement planning at least 4 weeks in advance   
  
---  
##  👤 Author   
**Vivaan Sundan ** Aspiring Data Analyst|Python•SQL•Data Visualization  LinkedIn • GitHub   
  
  
