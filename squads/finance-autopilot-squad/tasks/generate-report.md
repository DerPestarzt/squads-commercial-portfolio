---
task: generateReport()
responsavel: "Remy"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: financial_data
    tipo: string
    obrigatorio: true
  - nome: report_type
    tipo: string
    obrigatorio: true
  - nome: period
    tipo: string
    obrigatorio: true
Saida:
  - nome: financial_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate financial data and report type
  - Format report according to selected type
  - Include comparative periods analysis
  - Calculate and include financial ratios
---

# Task: Generate Report

## Overview

Generate a formatted financial report (Income Statement, Balance Sheet, Cash Flow, or Budget vs. Actual) with comparative periods and ratio analysis.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `financial_data` | YES | Financial data for the reporting period |
| `report_type` | YES | income_statement, balance_sheet, cash_flow, or budget_vs_actual |
| `period` | YES | Reporting period (month, quarter, year) |
| `comparison_period` | NO | Prior period for comparison (default: prior equivalent period) |
| `reporting_standard` | NO | IFRS, GAAP, or BR-GAAP (default: IFRS) |
| `include_ratios` | NO | Include financial ratios (default: true) |

---

## Execution Steps

1. **Data Validation** — Verify financial data completeness and consistency.
2. **Classification** — Classify items according to the reporting standard.
3. **Calculation** — Compute subtotals, totals, and derived figures.
4. **Comparison** — Calculate period-over-period variances.
5. **Ratios** — Compute relevant financial ratios.
6. **Analysis** — Generate key observations and trends.
7. **Report Formatting** — Produce the formatted report.

---

## Output by Report Type

### Income Statement (DRE)
- Net Revenue
- (-) Cost of Goods Sold / Services
- = Gross Profit (Gross Margin %)
- (-) Operating Expenses (by category)
- = EBITDA (EBITDA Margin %)
- (-) Depreciation and Amortization
- = EBIT (Operating Margin %)
- (+/-) Financial Result
- = EBT
- (-) Income Tax
- = Net Income (Net Margin %)

### Balance Sheet
- Current Assets (cash, receivables, inventory, prepaid)
- Non-Current Assets (PP&E, intangibles, investments)
- Total Assets
- Current Liabilities (payables, short-term debt, accruals)
- Non-Current Liabilities (long-term debt, provisions)
- Total Liabilities
- Shareholders' Equity (capital, reserves, retained earnings)

### Cash Flow Statement
- Operating Activities (indirect method: net income + adjustments + working capital)
- Investing Activities (capex, acquisitions, disposals)
- Financing Activities (debt, equity, dividends)
- Net Change in Cash
- Opening Cash Balance
- Closing Cash Balance

### Budget vs. Actual
- Line-by-line comparison (budget, actual, variance absolute, variance %)
- Favorable/Unfavorable classification
- YTD cumulative analysis
- Variance explanations

---

## Quality Criteria

- [ ] Financial disclaimer present at top and bottom
- [ ] Reporting standard stated (IFRS/GAAP/BR-GAAP)
- [ ] Comparative period included
- [ ] All subtotals and totals verified (balance sheet balances, cash flow reconciles)
- [ ] Financial ratios included with interpretation
- [ ] Variances classified as favorable/unfavorable
- [ ] Data quality issues flagged
- [ ] Professional review recommended
