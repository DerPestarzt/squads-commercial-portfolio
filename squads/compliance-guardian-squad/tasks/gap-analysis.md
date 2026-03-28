---
task: gapAnalysis()
responsavel: "Rex"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: target_regulation
    tipo: string
    obrigatorio: true
  - nome: current_compliance_state
    tipo: string
    obrigatorio: true
Saida:
  - nome: gap_matrix
    tipo: string
    obrigatorio: true
Checklist:
  - Validate target regulation and current state inputs
  - Map current controls to regulatory requirements
  - Identify gaps and pending obligations
  - Prioritize remediation by risk level
---

# Task: Gap Analysis

## Overview

Identify compliance gaps between an organization's current state and the requirements of a target regulation. Produce a gap matrix with pending obligations and risk-prioritized remediation.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `target_regulation` | YES | The regulation to analyze against (LGPD, GDPR, SOX, HIPAA, PCI-DSS) |
| `current_compliance_state` | YES | Description of current policies, controls, and measures in place |
| `organization_context` | NO | Organization size, industry, jurisdiction |
| `previous_audit` | NO | Previous audit report to cross-reference |
| `priority_areas` | NO | Specific areas to prioritize in the analysis |

---

## Execution Steps

1. **Regulation Decomposition** — Route to regulation-analyst to extract all obligations from the target regulation.
2. **Current State Assessment** — Map the organization's current controls to regulatory obligations.
3. **Gap Identification** — Identify obligations without adequate controls.
4. **Cross-Regulation Check** — Identify where compliance with one regulation may satisfy another.
5. **Risk Prioritization** — Score each gap by non-compliance risk and penalty exposure.
6. **Remediation Mapping** — Define specific actions needed to close each gap.
7. **Report Compilation** — Generate the gap analysis report.

---

## Output

### Gap Matrix

| # | Regulation | Article | Obligation | Current Status | Gap Description | Risk | Priority | Remediation |
|---|-----------|---------|-----------|---------------|----------------|------|----------|-------------|
| 1 | GDPR | Art. 30 | Maintain ROPA | Not implemented | No processing records exist | HIGH | Immediate | Create ROPA |

### Pending Obligations

Organized by priority tier:
- **Tier 1 — Immediate** (0-30 days): Obligations with active penalty risk
- **Tier 2 — Short-term** (30-90 days): Obligations with enforcement exposure
- **Tier 3 — Medium-term** (90-180 days): Obligations to strengthen compliance posture
- **Tier 4 — Long-term** (180+ days): Best practice improvements

### Risk Prioritization

| Gap | Likelihood of Enforcement | Potential Penalty | Business Impact | Overall Risk |
|-----|--------------------------|-------------------|-----------------|-------------|
| ... | HIGH/MEDIUM/LOW | [Amount range] | [Description] | CRITICAL/HIGH/MEDIUM/LOW |

---

## Quality Criteria

- [ ] Mandatory disclaimer present at top and bottom
- [ ] All obligations cite specific articles
- [ ] Every gap has a defined remediation action
- [ ] Risk prioritization is justified with rationale
- [ ] Cross-regulation efficiencies identified
- [ ] Confidence levels included
- [ ] Professional legal review recommended
