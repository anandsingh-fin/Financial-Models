# TCS Financial Model - 3 Statement Model + DCF Valuation

A complete Equity Research Financial Model built from scratch for **Tata Consultancy Services Ltd (TCS)** in Google Sheets.

This model covers historical analysis from FY21 to FY26 and forecast from FY27E to FY30E, followed by DCF Valuation, Sensitivity Analysis, and a live Scenario Analysis tool.

**Live Google Sheet:** https://docs.google.com/spreadsheets/d/1cg2udbo8OkpTXmFgb1jsfpF4OAbd_9u6ioohboM3tQs/edit?usp=sharing

> Note: Open the Google Sheet link to see the live model with automatic CMP update using GOOGLEFINANCE.

## Project Overview

- **Company:** Tata Consultancy Services Ltd (TCS)
- **Sector:** IT Services
- **Exchange:** 【entity-NSE¦canonical_name=NSE】: TCS
- **Shares Outstanding:** 361.81 Cr
- **Model Type:** 3-Statement Model + DCF Valuation
- **Forecast Period:** FY27E - FY30E
- **Historical Period:** FY21 - FY26
- **Source:** Screener.in, Annual Reports FY21-FY26

## Model Structure

The model contains the following sheets:

### 1. Cover
- Company overview
- Live Current Market Price (CMP) using `GOOGLEFINANCE("NSE:TCS","price")`
- Market Cap calculation
- Fair Value linked from DCF
- Upside / Downside %
- Automatic Recommendation Signal: BUY / HOLD / SELL

### 2. Assumptions
All key drivers in one place:
- Revenue Growth: 6.0%, 6.0%, 5.5%, 5.5% (FY27E-FY30E)
- EBITDA Margin: 25.5%, 25.5%, 26.0%, 26.0%
- Other Income: Rs. 5,000 Cr per year
- Depreciation Growth: 5%
- Debtor Days: 68, Inventory Days: 0, Creditor Days: 32
- Capex: Rs. 3,500 Cr per year
- Tax Rate: 25%
- Dividend Payout: 80%
- Risk Free Rate: 6.8%, Beta: 0.65, Market Return: 12%
- Terminal Growth Rate: 4%

### 3. P&L (Profit & Loss)
- Revenue, EBITDA, EBIT, PBT, PAT, EPS, Dividend
- Forecast linked to Assumptions sheet
- FY27E PAT: Rs. 53,503 Cr
- FY28E PAT: Rs. 56,532 Cr

### 4. BS (Balance Sheet)
- Simplified Balance Sheet as per Screener.in format
- Equity Capital, Reserves, Borrowings, Other Liabilities
- Fixed Assets, CWIP, Investments, Other Assets
- Reserves forecast: Previous Reserves + PAT - Dividend
- Balance Sheet is balanced for all forecast years

### 5. Cash Flow
- Cash from Operating Activity (CFO)
- Cash from Investing Activity (CFI)
- Cash from Financing Activity (CFF)
- Net Cash Flow and Free Cash Flow
- CFO / EBITDA conversion based on historical average (~95%)
- FY27E Free Cash Flow: Rs. 64,946 Cr

### 6. DCF (Discounted Cash Flow Valuation)
- Free Cash Flow: FY27E Rs. 64,946 Cr, FY28E Rs. 68,012 Cr, FY29E Rs. 72,940 Cr, FY30E Rs. 77,128 Cr
- Cost of Equity = Risk Free Rate + Beta x (Market Return - Risk Free Rate)
- WACC: 10.18% (Debt is negligible, so WACC = Cost of Equity)
- Terminal Value using Gordon Growth Method
- Enterprise Value: Rs. 11,02,579 Cr
- Equity Value: Rs. 10,91,296 Cr
- **Fair Value Per Share: Rs. 3,016**

### 7. Scenario Analysis
A separate what-if analysis tool built inside the DCF sheet:
- Yellow Input Cells: WACC % and Terminal Growth % - type any value
- Blue Output Cells: Fair Value, CMP (Live), Upside %, Signal
- Main model remains unchanged while testing different scenarios
- Automatic BUY / HOLD / SELL signal based on upside

Recommendation Logic:
- Upside > 15% : BUY
- Upside 0% to 15% : HOLD
- Upside < 0% : SELL

## Valuation Summary

| Particulars | Value |
| :--- | :--- |
| Enterprise Value | Rs. 11,02,579 Cr |
| Less: Debt | Rs. 11,283 Cr |
| Equity Value | Rs. 10,91,296 Cr |
| Shares Outstanding | 361.81 Cr |
| **Fair Value Per Share** | **Rs. 3,016** |

CMP and Upside in the live sheet update automatically using Google Finance, so Recommendation may change with market price.

## Key Insights

- TCS is a debt-free, asset-light, cash-generating company
- Reserves continue to grow even after 80% dividend payout
- Fixed Assets are declining as Depreciation > Capex, showing asset-light model
- CFO / EBITDA conversion is ~95%, showing high quality of earnings
- Around 80% of DCF value comes from Terminal Value, making valuation sensitive to WACC and Terminal Growth

## How To Use This Model

1. Open the Live Google Sheet link above
2. Check Cover sheet for live CMP, Fair Value, Upside and Signal
3. Change assumptions in Assumptions sheet to see impact on P&L, BS, Cash Flow and DCF
4. Use Scenario Analysis section in DCF sheet to test any WACC and Terminal Growth value without changing the main model
5. All forecast cells are formula-driven, no hard-coding in forecast period

## Tools Used

- Google Sheets
- GOOGLEFINANCE function for live price
- Screener.in for historical financials

## Disclaimer

This model is built for learning and educational purposes only. It is not investment advice. Assumptions are based on historical trends and analyst judgement. Please do your own research before making any investment decision.

## Author

Built as a learning project to understand 3-Statement Modelling, Valuation, and Equity Research from zero to complete DCF.
