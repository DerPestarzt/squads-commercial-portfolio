---
task: pipelineReport()
responsavel: "Metrics"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: pipeline_data
    tipo: string
    obrigatorio: true
  - nome: time_period
    tipo: string
    obrigatorio: true
Saida:
  - nome: funnel_report
    tipo: string
    obrigatorio: true
  - nome: recommendations
    tipo: string
    obrigatorio: true
Checklist:
  - Validate pipeline data structure and completeness
  - Calculate funnel metrics and conversion rates
  - Generate visualization and analysis
  - Produce strategic recommendations
---

## Execution Modes

**Choose your execution mode:**

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Autonomous analysis with logged assumptions
- Minimal user interaction
- **Best for:** Regular pipeline reviews with structured data

### 2. Interactive Mode - Balanced, Educational (5-10 prompts) **[DEFAULT]**
- Guided analysis with metric explanations
- Checkpoints for interpretation and strategy
- **Best for:** First-time analysis, team discussions

### 3. Pre-Flight Planning - Comprehensive Upfront Planning
- Full data validation and scope definition upfront
- All assumptions confirmed before analysis
- **Best for:** Board presentations, strategic planning

**Parameter:** `mode` (optional, default: `interactive`)

---

## Task Definition (AIOX Task Format V1.0)

```yaml
task: pipelineReport()
responsável: @pipeline-analyst (Parker)
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: pipeline_data
  tipo: array
  origem: Pipeline context / User Input
  obrigatório: false
  validação: Array of deal objects with stage, value, and age fields

- campo: deal_descriptions
  tipo: string
  origem: User Input
  obrigatório: false
  validação: Free-text description of current pipeline. At least one of pipeline_data or deal_descriptions is required.

- campo: time_period
  tipo: string
  origem: User Input
  obrigatório: false
  validação: Reporting period (e.g., "Q1 2026", "March 2026", "Last 30 days"). Default: current month.

- campo: target_revenue
  tipo: number
  origem: User Input
  obrigatório: false
  validação: Revenue target for forecast comparison. Default: not set.

**Saída:**
- campo: funnel_report
  tipo: object
  destino: User output
  persistido: false

- campo: ascii_funnel
  tipo: string
  destino: User output (part of funnel_report)
  persistido: false

- campo: metrics
  tipo: object
  destino: Pipeline context
  persistido: true

- campo: bottleneck_analysis
  tipo: array
  destino: User output (part of funnel_report)
  persistido: false

- campo: recommendations
  tipo: array
  destino: User output (part of funnel_report)
  persistido: false

- campo: forecast
  tipo: object
  destino: Pipeline context
  persistido: true
```

---

## Pre-Conditions

**Purpose:** Validate prerequisites BEFORE task execution (blocking)

**Checklist:**

```yaml
pre-conditions:
  - [ ] At least one of pipeline_data or deal_descriptions is provided
    tipo: pre-condition
    blocker: true
    validação: |
      Verify pipeline_data is non-empty array OR deal_descriptions is non-empty string
    error_message: "Pre-condition failed: Provide either structured pipeline data or deal descriptions"
```

---

## Post-Conditions

**Purpose:** Validate execution success AFTER task completes

**Checklist:**

```yaml
post-conditions:
  - [ ] Report contains ASCII funnel, metrics, and recommendations
    tipo: post-condition
    blocker: true
    validação: |
      Verify funnel_report contains ascii_funnel, metrics, bottleneck_analysis, and recommendations
    error_message: "Post-condition failed: Report is incomplete — missing required sections"
  - [ ] All stage metrics are non-negative numbers
    tipo: post-condition
    blocker: true
    validação: |
      Verify all metric values are >= 0
    error_message: "Post-condition failed: Negative metric values detected"
```

---

## Acceptance Criteria

**Purpose:** Definitive pass/fail criteria for task completion

**Checklist:**

```yaml
acceptance-criteria:
  - [ ] ASCII funnel accurately represents pipeline stage distribution
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert funnel widths are proportional to deal counts or values per stage
    error_message: "Acceptance criterion not met: Funnel visualization does not match data"
  - [ ] Conversion rates calculated between each stage
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert conversion_rate exists for each stage transition
    error_message: "Acceptance criterion not met: Missing conversion rate calculations"
  - [ ] At least one bottleneck identified with supporting data
    tipo: acceptance-criterion
    blocker: false
    validação: |
      Assert bottleneck_analysis has at least one entry with stage, metric, and explanation
    error_message: "Warning: No bottlenecks identified — verify pipeline health is truly optimal"
  - [ ] Recommendations are specific and actionable
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert recommendations array has at least 2 entries with specific actions
    error_message: "Acceptance criterion not met: Recommendations are missing or too vague"
```

---

# Pipeline Report

## Purpose

Analyze the current sales pipeline to produce a comprehensive funnel report with visual representation, key metrics, bottleneck identification, revenue forecast, and strategic recommendations.

## Prerequisites

- Pipeline data (structured or described) available
- Understanding of sales stages used in the pipeline
- Revenue targets for forecast comparison (optional)

## Process

### Step 1: Parse Pipeline Data

Accept data in multiple formats and normalize:

**Structured format (preferred):**
```yaml
pipeline:
  - deal: "Acme Corp"
    stage: "Discovery"
    value: 50000
    age_days: 12
    probability: 20
    owner: "Rep A"
  - deal: "Beta Inc"
    stage: "Proposal"
    value: 120000
    age_days: 35
    probability: 60
    owner: "Rep B"
```

**Free-text format:**
Parse deal descriptions and extract stage, value, and other attributes. Ask for clarification if ambiguous.

**Standard Pipeline Stages:**

| Stage | Order | Typical Probability |
|-------|-------|-------------------|
| Prospecting | 1 | 10% |
| Discovery | 2 | 20% |
| Qualification | 3 | 40% |
| Proposal | 4 | 60% |
| Negotiation | 5 | 80% |
| Closed Won | 6 | 100% |
| Closed Lost | -- | 0% |

### Step 2: Calculate Stage Metrics

For each stage, compute:

| Metric | Formula | Description |
|--------|---------|-------------|
| Deal Count | count(deals in stage) | Number of deals |
| Total Value | sum(deal values) | Pipeline value at stage |
| Avg Deal Size | total_value / deal_count | Average deal value |
| Avg Age (days) | avg(deal age_days) | How long deals stay |
| Conversion Rate | deals_next_stage / deals_this_stage | Stage-to-stage conversion |
| Weighted Value | total_value * stage_probability | Expected revenue |
| Velocity | avg_deal_value * conversion_rate / avg_age | Pipeline speed |

**Aggregate Metrics:**

| Metric | Formula |
|--------|---------|
| Total Pipeline Value | sum(all deal values) |
| Weighted Pipeline | sum(weighted values) |
| Avg Sales Cycle | avg(age of Closed Won deals) |
| Win Rate | Closed Won / (Closed Won + Closed Lost) |
| Avg Deal Size | Total Value / Total Deals |

### Step 3: Generate ASCII Funnel

Create a visual funnel representation:

```
                    SALES PIPELINE FUNNEL
                    Period: March 2026

    ================================================
    |            PROSPECTING (15 deals)            |  $375K
    ================================================
        ========================================
        |        DISCOVERY (10 deals)          |    $420K
        ========================================
            ============================
            |   QUALIFICATION (7)      |          $380K
            ============================
                ====================
                | PROPOSAL (4)     |              $340K
                ====================
                    ============
                    | NEGOT (3)|                   $290K
                    ============
                      ========
                      |WON(2)|                    $210K
                      ========

    Conversion:  67%    70%    57%    75%    67%
    Avg Age:     5d     12d    18d    25d    30d
```

**Funnel Width Calculation:**
- Widest stage = full width (48 chars)
- Other stages = (stage_deals / max_deals) * 48 chars
- Minimum width = 8 chars (for readability)

### Step 4: Identify Bottlenecks

Analyze for pipeline problems:

| Bottleneck Type | Detection Signal | Severity |
|-----------------|-----------------|----------|
| Conversion Drop | Stage conversion < 50% | High |
| Stale Deals | Avg age > 2x benchmark | High |
| Top-Heavy Funnel | >60% deals in early stages | Medium |
| Bottom-Heavy Funnel | Few deals in early stages | High |
| Value Concentration | >50% value in 1-2 deals | Medium |
| Low Win Rate | Win rate < 20% | High |
| Long Sales Cycle | Avg cycle > industry avg | Medium |

For each bottleneck detected:

```yaml
bottleneck:
  stage: "Qualification → Proposal"
  type: "Conversion Drop"
  severity: "High"
  metric: "Conversion rate: 35% (benchmark: 55%)"
  impact: "Estimated $180K in lost revenue per quarter"
  root_causes:
    - "Unclear value proposition for mid-market segment"
    - "Missing technical validation step"
  recommendation: "Add solution architect to qualification calls"
```

### Step 5: Forecast and Recommend

**Revenue Forecast:**

```
Weighted Forecast = SUM(deal_value * stage_probability)
Best Case         = SUM(deal_value) for all active deals
Worst Case        = SUM(deal_value) for Negotiation+ only
Expected          = Weighted Forecast adjusted for historical win rate
```

**Forecast vs Target:**
```
Target:    $500,000
Weighted:  $385,000 (77% of target)
Gap:       $115,000
Coverage:  1.3x (pipeline / target ratio; healthy >= 3x)
```

**Generate Recommendations:**

1. Address identified bottlenecks (specific actions)
2. Pipeline coverage recommendations
3. Deal acceleration suggestions
4. Resource allocation advice
5. Next review cadence suggestion

**Output Format:**

```
## Pipeline Analysis Report

**Period:** {time_period}
**Generated:** {date}

### Summary Metrics

| Metric | Value |
|--------|-------|
| Total Pipeline Value | ${total_value} |
| Weighted Pipeline | ${weighted_value} |
| Active Deals | {deal_count} |
| Avg Deal Size | ${avg_deal_size} |
| Win Rate | {win_rate}% |
| Avg Sales Cycle | {avg_cycle} days |

### Funnel Visualization

{ascii_funnel}

### Stage Breakdown

| Stage | Deals | Value | Avg Age | Conv Rate |
|-------|-------|-------|---------|-----------|
| ... | ... | ... | ... | ... |

### Bottlenecks

{bottleneck analysis for each issue found}

### Revenue Forecast

| Scenario | Amount | vs Target |
|----------|--------|-----------|
| Best Case | ${best} | {%} |
| Weighted | ${weighted} | {%} |
| Worst Case | ${worst} | {%} |
| Target | ${target} | -- |

### Recommendations

1. {recommendation with specific action}
2. {recommendation with specific action}
3. {recommendation with specific action}

### Next Steps
- Review again in {cadence}
- Focus area: {key bottleneck}
```

## Quality Criteria

- [ ] All pipeline data accurately parsed and categorized
- [ ] Stage metrics calculated correctly (verifiable math)
- [ ] ASCII funnel proportional to actual data
- [ ] Conversion rates computed for all stage transitions
- [ ] At least one bottleneck identified (or explicit "healthy pipeline" statement)
- [ ] Revenue forecast includes weighted, best, and worst scenarios
- [ ] Recommendations are specific, actionable, and data-driven
- [ ] Report is clear enough for non-technical stakeholders

## Error Handling

**Strategy:** graceful-fallback

**Common Errors:**

1. **Error:** No Pipeline Data Provided
   - **Cause:** Neither pipeline_data nor deal_descriptions provided
   - **Resolution:** Prompt user for pipeline information
   - **Recovery:** "Describe your current deals: company names, stages, and approximate values"

2. **Error:** Insufficient Data for Metrics
   - **Cause:** Too few deals to calculate meaningful metrics
   - **Resolution:** Calculate available metrics, note statistical limitations
   - **Recovery:** Flag: "With fewer than 5 deals, metrics are directional only"

3. **Error:** Unknown Pipeline Stages
   - **Cause:** Deal stages do not match standard stages
   - **Resolution:** Map custom stages to standard equivalents, confirm with user
   - **Recovery:** Show mapping and ask: "Is this mapping correct?"

4. **Error:** Missing Deal Values
   - **Cause:** Some deals have no monetary value assigned
   - **Resolution:** Use deal count metrics instead of value metrics where needed
   - **Recovery:** Flag deals without values, suggest adding estimates

5. **Error:** No Target Revenue Set
   - **Cause:** target_revenue not provided for forecast comparison
   - **Resolution:** Skip target comparison section, show absolute forecast only
   - **Recovery:** Suggest: "Set a revenue target for gap analysis"

---

## Performance

**Expected Metrics:**

```yaml
duration_expected: 2-5 min
cost_estimated: $0.002-0.010
token_usage: ~1,500-4,500 tokens
```

**Optimization Notes:**
- Parse and validate data upfront to avoid re-processing
- Generate funnel visualization after metrics are complete
- Cache stage definitions for consistent analysis

---

## Metadata

```yaml
story: N/A
version: 1.0.0
squad: sales-pipeline-squad
agent: pipeline-analyst
dependencies: []
tags:
  - pipeline
  - analytics
  - funnel
  - forecasting
  - reporting
updated_at: 2026-03-28
```
