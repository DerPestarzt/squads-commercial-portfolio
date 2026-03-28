---
task: retentionPlaybook()
responsavel: "Remy"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: customer_name
    tipo: string
    obrigatorio: true
  - nome: risk_level
    tipo: string
    obrigatorio: true
  - nome: risk_drivers
    tipo: string
    obrigatorio: true
Saida:
  - nome: playbook
    tipo: string
    obrigatorio: true
  - nome: success_metrics
    tipo: string
    obrigatorio: true
Checklist:
  - Validate customer name and risk classification
  - Assess risk drivers and root causes
  - Design personalized retention action plan
  - Define measurable success metrics and milestones
---

# Task: Retention Playbook Generation

## Metadata

| Field        | Value                              |
|--------------|------------------------------------|
| **Task ID**  | cs-retention-playbook              |
| **Agent**    | @retention-strategist (Remy)       |
| **Command**  | `*retention-playbook`             |
| **Duration** | 3-5 minutes                        |
| **Mode**     | Interactive                        |

## Description

Generate a personalized, actionable retention playbook for an at-risk customer.
The playbook includes a situation assessment, step-by-step action plan with
owners and timelines, talking points, concession framework, and measurable
success criteria.

## Input Contract

### Required Inputs

| Input              | Type           | Description                                   |
|--------------------|----------------|-----------------------------------------------|
| `customer_name`    | string         | Customer name or account identifier           |
| `risk_level`       | string         | critical / high / medium / low                |
| `risk_drivers`     | text/array     | Key factors driving churn risk                |

### Optional Inputs

| Input              | Type           | Default       | Description                        |
|--------------------|----------------|---------------|------------------------------------|
| `health_score`     | number         | null          | Current health score               |
| `segment`          | string         | auto-detect   | enterprise / mid_market / smb      |
| `arr`              | number         | null          | Annual recurring revenue           |
| `renewal_date`     | date           | null          | Contract renewal date              |
| `key_contacts`     | array          | null          | Key stakeholders and roles         |
| `relationship_history` | text       | null          | CSM notes, interaction history     |
| `previous_playbook`| text           | null          | Prior retention attempt details    |
| `concession_budget`| string         | "standard"    | Concession authority level         |

### Input Example

```
Build a retention playbook for DataFlow Systems:
- Risk level: High (score 32)
- Risk drivers: Usage declined 30%, 2 escalations, competitor eval started
- Segment: Enterprise, $250K ARR
- Renewal: 60 days
- Key contacts: CTO (neutral), VP Eng (detractor), Dir Product (champion)
- History: Successful onboarding, issues started after their reorg in Q2
```

## Execution Steps

1. **Assess Situation**
   - Classify risk level and urgency
   - Map stakeholder landscape (champions, neutrals, detractors)
   - Identify root cause vs. symptoms
   - Determine playbook template (from `data/retention-playbooks.md`)

2. **Select Playbook Template**
   - Match primary risk driver to template:
     - Declining usage → Usage Recovery Playbook
     - Support escalation → Service Recovery Playbook
     - Renewal risk → Renewal Rescue Playbook
     - Sponsor change → Relationship Rebuild Playbook
     - Competitor threat → Competitive Defense Playbook
   - Customize template for segment and situation

3. **Build Action Plan**
   - Define actions for each phase (immediate, short-term, medium-term)
   - Assign owners (CSM, Manager, Executive, Technical)
   - Set specific timelines and deadlines
   - Prioritize actions by impact and effort

4. **Craft Talking Points**
   - Opening conversation framework
   - Value reinforcement messaging
   - Objection handling scripts for known concerns
   - Commitment and next-step language

5. **Define Concession Framework**
   - Tier 1: No-cost value adds (training, support upgrade)
   - Tier 2: Service credits or extended terms
   - Tier 3: Pricing adjustments (requires approval)
   - Each tier with ROI justification and approval path

6. **Set Success Metrics**
   - Define what "recovered" looks like (quantified)
   - Milestone checkpoints at 7, 14, 30, 60 days
   - Escalation triggers if playbook is not working
   - Exit criteria for returning to standard CS operations

7. **Format and Validate**
   - Apply quality checklist from `checklists/cs-quality.md`
   - Ensure all sections are complete and actionable

## Output Contract

### Primary Output: Retention Playbook

| Section               | Contents                                          |
|-----------------------|---------------------------------------------------|
| `situation_summary`   | 3-5 sentence assessment of current state          |
| `risk_classification` | Risk level, drivers, urgency, timeline            |
| `stakeholder_map`     | Key contacts with stance and influence level       |
| `action_plan`         | Phased actions with owner, timeline, priority      |
| `talking_points`      | Conversation frameworks and scripts                |
| `concession_framework`| Tiered offers with approval requirements           |
| `success_metrics`     | Measurable outcomes and milestone checkpoints      |
| `follow_up_cadence`   | Touchpoint schedule with content guidance          |
| `escalation_path`     | When and how to escalate                          |

### Output Example

```markdown
# Retention Playbook: DataFlow Systems

## Situation Summary
DataFlow Systems is a high-value enterprise account ($250K ARR) showing
significant churn risk (score: 32, HIGH). Usage has declined 30% since
their Q2 reorganization, they have initiated a competitor evaluation, and
the relationship is strained by 2 recent escalations. Renewal is in 60 days.

## Stakeholder Map
| Name        | Role        | Stance    | Influence | Strategy         |
|-------------|-------------|-----------|-----------|------------------|
| J. Chen     | CTO         | Neutral   | High      | Win with ROI data|
| R. Patel    | VP Eng      | Detractor | High      | Address concerns |
| S. Kim      | Dir Product | Champion  | Medium    | Leverage as ally |

## Action Plan

### Phase 1: Immediate (Days 1-3)
| # | Action                              | Owner       | Priority |
|---|-------------------------------------|-------------|----------|
| 1 | Executive sponsor call to CTO       | CS VP       | P0       |
| 2 | 1:1 with champion (S. Kim)          | CSM         | P0       |
| 3 | Compile value delivered report       | CSM         | P1       |

### Phase 2: Short-Term (Days 4-14)
| # | Action                              | Owner       | Priority |
|---|-------------------------------------|-------------|----------|
| 4 | Strategic review meeting             | CSM + Mgr   | P0       |
| 5 | Technical deep-dive on underused features | SE     | P1       |
| 6 | Competitive comparison document      | CSM         | P1       |

### Phase 3: Medium-Term (Days 15-45)
| # | Action                              | Owner       | Priority |
|---|-------------------------------------|-------------|----------|
| 7 | 30-day success plan checkpoint       | CSM         | P0       |
| 8 | Executive QBR with ROI presentation  | CS VP + CSM | P0       |
| 9 | Renewal proposal with terms          | CSM + Sales | P1       |
```

## Post-Conditions

- Playbook document is generated and formatted
- Handed off to @cs-chief for review
- CSM team receives actionable document for execution

## Error Handling

| Error                           | Resolution                                 |
|---------------------------------|--------------------------------------------|
| Risk level not provided         | Request churn analysis first               |
| No stakeholder information      | Build playbook with generic roles          |
| Previous playbook failed        | Escalate approach, avoid repeating tactics |
