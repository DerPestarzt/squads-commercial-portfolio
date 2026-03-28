---
task: qbrGeneration()
responsavel: "Quinn"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: customer_name
    tipo: string
    obrigatorio: true
  - nome: customer_context
    tipo: string
    obrigatorio: true
Saida:
  - nome: qbr_document
    tipo: string
    obrigatorio: true
  - nome: expansion_opportunities
    tipo: string
    obrigatorio: true
Checklist:
  - Validate customer name and context
  - Calculate ROI and usage metrics
  - Identify expansion opportunities
  - Generate comprehensive QBR document
---

# Task: QBR Generation

## Metadata

| Field        | Value                          |
|--------------|--------------------------------|
| **Task ID**  | cs-qbr-generation              |
| **Agent**    | @qbr-builder (Quinn)           |
| **Command**  | `*qbr-report`                 |
| **Duration** | 5-8 minutes                    |
| **Mode**     | Interactive                    |

## Description

Generate a comprehensive Quarterly Business Review document that demonstrates
value delivered, presents usage analytics, calculates ROI, identifies expansion
opportunities, and provides a forward-looking success roadmap.

## Input Contract

### Required Inputs

| Input              | Type           | Description                              |
|--------------------|----------------|------------------------------------------|
| `customer_name`    | string         | Customer name or account identifier      |
| `customer_context` | text           | Customer background, goals, priorities   |

### Optional Inputs

| Input              | Type           | Default         | Description                    |
|--------------------|----------------|-----------------|--------------------------------|
| `segment`          | string         | auto-detect     | enterprise / mid_market / smb  |
| `arr`              | number         | null            | Annual recurring revenue       |
| `contract_start`   | date           | null            | Contract start date            |
| `usage_metrics`    | object/text    | null            | Product usage data             |
| `support_summary`  | text           | null            | Support ticket overview        |
| `nps_csat`         | object         | null            | Survey scores                  |
| `previous_qbr`     | text           | null            | Last QBR outcomes              |
| `customer_goals`   | array          | null            | Stated business objectives     |
| `presentation_mode`| string         | "full"          | full / executive / data / talking |
| `quarter`          | string         | current quarter | e.g., "Q1 2026"               |

### Input Example

```
Generate a QBR for CloudNative Corp:
- Enterprise customer, $180K ARR, contracted since Jan 2025
- Q1 2026 review
- 450 active users out of 500 licenses
- Feature adoption: 75% (analytics module underused)
- Support: 12 tickets (3 P1, avg resolution 24h)
- NPS: 7 (passive), CSAT: 82%
- Goals: reduce deployment time 40%, improve developer productivity
- Previous QBR: agreed on analytics adoption plan, 3/5 milestones met
```

## Execution Steps

1. **Gather Context**
   - Parse customer background and contract details
   - Identify quarter being reviewed
   - Load previous QBR outcomes if available
   - Determine presentation mode and segment

2. **Build Executive Summary**
   - Summarize quarter in 3-5 sentences
   - Highlight top achievement and top concern
   - Set the strategic tone for the review

3. **Compile Value Delivered**
   - Map usage metrics to original business case
   - Quantify outcomes against customer goals
   - Highlight features delivering the most value
   - Note progress on previously agreed milestones

4. **Create Usage Dashboard**
   - Active users vs. licensed (utilization rate)
   - Feature adoption by module/capability
   - Usage trends MoM within the quarter
   - Engagement depth metrics

5. **Calculate ROI**
   ```
   Total Investment = License ($ARR/4) + Est. Internal Resources
   Quantified Benefits = Time Savings + Cost Avoidance + Productivity Gains
   ROI % = ((Benefits - Investment) / Investment) * 100
   ```
   - Present transparent calculation
   - Compare to projected ROI from sales cycle
   - Note any assumptions clearly

6. **Assess Support & Satisfaction**
   - Ticket volume, severity distribution, resolution times
   - CSAT/NPS trends and comparison to previous quarter
   - Outstanding issues and their status
   - Support experience highlights

7. **Identify Expansion Opportunities**
   - Underutilized features with potential value
   - New use cases based on usage patterns
   - Department/team expansion potential
   - Align recommendations to customer priorities

8. **Evaluate Risks**
   - Current health score and trend
   - Open items or dependencies
   - Resource gaps or training needs
   - Contract considerations

9. **Plan Next Quarter**
   - 3-5 mutual success milestones
   - Product roadmap items relevant to customer
   - Training and enablement schedule
   - Meeting cadence and checkpoints

10. **Format and Validate**
    - Apply template from `templates/qbr-tmpl.md`
    - Validate against quality checklist
    - Adjust format for presentation mode

## Output Contract

### Primary Output: QBR Document

| Section                | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `executive_summary`    | text     | 3-5 sentence quarter overview             |
| `value_delivered`      | section  | Quantified outcomes and achievements       |
| `usage_metrics`        | table    | Usage dashboard with trends               |
| `roi_calculation`      | section  | Transparent ROI with methodology          |
| `support_satisfaction` | section  | Ticket metrics, NPS/CSAT, highlights      |
| `expansion_opps`       | section  | Opportunities aligned to customer goals   |
| `risk_mitigation`      | section  | Current risks and mitigation plans        |
| `next_quarter_plan`    | section  | Milestones, roadmap, cadence              |
| `appendix`             | section  | Detailed metrics tables (if full mode)    |

### Output Example (Executive Summary Section)

```markdown
# Quarterly Business Review: CloudNative Corp
**Q1 2026 | Enterprise | $180K ARR**

## Executive Summary

CloudNative Corp had a productive Q1 2026 with strong platform utilization
(90% license usage) and continued progress on deployment automation goals.
Three of five milestones from the previous QBR were achieved, with the
analytics adoption initiative showing early traction. The primary area of
focus for Q2 should be completing the analytics rollout and addressing the
three P1 support incidents that impacted developer confidence. Overall health
is stable at Green (score: 72) with upward trajectory.
```

## Post-Conditions

- Complete QBR document generated in selected presentation mode
- Handed off to @cs-chief for quality review
- Ready for CSM to customize and deliver to customer

## Error Handling

| Error                         | Resolution                                 |
|-------------------------------|--------------------------------------------|
| No usage metrics available    | Build qualitative QBR, note data gaps      |
| Cannot calculate ROI          | Present value narrative without numbers     |
| Previous QBR not available    | Skip continuity section, start fresh       |
| Customer goals unknown        | Ask user or use generic SaaS value drivers |
