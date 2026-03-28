---

# Quick Outreach Workflow

## Purpose

Streamlined single-session workflow that combines prospect research, lead qualification, and follow-up email drafting into one rapid execution. Designed for when you need to identify a prospect, qualify them, and draft an outreach email quickly without full pipeline analysis.

## Prerequisites

- Sales Pipeline Squad agents available: @prospector, @qualifier, @follow-up-writer
- At minimum: a target prospect description or industry + company size + geography
- Squad data files accessible: `data/icp-templates.md`, `data/sales-frameworks.md`, `data/email-templates.md`

## Duration Target

**Target:** < 5 minutes total

| Step | Target Duration | Agent |
|------|----------------|-------|
| Step 1: Quick Research | 1-2 min | @prospector |
| Step 2: Rapid Qualification | 1-2 min | @qualifier |
| Step 3: Draft Email | 1 min | @follow-up-writer |
| Checkpoint | 30 sec | User review |

---

## Workflow Execution

This workflow runs as a single continuous session. All three steps execute sequentially with minimal pauses. There is one checkpoint at the end for final review.

### Step 1: Quick Research (@prospector)

| Property | Value |
|----------|-------|
| **Agent** | @prospector (Reese) |
| **Task** | `tasks/prospect-research.md` (YOLO mode) |
| **Input** | industry, company_size, geography OR specific company name |
| **Output** | Top 1-3 prospect profiles with fit scores |

**Simplified Execution:**
1. Accept user input (can be as brief as a company name or "SaaS companies, 50-200 employees, US")
2. Run prospect research in YOLO mode with `max_prospects: 3`
3. Select the top-scoring prospect automatically
4. Pass prospect profile to Step 2 immediately (no checkpoint)

**Fast-Path:** If user provides a specific company name, skip research scoring and build a quick profile directly.

---

### Step 2: Rapid Qualification (@qualifier)

| Property | Value |
|----------|-------|
| **Agent** | @qualifier (Quinn) |
| **Task** | `tasks/qualify-lead.md` (YOLO mode) |
| **Input** | Top prospect from Step 1 |
| **Output** | BANT scorecard with recommendation |

**Simplified Execution:**
1. Apply BANT framework (faster than MEDDIC for quick assessment)
2. Score all four dimensions using available data
3. Mark unknown dimensions with confidence: "low" rather than prompting user
4. Generate recommendation (pursue/nurture/disqualify)
5. Pass to Step 3 immediately (no checkpoint)

**Auto-Continue Rule:** If recommendation is "disqualify" AND there are other prospects from Step 1, automatically qualify the next prospect. If all prospects are disqualified, proceed to checkpoint with advisory.

---

### Step 3: Draft Email (@follow-up-writer)

| Property | Value |
|----------|-------|
| **Agent** | @follow-up-writer (Faye) |
| **Task** | `tasks/write-followup.md` (YOLO mode) |
| **Input** | Qualified prospect from Step 2, stage: "cold" (default for new prospects) |
| **Output** | Email draft with subject line and CTA |

**Simplified Execution:**
1. Default to "cold" stage (override if user specifies otherwise)
2. Default to "professional" tone
3. Draft one email with one recommended subject line
4. Include CTA appropriate for cold outreach
5. Proceed to checkpoint

---

## Checkpoint: Final Review

```
CHECKPOINT: Quick Outreach Complete

Prospect: {company_name} (Fit Score: {score}/100)
Qualification: {BANT score}/100 — {recommendation}
Email: "{subject_line}" ({word_count} words)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{Full email displayed here}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Options:
  [1] Approve (workflow complete)
  [2] Revise email (adjust tone, CTA, or content)
  [3] Try a different prospect from the list
  [4] Run full-pipeline workflow for deeper analysis
```

---

## Success Criteria

The workflow is considered successful when:

- [ ] At least 1 prospect identified and profiled
- [ ] Lead qualification completed with BANT scorecard
- [ ] Follow-up email drafted with subject line and CTA
- [ ] User reviewed final output at checkpoint
- [ ] Total duration under 5 minutes

## Error Handling

**Strategy:** fast-fallback

| Error | Step | Recovery |
|-------|------|----------|
| No prospects found | Step 1 | Ask user for a specific company name, bypass research |
| Insufficient data for qualification | Step 2 | Score with available data, mark low-confidence dimensions |
| All prospects disqualified | Step 2 | Draft nurture-stage email instead, note advisory |
| Email draft fails | Step 3 | Provide qualification results only, suggest manual email |
| User input too vague | Step 1 | Ask one clarifying question (max 1 to stay fast) |
| Timeout (>7 min) | Any | Present whatever is complete, suggest continuing manually |

**No-Abort Design:** This workflow does not have intermediate abort points. If the user wants to stop, they can decline at the final checkpoint. Partial results are always displayed.

## Comparison with Full Pipeline

| Aspect | Quick Outreach | Full Pipeline |
|--------|---------------|---------------|
| Duration | < 5 min | < 12 min |
| Prospects analyzed | 1-3 | Up to 50 |
| Qualification depth | BANT only (fast) | BANT or MEDDIC |
| Emails drafted | 1 | Multiple |
| Pipeline report | Not included | Full analysis |
| Checkpoints | 1 (end) | 4 (per phase) |
| Best for | Quick outreach needs | Strategic planning |

## Workflow Diagram

```
[User Input] ──> Step 1: Quick Research (@prospector, YOLO)
                    │
                    ▼ (auto-continue, no checkpoint)
              Step 2: Rapid Qualification (@qualifier, YOLO)
                    │
                    ▼ (auto-continue, no checkpoint)
              Step 3: Draft Email (@follow-up-writer, YOLO)
                    │
                    ▼
              [CHECKPOINT: Final Review]
                    │
                    ▼
              [COMPLETE]
```

---

## Metadata

```yaml
workflow: quick-outreach
version: 1.0.0
squad: sales-pipeline-squad
agents:
  - prospector
  - qualifier
  - follow-up-writer
tasks:
  - prospect-research.md
  - qualify-lead.md
  - write-followup.md
tags:
  - outreach
  - quick
  - streamlined
updated_at: 2026-03-28
```
