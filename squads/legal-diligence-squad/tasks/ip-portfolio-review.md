---
task: ipPortfolioReview()
responsavel: "IP Analyst"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: ip_assets
    tipo: string
    obrigatorio: true
  - nome: industry_context
    tipo: string
    obrigatorio: false
  - nome: transaction_context
    tipo: string
    obrigatorio: false
Saida:
  - nome: portfolio_assessment
    tipo: string
    obrigatorio: true
Checklist:
  - Validate IP asset descriptions
  - Assess each IP category for completeness
  - Identify gaps, risks, and encumbrances
  - Generate valuation indicators and recommendations
---


> **DISCLAIMER: All outputs from this task are for DECISION SUPPORT only and do NOT constitute legal advice.**

## Task Definition (AIOX Task Format V1.0)

```yaml
task: ipPortfolioReview()
responsavel: @ip-analyst
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: ip_assets
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Description of IP assets (patents, trademarks, copyrights, trade secrets, licenses, open source)

- campo: industry
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Industry context for relevance assessment
  default: config.industry

- campo: transaction_context
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Context of the deal (acquisition, investment, licensing)
  default: M&A

**Saida:**
- campo: ip_assessment
  tipo: markdown
  destino: User Output
  formato: Portfolio assessment with gaps, risks, and valuation indicators
  disclaimer: MANDATORY at top and bottom
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Assess all IP assets with standard criteria
- **Best for:** Quick portfolio overview

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm IP types, transaction context, and focus areas
- **Best for:** Comprehensive IP due diligence

---

## Steps

### Step 1: IP Asset Inventory
- Catalog all IP assets by type (patents, trademarks, copyrights, trade secrets, domains, licenses)
- Verify ownership chain and assignment completeness
- Check registration status and expiration dates
- Map geographic coverage

### Step 2: Patent Assessment
- Portfolio size and technology coverage
- Filing jurisdictions and prosecution status
- Expiration timeline and remaining useful life
- Key patents identification
- Preliminary freedom-to-operate concerns (for attorney follow-up)

### Step 3: Trademark Assessment
- Registration status per jurisdiction and class
- Coverage completeness relative to business scope
- Opposition or cancellation proceedings
- Brand protection gaps

### Step 4: Copyright and Trade Secret Assessment
- Ownership documentation completeness
- Work-for-hire and assignment chain
- Trade secret protection measures
- Employee/contractor NDA coverage

### Step 5: Open Source Compliance
- Inventory of open source components
- License categorization (permissive, weak copyleft, strong copyleft)
- Copyleft contamination risk
- Attribution compliance

### Step 6: Risk and Gap Analysis
- Identify coverage gaps by IP type
- Assess risks with likelihood x impact
- Identify qualitative valuation indicators (NOT dollar valuations)
- Compile recommendations

### Step 7: Report Compilation
- Include mandatory disclaimer at top and bottom
- Portfolio overview with status dashboard
- Assessment by IP type
- Risk summary with severity ratings
- Recommendations for portfolio strengthening
- Explicit limitations of analysis

---

## Output

IP portfolio assessment with:
- Mandatory disclaimer (top and bottom)
- Portfolio overview dashboard (count by type, status)
- Assessment per IP type (patents, trademarks, copyrights, trade secrets, open source)
- Coverage gaps identified
- Risk summary (likelihood x impact)
- Qualitative valuation indicators
- Prioritized recommendations
- Explicit limitations of analysis
