---
task: contentBrief()
responsavel: "Content Optimizer"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: primary_keyword
    tipo: string
    obrigatorio: true
  - nome: content_type
    tipo: string
    obrigatorio: false
  - nome: target_audience
    tipo: string
    obrigatorio: false
Saida:
  - nome: content_brief
    tipo: string
    obrigatorio: true
Checklist:
  - Validate primary keyword input
  - Research SERP competition for target keyword
  - Define content structure and headings
  - Generate structured brief following template
---


## Task Definition (AIOX Task Format V1.0)

```yaml
task: contentBrief()
responsavel: @content-optimizer
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: target_keyword
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Primary keyword to target

- campo: content_type
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: One of [blog, landing, product, pillar]
  default: blog

- campo: audience
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Target audience description
  default: general

**Saida:**
- campo: content_brief
  tipo: markdown
  destino: User Output
  formato: Structured brief following content-brief-tmpl.md
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Generate brief from keyword alone
- **Best for:** Rapid content production

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm intent, audience, and content angle
- **Best for:** Quality content planning

---

## Steps

### Step 1: Keyword Analysis
- Confirm primary keyword and search intent
- Identify secondary and semantic keywords
- Analyze SERP landscape for the keyword

### Step 2: Competitor Content Review
- Identify top 5 ranking pages for the keyword
- Analyze their content structure, word count, and angle
- Identify gaps and differentiation opportunities

### Step 3: Brief Construction
Build the brief using `templates/content-brief-tmpl.md`:

1. **Target Keyword** -- Primary keyword with volume and difficulty
2. **Secondary Keywords** -- 5-10 related keywords to include
3. **Search Intent** -- Informational / Commercial / Transactional
4. **Target Audience** -- Who this content serves
5. **Suggested Titles** -- 3 title variants (within 60 chars)
6. **Meta Description** -- Draft meta (within 160 chars)
7. **Content Outline** -- Full H2/H3 structure
8. **Word Count Target** -- Based on competitor analysis
9. **Semantic Keywords** -- LSI terms to weave in naturally
10. **Internal Linking Targets** -- Pages to link to/from
11. **Competing Pages** -- Top 3-5 to outperform
12. **Featured Snippet Opportunity** -- If applicable, format guidance
13. **Images/Media** -- Recommended visual elements
14. **CTA Guidance** -- Call-to-action recommendations

### Step 4: Deliver Brief
- Format as structured markdown
- Include all sections from the template

---

## Output

A complete content brief following `templates/content-brief-tmpl.md` that a writer can use to produce search-optimized content without additional SEO input.
