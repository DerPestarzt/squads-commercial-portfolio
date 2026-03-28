---
task: anomalyDetection()
responsavel: "Ada"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: financial_dataset
    tipo: string
    obrigatorio: true
Saida:
  - nome: anomaly_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate financial dataset structure
  - Scan for duplicates, gaps, and outliers
  - Classify anomalies by severity
  - Generate investigation recommendations
---

# Task: Anomaly Detection

## Overview

Scan a financial dataset for anomalies including duplicates, gaps, statistical outliers, and unusual patterns. Classify each anomaly by severity and provide investigation recommendations.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `financial_dataset` | YES | Financial transactions or records to analyze |
| `period` | NO | Analysis period (default: full dataset) |
| `sensitivity` | NO | Detection sensitivity: low, medium, high (default: medium) |
| `focus_areas` | NO | Specific anomaly types to prioritize |
| `known_exceptions` | NO | Known legitimate exceptions to exclude |

---

## Execution Steps

1. **Data Profiling** — Compute basic statistics (count, mean, median, std dev, min, max).
2. **Duplicate Detection** — Identify potential duplicate transactions.
3. **Gap Detection** — Find missing sequential numbers or date gaps.
4. **Statistical Outlier Detection** — Apply z-score and standard deviation analysis.
5. **Benford's Law Analysis** — Test first-digit distribution against expected distribution.
6. **Pattern Analysis** — Identify unusual patterns (timing, frequency, concentration).
7. **Rule-Based Checks** — Apply rule-based detection (round numbers, split transactions, thresholds).
8. **Severity Classification** — Classify each anomaly by severity.
9. **Report Generation** — Compile the anomaly report with investigation recommendations.

---

## Output

### Anomaly Report

1. **Scan Summary** — Dataset description, transaction count, anomaly count by severity
2. **Anomalies** — Each anomaly includes:
   - Severity: CRITICAL / HIGH / MEDIUM / LOW
   - Detection method: Statistical / Rule-Based / Pattern
   - Confidence: HIGH / MEDIUM / LOW
   - Description of the anomaly
   - Affected transactions (count and total amount)
   - Possible legitimate explanations
   - Investigation recommendation
3. **Statistical Summary** — Dataset statistics (mean, median, std dev, etc.)
4. **Benford's Law Analysis** — First-digit distribution comparison (if applicable)
5. **Recommendations** — Priority investigation items and process improvements

### Severity Classification

| Severity | Criteria |
|----------|----------|
| CRITICAL | Potential material misstatement, possible fraud indicators, large amounts |
| HIGH | Significant discrepancies, patterns suggesting control weaknesses |
| MEDIUM | Notable deviations worth investigating, moderate amounts |
| LOW | Minor irregularities, potential process improvements |

---

## Quality Criteria

- [ ] Financial disclaimer present at top and bottom
- [ ] All anomalies classified by severity
- [ ] Detection method and confidence stated for each anomaly
- [ ] Possible legitimate explanations considered
- [ ] Investigation recommendations are specific and actionable
- [ ] Statistical summary included
- [ ] No accusations of fraud (flag for investigation only)
- [ ] Professional review recommended
