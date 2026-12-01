# Automated Bank Reconciliation Using Excel & Power Query

## 1. Project Overview

This project demonstrates how Microsoft Excel and Power Query can be used to streamline the bank reconciliation process through data cleaning, transaction matching, exception identification and reconciliation reporting.

The project uses synthetic bank statement and cashbook data for October 2026 to simulate a practical accounting and audit reconciliation exercise.

## 2. Project Objectives

- Automate the comparison of bank statement and cashbook transactions.
- Identify matched and unmatched transactions.
- Detect potential duplicate transactions.
- Identify reconciling items requiring further investigation.
- Improve the efficiency and accuracy of reconciliation procedures.
- Present reconciliation results in a structured reporting format.

## 3. Tools and Technologies

- Microsoft Excel
- Power Query
- Excel formulas
- PivotTables and data analysis techniques

## 4. Methodology

The project followed these key stages:

**Stage 1: Data Preparation**
- Imported bank statement and cashbook records.
- Cleaned and standardised transaction descriptions and references.
- Prepared transaction amounts for comparison.

**Stage 2: Transaction Matching**
- Developed matching keys using transaction references and signed amounts.
- Applied one-to-one matching logic to avoid matching a single transaction multiple times.
- Classified transactions according to their matching status.

**Stage 3: Exception Identification**
- Identified bank-only transactions.
- Identified cashbook-only transactions.
- Investigated potential duplicate transactions.
- Identified bank charges, direct debits, unpresented cheques and deposits in transit.

**Stage 4: Reconciliation Reporting**
- Prepared bank and cashbook reconciliation schedules.
- Summarised matched and unmatched transactions.
- Presented key reconciliation findings for review.

## 5. Key Results

The matching exercise produced the following results:

| Metric | Result |
|---|---:|
| Bank statement records | 56 |
| Cashbook records | 55 |
| Matched transactions | 50 |
| Bank-side exceptions | 6 |
| Cashbook-side exceptions | 5 |

The bank-side exceptions include five bank-only items and one excess occurrence of a potential duplicate transaction.

Other identified items included:
- Bank charges totalling ₦5,950.
- Direct debit of ₦8,500.
- Potential duplicate transaction of ₦22,000.
- Unpresented cheques totalling ₦45,500.
- Deposits in transit totalling ₦73,500.
- Pending transfer of ₦22,000.

These items require appropriate supporting documentation and review before final adjustment.

## 6. Key Learning Outcomes

Through this project, I developed practical experience in:

- Data cleaning and transformation using Power Query.
- Building transaction matching logic.
- Performing bank and cashbook reconciliations.
- Identifying duplicate and unmatched transactions.
- Investigating reconciliation differences.
- Presenting financial data for review and decision-making.

## 7. Important Notes

This is an independent portfolio project using synthetic data. It does not contain confidential client or employer information.

The original dataset did not include opening and closing balances. Accordingly, the project focuses on transaction-level reconciliation and exception identification rather than claiming a fully verified closing bank balance.

Potential reconciling items are subject to supporting evidence and review.

## 8. Project File

[Download/View the Excel Project Workbook](https://1drv.ms/x/c/C43898D0A6817248/IQBt8U_iNb5KT4Oc5DjMW8n6ARQjJyL4ympoVGVIyMY6cb0?e=ZVn22B)

---

**Author:** Akinwumi Oluwashola Anthony  
**Professional Background:** ACA | Finance | External Audit  
**Project Area:** Financial Data Analytics
