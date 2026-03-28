---
task: complianceAudit()
responsavel: "Cassandra"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: organization_description
    tipo: string
    obrigatorio: true
  - nome: data_treated
    tipo: string
    obrigatorio: true
  - nome: systems
    tipo: string
    obrigatorio: false
Saida:
  - nome: audit_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate organization description and data types
  - Assess compliance posture against target frameworks
  - Classify findings by severity
  - Generate remediation roadmap
---

# Task: Compliance Audit

## Overview

Perform a comprehensive compliance audit against one or more regulatory frameworks, producing a severity-classified findings report with actionable remediation plan.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `organization_description` | YES | Description of the organization, its size, industry, and operations |
| `data_treated` | YES | Types of personal data collected and processed |
| `systems` | YES | Systems, applications, and services that process personal data |
| `target_regulations` | NO | Specific regulations to audit against (default: all configured) |
| `scope` | NO | Specific areas to focus on (default: full audit) |
| `existing_controls` | NO | Current compliance controls already in place |

---

## Execution Steps

1. **Scope Definition** — Define audit boundaries based on input.
2. **Regulatory Mapping** — Route to regulation-analyst to identify applicable obligations.
3. **Data Flow Analysis** — Route to privacy-auditor to map data flows and processing activities.
4. **Control Assessment** — Evaluate existing controls against regulatory requirements.
5. **Gap Identification** — Identify areas where controls are missing or insufficient.
6. **Risk Scoring** — Classify each finding by severity and likelihood.
7. **Remediation Planning** — Develop prioritized remediation recommendations.
8. **Report Generation** — Compile the complete audit report.

---

## Output

### Audit Report

The report includes:

1. **Executive Summary** — Overall compliance posture, key metrics, critical findings count.
2. **Scope and Methodology** — What was audited and how.
3. **Findings** — Each finding includes:
   - Severity: CRITICAL / HIGH / MEDIUM / LOW / INFORMATIONAL
   - Regulatory reference (specific article)
   - Description of the issue
   - Evidence / basis for finding
   - Risk assessment (likelihood x impact)
   - Confidence level: HIGH / MEDIUM / LOW
   - Remediation recommendation
   - Priority: Immediate / Short-term (30 days) / Medium-term (90 days) / Long-term (180 days)
   - Estimated effort: Low / Medium / High
4. **Risk Matrix** — Visual risk matrix (likelihood vs. impact).
5. **Remediation Roadmap** — Prioritized action plan with timeline.
6. **Appendices** — Data flow diagrams, regulatory mapping, methodology notes.

### Severity Classification

| Severity | Criteria | Example |
|----------|----------|---------|
| CRITICAL | Immediate regulatory violation with penalty risk | Processing without legal basis |
| HIGH | Significant gap with enforcement exposure | Missing DPIA for high-risk processing |
| MEDIUM | Notable gap with moderate risk | Incomplete privacy policy |
| LOW | Minor gap with limited risk | Training records not up to date |
| INFORMATIONAL | Best practice recommendation | Consider implementing privacy by design |

---

## Quality Criteria

- [ ] Mandatory disclaimer present at top and bottom
- [ ] All findings cite specific regulatory articles
- [ ] Severity classifications are consistent and justified
- [ ] Remediation recommendations are actionable and prioritized
- [ ] Risk matrix is complete
- [ ] Confidence levels stated for each finding
- [ ] Professional legal review recommended explicitly
