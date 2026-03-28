# Ideal Customer Profile Templates

> Frameworks for defining, segmenting, and scoring your best-fit customers.

---

## ICP Framework by Vertical

### SaaS B2B

| Dimension | Ideal Profile |
|-----------|--------------|
| Company size | 50-500 employees |
| Annual revenue | $5M-$100M |
| Growth stage | Series A through Series C |
| Tech stack | Cloud-native; uses APIs; modern tooling (Slack, Notion, etc.) |
| Pain profile | Manual processes slowing growth; scaling bottlenecks; data silos |
| Decision-maker | VP/Director level; reports to C-suite |
| Sales cycle | 30-60 days |
| ACV range | $12K-$60K |
| Red flags | No budget allocated; "just exploring"; heavy legacy dependencies |

### E-commerce

| Dimension | Ideal Profile |
|-----------|--------------|
| Monthly revenue | $100K-$5M |
| Platform | Shopify Plus, WooCommerce, BigCommerce, or headless |
| SKU count | 100-10,000 |
| Pain profile | Low conversion rates; high CAC; cart abandonment; manual fulfillment |
| Decision-maker | Founder, Head of E-commerce, or Marketing Director |
| Sales cycle | 14-30 days |
| ACV range | $6K-$36K |
| Red flags | Under $50K/mo revenue; no marketing budget; dropshipping-only |

### Professional Services

| Dimension | Ideal Profile |
|-----------|--------------|
| Firm size | 10-200 professionals |
| Annual revenue | $2M-$50M |
| Firm type | Consulting, legal, accounting, agency |
| Pain profile | Low utilization rates; manual time tracking; poor project visibility |
| Decision-maker | Managing Partner, COO, or Operations Director |
| Sales cycle | 45-90 days |
| ACV range | $8K-$48K |
| Red flags | Solo practitioners; firms under $1M; no tech adoption history |

---

## Buyer Persona Template

Use this template to define each persona involved in the buying decision.

```
## Persona: {{Role Title}}

### Demographics
- **Title:** {{e.g., VP of Sales}}
- **Reports to:** {{e.g., CRO}}
- **Team size:** {{e.g., 15-40 reps}}
- **Experience level:** {{e.g., 8-15 years in role}}

### Pain Points
1. {{Primary pain -- what keeps them up at night}}
2. {{Secondary pain -- daily frustration}}
3. {{Tertiary pain -- aspirational gap}}

### Goals
1. {{Primary goal -- what success looks like this quarter}}
2. {{Secondary goal -- what they want to achieve this year}}
3. {{Career goal -- personal advancement tied to this purchase}}

### Common Objections
1. "{{Objection 1}}" --> Response: {{counter}}
2. "{{Objection 2}}" --> Response: {{counter}}
3. "{{Objection 3}}" --> Response: {{counter}}

### Buying Triggers
- {{Event that initiates search, e.g., missed quarterly target}}
- {{Organizational change, e.g., new CRO hired}}
- {{External trigger, e.g., competitor launched similar capability}}

### Preferred Communication
- **Channel:** {{Email / LinkedIn / Phone}}
- **Content type:** {{Case studies / ROI calculators / Peer benchmarks}}
- **Meeting format:** {{15-min call / 30-min demo / Workshop}}

### Influence in Decision
- **Role:** {{Decision-maker / Influencer / Champion / Blocker}}
- **Budget authority:** {{Full / Partial / None}}
- **Technical evaluation:** {{Yes / No}}
```

---

## Segmentation Criteria

### Company Attributes

| Criteria | Tiers | Scoring Weight |
|----------|-------|---------------|
| **Employee count** | 1-49 (S), 50-200 (M), 201-1000 (L), 1000+ (XL) | 15% |
| **Annual revenue** | <$1M, $1-10M, $10-50M, $50-200M, $200M+ | 20% |
| **Industry** | Primary verticals (high fit) vs. adjacent (medium) vs. other (low) | 20% |
| **Geography** | Tier 1 markets (US, UK, CA, AU), Tier 2, Tier 3 | 10% |
| **Growth rate** | Declining, Stable, Growing (10-30%), Hypergrowth (30%+) | 15% |
| **Tech stack** | Modern/cloud-native, Hybrid, Legacy-dominant | 10% |
| **Funding stage** | Bootstrapped, Seed, Series A-C, Late-stage/Public | 10% |

### Behavioral Signals

| Signal | Weight | Source |
|--------|--------|--------|
| Visited pricing page | High | Website analytics |
| Downloaded content | Medium | Marketing automation |
| Attended webinar | Medium | Event platform |
| Requested demo | Very High | CRM / form submission |
| Engaged with competitor content | Medium | Intent data provider |
| Job posting for related role | High | LinkedIn / job boards |
| Recent funding round | High | Crunchbase / news |

---

## Fit Scoring Methodology

### Score Scale (1-10)

| Score | Label | Definition |
|-------|-------|-----------|
| 9-10 | **Ideal** | Matches ICP on all dimensions; active buying signals; strong pain fit |
| 7-8 | **Strong** | Matches ICP on most dimensions; some buying signals present |
| 5-6 | **Moderate** | Partial ICP match; potential fit but gaps exist; needs nurturing |
| 3-4 | **Weak** | Significant ICP mismatches; low probability of conversion |
| 1-2 | **Poor** | Does not match ICP; disqualify or archive |

### Scoring Dimensions

| Dimension | Weight | Score 1-3 (Low) | Score 4-6 (Medium) | Score 7-10 (High) |
|-----------|--------|-----------------|--------------------|--------------------|
| **Company fit** | 25% | Wrong size/industry | Adjacent vertical or size | Exact ICP match |
| **Pain fit** | 25% | No recognized pain | Aware of problem | Active pain, seeking solution |
| **Budget fit** | 20% | No budget | Budget possible but unconfirmed | Budget allocated |
| **Timing fit** | 15% | No timeline | "This year" | "This quarter" or sooner |
| **Champion fit** | 15% | No internal advocate | Friendly contact | Active champion with influence |

### Composite Score Calculation

```
Fit Score = (Company * 0.25) + (Pain * 0.25) + (Budget * 0.20) + (Timing * 0.15) + (Champion * 0.15)
```

### Action Thresholds

| Composite Score | Action |
|----------------|--------|
| 8.0-10.0 | Priority pursuit -- assign senior AE, fast-track |
| 6.0-7.9 | Active pipeline -- standard sales process |
| 4.0-5.9 | Nurture -- marketing-led, monthly touchpoints |
| 1.0-3.9 | Disqualify -- archive, revisit quarterly |
