# Workflow: Proactive Customer Success

## Metadata

| Field          | Value                              |
|----------------|------------------------------------|
| **Workflow ID**| proactive-cs                       |
| **Command**    | `*health-check` (triggers flow)    |
| **Duration**   | < 10 minutes end-to-end            |
| **Agents**     | health-scorer → churn-predictor → retention-strategist |

## Description

A three-phase proactive workflow that assesses customer health, analyzes churn
risk for at-risk accounts, and generates retention playbooks for those needing
intervention. The workflow automatically chains based on results, enabling CSMs
to go from raw data to actionable playbook in a single session.

## Workflow Diagram

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Phase 1        │     │  Phase 2         │     │  Phase 3            │
│  Health Check   │────►│  Churn Analysis  │────►│  Retention Playbook │
│  @health-scorer │     │  @churn-predictor│     │  @retention-strat.  │
│  (3-5 min)      │     │  (2-3 min)       │     │  (3-5 min)          │
└─────────────────┘     └──────────────────┘     └─────────────────────┘
        │                       │                         │
   [Checkpoint 1]          [Checkpoint 2]            [Checkpoint 3]
   Score + Zone            Risk Level              Playbook Ready
```

## Phases

### Phase 1: Health Assessment
**Agent:** @health-scorer (Halo)
**Task:** `tasks/health-assessment.md`
**Duration:** 3-5 minutes

**Inputs:**
- Customer data provided by user

**Execution:**
1. Score all available health dimensions
2. Calculate composite score
3. Classify zone (green/yellow/red)
4. Generate health scorecard

**Checkpoint 1 — Decision Gate:**
| Zone   | Action                                          |
|--------|-------------------------------------------------|
| Green  | STOP — Present scorecard, suggest nurture plan  |
| Yellow | CONTINUE — Proceed to Phase 2                   |
| Red    | CONTINUE (URGENT) — Proceed to Phase 2           |

**User prompt at checkpoint:**
> Health score is **{score}/100 ({zone} zone)**. {summary}
>
> Would you like me to run a churn risk analysis? (Recommended for {zone} zone accounts)

---

### Phase 2: Churn Risk Analysis
**Agent:** @churn-predictor (Cassandra)
**Task:** `tasks/churn-risk-analysis.md`
**Duration:** 2-3 minutes

**Inputs (auto-forwarded from Phase 1):**
- Health scorecard with dimension breakdown
- Customer context from original input
- Zone classification

**Execution:**
1. Detect churn signals from health data and context
2. Score risk level and confidence
3. Estimate churn timeline
4. Generate risk report

**Checkpoint 2 — Decision Gate:**
| Risk Level | Action                                         |
|------------|-------------------------------------------------|
| Low        | STOP — Present risk report, standard monitoring |
| Medium     | SUGGEST — Offer Phase 3, user decides           |
| High       | CONTINUE — Proceed to Phase 3                   |
| Critical   | CONTINUE (URGENT) — Proceed to Phase 3          |

**User prompt at checkpoint:**
> Churn risk is **{risk_level}** ({confidence}% confidence). {timeline}.
>
> Would you like me to generate a retention playbook? (Strongly recommended for {risk_level} risk)

---

### Phase 3: Retention Playbook
**Agent:** @retention-strategist (Remy)
**Task:** `tasks/retention-playbook.md`
**Duration:** 3-5 minutes

**Inputs (auto-forwarded from Phase 2):**
- Risk level and risk drivers
- Health scorecard
- Customer context
- Churn timeline

**Execution:**
1. Select appropriate playbook template
2. Customize for customer situation
3. Build action plan with owners and timelines
4. Craft talking points and concession framework
5. Define success metrics

**Checkpoint 3 — Completion:**
> Retention playbook generated for **{customer_name}**.
>
> Includes: {action_count} action items, {phase_count} phases,
> first action due in {first_deadline}.

## Workflow Rules

1. **Green zone = early exit.** Do not push users through unnecessary phases.
2. **Checkpoints are mandatory.** Always pause for user confirmation before
   proceeding to the next phase.
3. **Context flows forward.** Each phase receives all outputs from previous
   phases — no data is lost between handoffs.
4. **User can skip phases.** At any checkpoint, user can jump to a specific
   phase or exit the workflow.
5. **Total time < 10 minutes.** If any phase exceeds its time budget, surface
   what is available and offer to continue.

## Quick Commands

| Command               | Effect                                   |
|-----------------------|------------------------------------------|
| `*health-check`      | Start at Phase 1                         |
| `*churn-analysis`    | Start at Phase 2 (requires health data)  |
| `*retention-playbook`| Start at Phase 3 (requires risk data)    |

## Error Recovery

| Error                    | Recovery                                    |
|--------------------------|---------------------------------------------|
| Phase 1 fails (no data)  | Request minimum data, retry                |
| Phase 2 inconclusive     | Present findings with low confidence note  |
| Phase 3 missing context  | Generate generic playbook, flag gaps       |
| User exits mid-workflow  | Save progress, resume point documented     |
