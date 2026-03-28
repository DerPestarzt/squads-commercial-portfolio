# Workflow: QBR Preparation

## Metadata

| Field          | Value                              |
|----------------|------------------------------------|
| **Workflow ID**| qbr-prep                           |
| **Command**    | `*qbr-report`                     |
| **Duration**   | < 8 minutes end-to-end             |
| **Agents**     | cs-chief → health-scorer → qbr-builder |

## Description

A streamlined three-phase workflow that gathers customer context, collects
health metrics, and generates a complete Quarterly Business Review document.
Designed to reduce QBR preparation from hours of manual work to under 8 minutes.

## Workflow Diagram

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Phase 1        │     │  Phase 2         │     │  Phase 3            │
│  Context Gather │────►│  Metrics Collect │────►│  QBR Generation     │
│  @cs-chief      │     │  @health-scorer  │     │  @qbr-builder       │
│  (1-2 min)      │     │  (2-3 min)       │     │  (4-5 min)          │
└─────────────────┘     └──────────────────┘     └─────────────────────┘
        │                       │                         │
   [Checkpoint 1]          [Checkpoint 2]            [Checkpoint 3]
   Context Ready           Metrics Ready             QBR Complete
```

## Phases

### Phase 1: Context Gathering
**Agent:** @cs-chief (Sierra)
**Duration:** 1-2 minutes

**Execution:**
1. Collect customer name, segment, and contract details
2. Identify quarter being reviewed
3. Gather customer goals and priorities
4. Load previous QBR outcomes if mentioned
5. Determine presentation mode (full/executive/data/talking)

**Checkpoint 1:**
> Customer context gathered for **{customer_name}** ({segment}, {arr}).
> Reviewing **{quarter}**.
>
> I have the following context: {summary}. Shall I proceed to metrics collection?

**Elicitation points (if needed):**
- Customer segment if not clear
- Quarter being reviewed
- Specific focus areas for the QBR
- Presentation mode preference

---

### Phase 2: Metrics Collection
**Agent:** @health-scorer (Halo)
**Task:** `tasks/health-assessment.md` (scoring subset)
**Duration:** 2-3 minutes

**Inputs (from Phase 1):**
- Customer context and segment
- Available metrics from user input

**Execution:**
1. Score available health dimensions
2. Calculate composite health score
3. Identify trends from available data
4. Compile metrics dashboard data
5. Note any data gaps

**Checkpoint 2:**
> Health metrics compiled. Score: **{score}/100** ({zone} zone).
>
> Data coverage: {coverage_pct}% of dimensions scored.
> {data_gaps_note}
>
> Ready to generate the QBR document. Proceed?

---

### Phase 3: QBR Generation
**Agent:** @qbr-builder (Quinn)
**Task:** `tasks/qbr-generation.md`
**Duration:** 4-5 minutes

**Inputs (from Phase 1 + Phase 2):**
- Full customer context
- Health scorecard and metrics
- Previous QBR outcomes
- Customer goals and priorities

**Execution:**
1. Build executive summary
2. Compile value delivered section
3. Create usage metrics dashboard
4. Calculate ROI (if sufficient data)
5. Assess support and satisfaction
6. Identify expansion opportunities
7. Evaluate risks and mitigation
8. Plan next quarter milestones
9. Format per presentation mode
10. Validate against quality checklist

**Checkpoint 3 — Completion:**
> QBR document generated for **{customer_name}** — **{quarter}**.
>
> Sections: {section_count} | Mode: {presentation_mode}
> Key highlight: {top_achievement}
> Key concern: {top_concern}
>
> The QBR is ready for your review and customization.

## Workflow Rules

1. **Phase 1 is always interactive.** Gather enough context before proceeding.
2. **Phase 2 uses available data.** Score what is available, flag gaps — do not
   block on missing data.
3. **Phase 3 adapts to data quality.** If metrics are sparse, build a
   qualitative QBR. If rich data, build a quantitative QBR.
4. **Total time < 8 minutes.** Optimize each phase for speed without
   sacrificing quality.

## Presentation Mode Guide

| Mode     | Best For                        | Sections Included      |
|----------|---------------------------------|------------------------|
| Full     | Detailed quarterly review       | All 8 sections         |
| Executive| C-suite summary                 | Summary + ROI + Risks  |
| Data     | Metrics appendix                | Usage + Support tables |
| Talking  | CSM conversation prep           | Bullet-point guide     |

## Error Recovery

| Error                     | Recovery                                   |
|---------------------------|--------------------------------------------|
| Minimal customer context  | Generate template QBR, mark fill-in points |
| No usage metrics          | Build qualitative narrative QBR            |
| ROI cannot be calculated  | Present value narrative without numbers    |
| User unsure of segment    | Default to mid-market, note assumption     |
