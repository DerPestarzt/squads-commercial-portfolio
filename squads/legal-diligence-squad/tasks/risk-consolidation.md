---
task: riskConsolidation()
responsavel: "Risk Assessor"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: findings
    tipo: string
    obrigatorio: true
  - nome: deal_description
    tipo: string
    obrigatorio: false
Saida:
  - nome: risk_register
    tipo: string
    obrigatorio: true
  - nome: executive_summary
    tipo: string
    obrigatorio: true
Checklist:
  - Validate input findings from prior analyses
  - Consolidate risks into unified register
  - Score each risk by likelihood and impact
  - Generate decision-ready executive summary
---


> **DISCLAIMER: All outputs from this task are for DECISION SUPPORT only and do NOT constitute legal advice.**

## Task Definition (AIOX Task Format V1.0)

```yaml
task: riskConsolidation()
responsavel: @risk-assessor
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: findings
  tipo: string
  origem: User Input / Previous Task Outputs
  obrigatorio: true
  validacao: Findings from DD review, contract analysis, IP review, or any combination

- campo: deal_context
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Deal description for context
  default: from previous tasks

**Saida:**
- campo: risk_register
  tipo: markdown
  destino: User Output
  formato: Unified risk register with likelihood x impact, executive summary, preliminary go/no-go

- campo: executive_summary
  tipo: markdown
  destino: User Output
  formato: Decision-ready summary for stakeholders
  disclaimer: MANDATORY at top and bottom
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Consolidate all findings automatically
- **Best for:** Quick risk overview after other analyses

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm findings, validate risk scores, review go/no-go
- **Best for:** Formal deal review process

---

## Steps

### Step 1: Finding Collection
- Collect findings from all available sources:
  - DD analyst findings
  - Contract reviewer findings
  - IP analyst findings
  - User-provided additional findings
- Deduplicate and normalize entries

### Step 2: Risk Scoring
For each finding, assign:
- **Likelihood** (1-5): Very Low, Low, Medium, High, Very High
- **Impact** (1-5): Negligible, Minor, Moderate, Major, Critical
- **Risk Score** = Likelihood x Impact (1-25)
- **Category**: LOW (1-4), MEDIUM (5-9), HIGH (10-15), CRITICAL (16-25)

### Step 3: Risk Register Construction
Compile into unified register:

| # | Risk | Source | Likelihood | Impact | Score | Category | Mitigation | Residual Risk |
|---|------|--------|-----------|--------|-------|----------|------------|---------------|
| 1 | {risk} | {DD/Contract/IP} | {1-5} | {1-5} | {score} | {cat} | {strategy} | {residual} |

### Step 4: Deal-Breaker Analysis
- Identify all CRITICAL risks (score >= 16)
- Assess curability (Can this be resolved pre-closing?)
- Determine if mitigation is feasible
- Flag items requiring immediate escalation

### Step 5: Mitigation Strategy
For each HIGH and CRITICAL risk:
- Proposed mitigation approach
- Implementation complexity (Low / Medium / High)
- Residual risk after mitigation
- Timeline consideration
- Cost implications (qualitative)

### Step 6: Preliminary Go/No-Go
- **PRELIMINARY GO**: No CRITICAL; HIGH risks mitigable; acceptable overall profile
- **PRELIMINARY CONDITIONAL GO**: CRITICAL risks present but curable; conditions identified
- **PRELIMINARY NO-GO**: Uncurable CRITICAL risks; fundamental structural issues

**This assessment is ALWAYS PRELIMINARY and NEVER definitive.**

### Step 7: Executive Summary
- One-page decision-ready summary
- Key numbers: total risks by category
- Top 3 concerns
- Preliminary recommendation with rationale
- Immediate next steps

---

## Output

1. **Mandatory disclaimer** (top)
2. **Executive Summary** -- Deal overview, risk profile, preliminary recommendation
3. **Unified Risk Register** -- All risks scored and categorized
4. **Risk Heat Map** -- Likelihood x impact visualization
5. **Deal-Breaker Analysis** -- CRITICAL risks with curability assessment
6. **Mitigation Strategies** -- Per HIGH/CRITICAL risk
7. **Preliminary Go/No-Go** -- Clearly labeled as PRELIMINARY
8. **Assumptions and Limitations** -- All assumptions and analysis limitations
9. **Recommended Next Steps** -- Actions for decision-makers
10. **Mandatory disclaimer** (bottom)
