# Workflow: Quick Pricing

## Metadata

| Field          | Value                              |
|----------------|------------------------------------|
| **Workflow ID**| quick-pricing                      |
| **Command**    | `*price-optimize` (single product) |
| **Duration**   | < 5 minutes end-to-end             |
| **Agents**     | ecom-chief → pricing-strategist    |

## Description

A streamlined two-phase workflow for rapid pricing optimization of a single
product. Gathers product details and costs, runs pricing analysis, and delivers
a recommendation with margin impact and competitive context — all in under
5 minutes.

## Workflow Diagram

```
┌─────────────────┐     ┌──────────────────────┐
│  Phase 1        │     │  Phase 2             │
│  Product Setup  │────►│  Price Optimization  │
│  @ecom-chief    │     │  @pricing-strategist │
│  (1-2 min)      │     │  (2-3 min)           │
└─────────────────┘     └──────────────────────┘
        │                         │
   [Checkpoint 1]            [Checkpoint 2]
   Data Confirmed            Price Ready
```

## Phases

### Phase 1: Product Data Collection
**Agent:** @ecom-chief (Maxwell)
**Duration:** 1-2 minutes

**Execution:**
1. Collect product name and SKU
2. Confirm cost (COGS)
3. Get current selling price (if exists)
4. Gather competitor prices (if known)
5. Identify any pricing constraints (MAP, etc.)

**Checkpoint 1:**
> Product data confirmed:
> - **Product:** {product_name}
> - **Cost:** {cost}
> - **Current Price:** {current_price}
> - **Competitors:** {competitor_summary}
>
> Ready to optimize pricing. Proceed?

**Elicitation points:**
- Cost is required — prompt if missing
- Current price helps but is not blocking
- Competitor prices enhance the recommendation

---

### Phase 2: Price Optimization
**Agent:** @pricing-strategist (Petra)
**Task:** `tasks/price-optimization.md`
**Duration:** 2-3 minutes

**Inputs (from Phase 1):**
- Product details and cost
- Current price
- Competitor prices
- Constraints

**Execution:**
1. Calculate current margin (if current price exists)
2. Determine competitive position (if competitor data exists)
3. Apply pricing strategy from config
4. Generate three price options (conservative, recommended, aggressive)
5. Apply psychological pricing
6. Calculate revenue impact per option

**Checkpoint 2 — Completion:**
> Pricing recommendation ready for **{product_name}**:
>
> | Option       | Price    | Margin  | Impact        |
> |-------------|----------|---------|---------------|
> | Conservative| {price_c}| {margin_c}| {impact_c}  |
> | Recommended | {price_r}| {margin_r}| {impact_r}  |
> | Aggressive  | {price_a}| {margin_a}| {impact_a}  |
>
> **Recommended: {price_r}** — {rationale}

## Workflow Rules

1. **Speed is priority.** This workflow is designed for quick decisions.
2. **Minimum viable data:** Product name + cost is enough to start.
3. **Competitor data is optional** but significantly improves recommendations.
4. **Single product focus.** For multiple products, use `*ops-report` or
   batch mode in `*price-optimize`.
5. **Total time < 5 minutes.** If Phase 1 data is provided upfront, the
   workflow can complete in 2-3 minutes.

## Example Session

```
User: /ecomOps *price-optimize

Maxwell: What product would you like to optimize pricing for?

User: Our new Bamboo Cutting Board Set
      Cost: $12.50
      I'm thinking of pricing at $34.99
      Similar products on Amazon are $29.99-$39.99

Petra: ## Quick Pricing: Bamboo Cutting Board Set

       **Current Analysis:**
       - Cost: $12.50 | Proposed: $34.99 | Margin: 64.3%
       - Market range: $29.99-$39.99 (avg $34.99)
       - Your position: At Market

       **Recommendations:**
       | Option       | Price   | Margin | Position     |
       |-------------|---------|--------|--------------|
       | Conservative| $32.99  | 62.1%  | Competitive  |
       | Recommended | $34.99  | 64.3%  | At Market    |
       | Aggressive  | $37.99  | 67.1%  | Above Market |

       **Verdict:** Your proposed $34.99 is well-positioned.
       At market center with healthy 64% margin.

       Consider $37.99 if your product has premium features
       (organic bamboo, extra pieces, etc.) that justify
       above-market pricing.
```

## Error Recovery

| Error                     | Recovery                                    |
|---------------------------|---------------------------------------------|
| No cost provided          | Cannot proceed — request COGS               |
| No competitor context     | Use cost-plus pricing only, note limitation |
| Product already optimal   | Confirm current pricing, suggest monitoring |
