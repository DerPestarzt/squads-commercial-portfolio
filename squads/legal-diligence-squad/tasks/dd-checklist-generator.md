---
task: ddChecklistGenerator()
responsavel: "Due Diligence Analyst"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: deal_type
    tipo: string
    obrigatorio: true
  - nome: jurisdiction
    tipo: string
    obrigatorio: false
  - nome: target_industry
    tipo: string
    obrigatorio: false
Saida:
  - nome: dd_checklist
    tipo: string
    obrigatorio: true
Checklist:
  - Validate deal type input
  - Customize checklist categories for deal type
  - Include jurisdiction-specific requirements
  - Generate document request list
---


> **DISCLAIMER: All outputs from this task are for DECISION SUPPORT only and do NOT constitute legal advice.**

## Task Definition (AIOX Task Format V1.0)

```yaml
task: ddChecklistGenerator()
responsavel: @due-diligence-analyst
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: deal_type
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: One of [M&A, investment, JV, licensing, asset_purchase, merger]

- campo: jurisdiction
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Primary jurisdiction for regulatory requirements
  default: config.jurisdiction

- campo: industry
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Target company industry for sector-specific items
  default: config.industry

**Saida:**
- campo: dd_checklist
  tipo: markdown
  destino: User Output
  formato: Customized DD checklist by category with document request list
  disclaimer: MANDATORY at top and bottom
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Generate standard checklist for deal type
- **Best for:** Quick checklist for common deal types

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm deal type, jurisdiction, industry, and special considerations
- **Best for:** Tailored checklists for specific transactions

---

## Steps

### Step 1: Context Gathering
- Confirm deal type (M&A, investment, JV, licensing, etc.)
- Identify primary jurisdiction for regulatory items
- Determine industry for sector-specific considerations
- Note any special areas of concern

### Step 2: Checklist Construction
Build checklist organized by DD category:

**Corporate:**
- [ ] Articles of incorporation / bylaws
- [ ] Board meeting minutes (last 3 years)
- [ ] Shareholder agreements
- [ ] Cap table (fully diluted)
- [ ] Organizational chart
- [ ] List of subsidiaries and affiliates
- [ ] Good standing certificates
- [ ] {jurisdiction-specific items}

**Financial:**
- [ ] Audited financial statements (last 3 years)
- [ ] Unaudited interim financial statements
- [ ] Tax returns (last 3 years)
- [ ] Budget and projections
- [ ] Outstanding debt schedule
- [ ] Bank account list
- [ ] {industry-specific items}

**IP:**
- [ ] Patent portfolio list
- [ ] Trademark registrations
- [ ] Copyright registrations
- [ ] Trade secret inventory
- [ ] License agreements (in and out)
- [ ] Open source usage log
- [ ] IP assignment agreements
- [ ] {technology-specific items}

**Employment:**
- [ ] Employment agreements (key employees)
- [ ] Benefit plans summary
- [ ] Organizational chart
- [ ] Non-compete agreements
- [ ] Stock option/equity plans
- [ ] Pending employment claims
- [ ] {jurisdiction labor law items}

**Litigation:**
- [ ] Pending litigation list
- [ ] Threatened claims
- [ ] Settlement agreements (last 5 years)
- [ ] Regulatory proceedings
- [ ] Compliance orders

**Regulatory:**
- [ ] Licenses and permits
- [ ] Regulatory filings
- [ ] Compliance certifications
- [ ] Government contracts
- [ ] {industry-specific regulatory items}

### Step 3: Customization
- Add jurisdiction-specific requirements
- Add industry-specific documents
- Add deal-type-specific items
- Remove irrelevant categories

### Step 4: Output Formatting
- Organize by category with checkboxes
- Include document request column
- Add priority indicators
- Include responsible party column

---

## Output

Customized DD checklist with:
- Mandatory disclaimer (top and bottom)
- Checklist organized by DD category
- Each item with checkbox, document name, priority, responsible party
- Jurisdiction-specific requirements highlighted
- Industry-specific requirements highlighted
- Total document count and completion tracking
- Explicit limitations of analysis
