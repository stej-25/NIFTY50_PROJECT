# NIFTY50 Historical Stock Market Analysis

## 📌 Overview
This project analyzes historical NIFTY50 stock market data by:
- Reading and combining multiple CSV files of individual stocks.
- Cleaning and standardizing columns.
- Performing descriptive analysis.
- Generating visualizations and performance summaries.

## 🗂 Project Workflow
1. **Data Loading**  
   - Reads all `.csv` files in the working directory.  
   - Adds a `_source_file` column to track stock symbols.

2. **Data Cleaning**  
   - Standardizes column names.  
   - Ensures `symbol` and `date` columns exist and are properly formatted.  
   - Converts OHLC and volume columns to numeric.  
   - Removes invalid or duplicate rows.

3. **Analysis & Visualization**  
   - Price trends over time.  
   - Summary statistics for each stock.  
   - Total returns calculation.  
   - Matplotlib & Seaborn visualizations.

4. **Outputs**  
   - Cleaned combined dataset.  
   - Analysis plots saved in the `nifty50_outputs/` directory.

## ⚙️ Requirements
Install the dependencies with:
```bash
pip install pandas numpy matplotlib seaborn
```

## ▶️ Usage
1. Place your NIFTY50 CSV files in the project directory.  
2. Open and run the Jupyter Notebook:
```bash
jupyter notebook nifty50_project.ipynb
```
3. View generated plots and results in `nifty50_outputs/`.

## 📁 Example Output Files
- `nifty50_outputs/price_trends.png` – Price trends per stock.  
- `nifty50_outputs/returns_summary.csv` – Percentage returns summary.  

## 📌 Notes
- CSV files should contain at least `date`, `open`, `high`, `low`, `close`, and `volume` columns.  
- The project auto-detects common date column names (`date`, `timestamp`, `trade_date`).
