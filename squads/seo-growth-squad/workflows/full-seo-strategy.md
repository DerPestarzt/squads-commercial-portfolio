---

# Full SEO Strategy Workflow

## Purpose

End-to-end SEO strategy workflow that orchestrates all four squad agents in sequence: technical audit, keyword research, content planning, and optimization prioritization. Produces a complete SEO strategy from site health assessment to an actionable content calendar.

## Prerequisites

- SEO Growth Squad agents available: @technical-auditor, @keyword-strategist, @content-optimizer, @performance-analyst
- At minimum: website URL or site description
- Squad data files accessible: `data/seo-frameworks.md`, `data/on-page-checklist.md`, `data/content-templates.md`

## Duration Target

**Target:** < 12 minutes total

| Phase | Target Duration | Agent |
|-------|----------------|-------|
| Phase 1: Site Audit | 2-4 min | @technical-auditor |
| Phase 2: Keyword Research | 3-5 min | @keyword-strategist |
| Phase 3: Content Plan | 2-3 min | @content-optimizer |
| Phase 4: Optimization Priorities | 1-2 min | @performance-analyst |

---

## Workflow Phases

### Phase 1: Technical Site Audit

| Property | Value |
|----------|-------|
| **Agent** | @technical-auditor |
| **Task** | `tasks/site-audit.md` |
| **Input** | URL or site description (from user) |
| **Output** | Audit report with severity-classified findings |
| **Checkpoint** | User reviews audit findings before proceeding |

**Execution:**
1. Activate @technical-auditor
2. Execute `site-audit` task
3. Present findings classified by severity

**Checkpoint 1 -- Audit Review:**
```
CHECKPOINT: Review Technical Audit

Audit complete. Found {count} issues:
  CRITICAL: {n}
  WARNING: {n}
  INFO: {n}

Top 3 priorities:
1. {issue}
2. {issue}
3. {issue}

Proceed to keyword research? [Y/n]
```

---

### Phase 2: Keyword Research

| Property | Value |
|----------|-------|
| **Agent** | @keyword-strategist |
| **Task** | `tasks/keyword-research.md` |
| **Input** | Niche, seed keywords, competitors (from user + audit context) |
| **Output** | Keyword clusters, topic map, opportunities |
| **Checkpoint** | User reviews keyword clusters before content planning |

**Execution:**
1. Activate @keyword-strategist
2. Use audit findings to inform niche context
3. Execute `keyword-research` task
4. Present clusters and topic map

**Checkpoint 2 -- Keyword Review:**
```
CHECKPOINT: Review Keyword Strategy

Generated {n} keyword clusters across {n} topics.
Top opportunities:
1. {cluster} - {intent} - {priority}
2. {cluster} - {intent} - {priority}
3. {cluster} - {intent} - {priority}

Proceed to content planning? [Y/n]
```

---

### Phase 3: Content Plan

| Property | Value |
|----------|-------|
| **Agent** | @content-optimizer |
| **Task** | Content planning from keyword clusters |
| **Input** | Keyword clusters and topic map (from Phase 2) |
| **Output** | Content calendar with briefs and priorities |
| **Checkpoint** | User reviews content calendar |

**Execution:**
1. Activate @content-optimizer
2. Map keyword clusters to content types and pages
3. Generate content calendar with priority ordering
4. Create brief outlines for top-priority pieces

---

### Phase 4: Optimization Priorities + Content Calendar

| Property | Value |
|----------|-------|
| **Agent** | @performance-analyst |
| **Task** | Prioritization and calendar assembly |
| **Input** | Audit findings, keyword data, content plan |
| **Output** | Unified strategy document with priorities and calendar |

**Execution:**
1. Activate @performance-analyst
2. Combine technical fixes, keyword targets, and content plan
3. Prioritize actions by estimated impact
4. Produce final strategy document with content calendar

---

## Final Deliverable

A unified SEO strategy document containing:
1. Technical audit summary with fix priorities
2. Keyword strategy with clusters and intent mapping
3. Content calendar with topic assignments and deadlines
4. Optimization priority list (Quick Wins / Medium-Term / Strategic)
5. KPI targets for tracking progress
