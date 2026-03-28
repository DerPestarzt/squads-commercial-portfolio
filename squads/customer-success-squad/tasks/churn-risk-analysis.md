---
task: churnRiskAnalysis()
responsavel: "Cassandra"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: customer_data
    tipo: string
    obrigatorio: true
  - nome: health_score
    tipo: string
    obrigatorio: false
Saida:
  - nome: risk_report
    tipo: string
    obrigatorio: true
  - nome: recommended_actions
    tipo: string
    obrigatorio: true
Checklist:
  - Validate customer data inputs
  - Identify early warning signals
  - Calculate churn risk probability and timeline
  - Generate prioritized intervention recommendations
---

# Task: Churn Risk Analysis

## Metadata

| Field        | Value                          |
|--------------|--------------------------------|
| **Task ID**  | cs-churn-risk-analysis         |
| **Agent**    | @churn-predictor (Cassandra)   |
| **Command**  | `*churn-analysis`             |
| **Duration** | 3-5 minutes                    |
| **Mode**     | Interactive                    |

## Description

Analyze churn risk for a single customer or across a portfolio. Identify
early warning signals, calculate risk probability, estimate churn timeline,
and produce a prioritized risk matrix with recommended interventions.

## Input Contract

### Required Inputs

| Input              | Type           | Description                                   |
|--------------------|----------------|-----------------------------------------------|
| `customer_data`    | text/structured| Customer info, metrics, or portfolio overview |

### Optional Inputs

| Input              | Type           | Default       | Description                        |
|--------------------|----------------|---------------|------------------------------------|
| `health_score`     | number/object  | null          | Output from @health-scorer         |
| `renewal_date`     | date           | null          | Contract renewal date              |
| `arr`              | number         | null          | Annual recurring revenue           |
| `contract_length`  | string         | null          | Contract duration                  |
| `interaction_log`  | text           | null          | Recent CSM/support interactions    |
| `mode`             | string         | "single"      | single / portfolio                 |

### Input Examples

**Single customer:**
```
Analyze churn risk for TechStart Inc.
- Health score: 38 (yellow zone, declining)
- Usage dropped 25% in last 60 days
- 2 executive escalations last month
- Renewal in 45 days, $85K ARR
- Their VP of Engineering (our champion) left 3 weeks ago
```

**Portfolio mode:**
```yaml
portfolio:
  - name: TechStart Inc
    health: 38
    arr: 85000
    renewal_days: 45
    notes: "Champion left, usage declining"
  - name: GlobalRetail
    health: 62
    arr: 200000
    renewal_days: 120
    notes: "Slow feature adoption, competitor evaluation"
  - name: FinanceFirst
    health: 25
    arr: 150000
    renewal_days: 30
    notes: "Executive complaint, 5 open P1 tickets"
```

## Execution Steps

### Single Customer Mode

1. **Collect Signals**
   - Map all available data to primary signal categories
   - Map remaining data to secondary signal categories
   - Identify data gaps that limit confidence

2. **Score Each Signal**
   - Rate each detected signal 0-100 (higher = healthier)
   - Apply signal weights from methodology
   - Note signal velocity (worsening / stable / improving)

3. **Calculate Risk Score**
   ```
   risk_score = sum(signal_score * signal_weight)
   confidence = data_completeness * pattern_match_strength
   ```

4. **Determine Risk Level**
   - Critical (0-20): Churn likely within 30 days
   - High (21-40): Churn likely within 60 days
   - Medium (41-60): Churn possible within 90 days
   - Low (61-100): No immediate churn risk

5. **Build Early Warning Timeline**
   - Sequence detected signals chronologically
   - Identify inflection points where risk accelerated
   - Estimate remaining window for intervention

6. **Generate Recommendations**
   - Immediate actions (24-48 hours)
   - Short-term interventions (1-2 weeks)
   - Escalation path if needed

### Portfolio Mode

1. **Score all accounts** using single-customer methodology
2. **Build Risk Matrix** (risk level vs. ARR)
3. **Priority sort** by combined risk and revenue impact
4. **Calculate portfolio risk** (total ARR at risk per level)
5. **Identify systemic patterns** across accounts

## Output Contract

### Single Customer Output

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `customer_name`        | string   | Customer identifier                       |
| `risk_level`           | string   | critical / high / medium / low            |
| `risk_score`           | number   | Composite risk score (0-100)              |
| `confidence`           | string   | Percentage with qualifier                 |
| `predicted_timeline`   | string   | Estimated time to churn event             |
| `signals_detected`     | array    | Ranked list of risk signals with evidence |
| `contributing_factors` | array    | Root cause analysis                       |
| `intervention_window`  | string   | Remaining time to act effectively         |
| `recommended_actions`  | array    | Prioritized intervention steps            |

### Portfolio Output (additional)

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `risk_matrix`          | table    | All accounts by risk level and ARR        |
| `total_arr_at_risk`    | object   | ARR summed by risk category               |
| `priority_list`        | array    | Accounts sorted by intervention priority  |
| `systemic_patterns`    | array    | Cross-account risk patterns               |

### Output Example

```markdown
# Churn Risk Analysis: TechStart Inc

## Risk Summary
| Metric              | Value                    |
|---------------------|--------------------------|
| **Risk Level**      | CRITICAL                 |
| **Risk Score**      | 18/100                   |
| **Confidence**      | 78%                      |
| **Predicted Timeline** | Churn within 30 days  |
| **Intervention Window** | 10-15 days remaining |

## Detected Signals (by impact)
1. **Champion Departure** [CRITICAL] — VP of Engineering left 3 weeks ago
2. **Usage Decline** [HIGH] — 25% drop in 60 days, accelerating
3. **Support Escalations** [HIGH] — 2 executive escalations in 30 days
4. **Renewal Proximity** [MEDIUM] — 45 days to renewal, no discussion started

## Recommended Actions
- **[24h]** Executive sponsor call — VP-level outreach to new stakeholder
- **[48h]** Emergency value audit with remaining champion
- **[1 week]** Custom success plan with 30-day milestones
- **[Escalate]** If no response in 72h, escalate to CS VP
```

## Post-Conditions

- Risk report is generated and formatted
- If risk level is Critical or High, recommend routing to `*retention-playbook`
- Portfolio mode produces downloadable risk matrix

## Error Handling

| Error                        | Resolution                                  |
|------------------------------|---------------------------------------------|
| No data for risk signals     | Request health score or usage overview first |
| Single data point only       | Score with low confidence, flag limitation   |
| Conflicting signals          | Weight recent signals higher, note conflict  |
