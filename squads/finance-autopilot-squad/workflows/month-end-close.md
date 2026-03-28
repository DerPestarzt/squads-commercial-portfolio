# Workflow: Month-End Close

## Overview

End-to-end month-end closing workflow: reconcile accounts, detect anomalies, generate financial reports, and analyze budget variance.

**Estimated Duration:** < 12 minutes

---

## Pipeline

```
reconciliation → anomaly-detection → report-generation → variance-analysis
```

---

## Phases

### Phase 1: Reconciliation (reconciler) — ~3 min

**Objective:** Reconcile all accounts for the closing period.

**Steps:**
1. Reconcile bank statements against internal records.
2. Identify all unmatched transactions.
3. Compute discrepancies and adjusted balances.
4. Flag items requiring investigation before close.

**Output:** Reconciliation report with matched/unmatched items

**Gate:** Proceed when reconciliation is complete. Critical unmatched items flagged but do not block.

---

### Phase 2: Anomaly Detection (anomaly-detector) — ~3 min

**Objective:** Scan the period's transactions for anomalies before reporting.

**Steps:**
1. Run statistical outlier detection on the period's transactions.
2. Check for duplicate transactions.
3. Verify sequential completeness (no gaps).
4. Apply Benford's Law analysis if sufficient transaction volume.
5. Flag unusual patterns (timing, amounts, concentrations).

**Output:** Anomaly report with severity classifications

**Gate:** Proceed when scan is complete. CRITICAL anomalies flagged for investigation but do not block reporting.

---

### Phase 3: Financial Reporting (report-builder) — ~4 min

**Objective:** Generate the period's financial statements.

**Steps:**
1. Generate Income Statement (DRE) with prior period comparison.
2. Generate Balance Sheet with prior period comparison.
3. Generate Cash Flow Statement.
4. Calculate financial ratios (liquidity, profitability, efficiency, leverage).
5. Include notes on reconciliation issues and anomalies detected.

**Output:** Income Statement + Balance Sheet + Cash Flow + Ratio Analysis

**Gate:** Proceed when all statements are generated and cross-validated (balance sheet balances, cash flow reconciles to cash position).

---

### Phase 4: Variance Analysis (report-builder) — ~2 min

**Objective:** Compare actual results against budget.

**Steps:**
1. Align actual results to budget line items.
2. Calculate variances (absolute and percentage).
3. Classify as favorable/unfavorable.
4. Identify and analyze material variances.
5. Compute YTD cumulative position.

**Output:** Budget vs. Actual variance report

**Gate:** Complete when variance analysis covers all budget lines.

---

## Final Output

1. **Reconciliation Report** — Account reconciliation with discrepancies
2. **Anomaly Report** — Detected anomalies with severity and investigation needs
3. **Income Statement** — Current and comparative periods
4. **Balance Sheet** — Current and comparative periods
5. **Cash Flow Statement** — Operating, investing, financing activities
6. **Financial Ratios** — Key ratios with interpretation
7. **Budget vs. Actual** — Variance analysis with explanations
8. **Executive Summary** — One-page month-end overview for leadership

---

## Quality Gates

- [ ] Financial disclaimer appears in every output document
- [ ] Reconciliation complete before reporting
- [ ] Anomalies flagged before finalizing reports
- [ ] Financial statements cross-validated (BS balances, CF reconciles)
- [ ] Comparative periods included
- [ ] Financial ratios calculated and interpreted
- [ ] Material variances analyzed with explanations
- [ ] Professional review recommended in every document
