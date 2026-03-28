---
task: dueDiligenceReview()
responsavel: "Due Diligence Analyst"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: deal_description
    tipo: string
    obrigatorio: true
  - nome: documents_list
    tipo: string
    obrigatorio: true
  - nome: dd_categories
    tipo: string
    obrigatorio: false
Saida:
  - nome: dd_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate deal description and document list
  - Categorize and review documents
  - Identify material issues and risk factors
  - Generate findings report with risk ratings
---


> **DISCLAIMER: All outputs from this task are for DECISION SUPPORT only and do NOT constitute legal advice.**

## Task Definition (AIOX Task Format V1.0)

```yaml
task: dueDiligenceReview()
responsavel: @due-diligence-analyst
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: deal_context
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Description of the deal (type, parties, jurisdiction, industry)

- campo: document_list
  tipo: array
  origem: User Input
  obrigatorio: true
  validacao: List of documents or document descriptions available for review

- campo: focus_categories
  tipo: array
  origem: User Input
  obrigatorio: false
  validacao: Subset of DD categories to prioritize
  default: all

**Saida:**
- campo: dd_report
  tipo: markdown
  destino: User Output
  formato: DD report with findings by category, material issues, risk rating
  disclaimer: MANDATORY at top and bottom
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Review all documents against standard checklist
- **Best for:** Quick preliminary review

### 2. Interactive Mode - Balanced (5-8 prompts) **[DEFAULT]**
- Confirm deal context, prioritize categories, review findings
- **Best for:** Comprehensive diligence

### 3. Pre-Flight Planning - Comprehensive
- Full scoping before review begins
- **Best for:** Large transactions, cross-border deals

---

## Steps

### Step 1: Deal Context Gathering
- Collect deal type (M&A, investment, JV, licensing)
- Identify parties, jurisdiction, and industry
- Understand deal timeline and materiality thresholds

### Step 2: Document Inventory
- Catalog all provided documents
- Categorize by DD category
- Identify missing documents against standard checklist
- Assess data room completeness percentage

### Step 3: Category-by-Category Review
For each DD category:
- Review all documents in the category
- Identify material findings with severity
- Flag red flags requiring follow-up
- Note information gaps

### Step 4: Red Flag Identification
- Compile all red flags across categories
- Classify by materiality (CRITICAL / HIGH / MEDIUM / LOW)
- Assess potential deal impact for each red flag
- Identify items requiring additional diligence

### Step 5: Report Compilation
- Use template: `templates/dd-report-tmpl.md`
- Include mandatory disclaimer at top and bottom
- Summarize findings by category
- Highlight material issues
- Assign per-category risk ratings
- Recommend follow-up actions

---

## Output

DD report following `templates/dd-report-tmpl.md` with:
- Mandatory disclaimer (top and bottom)
- Executive summary with overall risk assessment
- Data room completeness assessment
- Findings by category with severity classification
- Red flag summary with materiality ratings
- Recommended next steps
- Explicit limitations of analysis
