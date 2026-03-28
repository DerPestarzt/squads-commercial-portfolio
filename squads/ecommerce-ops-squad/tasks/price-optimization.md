---
task: priceOptimization()
responsavel: "Petra"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: product
    tipo: string
    obrigatorio: true
  - nome: competitor_prices
    tipo: string
    obrigatorio: false
Saida:
  - nome: pricing_report
    tipo: string
    obrigatorio: true
  - nome: revenue_impact
    tipo: string
    obrigatorio: true
Checklist:
  - Validate product data and cost inputs
  - Analyze competitive pricing landscape
  - Calculate margin for each pricing option
  - Project revenue impact per recommendation
---

# Task: Price Optimization

## Metadata

| Field        | Value                              |
|--------------|------------------------------------|
| **Task ID**  | ecom-price-optimization            |
| **Agent**    | @pricing-strategist (Petra)        |
| **Command**  | `*price-optimize`                 |
| **Duration** | 3-5 minutes                        |
| **Mode**     | Interactive                        |

## Description

Analyze current pricing for one or more products and generate optimized pricing
recommendations based on costs, competitive landscape, margin targets, and
psychological pricing principles. Output includes specific price points with
projected margin impact and implementation guidance.

## Input Contract

### Required Inputs

| Input              | Type           | Description                              |
|--------------------|----------------|------------------------------------------|
| `product`          | text/structured| Product name, SKU, and cost (COGS)       |

### Optional Inputs

| Input              | Type           | Default           | Description                   |
|--------------------|----------------|-------------------|-------------------------------|
| `current_price`    | number         | null              | Current selling price         |
| `competitor_prices`| array          | null              | Known competitor prices       |
| `category`         | string         | auto-detect       | Product category              |
| `sales_volume`     | number         | null              | Monthly units sold            |
| `target_margin`    | number         | from config       | Desired margin percentage     |
| `strategy`         | string         | from config       | competitive/premium/value     |
| `constraints`      | text           | null              | MAP, minimum price, etc.      |

### Input Examples

**Single product:**
```
Optimize pricing for:
Product: Wireless Bluetooth Headphones Pro
Cost: $28.50
Current price: $59.99
Competitors: Amazon Basics ($45.99), Sony ($79.99), JBL ($64.99)
Monthly sales: 250 units
Category: Electronics
```

**Batch mode:**
```yaml
products:
  - name: "Wireless Headphones Pro"
    sku: "WHP-001"
    cost: 28.50
    current_price: 59.99
    competitor_avg: 63.65
  - name: "Bluetooth Speaker Mini"
    sku: "BSM-002"
    cost: 15.00
    current_price: 34.99
    competitor_avg: 39.99
  - name: "USB-C Charging Cable 6ft"
    sku: "UCC-003"
    cost: 2.50
    current_price: 12.99
    competitor_avg: 9.99
```

## Execution Steps

1. **Analyze Cost Structure**
   - Validate COGS data
   - Calculate current margin: `(price - cost) / price * 100`
   - Identify margin classification (critical/low/healthy/premium)

2. **Competitive Positioning**
   - Plot price against competitors (if data available)
   - Calculate price index: `your_price / market_avg * 100`
   - Determine current position (deep value / competitive / at market / above / luxury)

3. **Calculate Optimal Price Range**
   ```
   Floor = Cost * (1 + min_margin_pct/100)
   Target = Cost * (1 + target_margin_pct/100)
   Ceiling = min(competitor_ceiling, value_ceiling)
   ```

4. **Apply Pricing Strategy**
   - **Competitive:** Stay within config competitive_range_pct of market avg
   - **Premium:** Position 10-20% above market with value justification
   - **Value:** Position 5-15% below market to drive volume

5. **Apply Psychological Pricing**
   - Round to nearest psychological ending (.99, .95, .00)
   - Consider anchor pricing for comparison display
   - Evaluate bundle pricing opportunities

6. **Generate Alternatives**
   - Conservative option (smaller change, lower risk)
   - Recommended option (optimal balance)
   - Aggressive option (maximum impact, higher risk)

7. **Project Revenue Impact**
   ```
   Revenue Impact = (New Price - Current Price) * Est. Volume * Elasticity Factor
   Margin Impact = New Margin% - Current Margin%
   ```

8. **Format Output**
   - Use `templates/pricing-report-tmpl.md`
   - Validate against `checklists/ecom-quality.md`

## Output Contract

### Primary Output: Pricing Recommendations

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `product_name`         | string   | Product identifier                        |
| `current_price`        | number   | Current selling price                     |
| `current_margin_pct`   | number   | Current margin percentage                 |
| `recommended_price`    | number   | Optimal recommended price                 |
| `recommended_margin_pct`| number  | Margin at recommended price               |
| `price_alternatives`   | array    | Conservative, moderate, aggressive options|
| `competitive_position` | string   | Position relative to market               |
| `revenue_impact`       | object   | Projected monthly revenue change          |
| `psychological_tactic` | string   | Applied pricing psychology                |
| `implementation`       | object   | When and how to implement                 |

### Output Example

```markdown
# Pricing Optimization: Wireless Headphones Pro

## Current State
| Metric            | Value     |
|-------------------|-----------|
| Cost (COGS)       | $28.50    |
| Current Price     | $59.99    |
| Current Margin    | 52.5%     |
| Market Average    | $63.65    |
| Price Index       | 94 (Competitive) |

## Recommendation
| Option        | Price   | Margin | Position       | Revenue Impact |
|---------------|---------|--------|----------------|----------------|
| Conservative  | $62.99  | 54.7%  | At Market      | +$750/mo       |
| **Recommended** | **$64.99** | **56.2%** | **At Market** | **+$1,250/mo** |
| Aggressive    | $69.99  | 59.3%  | Above Market   | +$1,800/mo*    |

*Aggressive option assumes 10% volume reduction from price elasticity.

## Rationale
- Current price is 6% below market average — room to increase
- Competitors cluster at $63-$80 range — $64.99 is competitive
- Psychological pricing: $64.99 reads as "mid-sixties" tier
- Margin improvement: +3.7 percentage points at recommended price

## Implementation
- **When:** Next price update cycle
- **Method:** Direct price change (no promotional framing)
- **Monitor:** Track conversion rate for 14 days post-change
- **Rollback:** If conversion drops >15%, revert to $59.99
```

## Post-Conditions

- Pricing report generated with recommendations
- Revenue impact projected for each option
- Handed off to @ecom-chief for strategic review

## Error Handling

| Error                          | Resolution                                |
|--------------------------------|-------------------------------------------|
| No cost data provided          | Cannot calculate margin — request COGS    |
| No competitor data             | Use cost-plus only, flag competitive gap  |
| Margin already at ceiling      | Focus on volume/bundle strategies instead |
| Price constrained by MAP       | Optimize within MAP constraints           |
