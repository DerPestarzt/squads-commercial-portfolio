# Workflow Patterns — Orchestration & Task Contracts

**Source:** FR3, FR4, FR11, NFR3
**Reference:** `squad-creator-pro/workflows/create-squad.yaml` state machine pattern

---

## Workflow Architecture

Cada squad tem exatamente **2 workflows**:

| Workflow | Purpose | Duration Target | Checkpoints |
|----------|---------|----------------|-------------|
| **Main (full)** | End-to-end pipeline completo | < 15 min | 3-5 human checkpoints |
| **Quick** | Versão simplificada para 1 task | < 5 min | 0-1 checkpoint |

### Design Principle: Simplificado vs squad-creator-pro

O `squad-creator-pro` usa workflows YAML com state machines complexas (8+ states, triggers, recovery). Para squads comerciais, usamos **Markdown workflows** — mais simples, mais portáveis, cross-CLI compatíveis.

**Rationale:** Squads comerciais são consumidos por usuários finais, não por developers do framework. Simplicidade > sofisticação.

---

## Workflow File Specification

### Main Workflow Template

```markdown
# {Workflow Name}

{1-2 sentences: what this workflow accomplishes end-to-end}

## Prerequisites

- {What the user needs before starting}
- config.yaml configured with: {required fields}

## Workflow Sequence

### Phase 1: {Phase Name}
**Agent:** @{specialist-agent}
**Task:** `tasks/{task-name}.md`
**Input:** {what the user provides or previous phase output}
**Output:** {what this phase produces}

{Brief instruction on what happens in this phase}

**Checkpoint:** {What to review before proceeding}
> Type `continue` to proceed or provide feedback to refine.

### Phase 2: {Phase Name}
**Agent:** @{specialist-agent}
**Task:** `tasks/{task-name}.md`
**Input:** {Output from Phase 1 + any additional user input}
**Output:** {what this phase produces}

{Brief instruction}

**Checkpoint:** {Review criteria}
> Type `continue` to proceed or provide feedback.

### Phase 3: {Phase Name}
...

### Final Output
**Agent:** @{orchestrator or specialist}

{Description of consolidated final deliverable}

## Success Criteria

- [ ] {Criterion 1: measurable outcome}
- [ ] {Criterion 2: quality indicator}
- [ ] {Criterion 3: completeness check}

## Error Handling

- **Insufficient input:** Agent asks clarifying questions, does not proceed with assumptions
- **Phase failure:** Return to previous checkpoint with explanation
- **User abort:** Save progress achieved so far, provide partial output
```

---

## Workflow Catalog by Squad

### sales-pipeline-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `full-pipeline.md` | Prospect → Qualify → Follow-up → Report | prospector → qualifier → follow-up-writer → pipeline-analyst | ~12 min |
| `quick-outreach.md` | Prospect + Qualify + Email | prospector → qualifier → follow-up-writer | ~5 min |

### customer-success-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `proactive-cs.md` | Health Check → Churn Analysis → Retention Playbook | health-scorer → churn-predictor → retention-strategist | ~10 min |
| `qbr-prep.md` | Context → Metrics → QBR Document | cs-chief → qbr-builder | ~8 min |

### ecommerce-ops-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `full-ops-review.md` | Catalog Audit → Pricing → Reviews → Competitors → Report | catalog-optimizer → pricing-strategist → review-analyst → competitor-tracker | ~15 min |
| `quick-pricing.md` | Price Optimization (1 product/category) | pricing-strategist | ~4 min |

### compliance-guardian-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `full-compliance-audit.md` | Regulation Map → Privacy Audit → Gap Analysis → Policy Draft → Training Plan | regulation-analyst → privacy-auditor → policy-writer → compliance-trainer | ~15 min |
| `quick-dpia.md` | DPIA for 1 specific project | policy-writer | ~8 min |

### finance-autopilot-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `month-end-close.md` | Reconciliation → Anomaly Detection → Report → Variance Analysis | reconciler → anomaly-detector → report-builder | ~12 min |
| `quick-forecast.md` | Forecast 1 metric (revenue/cash/expenses) | forecaster | ~5 min |

### seo-growth-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `full-seo-strategy.md` | Site Audit → Keyword Research → Content Plan → Optimization Priorities | technical-auditor → keyword-strategist → content-optimizer | ~12 min |
| `quick-optimize.md` | Optimize 1 page or create 1 content brief | content-optimizer | ~5 min |

### legal-diligence-squad

| Workflow | Phases | Agents | Duration |
|----------|--------|--------|----------|
| `full-due-diligence.md` | Checklist → Document Review → Contract Analysis → IP Review → Risk Consolidation → Summary | due-diligence-analyst → contract-reviewer → ip-analyst → risk-assessor | ~15 min |
| `quick-contract-review.md` | Analyze 1 contract | contract-reviewer | ~8 min |

---

## Task Contract Specification

### Task File Template

```markdown
# {Task Name}

{1 sentence: what this task accomplishes}

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| {field_1} | string | Yes | {what this input is} |
| {field_2} | string | No | {optional context} |
| config.{field} | from config.yaml | Auto | {configuration dependency} |

## Output

| Deliverable | Format | Description |
|-------------|--------|-------------|
| {output_1} | {markdown table / list / document} | {what is produced} |
| {output_2} | {score / rating / classification} | {assessment output} |

## Process

1. **{Step 1}:** {What to do with the input}
2. **{Step 2}:** {Analysis or transformation}
3. **{Step 3}:** {Synthesis and output generation}

## Framework

{If the task uses a specific methodology, document it here}

### {Framework Name} (e.g., BANT Qualification)

| Dimension | Description | Scoring |
|-----------|-------------|---------|
| {dim_1} | {what to evaluate} | {1-10 or qualitative} |
| {dim_2} | {what to evaluate} | {scoring criteria} |

## Quality Criteria

- [ ] {Output includes all required deliverables}
- [ ] {Methodology correctly applied}
- [ ] {Sources/assumptions explicitly stated}
- [ ] {Guardrails respected (no fabricated data, disclaimers present)}

## Error Handling

- **Missing required input:** Ask user for the specific missing field
- **Ambiguous input:** Present interpretation and ask for confirmation
- **Insufficient data for analysis:** Provide partial analysis with explicit caveats
```

### Task Naming Convention

```
{action}-{object}.md

Examples:
  prospect-research.md     # Action: prospect, Object: research
  qualify-lead.md           # Action: qualify, Object: lead
  generate-report.md        # Action: generate, Object: report
  compliance-audit.md       # Action: compliance (domain), Object: audit
```

---

## Checkpoint Design

### Checkpoint Types

| Type | When to Use | User Action |
|------|------------|-------------|
| **Review & Continue** | After analysis, before next phase | Read output, type `continue` or give feedback |
| **Approve & Proceed** | After critical output (financial, legal) | Explicit approval required |
| **Select & Configure** | When options need user choice | Select from numbered options |

### Checkpoint Template

```markdown
**Checkpoint: {Phase Name} Complete**

{Summary of what was produced in this phase}

**Key findings:**
- {Finding 1}
- {Finding 2}

> **Options:**
> 1. Continue to next phase ({next phase name})
> 2. Refine this output (provide feedback)
> 3. Skip to final report
> 4. Abort workflow
```

---

*Source: FR3, FR4, FR11, NFR3, squad-creator-pro workflow patterns (simplified for commercial use)*
