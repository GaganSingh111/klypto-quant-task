# NIFTY Options Quant Task – Klypto

## Project Overview
This project is submitted as part of the Klypto Quant take-home task.  
The goal of the task is to analyze NIFTY spot and options data and build a structured pipeline that can later be extended into a full trading and regime-based system.

Due to time and data constraints, the focus of this submission is on building a **clean and correct foundation** rather than implementing every advanced component mentioned in the task.

---

## Data Sources
All data used in this project is taken from **official NSE historical data**:
- NIFTY Spot (daily OHLC data)
- NIFTY Options (historical ATM strikes)

No synthetic data or third-party datasets were used.

---

## What Has Been Implemented
The following components are completed in this submission:

- Loading and cleaning NSE spot and options data  
- Standardizing column names and timestamps  
- Dynamic ATM strike calculation using spot prices  
- Merging spot and options data  
- Basic feature engineering, including:
  - Distance from ATM
  - Open Interest strength
  - Simple market direction
  - Regime proxy (Range vs Trend)
- Saving clean and processed datasets for further use

The notebooks are structured to be easy to understand and reproducible.

---

## Assumptions and Limitations
The task specification includes intraday 5-minute data, ATM± strikes, Greeks, HMM-based regime detection, strategy backtesting, and machine learning models.

However, while working on the task, the following limitations were observed:

- NSE historical data does not provide bulk intraday 5-minute data for spot, futures, and multiple option strikes together
- ATM±1 and ATM±2 strikes cannot be reliably fetched for historical intraday data without broker APIs
- Greeks and implied volatility require precise intraday IV data
- Backtesting without execution prices, slippage, and transaction costs would not be realistic
- Machine learning models require proper trade labels to avoid overfitting

Instead of approximating or fabricating unavailable data, these components have been **intentionally scoped as future extensions**.

---

## Project Structure
- `notebooks/1_data_acquisition.ipynb`  
  Data loading, cleaning, and ATM calculation

- `notebooks/2_feature_engineering.ipynb`  
  Feature engineering and basic regime logic

- `data/processed/options_base.csv`  
  Cleaned base dataset

- `data/processed/final_features.csv`  
  Final feature-engineered dataset

---

## How This Can Be Extended
With access to broker APIs (such as Kite Connect or Breeze), this project can be extended to:
- Fetch intraday 5-minute data
- Handle futures rollover properly
- Compute Greeks and implied volatility
- Apply HMM-based regime detection
- Implement regime-filtered strategies
- Add machine learning-based signal filtering

The current structure is designed to support these additions without major refactoring.

---

## Final Note
This submission focuses on correctness, clarity, and honest handling of real-world data constraints.  
The intention is to demonstrate structured thinking and a solid foundation that can be built upon further.
