---
task: seoReport()
responsavel: "Performance Analyst"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: performance_data
    tipo: string
    obrigatorio: true
  - nome: analysis_period
    tipo: string
    obrigatorio: false
  - nome: focus_area
    tipo: string
    obrigatorio: false
Saida:
  - nome: seo_dashboard
    tipo: string
    obrigatorio: true
Checklist:
  - Validate performance data inputs
  - Analyze traffic trends and ranking positions
  - Identify wins, issues, and opportunities
  - Generate dashboard with actionable items
---


## Task Definition (AIOX Task Format V1.0)

```yaml
task: seoReport()
responsavel: @performance-analyst
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: performance_metrics
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Performance data, metrics description, or site/page context

- campo: period
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Analysis period (e.g., "last 30 days", "Q1 2026")
  default: "last 30 days"

- campo: focus
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Specific focus area (traffic, rankings, CTR, cannibalization, decay)
  default: all

**Saida:**
- campo: performance_analysis
  tipo: markdown
  destino: User Output
  formato: Dashboard with trends, wins, issues, and action items
```

---

## Execution Modes

### 1. YOLO Mode - Fast (0-1 prompts)
- Analyze all available metrics
- **Best for:** Regular periodic reports

### 2. Interactive Mode - Balanced (3-5 prompts) **[DEFAULT]**
- Confirm period, focus areas, and KPIs
- **Best for:** Strategic performance reviews

---

## Steps

### Step 1: Data Collection
- Gather performance metrics from user (traffic, rankings, CTR data)
- Confirm analysis period and comparison baseline
- Identify focus areas

### Step 2: Traffic Trend Analysis
- Overall organic traffic trajectory
- Top gaining pages (what's working)
- Top losing pages (what needs attention)
- New landing pages performance

### Step 3: Ranking Position Analysis
- Position distribution across keyword portfolio
- Keywords in striking distance (positions 11-20)
- Position changes (gains and losses)
- New keyword rankings (emerging topics)

### Step 4: CTR Optimization Analysis
- CTR by position bucket
- Pages with below-average CTR (title/meta needs improvement)
- High CTR patterns to replicate

### Step 5: Issue Detection
- **Cannibalization:** Multiple pages competing for same keywords
- **Content Decay:** Pages losing traffic over time
- **Technical Issues:** Speed, mobile, indexation problems affecting performance

### Step 6: Compile Report
- Executive summary with key metrics
- Trends dashboard
- Wins and issues sections
- Prioritized action items with owner assignment

---

## Output

1. **Executive Summary** -- Key metrics snapshot, overall health assessment
2. **Traffic Dashboard** -- Period-over-period trends, top pages
3. **Ranking Overview** -- Position distribution, movement summary
4. **Wins** -- Pages and keywords trending positively
5. **Issues** -- Cannibalization, decay, CTR problems identified
6. **Action Items** -- Prioritized with: action, owner agent, effort, expected impact
7. **Strategic Recommendations** -- Next steps for sustained growth
