---
task: reconciliation()
responsavel: "Rita"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: extract
    tipo: string
    obrigatorio: true
  - nome: records
    tipo: string
    obrigatorio: true
Saida:
  - nome: reconciliation_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate extract and records data formats
  - Match transactions by reference and amount
  - Identify unmatched and discrepancy items
  - Generate reconciliation summary report
---

# Task: Reconciliation

## Overview

Reconcile financial records against bank statements or external extracts to identify matched transactions, unmatched items, and discrepancies.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `extract` | YES | Bank statement or external extract (transactions with date, amount, reference) |
| `records` | YES | Internal accounting records (transactions with date, amount, reference) |
| `period` | NO | Reconciliation period (default: full dataset) |
| `tolerance` | NO | Amount matching tolerance (default: R$ 0.01) |
| `match_criteria` | NO | Matching fields (default: date + amount + reference) |

---

## Execution Steps

1. **Data Validation** — Verify both datasets have required fields (date, amount, reference).
2. **Opening Balance** — Verify opening balances match between extract and records.
3. **Exact Matching** — Match transactions by all criteria (date + amount + reference).
4. **Fuzzy Matching** — Attempt matching on partial criteria for remaining items.
5. **Discrepancy Identification** — Catalog all unmatched and partially matched items.
6. **Aging Analysis** — Age outstanding items by date.
7. **Reconciliation Statement** — Compute adjusted balances and remaining difference.
8. **Report Generation** — Compile the reconciliation report.

---

## Output

### Reconciliation Report

1. **Summary** — Total matched, unmatched (extract), unmatched (book), discrepancy amount
2. **Matched Transactions** — Complete list with any amount differences
3. **Unmatched — Bank Extract** — Items in extract not found in records with possible reasons
4. **Unmatched — Book Records** — Items in records not found in extract with possible reasons
5. **Amount Discrepancies** — Matched by reference but different amounts
6. **Reconciliation Statement** — Adjusted balance calculation
7. **Recommendations** — Action items for unresolved items

---

## Quality Criteria

- [ ] Financial disclaimer present at top and bottom
- [ ] All transactions accounted for (matched + unmatched = total)
- [ ] Discrepancy total is accurate
- [ ] Tolerance threshold stated
- [ ] Matching criteria documented
- [ ] Outstanding items have investigation recommendations
- [ ] Professional review recommended
