Trade Reconciliation (Excel)

An automated Microsoft Excel reconciliation model built to cross-check internal equity trade logs against broker execution receipts and isolate discrepancies for audit review.

Project Overview

In financial operations, manual trade logging can result in quantity mismatches, execution price variances, missing trades, or wrong broker assignments. This workbook compares internal records against external broker statements across multiple Indian brokerage platforms (Zerodha, ICICI Securities, HDFC Securities, Kotak Neo, and Morgan Stanley India) to automatically flag anomalies.

Workbook Structure

1. My_Records: Internal trade ledger capturing Trade_ID, Trade_Date, NSE ticker (Stock), Action (BUY/SELL), Broker, Quantity, Price (INR ₹), and Total_Money.
2. Broker_Receipt: External execution records received from brokers used as the source of truth for verification.
3. Mistakes: Exception report isolating mismatched records, calculation discrepancies, or missing trade IDs requiring investigation.

Key Excel Techniques Used

• Cross-Sheet Lookup & Matching: INDEX/MATCH (or VLOOKUP / COUNTIF) to align internal Trade_ID entries with Broker_Receipt records.
• Variance & Exception Checks: Conditional logic (IF, AND, OR) to detect differences in quantity, execution price, trade action, or total settlement value.
• Financial Audit Formatting: Standardized INR (₹) currency formatting and structured tabular layouts for clean exception reporting.

How to Use

1. Download the .xlsx file and open it in Microsoft Excel.
2. Paste or update internal trade entries in My_Records and broker statements in Broker_Receipt.
3. Review the Mistakes tab to inspect flagged discrepancies and variance amounts.
