---
task: financialForecast()
responsavel: "Felix"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: historical_data
    tipo: string
    obrigatorio: true
  - nome: projection_period
    tipo: string
    obrigatorio: true
Saida:
  - nome: forecast_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate historical data completeness
  - Generate optimistic, base, and pessimistic scenarios
  - Calculate confidence intervals
  - Include sensitivity analysis on key assumptions
---

# Task: Financial Forecast

## Overview

Generate a 3-scenario financial projection (optimistic, base, pessimistic) with confidence intervals, stated assumptions, and sensitivity analysis.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `historical_data` | YES | Historical financial data (minimum 3 periods recommended) |
| `projection_period` | YES | Number of months/quarters to project |
| `metric` | NO | Specific metric to forecast (default: revenue) |
| `assumptions` | NO | User-provided assumptions to incorporate |
| `known_events` | NO | Planned events that will impact projections (new product, price change, etc.) |
| `growth_drivers` | NO | Key growth drivers and constraints |

---

## Execution Steps

1. **Data Analysis** — Analyze historical data for trends, seasonality, and growth patterns.
2. **Assumption Definition** — Define assumptions for each scenario.
3. **Methodology Selection** — Choose appropriate forecasting method based on data characteristics.
4. **Base Projection** — Generate the base (most likely) scenario.
5. **Optimistic Scenario** — Adjust for favorable conditions.
6. **Pessimistic Scenario** — Adjust for adverse conditions.
7. **Confidence Intervals** — Calculate 80% and 95% confidence intervals for base scenario.
8. **Sensitivity Analysis** — Test impact of key variable changes.
9. **Report Compilation** — Generate the forecast report.

---

## Output

### 3-Scenario Forecast

1. **Parameters** — Metric, historical period, projection period, methodology, currency
2. **Assumptions** — Explicit assumptions for each scenario
3. **Projections Table** — Monthly/quarterly figures for all 3 scenarios
4. **Confidence Intervals** — 80% and 95% bands for base scenario
5. **Growth Rates** — MoM, QoQ, YoY, CAGR by scenario
6. **Sensitivity Analysis** — Impact table for key variables at +/- 10% and 20%
7. **Key Risks** — Factors that could push results outside forecast range
8. **Recommendations** — Data-driven strategic recommendations

---

## Quality Criteria

- [ ] Financial disclaimer present at top and bottom
- [ ] 3 scenarios included (optimistic, base, pessimistic)
- [ ] Assumptions explicitly stated for each scenario
- [ ] 80% and 95% confidence intervals included
- [ ] Methodology described
- [ ] Sensitivity analysis included
- [ ] Growth rates calculated
- [ ] Key risks identified
- [ ] Professional review recommended
