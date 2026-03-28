---
task: budgetAnalysis()
responsavel: "Remy"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: budget_planned
    tipo: string
    obrigatorio: true
  - nome: actual_results
    tipo: string
    obrigatorio: true
  - nome: period
    tipo: string
    obrigatorio: true
Saida:
  - nome: variance_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate budget and actual data by line item
  - Calculate variances (absolute and percentage)
  - Identify trends and significant deviations
  - Generate actionable recommendations
---

# Task: Budget Analysis

## Overview

Analyze budget planned vs. actual results to produce a variance analysis with explanations, trends, and actionable recommendations.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `budget_planned` | YES | Planned budget figures by line item |
| `actual_results` | YES | Actual financial results by line item |
| `period` | YES | Analysis period (month, quarter, year) |
| `prior_periods` | NO | Previous period actuals for trend analysis |
| `department_breakdown` | NO | Budget by department/cost center |
| `notes` | NO | Known factors affecting variances |

---

## Execution Steps

1. **Data Alignment** — Match budget line items to actual line items.
2. **Variance Calculation** — Compute absolute and percentage variances.
3. **Classification** — Classify variances as favorable or unfavorable.
4. **Materiality Assessment** — Identify material variances (above threshold).
5. **Trend Analysis** — Compare variances across periods if prior data available.
6. **Root Cause Analysis** — Analyze drivers of material variances.
7. **YTD Analysis** — Compute year-to-date cumulative variances.
8. **Report Compilation** — Generate the variance analysis report.

---

## Output

### Variance Analysis Report

1. **Summary**
   - Total budget vs. actual (revenue, expenses, net income)
   - Overall variance (absolute and percentage)
   - Number of favorable vs. unfavorable variances
   - Top 3 favorable and top 3 unfavorable variances

2. **Detailed Variance Table**

   | Line Item | Budget | Actual | Variance | Var % | F/U | Materiality |
   |-----------|--------|--------|----------|-------|-----|-------------|
   | Revenue | R$ | R$ | R$ | % | F/U | Material/Immaterial |

3. **Material Variance Analysis**
   - For each material variance: driver analysis, explanation, impact, corrective action

4. **YTD Cumulative Analysis**
   - Year-to-date budget vs. actual with cumulative variance

5. **Trend Analysis** (if prior periods available)
   - Variance trend over time
   - Improving/deteriorating classification

6. **Recommendations**
   - Budget adjustment suggestions
   - Cost control opportunities
   - Revenue enhancement opportunities

---

## Quality Criteria

- [ ] Financial disclaimer present at top and bottom
- [ ] All variances calculated correctly (actual - budget)
- [ ] Variances classified as favorable/unfavorable correctly
- [ ] Material variances identified and analyzed
- [ ] YTD cumulative analysis included
- [ ] Recommendations are specific and actionable
- [ ] Trend analysis included if prior periods available
- [ ] Professional review recommended
