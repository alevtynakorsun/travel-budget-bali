# TravelBudget: Bali Trip Expense Analysis

A Python learning project for cleaning and analyzing travel
expenses using CSV, Excel, SQLite, and the NBU API

## Goal

Validate data quality, convert transaction amounts to Ukrainian
hryvnias, and compare actual spending with the total trip budget
and category budgets

Trip dates: March 21 – April 14, 2026

## Tools

- Python
- pandas
- requests
- sqlite3
- Google Colab

## Data Sources

- CSV — transactions in IDR, USD, EUR, and UAH
- Excel — the total trip budget and category budgets
- SQLite — category mappings and trip details
- NBU API — official exchange rates for transaction dates

## Data Processing

- Remove exact duplicate records
- Validate required fields, currencies, amounts, and dates
- Check that transactions belong to a known trip
- Standardize categories using a reference table
- Convert Boolean fields while preserving unknown values
- Retrieve exchange rates with checks for HTTP status,
  non-empty responses, and matching currency codes
- Convert amounts to UAH using exchange rates per currency unit
- Account for refunds
- Analyze spending by category, day, and medical event
- Export results to CSV and validate the saved data

## Project Structure

- TravelBudget.ipynb — code, explanations, and analysis results
- raw/ — source CSV, Excel, and SQLite files
- processed/ — cleaned data and reports

## How to Run

1. Upload the TravelBudget folder to Google Drive
2. Open TravelBudget.ipynb in Google Colab
3. Check the file paths and filenames in the code
4. Make sure the TravelBudget folder contains a processed folder
5. Run all cells from top to bottom and allow Google Drive
   access when prompted

The notebook currently uses this path:
`/content/drive/MyDrive/TravelBudget/`

An internet connection is required to retrieve exchange rates

A full run sends new requests to the NBU API and overwrites
the output CSV files

## Key Results

- Input data — 93 records
- Removed 4 duplicate records
- Rejected 9 invalid records
- Included 80 transactions in the analysis
- Total spending after refunds — UAH 120,579.95
- Total budget — UAH 90,000
- Budget overrun — UAH 30,579.95, or 33.98%
- Largest budget overrun in UAH — accommodation:
  UAH 22,025.56
- Spending associated with two medical events, including
  related transportation — UAH 15,882.05, or 13.17%
  of total spending

## Output Files

The processed folder contains:

- expenses_clean.csv — cleaned transactions and calculated amounts
- expenses_rejected.csv — rejected records
- fx_rates.csv — retrieved foreign exchange rates
- category_comparison.csv — budget versus actual spending
  by category
- daily_spending.csv — spending by day
- medical_event_spending.csv — spending by medical event

## Data Origin and Limitations

Expenses, budgets, and merchant names are synthetic training data
Medical expenses do not represent actual invoices

The trip dates are from my actual trip

Currency conversion uses official NBU exchange rates
Actual bank exchange rates and fees may differ

The results demonstrate analysis of a training dataset
and do not represent the actual cost of my trip
