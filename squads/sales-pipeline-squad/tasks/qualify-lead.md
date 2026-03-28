---
task: qualifyLead()
responsavel: "Quinn"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: prospect_profile
    tipo: string
    obrigatorio: true
  - nome: framework
    tipo: string
    obrigatorio: true
Saida:
  - nome: scorecard
    tipo: string
    obrigatorio: true
  - nome: recommendation
    tipo: string
    obrigatorio: true
Checklist:
  - Validate prospect profile data completeness
  - Apply selected qualification framework
  - Score each dimension with rationale
  - Generate pursue/nurture/disqualify recommendation
---

## Execution Modes

**Choose your execution mode:**

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Autonomous qualification with logged scoring decisions
- Minimal user interaction
- **Best for:** Well-documented prospects with clear data

### 2. Interactive Mode - Balanced, Educational (5-10 prompts) **[DEFAULT]**
- Guided qualification with framework explanations
- Checkpoints for each scoring dimension
- **Best for:** Learning qualification frameworks, nuanced leads

### 3. Pre-Flight Planning - Comprehensive Upfront Planning
- Full prospect analysis upfront
- All qualification questions gathered first
- **Best for:** Enterprise deals, complex multi-stakeholder situations

**Parameter:** `mode` (optional, default: `interactive`)

---

## Task Definition (AIOX Task Format V1.0)

```yaml
task: qualifyLead()
responsável: @qualifier (Quinn)
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: prospect_profile
  tipo: object
  origem: Pipeline context / User Input
  obrigatório: false
  validação: Must contain at least company_name. Can be output from prospect-research task.

- campo: free_description
  tipo: string
  origem: User Input
  obrigatório: false
  validação: Non-empty string describing the prospect/opportunity. At least one of prospect_profile or free_description is required.

- campo: framework
  tipo: string
  origem: User Input
  obrigatório: false
  validação: "BANT" or "MEDDIC". Default: "BANT"

- campo: additional_context
  tipo: string
  origem: User Input
  obrigatório: false
  validação: Any extra notes about the prospect or opportunity

**Saída:**
- campo: scorecard
  tipo: object
  destino: Pipeline context
  persistido: true

- campo: overall_score
  tipo: number
  destino: Pipeline context
  persistido: true

- campo: recommendation
  tipo: string
  destino: Pipeline context / User output
  persistido: true

- campo: next_steps
  tipo: array
  destino: User output
  persistido: false
```

---

## Pre-Conditions

**Purpose:** Validate prerequisites BEFORE task execution (blocking)

**Checklist:**

```yaml
pre-conditions:
  - [ ] At least one of prospect_profile or free_description is provided
    tipo: pre-condition
    blocker: true
    validação: |
      Verify prospect_profile is non-null OR free_description is non-empty
    error_message: "Pre-condition failed: Provide either a prospect profile or a free-text description of the lead"
  - [ ] Sales frameworks reference exists
    tipo: pre-condition
    blocker: false
    validação: |
      Check data/sales-frameworks.md exists for framework definitions
    error_message: "Warning: sales-frameworks.md not found. Will use built-in BANT/MEDDIC definitions."
```

---

## Post-Conditions

**Purpose:** Validate execution success AFTER task completes

**Checklist:**

```yaml
post-conditions:
  - [ ] Scorecard contains scores for all framework dimensions
    tipo: post-condition
    blocker: true
    validação: |
      Verify scorecard has entries for each dimension with scores 1-10
    error_message: "Post-condition failed: Incomplete scorecard — missing dimension scores"
  - [ ] Recommendation is one of pursue/nurture/disqualify
    tipo: post-condition
    blocker: true
    validação: |
      Verify recommendation is exactly "pursue", "nurture", or "disqualify"
    error_message: "Post-condition failed: Invalid recommendation value"
```

---

## Acceptance Criteria

**Purpose:** Definitive pass/fail criteria for task completion

**Checklist:**

```yaml
acceptance-criteria:
  - [ ] All framework dimensions scored with justification
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert each dimension has score (1-10) and rationale string
    error_message: "Acceptance criterion not met: Missing scores or justifications"
  - [ ] Overall score calculated correctly from dimension scores
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert overall_score equals weighted average of dimension scores
    error_message: "Acceptance criterion not met: Overall score calculation error"
  - [ ] Clear recommendation with actionable next steps
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert recommendation is set and next_steps array has at least 1 entry
    error_message: "Acceptance criterion not met: Missing recommendation or next steps"
```

---

# Qualify Lead

## Purpose

Evaluate a prospect or opportunity using structured sales qualification frameworks (BANT or MEDDIC). Produce a detailed scorecard with per-dimension scores, an overall qualification score, and a clear pursue/nurture/disqualify recommendation.

## Prerequisites

- Prospect profile from prospect-research task OR free-text description
- Sales frameworks reference in `data/sales-frameworks.md` (optional, built-in fallback)
- Context about the opportunity or interaction history

## Process

### Step 1: Gather Prospect Information

Parse the input to extract qualification-relevant data:

- If `prospect_profile` provided: extract structured fields directly
- If `free_description` provided: analyze text to identify key signals
- If both provided: merge, with structured profile taking precedence

```
ELICIT: Missing Qualification Data (Interactive mode)
"To qualify this lead, I need clarity on:
 - What is the prospect's likely budget range?
 - Who is the decision maker?
 - What is their timeline for a solution?
 - What specific need/pain are they trying to solve?"
```

### Step 2: Apply Qualification Framework

Load framework definition from `data/sales-frameworks.md` or use built-in definitions.

#### BANT Framework

| Dimension | Weight | Score Range | Description |
|-----------|--------|-------------|-------------|
| **B**udget | 30% | 1-10 | Does the prospect have budget allocated? |
| **A**uthority | 25% | 1-10 | Are we talking to the decision maker? |
| **N**eed | 25% | 1-10 | Is there a genuine pain point we solve? |
| **T**imeline | 20% | 1-10 | Is there urgency or a defined timeline? |

**BANT Scoring Guide:**

| Score | Budget | Authority | Need | Timeline |
|-------|--------|-----------|------|----------|
| 9-10 | Budget approved, allocated | C-level sponsor, final say | Critical pain, must-solve | Within 30 days |
| 7-8 | Budget likely, pending approval | Director+, strong influence | Important pain, actively seeking | 1-3 months |
| 5-6 | Budget possible, not confirmed | Manager, part of committee | Recognized need, exploring | 3-6 months |
| 3-4 | Budget uncertain, other priorities | Individual contributor | Nice-to-have, low priority | 6-12 months |
| 1-2 | No budget, no signals | No access to decision maker | No clear need identified | No timeline |

#### MEDDIC Framework

| Dimension | Weight | Score Range | Description |
|-----------|--------|-------------|-------------|
| **M**etrics | 20% | 1-10 | Quantifiable measures of success |
| **E**conomic Buyer | 20% | 1-10 | Access to the person with budget authority |
| **D**ecision Criteria | 15% | 1-10 | Understanding of how they will decide |
| **D**ecision Process | 15% | 1-10 | Understanding of the buying process |
| **I**dentify Pain | 15% | 1-10 | Clarity on the business pain |
| **C**hampion | 15% | 1-10 | Internal advocate for our solution |

### Step 3: Score Each Dimension (1-10)

For each framework dimension:

1. Evaluate available evidence from the prospect data
2. Assign a score from 1-10 based on the scoring guide
3. Document the rationale for each score
4. Flag dimensions with insufficient data (score with available info, note uncertainty)

```yaml
scorecard:
  framework: "BANT"
  dimensions:
    - name: "Budget"
      score: 7
      weight: 0.30
      rationale: "Series B funded, expanding sales team. Budget likely but not confirmed."
      confidence: "medium"
    - name: "Authority"
      score: 8
      weight: 0.25
      rationale: "VP of Sales identified as primary contact. Reports directly to CEO."
      confidence: "high"
    - name: "Need"
      score: 9
      weight: 0.25
      rationale: "Explicit pain around manual lead routing causing 40% lead leakage."
      confidence: "high"
    - name: "Timeline"
      score: 6
      weight: 0.20
      rationale: "Q3 planning cycle mentioned but no hard deadline."
      confidence: "medium"
```

### Step 4: Calculate Overall Score

```
Overall Score = SUM(dimension_score * dimension_weight) * 10
```

Normalize to 0-100 scale for consistency with pipeline metrics.

**Example (BANT):**
```
Overall = (7 * 0.30 + 8 * 0.25 + 9 * 0.25 + 6 * 0.20) * 10
        = (2.10 + 2.00 + 2.25 + 1.20) * 10
        = 7.55 * 10
        = 75.5
```

### Step 5: Recommend Action

| Overall Score | Recommendation | Action |
|---------------|---------------|--------|
| 75-100 | **PURSUE** | Move to active pipeline, schedule next meeting |
| 50-74 | **NURTURE** | Add to nurture campaign, follow up in 2-4 weeks |
| 0-49 | **DISQUALIFY** | Remove from active pipeline, document reasons |

Generate specific next steps based on the weakest dimensions:

```yaml
recommendation: "pursue"
next_steps:
  - "Confirm budget allocation with VP of Sales in next call"
  - "Request introduction to CEO for executive sponsorship"
  - "Send ROI calculator to quantify value proposition"
  - "Propose pilot program to accelerate timeline"
```

**Output Format:**

```
## Lead Qualification Report

**Prospect:** {company_name}
**Framework:** {BANT/MEDDIC}
**Overall Score:** {score}/100
**Recommendation:** {PURSUE/NURTURE/DISQUALIFY}

### Scorecard

| Dimension | Score | Weight | Weighted | Confidence | Rationale |
|-----------|-------|--------|----------|------------|-----------|
| Budget | 7/10 | 30% | 2.10 | Medium | Series B funded, budget likely |
| Authority | 8/10 | 25% | 2.00 | High | VP of Sales, reports to CEO |
| Need | 9/10 | 25% | 2.25 | High | 40% lead leakage pain point |
| Timeline | 6/10 | 20% | 1.20 | Medium | Q3 planning, no hard deadline |

### Next Steps
1. {step 1}
2. {step 2}
3. {step 3}

### Risk Factors
- {risk 1}
- {risk 2}
```

## Quality Criteria

- [ ] All framework dimensions scored with clear rationale
- [ ] Scores are evidence-based, not arbitrary
- [ ] Overall score correctly calculated from weighted dimensions
- [ ] Recommendation aligns with score thresholds
- [ ] Next steps are specific and actionable
- [ ] Weak dimensions have improvement suggestions
- [ ] Confidence levels noted for each dimension
- [ ] Output is formatted and readable

## Error Handling

**Strategy:** graceful-fallback

**Common Errors:**

1. **Error:** No Input Provided
   - **Cause:** Neither prospect_profile nor free_description was given
   - **Resolution:** Prompt user for at least a brief description of the lead
   - **Recovery:** Provide template: "Tell me about the prospect: company, contact, situation"

2. **Error:** Insufficient Data for Scoring
   - **Cause:** Not enough information to score one or more dimensions
   - **Resolution:** Score available dimensions, mark others as "unknown" with score 3 (neutral-low)
   - **Recovery:** Flag unknown dimensions in output, suggest discovery questions

3. **Error:** Invalid Framework Selection
   - **Cause:** User specified a framework other than BANT or MEDDIC
   - **Resolution:** Default to BANT, notify user of available options
   - **Recovery:** Suggest BANT for SMB/mid-market, MEDDIC for enterprise

4. **Error:** Sales Frameworks File Not Found
   - **Cause:** `data/sales-frameworks.md` does not exist
   - **Resolution:** Use built-in framework definitions (above)
   - **Recovery:** Warn user, proceed with built-in definitions

---

## Performance

**Expected Metrics:**

```yaml
duration_expected: 2-4 min
cost_estimated: $0.002-0.008
token_usage: ~1,200-3,500 tokens
```

**Optimization Notes:**
- Reuse prospect data from prospect-research output when available
- Cache framework definitions for multi-lead qualification sessions
- Batch multiple leads if qualifying a list

---

## Metadata

```yaml
story: N/A
version: 1.0.0
squad: sales-pipeline-squad
agent: qualifier
dependencies:
  - data/sales-frameworks.md
tags:
  - qualification
  - BANT
  - MEDDIC
  - lead-scoring
updated_at: 2026-03-28
```
