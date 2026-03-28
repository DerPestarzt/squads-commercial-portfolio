---

# Full Due Diligence Workflow

> **DISCLAIMER: All outputs from this workflow are for DECISION SUPPORT only and do NOT constitute legal advice, legal opinion, or professional counsel. ALL findings MUST be validated by a qualified attorney in the relevant jurisdiction.**

## Purpose

End-to-end due diligence workflow that orchestrates all four squad agents in sequence: checklist generation, document review, contract analysis, IP review, risk consolidation, and deal summary. Produces a comprehensive due diligence package from initial scoping to preliminary go/no-go recommendation.

## Prerequisites

- Legal Diligence Squad agents available: @due-diligence-analyst, @contract-reviewer, @ip-analyst, @risk-assessor
- At minimum: deal context (type, parties, jurisdiction, industry)
- Squad data files accessible: `data/dd-frameworks.md`, `data/contract-patterns.md`, `data/ip-reference.md`, `data/risk-matrices.md`

## Duration Target

**Target:** < 15 minutes total

| Phase | Target Duration | Agent |
|-------|----------------|-------|
| Phase 1: DD Checklist | 1-2 min | @due-diligence-analyst |
| Phase 2: Document Review | 3-5 min | @due-diligence-analyst |
| Phase 3: Contract Analysis | 3-4 min | @contract-reviewer |
| Phase 4: IP Review | 2-3 min | @ip-analyst |
| Phase 5: Risk Consolidation | 2-3 min | @risk-assessor |
| Phase 6: Deal Summary | 1-2 min | @risk-assessor |

---

## Workflow Phases

### Phase 1: DD Checklist Generation

| Property | Value |
|----------|-------|
| **Agent** | @due-diligence-analyst |
| **Task** | `tasks/dd-checklist-generator.md` |
| **Input** | Deal type, jurisdiction, industry (from user) |
| **Output** | Customized DD checklist |
| **Checkpoint** | User confirms checklist scope |

**Execution:**
1. Activate @due-diligence-analyst
2. Gather deal context from user
3. Generate customized DD checklist
4. Present checklist for user confirmation

---

### Phase 2: Document Review

| Property | Value |
|----------|-------|
| **Agent** | @due-diligence-analyst |
| **Task** | `tasks/due-diligence-review.md` |
| **Input** | Deal context, document list (from user) |
| **Output** | DD report with findings by category |
| **Checkpoint** | User reviews findings and red flags |

**Execution:**
1. Collect document list from user
2. Execute systematic review against checklist
3. Categorize findings by severity
4. Present red flags for user review

**Checkpoint 1 -- DD Review:**
```
CHECKPOINT: Review DD Findings

Document review complete.
Data room completeness: {percentage}%
Findings: {count} total
  CRITICAL: {n}
  HIGH: {n}
  MEDIUM: {n}
  LOW: {n}

Top red flags:
1. {red flag}
2. {red flag}

DISCLAIMER: These findings are for decision support only.
Proceed to contract analysis? [Y/n]
```

---

### Phase 3: Contract Analysis

| Property | Value |
|----------|-------|
| **Agent** | @contract-reviewer |
| **Task** | `tasks/contract-deep-analysis.md` |
| **Input** | Material contracts identified in DD review |
| **Output** | Clause analysis with risk levels and negotiation points |
| **Checkpoint** | User reviews contract risks |

**Execution:**
1. Activate @contract-reviewer
2. Analyze material contracts flagged during DD
3. Produce clause-by-clause risk analysis
4. Present priority negotiation points

---

### Phase 4: IP Review

| Property | Value |
|----------|-------|
| **Agent** | @ip-analyst |
| **Task** | `tasks/ip-portfolio-review.md` |
| **Input** | IP assets description (from DD context) |
| **Output** | IP portfolio assessment with gaps and risks |
| **Checkpoint** | User reviews IP findings |

**Execution:**
1. Activate @ip-analyst
2. Assess IP portfolio from DD documentation
3. Evaluate open source compliance
4. Present IP risks and gaps

---

### Phase 5: Risk Consolidation

| Property | Value |
|----------|-------|
| **Agent** | @risk-assessor |
| **Task** | `tasks/risk-consolidation.md` |
| **Input** | All findings from Phases 2-4 |
| **Output** | Unified risk register with go/no-go framework |

**Execution:**
1. Activate @risk-assessor
2. Consolidate all findings into unified risk register
3. Score risks using likelihood x impact matrix
4. Identify deal-breakers and mitigation strategies

---

### Phase 6: Deal Summary

| Property | Value |
|----------|-------|
| **Agent** | @risk-assessor |
| **Task** | Executive summary generation |
| **Input** | Consolidated risk register |
| **Output** | Executive deal summary with PRELIMINARY go/no-go |

**Execution:**
1. Generate one-page executive summary
2. Include PRELIMINARY go/no-go recommendation
3. List immediate next steps
4. Include mandatory disclaimer

---

## Final Deliverable

A comprehensive due diligence package containing:
1. Customized DD checklist
2. DD report with categorized findings
3. Contract analysis with negotiation points
4. IP portfolio assessment
5. Unified risk register
6. Executive deal summary with PRELIMINARY go/no-go
7. Mandatory disclaimers on every document

**ALL documents include the mandatory disclaimer that this is for DECISION SUPPORT only and does NOT constitute legal advice.**
