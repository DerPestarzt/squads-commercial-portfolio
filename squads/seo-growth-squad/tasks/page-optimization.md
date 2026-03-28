---
task: pageOptimization()
responsavel: "Content Optimizer"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: page_url_or_content
    tipo: string
    obrigatorio: true
  - nome: primary_keyword
    tipo: string
    obrigatorio: false
Saida:
  - nome: comparison_table
    tipo: string
    obrigatorio: true
  - nome: optimization_suggestions
    tipo: string
    obrigatorio: true
Checklist:
  - Validate page URL or content input
  - Analyze current on-page SEO elements
  - Generate optimized title, meta, and headings
  - Produce before/after comparison with impact ratings
---


## Task Definition (AIOX Task Format V1.0)

```yaml
task: pageOptimization()
responsavel: @content-optimizer
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: page_url_or_content
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: URL of the page to optimize or pasted content

- campo: target_keyword
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Primary keyword (inferred from content if not provided)

**Saida:**
- campo: optimization_report
  tipo: markdown
  destino: User Output
  formato: Before/after comparison table with impact ratings

- campo: rewritten_elements
  tipo: markdown
  destino: User Output
  formato: Optimized title, meta, headings, and content suggestions
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Analyze and optimize with defaults
- **Best for:** Quick page improvements

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm target keyword and priorities
- Review recommendations before finalizing
- **Best for:** Careful optimization with context

---

## Steps

### Step 1: Current Page Analysis
- Extract current title tag, meta description, headings, word count
- Identify the current target keyword (or confirm with user)
- Assess content quality and topical coverage
- Check internal and external links

### Step 2: Title Tag Optimization
- Craft optimized title within 60 characters
- Include primary keyword near the start
- Add power words or numbers for CTR

### Step 3: Meta Description Optimization
- Write compelling meta within 160 characters
- Include primary keyword naturally
- Add clear call-to-action

### Step 4: Heading Hierarchy
- Ensure single H1 with primary keyword
- Optimize H2s with secondary keywords
- Fix any hierarchy issues (skipped levels)
- Add question-based headings for featured snippets

### Step 5: Content Body Optimization
- Assess keyword density (1-2% target)
- Identify semantic keywords to add
- Recommend content additions for thin sections
- Suggest featured snippet formatting

### Step 6: Internal Linking
- Identify pages to link to (contextual relevance)
- Suggest anchor text variations
- Recommend links from other pages to this one

### Step 7: Image Optimization
- Check alt text presence and keyword inclusion
- Recommend file naming conventions
- Suggest image compression if needed

### Step 8: Compile Report
- Before/after table for all elements
- Impact rating for each change (High / Medium / Low)
- Rewritten elements ready for implementation

---

## Output

| Element | Before | After | Impact |
|---------|--------|-------|--------|
| Title Tag | (current) | (optimized) | High/Medium/Low |
| Meta Description | (current) | (optimized) | High/Medium/Low |
| H1 | (current) | (optimized) | High/Medium/Low |
| H2 Structure | (current count) | (optimized structure) | High/Medium/Low |
| Word Count | (current) | (recommended) | High/Medium/Low |
| Internal Links | (current count) | (recommended) | High/Medium/Low |
| Image Alt Text | (status) | (optimized) | Medium/Low |

Plus rewritten elements ready for copy-paste implementation.
