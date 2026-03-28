---
task: healthAssessment()
responsavel: "Halo"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: customer_name
    tipo: string
    obrigatorio: true
  - nome: customer_data
    tipo: string
    obrigatorio: true
Saida:
  - nome: health_scorecard
    tipo: string
    obrigatorio: true
  - nome: recommendations
    tipo: string
    obrigatorio: true
Checklist:
  - Validate customer name and data inputs
  - Score each health dimension
  - Calculate composite health score
  - Generate priority-ranked recommendations
---

# Task: Health Assessment

## Metadata

| Field        | Value                          |
|--------------|--------------------------------|
| **Task ID**  | cs-health-assessment           |
| **Agent**    | @health-scorer (Halo)          |
| **Command**  | `*health-check`               |
| **Duration** | 3-5 minutes                    |
| **Mode**     | Interactive                    |

## Description

Perform a comprehensive, multidimensional health assessment for a single
customer or a batch of customers, producing a scored health scorecard with
trend analysis and actionable recommendations.

## Input Contract

### Required Inputs

| Input              | Type           | Description                                  |
|--------------------|----------------|----------------------------------------------|
| `customer_name`    | string         | Customer name or account identifier          |
| `customer_data`    | text/structured| Usage data, metrics, or descriptive overview |

### Optional Inputs

| Input              | Type           | Default       | Description                     |
|--------------------|----------------|---------------|---------------------------------|
| `time_period`      | string         | "90 days"     | Lookback period for trends      |
| `segment`          | string         | auto-detect   | enterprise / mid_market / smb   |
| `previous_score`   | number         | null          | Previous health score for delta |
| `support_data`     | text           | null          | Support ticket summary          |
| `nps_csat`         | object         | null          | Survey scores                   |
| `benchmark`        | boolean        | true          | Include segment benchmark       |

### Input Examples

**Minimal input:**
```
Customer: Acme Corp
They've been using our platform for 6 months. Usage has been declining
lately and they opened 3 support tickets last month.
```

**Structured input:**
```yaml
customer_name: Acme Corp
segment: mid_market
usage:
  dau_mau_ratio: 0.35
  logins_per_week: 12
  features_used: 8
  features_purchased: 15
support:
  tickets_last_90d: 7
  avg_resolution_hours: 48
  escalations: 1
nps: 6
csat: 72
engagement:
  trend_30d: -8%
  trend_60d: -12%
  trend_90d: -5%
```

## Execution Steps

1. **Parse Input**
   - Extract customer identifier and available data points
   - Identify which dimensions have sufficient data
   - Flag any missing dimensions

2. **Score Each Dimension**
   - Usage Frequency (0-100): Evaluate DAU/MAU, login patterns
   - Feature Adoption (0-100): Calculate adoption percentage
   - Support Tickets (0-100): Assess volume, severity, trends
   - NPS/CSAT (0-100): Map survey scores to health range
   - Engagement Trend (0-100): Analyze 30/60/90-day trajectory

3. **Calculate Composite Score**
   ```
   composite = (usage * 0.25) + (adoption * 0.20) + (support * 0.20)
             + (nps * 0.15) + (trend * 0.20)
   ```
   - Adjust weights if dimensions have missing data
   - Note confidence level based on data completeness

4. **Classify Zone**
   - Green (71-100): Healthy
   - Yellow (31-70): At Risk
   - Red (0-30): Critical

5. **Generate Trend Analysis**
   - Compare to previous score if available
   - Identify improving/declining dimensions
   - Project trajectory if current trends continue

6. **Produce Recommendations**
   - Priority-ranked actions based on weakest dimensions
   - Specific next steps for each recommendation
   - Suggested follow-up timeline

7. **Format Output**
   - Use `templates/health-scorecard-tmpl.md`
   - Validate against `checklists/cs-quality.md`

## Output Contract

### Primary Output: Health Scorecard

| Field                | Type     | Description                            |
|----------------------|----------|----------------------------------------|
| `customer_name`      | string   | Customer identifier                    |
| `composite_score`    | number   | Overall health score (0-100)           |
| `zone`               | string   | green / yellow / red                   |
| `dimension_scores`   | object   | Individual scores per dimension        |
| `trend`              | string   | improving / stable / declining         |
| `score_delta`        | number   | Change from previous score (if known)  |
| `confidence`         | string   | high / medium / low                    |
| `data_gaps`          | array    | Dimensions with insufficient data      |
| `recommendations`    | array    | Prioritized action items               |
| `next_review_date`   | string   | Suggested follow-up date               |

### Output Example

```markdown
# Health Scorecard: Acme Corp

**Overall Score: 48/100** | Zone: YELLOW (At Risk)
**Trend:** Declining (-12 pts from last quarter)
**Confidence:** Medium (NPS data from 60 days ago)

## Dimension Breakdown

| Dimension          | Score | Weight | Weighted | Trend |
|--------------------|-------|--------|----------|-------|
| Usage Frequency    | 42    | 25%    | 10.5     | ↓     |
| Feature Adoption   | 53    | 20%    | 10.6     | →     |
| Support Tickets    | 38    | 20%    | 7.6      | ↓     |
| NPS/CSAT           | 55    | 15%    | 8.25     | →     |
| Engagement Trend   | 35    | 20%    | 7.0      | ↓     |

## Recommendations
1. **[P0] Address usage decline** — Schedule adoption workshop this week
2. **[P1] Resolve open support issues** — Escalate 2 pending tickets
3. **[P2] Feature adoption gap** — Identify 3 unused high-value features
```

## Post-Conditions

- Health scorecard document is generated
- If zone is Yellow or Red, suggest routing to `*churn-analysis`
- Score is available for QBR integration if needed

## Error Handling

| Error                        | Resolution                              |
|------------------------------|-----------------------------------------|
| No customer data provided    | Request minimum: name + usage overview  |
| All dimensions missing data  | Cannot score — request more information |
| Conflicting data signals     | Note conflict, use conservative scoring |
