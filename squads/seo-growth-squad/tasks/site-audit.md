---
task: siteAudit()
responsavel: "Technical Auditor"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: url
    tipo: string
    obrigatorio: true
  - nome: focus_areas
    tipo: string
    obrigatorio: false
Saida:
  - nome: audit_report
    tipo: string
    obrigatorio: true
  - nome: fix_list
    tipo: string
    obrigatorio: true
Checklist:
  - Validate URL or site description input
  - Audit crawlability, indexation, and page speed
  - Classify findings by severity
  - Generate prioritized fix list with effort estimates
---


## Task Definition (AIOX Task Format V1.0)

```yaml
task: siteAudit()
responsavel: @technical-auditor
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: url
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Valid URL or site description

- campo: focus_areas
  tipo: array
  origem: User Input
  obrigatorio: false
  validacao: Subset of [crawlability, speed, mobile, structured-data, architecture, security]
  default: all

**Saida:**
- campo: audit_report
  tipo: markdown
  destino: User Output
  formato: Technical SEO audit with severity classifications

- campo: fix_list
  tipo: markdown
  destino: User Output
  formato: Prioritized fix list with effort estimates
```

---

## Execution Modes

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Run full audit with all default checks
- Minimal user interaction
- **Best for:** Quick health checks, periodic monitoring

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm focus areas and priorities
- Present findings with explanations
- **Best for:** First-time audits, comprehensive reviews

### 3. Pre-Flight Planning - Comprehensive Upfront
- Detailed scope definition before audit
- Custom severity thresholds
- **Best for:** Client deliverables, enterprise sites

---

## Steps

### Step 1: Gather Site Information
- Collect URL or site description from user
- Identify CMS/technology if detectable
- Confirm audit scope and focus areas

### Step 2: Crawlability Audit
- Check robots.txt configuration
- Validate XML sitemap presence and completeness
- Identify redirect chains and loops
- Assess canonical tag implementation
- Check for noindex/nofollow issues

### Step 3: Core Web Vitals Assessment
- Evaluate LCP (target < 2.5s)
- Evaluate INP (target < 200ms)
- Evaluate CLS (target < 0.1)
- Identify render-blocking resources
- Check image optimization

### Step 4: Mobile-Friendliness Check
- Viewport configuration
- Responsive design assessment
- Tap target sizing
- Font readability

### Step 5: Structured Data Review
- Schema.org markup validation
- Rich snippet eligibility
- Missing schema opportunities (FAQ, HowTo, Product, etc.)

### Step 6: Site Architecture Analysis
- URL structure assessment
- Internal linking depth
- Orphan page identification
- Navigation structure

### Step 7: Compile Report
- Classify all findings by severity (CRITICAL / WARNING / INFO)
- Generate prioritized fix list
- Calculate overall site health score
- Use template: `templates/site-audit-tmpl.md`

---

## Output

The audit report follows the template at `templates/site-audit-tmpl.md` and includes:
- Executive summary with health score
- Findings table with severity, category, description, impact, fix, and effort
- Prioritized fix list ordered by impact
- Core Web Vitals dashboard
