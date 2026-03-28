# Workflow: Quick Forecast

## Overview

Generate a quick forecast for a single financial metric with 3 scenarios and confidence intervals.

**Estimated Duration:** < 5 minutes

---

## Pipeline

```
forecaster (analysis + projection) → report-builder (formatted output)
```

---

## Phases

### Phase 1: Analysis and Projection (forecaster) — ~3 min

**Objective:** Analyze historical data and generate 3-scenario projection.

**Steps:**
1. Analyze the provided historical data for the target metric.
2. Identify trends, seasonality, and growth patterns.
3. Define assumptions for each scenario (optimistic, base, pessimistic).
4. Generate projections for the requested period.
5. Calculate 80% and 95% confidence intervals for the base scenario.
6. Perform sensitivity analysis on 2-3 key variables.

**Output:** Raw forecast data with scenarios, intervals, and sensitivity

**Gate:** Proceed when projections and confidence intervals are calculated.

---

### Phase 2: Report Formatting (report-builder) — ~2 min

**Objective:** Format the forecast into a professional report.

**Steps:**
1. Format the projection table with all 3 scenarios.
2. Present confidence interval bands.
3. Visualize growth rates (MoM, YoY, CAGR).
4. Format sensitivity analysis table.
5. Compile key risks and recommendations.

**Output:** Formatted forecast report

**Gate:** Complete when report includes all required sections.

---

## Final Output

1. **Forecast Report** — 3-scenario projection with confidence intervals
2. **Key Metrics** — Growth rates and summary statistics
3. **Sensitivity Analysis** — Impact of key variable changes
4. **Recommendations** — Data-driven strategic insights

---

## Quality Gates

- [ ] Financial disclaimer present
- [ ] 3 scenarios included with distinct assumptions
- [ ] 80% and 95% confidence intervals calculated
- [ ] Assumptions explicitly stated
- [ ] Methodology described
- [ ] Sensitivity analysis included
- [ ] Professional review recommended
