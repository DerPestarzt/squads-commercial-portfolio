---
task: competitiveAnalysis()
responsavel: "Hawk"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: your_product
    tipo: string
    obrigatorio: true
  - nome: competitors
    tipo: string
    obrigatorio: true
Saida:
  - nome: competitive_report
    tipo: string
    obrigatorio: true
  - nome: recommendations
    tipo: string
    obrigatorio: true
Checklist:
  - Validate product and competitor inputs
  - Build price and feature comparison matrices
  - Analyze market positioning
  - Generate impact-ranked strategic recommendations
---

# Task: Competitive Analysis

## Metadata

| Field        | Value                              |
|--------------|------------------------------------|
| **Task ID**  | ecom-competitive-analysis          |
| **Agent**    | @competitor-tracker (Hawk)         |
| **Command**  | `*competitor-watch`               |
| **Duration** | 3-5 minutes                        |
| **Mode**     | Interactive                        |

## Description

Analyze competitive landscape for products or categories. Build competitive
matrices comparing prices, features, ratings, and market positioning. Identify
threats, opportunities, and recommended strategic responses.

## Input Contract

### Required Inputs

| Input              | Type           | Description                              |
|--------------------|----------------|------------------------------------------|
| `your_product`     | text/structured| Your product with price and features     |
| `competitors`      | text/array     | At least 1 competitor product/brand      |

### Optional Inputs

| Input              | Type           | Default       | Description                        |
|--------------------|----------------|---------------|------------------------------------|
| `category`         | string         | auto-detect   | Product category                   |
| `market_segment`   | string         | "general"     | Target market segment              |
| `focus_area`       | string         | "all"         | price / features / positioning     |
| `competitor_prices`| array          | null          | Known competitor prices            |
| `competitor_features`| array        | null          | Known competitor features          |
| `competitor_ratings`| array         | null          | Known competitor ratings           |
| `strategic_goal`   | string         | null          | Your positioning objective         |

### Input Examples

**Simple input:**
```
Compare our Wireless Headphones Pro ($59.99) against:
- Amazon Basics ($45.99) — basic features, 4.0 stars
- Sony WH-1000XM5 ($79.99) — premium ANC, 4.7 stars
- JBL Tune 720BT ($64.99) — mid-range, 4.3 stars

Our product: Bluetooth 5.0, ANC, 40hr battery, 4.2 stars
```

**Structured input:**
```yaml
your_product:
  name: "Wireless Headphones Pro"
  price: 59.99
  features: ["Bluetooth 5.0", "ANC", "40hr battery", "foldable"]
  rating: 4.2
  reviews: 347

competitors:
  - name: "Amazon Basics Over-Ear"
    price: 45.99
    features: ["Bluetooth 5.0", "30hr battery"]
    rating: 4.0
    reviews: 12500
  - name: "Sony WH-1000XM5"
    price: 79.99
    features: ["Bluetooth 5.2", "Premium ANC", "30hr battery", "multipoint"]
    rating: 4.7
    reviews: 8900
  - name: "JBL Tune 720BT"
    price: 64.99
    features: ["Bluetooth 5.3", "57hr battery", "foldable"]
    rating: 4.3
    reviews: 5600
```

## Execution Steps

1. **Map Competitive Landscape**
   - Organize all competitors by price tier
   - Calculate market averages (price, rating, features)
   - Identify market segments and positioning clusters

2. **Build Price Comparison Matrix**
   - Your price vs. each competitor
   - Price index calculation (your price / market avg * 100)
   - Price position classification
   - Price range of market (min, avg, max)

3. **Build Feature Comparison Matrix**
   - Map features across all products
   - Identify feature parity (table stakes)
   - Your unique advantages
   - Your feature gaps
   - Emerging features across market

4. **Analyze Ratings & Reviews**
   - Rating comparison across competitors
   - Review volume comparison (social proof)
   - Sentiment themes comparison (if data available)

5. **Assess Market Positioning**
   - Map each player on price vs. quality axes
   - Identify positioning gaps in the market
   - Determine your current position
   - Recommend optimal positioning

6. **SWOT per Competitor**
   - Strengths: what they do well
   - Weaknesses: where they fall short
   - Opportunities: gaps you can exploit
   - Threats: areas where they outperform you

7. **Threat Assessment**
   - Classify each competitor's threat level
   - Identify most dangerous competitive moves
   - Predict likely competitor actions

8. **Generate Strategic Recommendations**
   - Pricing response (if needed)
   - Feature development priorities
   - Positioning adjustments
   - Marketing differentiation messages

## Output Contract

### Primary Output: Competitive Analysis Report

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `your_product`         | string   | Your product identifier                   |
| `competitors_analyzed` | number   | Number of competitors assessed            |
| `price_matrix`         | table    | Price comparison with index               |
| `feature_matrix`       | table    | Feature comparison across all products    |
| `rating_comparison`    | table    | Ratings and review volume                 |
| `positioning_map`      | text     | Market positioning description            |
| `swot_per_competitor`  | array    | SWOT analysis for each competitor         |
| `threat_assessment`    | array    | Threat level per competitor               |
| `opportunities`        | array    | Identified market opportunities           |
| `recommendations`      | array    | Strategic recommendations ranked          |

### Output Example

```markdown
# Competitive Analysis: Wireless Headphones Pro

## Price Matrix
| Product              | Price   | Index | Position     | vs. You |
|----------------------|---------|-------|--------------|---------|
| Amazon Basics        | $45.99  | 72    | Deep Value   | -$14.00 |
| **You (WHP Pro)**    | **$59.99** | **94** | **Competitive** | — |
| JBL Tune 720BT      | $64.99  | 102   | At Market    | +$5.00  |
| Sony WH-1000XM5     | $79.99  | 126   | Premium      | +$20.00 |
| **Market Average**   | **$62.74** | **100** | — | — |

## Feature Matrix
| Feature          | You | Amazon | JBL | Sony | Market % |
|------------------|-----|--------|-----|------|----------|
| Bluetooth 5.0+   | Yes | Yes    | Yes | Yes  | 100%     |
| ANC              | Yes | No     | No  | Yes  | 50%      |
| 40+ hr battery   | Yes | No     | Yes | No   | 50%      |
| Foldable         | Yes | No     | Yes | No   | 50%      |
| Multipoint       | No  | No     | No  | Yes  | 25%      |

**Your Advantages:** ANC + long battery + foldable at competitive price
**Your Gaps:** No multipoint connectivity (Sony has this)

## Threat Assessment
| Competitor        | Threat | Reason                                  |
|-------------------|--------|-----------------------------------------|
| Sony WH-1000XM5  | Medium | Premium tier, different audience         |
| JBL Tune 720BT   | HIGH   | Similar price, 57hr battery, higher rating |
| Amazon Basics     | Medium | Price fighter, but fewer features        |

## Strategic Recommendations
1. **[P0]** Emphasize ANC + battery combo in listings (vs. JBL and Amazon)
2. **[P1]** Consider adding multipoint to next product version
3. **[P1]** Position between JBL and Sony — "premium features, competitive price"
4. **[P2]** Increase review volume (347 vs. JBL's 5,600) via follow-up campaigns
```

## Post-Conditions

- Competitive report generated with matrices and recommendations
- Threat levels assessed for each competitor
- Handed off to @ecom-chief for strategic review

## Error Handling

| Error                          | Resolution                                |
|--------------------------------|-------------------------------------------|
| Only 1 competitor provided     | Analyze available, note limited scope     |
| No competitor prices known     | Focus on feature and positioning analysis |
| Category mismatch              | Flag misalignment, analyze within context |
