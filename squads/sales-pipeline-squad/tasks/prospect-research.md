---
task: prospectResearch()
responsavel: "Scout"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: industry
    tipo: string
    obrigatorio: true
  - nome: company_size
    tipo: string
    obrigatorio: true
  - nome: geography
    tipo: string
    obrigatorio: false
Saida:
  - nome: prospect_list
    tipo: string
    obrigatorio: true
  - nome: summary_report
    tipo: string
    obrigatorio: true
Checklist:
  - Validate industry and company_size inputs
  - Research prospects matching ICP criteria
  - Score and rank prospects by fit
  - Generate summary with recommendations
---

## Execution Modes

**Choose your execution mode:**

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Autonomous prospect research with logged decisions
- Minimal user interaction
- **Best for:** Well-defined ICP with clear parameters

### 2. Interactive Mode - Balanced, Educational (5-10 prompts) **[DEFAULT]**
- Explicit checkpoints for ICP refinement
- Educational explanations of scoring methodology
- **Best for:** New markets, complex ICPs

### 3. Pre-Flight Planning - Comprehensive Upfront Planning
- Full ICP analysis upfront (identify all gaps)
- Zero ambiguity in prospect criteria
- **Best for:** Enterprise prospecting, high-stakes campaigns

**Parameter:** `mode` (optional, default: `interactive`)

---

## Task Definition (AIOX Task Format V1.0)

```yaml
task: prospectResearch()
responsável: @prospector (Reese)
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: industry
  tipo: string
  origem: User Input
  obrigatório: true
  validação: Must be a recognized industry vertical (e.g., SaaS, FinTech, Healthcare, E-commerce)

- campo: company_size
  tipo: string
  origem: User Input
  obrigatório: true
  validação: Must be a valid range (e.g., "1-50", "51-200", "201-1000", "1000+")

- campo: geography
  tipo: string
  origem: User Input
  obrigatório: true
  validação: Must be a valid region, country, or city

- campo: icp_criteria
  tipo: object
  origem: User Input
  obrigatório: false
  validação: JSON object with optional keys (revenue_range, tech_stack, pain_points, decision_maker_titles)

- campo: max_prospects
  tipo: number
  origem: User Input
  obrigatório: false
  validação: Default: 10. Range: 1-50

**Saída:**
- campo: prospect_list
  tipo: array
  destino: Pipeline context
  persistido: true

- campo: fit_scores
  tipo: object
  destino: Pipeline context
  persistido: true

- campo: summary_report
  tipo: string
  destino: User output
  persistido: false
```

---

## Pre-Conditions

**Purpose:** Validate prerequisites BEFORE task execution (blocking)

**Checklist:**

```yaml
pre-conditions:
  - [ ] At least industry, company_size, and geography are provided
    tipo: pre-condition
    blocker: true
    validação: |
      Verify all three required inputs are non-empty strings
    error_message: "Pre-condition failed: industry, company_size, and geography are required inputs"
  - [ ] ICP template exists or custom criteria provided
    tipo: pre-condition
    blocker: false
    validação: |
      Check data/icp-templates.md exists OR icp_criteria input is provided
    error_message: "Warning: No ICP template found and no custom criteria provided. Will use default scoring."
```

---

## Post-Conditions

**Purpose:** Validate execution success AFTER task completes

**Checklist:**

```yaml
post-conditions:
  - [ ] Prospect list contains at least 1 prospect with complete profile
    tipo: post-condition
    blocker: true
    validação: |
      Verify prospect_list.length >= 1 and each entry has company_name, fit_score, and contact_info
    error_message: "Post-condition failed: No valid prospects generated"
  - [ ] All prospects have fit scores between 0-100
    tipo: post-condition
    blocker: true
    validação: |
      Verify every fit_score is a number in range [0, 100]
    error_message: "Post-condition failed: Invalid fit scores detected"
```

---

## Acceptance Criteria

**Purpose:** Definitive pass/fail criteria for task completion

**Checklist:**

```yaml
acceptance-criteria:
  - [ ] Prospect list generated with fit scores for each entry
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert prospect_list is non-empty and every prospect has a numeric fit_score
    error_message: "Acceptance criterion not met: Prospect list incomplete or missing scores"
  - [ ] Prospects ranked by fit score in descending order
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert prospect_list is sorted by fit_score descending
    error_message: "Acceptance criterion not met: Prospects not properly ranked"
  - [ ] Each prospect profile includes company name, industry match, size match, and recommendation
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert each prospect has company_name, industry_match, size_match, recommendation fields
    error_message: "Acceptance criterion not met: Prospect profiles incomplete"
```

---

# Prospect Research

## Purpose

Research and identify high-potential prospects matching an Ideal Customer Profile (ICP). Score each prospect for fit and return a ranked list with actionable recommendations.

## Prerequisites

- Industry, company size, and geography parameters defined
- ICP template available in `data/icp-templates.md` or custom criteria provided
- Understanding of target market characteristics

## Process

### Step 1: Validate Inputs

Verify all required inputs are present and well-formed:

| Input | Required | Validation |
|-------|----------|------------|
| `industry` | Yes | Non-empty string, recognized vertical |
| `company_size` | Yes | Valid range format (e.g., "51-200") |
| `geography` | Yes | Valid region/country/city |
| `icp_criteria` | No | Valid JSON if provided |
| `max_prospects` | No | Number 1-50, default 10 |

If any required input is missing, prompt the user with clear guidance:

```
ELICIT: Missing Input
"I need the following to begin prospect research:
 - industry: Which industry vertical? (e.g., SaaS, FinTech, Healthcare)
 - company_size: What employee range? (e.g., 51-200, 201-1000)
 - geography: Which region? (e.g., US West Coast, Brazil, EMEA)"
```

### Step 2: Apply ICP Template

1. Load ICP template from `data/icp-templates.md`
2. Merge with any custom `icp_criteria` provided (custom overrides template)
3. Build scoring rubric with weighted dimensions:

| Dimension | Weight | Description |
|-----------|--------|-------------|
| Industry Match | 25% | How closely the prospect's industry aligns |
| Company Size | 20% | Fit within target employee/revenue range |
| Geography | 15% | Location alignment with target market |
| Tech Stack | 15% | Technology compatibility (if applicable) |
| Pain Points | 15% | Alignment with known pain points |
| Budget Signals | 10% | Indicators of purchasing capacity |

### Step 3: Generate Prospect Profiles

For each prospect, build a structured profile:

```yaml
prospect:
  company_name: "Example Corp"
  industry: "SaaS"
  sub_industry: "Marketing Automation"
  company_size: "201-500"
  geography: "San Francisco, CA, US"
  website: "https://example.com"
  estimated_revenue: "$10M-$50M"
  tech_stack: ["React", "AWS", "Salesforce"]
  key_pain_points: ["Manual lead routing", "Low conversion rates"]
  decision_makers:
    - title: "VP of Sales"
      name: "TBD"
    - title: "CRO"
      name: "TBD"
  notes: "Recently raised Series B, expanding sales team"
```

### Step 4: Score Each Prospect

Apply the scoring rubric from Step 2:

```
Fit Score = (industry_score * 0.25) + (size_score * 0.20) + (geo_score * 0.15)
          + (tech_score * 0.15) + (pain_score * 0.15) + (budget_score * 0.10)
```

Each dimension scored 0-100, final score normalized to 0-100.

**Score Interpretation:**

| Score Range | Label | Action |
|-------------|-------|--------|
| 80-100 | Excellent Fit | Prioritize immediate outreach |
| 60-79 | Good Fit | Include in outreach campaign |
| 40-59 | Moderate Fit | Nurture / monitor |
| 0-39 | Low Fit | Deprioritize or exclude |

### Step 5: Rank and Recommend

1. Sort prospects by fit score (descending)
2. Generate summary with top recommendations
3. Flag any prospects with incomplete data for enrichment
4. Provide outreach priority tiers

**Output Format:**

```
## Prospect Research Results

**Parameters:** {industry} | {company_size} | {geography}
**Prospects Found:** {count}
**Average Fit Score:** {avg_score}

### Top Prospects

| Rank | Company | Fit Score | Size | Recommendation |
|------|---------|-----------|------|----------------|
| 1 | Acme Corp | 92 | 201-500 | Immediate outreach |
| 2 | Beta Inc | 85 | 51-200 | Immediate outreach |
| 3 | Gamma Ltd | 71 | 201-500 | Campaign inclusion |

### Recommendations
- {actionable recommendation 1}
- {actionable recommendation 2}
- {data enrichment suggestions}
```

## Quality Criteria

- [ ] All required inputs validated before processing
- [ ] ICP template correctly loaded and merged with custom criteria
- [ ] Each prospect has a complete profile with all required fields
- [ ] Fit scores calculated using consistent weighted methodology
- [ ] Prospects ranked correctly by descending fit score
- [ ] Output format is clear and actionable
- [ ] Recommendations are specific and data-driven
- [ ] No duplicate prospects in the list

## Error Handling

**Strategy:** graceful-fallback

**Common Errors:**

1. **Error:** Missing Required Inputs
   - **Cause:** User did not provide industry, company_size, or geography
   - **Resolution:** Prompt user for missing fields with examples
   - **Recovery:** Re-validate after user provides inputs

2. **Error:** ICP Template Not Found
   - **Cause:** `data/icp-templates.md` does not exist or is malformed
   - **Resolution:** Use default scoring weights, warn user
   - **Recovery:** Proceed with default ICP, suggest creating template

3. **Error:** No Prospects Match Criteria
   - **Cause:** Criteria too narrow or market too niche
   - **Resolution:** Suggest broadening criteria (larger geography, adjacent industries)
   - **Recovery:** Re-run with relaxed parameters

4. **Error:** Incomplete Prospect Data
   - **Cause:** Insufficient information available for scoring
   - **Resolution:** Flag incomplete prospects, score available dimensions only
   - **Recovery:** Recommend data enrichment for flagged prospects

---

## Performance

**Expected Metrics:**

```yaml
duration_expected: 2-5 min
cost_estimated: $0.002-0.010
token_usage: ~1,500-4,000 tokens
```

**Optimization Notes:**
- Validate inputs early to avoid wasted processing
- Cache ICP template for reuse across multiple runs
- Batch prospect scoring for efficiency

---

## Metadata

```yaml
story: N/A
version: 1.0.0
squad: sales-pipeline-squad
agent: prospector
dependencies:
  - data/icp-templates.md
tags:
  - prospecting
  - research
  - lead-generation
updated_at: 2026-03-28
```
