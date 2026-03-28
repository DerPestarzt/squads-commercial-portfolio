---
task: contractDeepAnalysis()
responsavel: "Contract Reviewer"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: contract_text
    tipo: string
    obrigatorio: true
  - nome: contract_type
    tipo: string
    obrigatorio: false
  - nome: client_side
    tipo: string
    obrigatorio: false
Saida:
  - nome: clause_analysis
    tipo: string
    obrigatorio: true
Checklist:
  - Validate contract text input
  - Analyze each clause for risk level
  - Compare against market standard terms
  - Generate negotiation suggestions
---


> **DISCLAIMER: All outputs from this task are for DECISION SUPPORT only and do NOT constitute legal advice.**

## Task Definition (AIOX Task Format V1.0)

```yaml
task: contractDeepAnalysis()
responsavel: @contract-reviewer
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: contract_description
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Contract text, clause descriptions, or contract summary

- campo: contract_type
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: One of [SPA, SHA, NDA, licensing, employment, services, other]
  default: inferred from content

- campo: client_side
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Which party the analysis favors (buyer, seller, licensee, licensor, etc.)
  default: buyer

**Saida:**
- campo: contract_analysis
  tipo: markdown
  destino: User Output
  formato: Clause analysis with risk level, market standard comparison, negotiation suggestions
  disclaimer: MANDATORY at top and bottom
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Analyze all clauses with defaults
- **Best for:** Quick risk identification

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm contract type, client side, and focus areas
- **Best for:** Detailed negotiation preparation

---

## Steps

### Step 1: Contract Context
- Identify contract type and parties
- Determine governing law and jurisdiction
- Confirm which party the analysis serves
- Note effective date and term

### Step 2: Clause Identification
- Identify all material clauses
- Prioritize by risk relevance:
  1. Change of control provisions
  2. Indemnification terms
  3. Termination triggers and consequences
  4. Non-compete / non-solicitation
  5. Liability limitations
  6. Representations and warranties
  7. Confidentiality
  8. Governing law / dispute resolution
  9. Force majeure
  10. IP-related provisions

### Step 3: Clause-by-Clause Analysis
For each material clause, produce:

| Field | Content |
|-------|---------|
| Clause Reference | Section/article number |
| Summary | Plain-language description |
| Risk Level | CRITICAL / HIGH / MEDIUM / LOW / ACCEPTABLE |
| Risk Description | What risk this presents to the client |
| Market Standard | How this compares to typical market practice |
| Deviation | Specific deviations from market norm |
| Negotiation Suggestion | Proposed modification to reduce risk |
| Confidence | HIGH / MEDIUM / LOW |

### Step 4: Cross-Clause Interaction
- Identify clauses that interact or conflict
- Flag inconsistencies between provisions
- Assess overall contractual balance

### Step 5: Priority Negotiation Points
- Rank negotiation points by risk level and feasibility
- Distinguish between must-have and nice-to-have changes
- Suggest alternative language where applicable (for discussion, NOT for execution)

### Step 6: Report Compilation
- Use template: `templates/contract-analysis-tmpl.md`
- Include mandatory disclaimer at top and bottom
- Include limitations of analysis

---

## Output

Contract analysis following `templates/contract-analysis-tmpl.md` with:
- Mandatory disclaimer (top and bottom)
- Contract overview (type, parties, governing law)
- Clause-by-clause analysis table
- Cross-clause interaction issues
- Risk summary
- Priority negotiation points
- Explicit limitations of analysis
