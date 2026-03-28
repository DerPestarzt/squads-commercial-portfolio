---
task: keywordResearch()
responsavel: "Keyword Strategist"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: industry_topic
    tipo: string
    obrigatorio: true
  - nome: seed_keywords
    tipo: string
    obrigatorio: false
  - nome: competitor_domains
    tipo: string
    obrigatorio: false
  - nome: target_market
    tipo: string
    obrigatorio: false
Saida:
  - nome: keyword_clusters
    tipo: string
    obrigatorio: true
  - nome: topic_map
    tipo: string
    obrigatorio: true
  - nome: opportunity_list
    tipo: string
    obrigatorio: true
Checklist:
  - Validate industry/topic description
  - Research and cluster keywords by intent
  - Build pillar-cluster topic hierarchy
  - Rank opportunities by priority score
---


## Task Definition (AIOX Task Format V1.0)

```yaml
task: keywordResearch()
responsavel: @keyword-strategist
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: niche
  tipo: string
  origem: User Input
  obrigatorio: true
  validacao: Industry or topic description

- campo: seed_keywords
  tipo: array
  origem: User Input
  obrigatorio: false
  validacao: List of initial keywords to expand from
  default: []

- campo: competitors
  tipo: array
  origem: User Input
  obrigatorio: false
  validacao: Competitor domains for gap analysis
  default: []

- campo: target_market
  tipo: string
  origem: User Input
  obrigatorio: false
  validacao: Geographic market (e.g., "US", "BR", "global")
  default: config.target_market

**Saida:**
- campo: keyword_clusters
  tipo: markdown
  destino: User Output
  formato: Grouped keywords with intent labels and volume estimates

- campo: content_map
  tipo: markdown
  destino: User Output
  formato: Topic map with pillar-cluster hierarchy

- campo: opportunities
  tipo: markdown
  destino: User Output
  formato: Ranked opportunity list with priority scores
```

---

## Execution Modes

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Expand from seed keywords automatically
- **Best for:** Quick keyword discovery, brainstorming

### 2. Interactive Mode - Balanced (5-8 prompts) **[DEFAULT]**
- Confirm niche, validate clusters, review gaps
- **Best for:** Strategic keyword planning

### 3. Pre-Flight Planning - Comprehensive
- Full competitive landscape analysis upfront
- **Best for:** Enterprise content strategy, new market entry

---

## Steps

### Step 1: Niche and Seed Collection
- Gather niche description and business context
- Collect seed keywords (or generate from niche)
- Identify competitor domains

### Step 2: Keyword Expansion
- Generate semantic variations from seeds
- Include question-based keywords
- Surface related searches and autocomplete suggestions
- Identify long-tail variants

### Step 3: Intent Classification
- Classify each keyword: informational / navigational / commercial / transactional
- Group by intent for content type alignment

### Step 4: Cluster Formation
- Group semantically related keywords into clusters
- Identify pillar topics (high-volume, broad)
- Map cluster topics (specific, supporting)
- Assign content types: blog, landing, product, pillar

### Step 5: Competitive Gap Analysis
- Map competitor keyword portfolios (if competitors provided)
- Identify keywords competitors rank for that are uncovered
- Surface differentiation opportunities

### Step 6: Opportunity Scoring
- Score each cluster: Volume x (1/Difficulty) x Relevance
- Rank by composite priority score
- Categorize: Quick Wins / Medium-Term / Strategic

### Step 7: Compile Output
- Keyword clusters with intent labels
- Topic map (pillar-cluster hierarchy)
- Content map (cluster to content type to target page)
- Opportunity list ranked by priority

---

## Output

1. **Keyword Clusters** -- 10-20 clusters with keywords, intent, estimated volume
2. **Topic Map** -- Visual hierarchy of pillar and cluster content
3. **Content Map** -- Each cluster mapped to content type and recommended page
4. **Gap Analysis** -- Topics competitors cover that are missing
5. **Opportunity List** -- Ranked by priority with Quick Win / Medium / Strategic labels
6. **Long-Tail Keywords** -- Low-competition variants for immediate targeting
