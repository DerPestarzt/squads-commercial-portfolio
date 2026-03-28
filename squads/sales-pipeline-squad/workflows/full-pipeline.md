---

# Full Pipeline Workflow

## Purpose

End-to-end sales pipeline workflow that orchestrates all four squad agents in sequence: prospect research, lead qualification, follow-up email drafting, and pipeline analysis. Produces a complete sales pipeline cycle from target market definition to actionable outreach with performance tracking.

## Prerequisites

- Sales Pipeline Squad agents available: @prospector, @qualifier, @follow-up-writer, @pipeline-analyst
- At minimum: target industry, company size, and geography defined
- Squad data files accessible: `data/icp-templates.md`, `data/sales-frameworks.md`, `data/email-templates.md`

## Duration Target

**Target:** < 12 minutes total

| Phase | Target Duration | Agent |
|-------|----------------|-------|
| Phase 1: Prospect Research | 2-5 min | @prospector |
| Phase 2: Lead Qualification | 2-4 min | @qualifier |
| Phase 3: Follow-Up Email | 1-3 min | @follow-up-writer |
| Phase 4: Pipeline Report | 2-5 min | @pipeline-analyst |

---

## Workflow Phases

### Phase 1: Prospect Research

| Property | Value |
|----------|-------|
| **Agent** | @prospector (Reese) |
| **Task** | `tasks/prospect-research.md` |
| **Input** | industry, company_size, geography, icp_criteria (from user) |
| **Output** | Ranked prospect list with fit scores |
| **Checkpoint** | User reviews prospect list before proceeding |

**Execution:**
1. Activate @prospector
2. Execute `prospect-research` task with user-provided parameters
3. Present ranked prospect list to user

**Checkpoint 1 — Prospect Review:**
```
CHECKPOINT: Review Prospects

Prospect list generated with {count} prospects.
Top 3: {top prospects with scores}

Options:
  [1] Approve and proceed to qualification (all prospects)
  [2] Select specific prospects to qualify
  [3] Refine criteria and re-research
  [4] Abort workflow
```

**Exit Criteria:**
- [ ] At least 1 prospect approved for qualification
- [ ] User has reviewed and accepted the prospect list

---

### Phase 2: Lead Qualification

| Property | Value |
|----------|-------|
| **Agent** | @qualifier (Quinn) |
| **Task** | `tasks/qualify-lead.md` |
| **Input** | Approved prospects from Phase 1 |
| **Output** | BANT/MEDDIC scorecards with recommendations |
| **Checkpoint** | User reviews qualifications before email drafting |

**Execution:**
1. Activate @qualifier
2. For each approved prospect, execute `qualify-lead` task
3. Present qualification scorecards sorted by overall score

**Checkpoint 2 — Qualification Review:**
```
CHECKPOINT: Review Qualifications

Qualified {count} leads:
  PURSUE: {count} leads (score >= 75)
  NURTURE: {count} leads (score 50-74)
  DISQUALIFY: {count} leads (score < 50)

Options:
  [1] Proceed to email drafting for PURSUE leads
  [2] Include NURTURE leads in outreach
  [3] Override a recommendation (change pursue/nurture/disqualify)
  [4] Abort workflow
```

**Exit Criteria:**
- [ ] All prospects have qualification scorecards
- [ ] User has reviewed recommendations
- [ ] At least 1 lead approved for follow-up email

---

### Phase 3: Follow-Up Email

| Property | Value |
|----------|-------|
| **Agent** | @follow-up-writer (Faye) |
| **Task** | `tasks/write-followup.md` |
| **Input** | Qualified leads from Phase 2 with context and recommended stage |
| **Output** | Personalized email drafts with subject lines and CTAs |
| **Checkpoint** | User reviews emails before pipeline report |

**Execution:**
1. Activate @follow-up-writer
2. For each approved lead, determine appropriate stage:
   - New prospect (from research) = "cold"
   - Previously contacted = stage based on interaction history
3. Execute `write-followup` task for each lead
4. Present email drafts for review

**Checkpoint 3 — Email Review:**
```
CHECKPOINT: Review Email Drafts

Drafted {count} follow-up emails:
{For each email: prospect name, subject line, stage, word count}

Options:
  [1] Approve all emails, proceed to pipeline report
  [2] Request revisions for specific emails
  [3] Skip pipeline report (end workflow)
  [4] Abort workflow
```

**Exit Criteria:**
- [ ] Email drafts created for all approved leads
- [ ] Each email has subject line, body, and CTA
- [ ] User has reviewed and approved emails

---

### Phase 4: Pipeline Report

| Property | Value |
|----------|-------|
| **Agent** | @pipeline-analyst (Parker) |
| **Task** | `tasks/pipeline-report.md` |
| **Input** | All deals from this workflow session + any existing pipeline data |
| **Output** | Funnel report with ASCII chart, metrics, bottleneck analysis, recommendations |
| **Checkpoint** | Final review of complete pipeline analysis |

**Execution:**
1. Activate @pipeline-analyst
2. Aggregate pipeline data:
   - New prospects researched in Phase 1
   - Qualification results from Phase 2
   - Outreach status from Phase 3
   - Any existing pipeline data the user provides
3. Execute `pipeline-report` task
4. Present comprehensive report

**Checkpoint 4 — Final Report Review:**
```
CHECKPOINT: Pipeline Report

Pipeline analysis complete:
  Total Pipeline Value: ${total}
  Weighted Forecast: ${weighted}
  Active Deals: {count}
  Top Bottleneck: {bottleneck}

Full report displayed above.

Options:
  [1] Accept report (workflow complete)
  [2] Request deeper analysis on specific area
  [3] Re-run with different parameters
```

**Exit Criteria:**
- [ ] Pipeline report generated with all sections
- [ ] ASCII funnel visualization included
- [ ] Bottleneck analysis completed
- [ ] Recommendations provided

---

## Success Criteria

The workflow is considered successful when:

- [ ] Prospect list generated with fit scores
- [ ] All approved leads qualified with BANT/MEDDIC scorecards
- [ ] Personalized follow-up emails drafted for approved leads
- [ ] Pipeline report generated with funnel, metrics, and recommendations
- [ ] Total duration under 12 minutes
- [ ] User approved output at each checkpoint

## Error Handling

**Strategy:** checkpoint-recovery

| Error | Phase | Recovery |
|-------|-------|----------|
| No prospects found | Phase 1 | Suggest broadening criteria, offer to retry |
| All leads disqualified | Phase 2 | Suggest adjusting thresholds or nurture approach |
| Email generation fails | Phase 3 | Skip to Phase 4 with partial data, flag gap |
| Insufficient data for report | Phase 4 | Generate partial report with available data |
| User aborts at checkpoint | Any | Save progress, allow resume from last checkpoint |
| Agent activation fails | Any | Retry once, then escalate to @sales-chief |
| Timeout (>15 min total) | Any | Save progress, suggest quick-outreach workflow |

**Abort Protocol:**
If user selects "Abort" at any checkpoint:
1. Save all completed phase outputs
2. Document progress and remaining phases
3. Provide instructions for resuming later

## Workflow Diagram

```
[User Input] ──> Phase 1: Prospect Research (@prospector)
                    │
                    ▼
              [Checkpoint 1: Review Prospects]
                    │
                    ▼
              Phase 2: Lead Qualification (@qualifier)
                    │
                    ▼
              [Checkpoint 2: Review Qualifications]
                    │
                    ▼
              Phase 3: Follow-Up Email (@follow-up-writer)
                    │
                    ▼
              [Checkpoint 3: Review Emails]
                    │
                    ▼
              Phase 4: Pipeline Report (@pipeline-analyst)
                    │
                    ▼
              [Checkpoint 4: Final Report]
                    │
                    ▼
              [COMPLETE]
```

---

## Metadata

```yaml
workflow: full-pipeline
version: 1.0.0
squad: sales-pipeline-squad
agents:
  - prospector
  - qualifier
  - follow-up-writer
  - pipeline-analyst
tasks:
  - prospect-research.md
  - qualify-lead.md
  - write-followup.md
  - pipeline-report.md
tags:
  - pipeline
  - end-to-end
  - orchestration
updated_at: 2026-03-28
```
