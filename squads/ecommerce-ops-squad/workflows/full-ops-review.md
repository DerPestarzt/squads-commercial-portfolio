# Workflow: Full Operations Review

## Metadata

| Field          | Value                                               |
|----------------|-----------------------------------------------------|
| **Workflow ID**| full-ops-review                                     |
| **Command**    | `*ops-report`                                      |
| **Duration**   | < 15 minutes end-to-end                             |
| **Agents**     | catalog-optimizer → pricing-strategist → review-analyst → competitor-tracker → ecom-chief |

## Description

A comprehensive five-phase operations review that audits the product catalog,
optimizes pricing, analyzes customer reviews, assesses the competitive landscape,
and produces a consolidated operations report with prioritized action items.
Designed for monthly or quarterly operational health checks.

## Workflow Diagram

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Phase 1     │   │  Phase 2     │   │  Phase 3     │   │  Phase 4     │   │  Phase 5     │
│  Catalog     │──►│  Pricing     │──►│  Reviews     │──►│  Competitors │──►│  Report      │
│  Audit       │   │  Optimize    │   │  Analysis    │   │  Watch       │   │  Consolidate │
│  @catalog-opt│   │  @pricing-str│   │  @review-ana │   │  @comp-track │   │  @ecom-chief │
│  (2-3 min)   │   │  (2-3 min)   │   │  (2-3 min)   │   │  (2-3 min)   │   │  (2-3 min)   │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
       │                  │                  │                  │                  │
  [Checkpoint 1]    [Checkpoint 2]    [Checkpoint 3]    [Checkpoint 4]    [Checkpoint 5]
  Catalog Score     Pricing Recs     Sentiment Recs    Competitive Map   Final Report
```

## Phases

### Phase 1: Catalog Audit
**Agent:** @catalog-optimizer (Cleo)
**Task:** `tasks/catalog-audit.md`
**Duration:** 2-3 minutes

**Inputs:**
- Product catalog data provided by user

**Execution:**
1. Audit product listings for SEO, descriptions, images
2. Score each listing (0-100)
3. Identify quick wins and critical gaps
4. Generate optimized copy for worst performers

**Checkpoint 1:**
> Catalog audit complete. Average quality score: **{avg_score}/100**.
>
> {high_count} products scoring well, {low_count} need improvement.
> Top issue: {top_issue}.
>
> Proceeding to pricing optimization. Continue?

---

### Phase 2: Pricing Optimization
**Agent:** @pricing-strategist (Petra)
**Task:** `tasks/price-optimization.md`
**Duration:** 2-3 minutes

**Inputs (from Phase 1 + user data):**
- Product catalog with current prices and costs
- Catalog quality context (from Phase 1)

**Execution:**
1. Analyze cost structure and current margins
2. Compare against competitive prices (if available)
3. Generate per-product pricing recommendations
4. Calculate total revenue impact

**Checkpoint 2:**
> Pricing analysis complete. {product_count} products analyzed.
>
> {underpriced_count} underpriced, {overpriced_count} overpriced.
> Projected revenue impact: **{revenue_impact}** from recommended changes.
>
> Proceeding to review analysis. Continue?

---

### Phase 3: Review Analysis
**Agent:** @review-analyst (Riva)
**Task:** `tasks/review-synthesis.md`
**Duration:** 2-3 minutes

**Inputs:**
- Customer reviews provided by user
- Catalog context (from Phase 1)

**Execution:**
1. Classify sentiment across all reviews
2. Identify complaint patterns and praise themes
3. Generate response templates
4. Surface product insights from customer voice

**Checkpoint 3:**
> Review analysis complete. Overall sentiment: **{sentiment}** ({score}).
>
> Top complaint: {top_complaint} ({count} mentions).
> Top praise: {top_praise} ({count} mentions).
>
> Proceeding to competitive analysis. Continue?

---

### Phase 4: Competitive Analysis
**Agent:** @competitor-tracker (Hawk)
**Task:** `tasks/competitive-analysis.md`
**Duration:** 2-3 minutes

**Inputs:**
- Competitor data provided by user
- Pricing context (from Phase 2)

**Execution:**
1. Build competitive price matrix
2. Map feature gaps and advantages
3. Assess threat levels per competitor
4. Identify strategic opportunities

**Checkpoint 4:**
> Competitive analysis complete. {competitor_count} competitors tracked.
>
> Your price position: **{position}** (index: {index}).
> Highest threat: **{top_threat}**.
> Biggest opportunity: {opportunity}.
>
> Proceeding to final report consolidation. Continue?

---

### Phase 5: Report Consolidation
**Agent:** @ecom-chief (Maxwell)
**Duration:** 2-3 minutes

**Inputs (all previous phases):**
- Catalog audit results
- Pricing recommendations
- Review analysis insights
- Competitive landscape assessment

**Execution:**
1. Compile executive summary across all domains
2. Consolidate action items from all phases
3. Priority-rank actions by revenue impact
4. Generate unified operations report

**Checkpoint 5 — Completion:**
> Operations report complete.
>
> **Summary:**
> - Catalog: {catalog_summary}
> - Pricing: {pricing_summary}
> - Reviews: {reviews_summary}
> - Competition: {competition_summary}
>
> **Top 3 Actions:**
> 1. {action_1}
> 2. {action_2}
> 3. {action_3}
>
> Total projected revenue impact: **{total_impact}**.

## Workflow Rules

1. **Checkpoints are advisory.** Users can skip phases or jump to specific ones.
2. **Context flows forward.** Each phase benefits from previous phase outputs.
3. **Phases can run independently.** If user only has data for some phases,
   skip others gracefully.
4. **Total time < 15 minutes.** Each phase targets 2-3 minutes.
5. **Final report is always generated.** Even with partial data from some phases.

## Quick Entry Points

| Command               | Effect                                    |
|-----------------------|-------------------------------------------|
| `*ops-report`        | Start full workflow at Phase 1            |
| `*catalog-audit`     | Phase 1 only                              |
| `*price-optimize`    | Phase 2 only                              |
| `*review-analysis`   | Phase 3 only                              |
| `*competitor-watch`  | Phase 4 only                              |

## Error Recovery

| Error                     | Recovery                                   |
|---------------------------|--------------------------------------------|
| No catalog data           | Skip Phase 1, start at Phase 2             |
| No cost data for pricing  | Skip margin analysis, do competitive only  |
| No reviews provided       | Skip Phase 3, note gap in final report     |
| No competitor data        | Skip Phase 4, note gap in final report     |
| User exits mid-workflow   | Generate partial report with available data|
