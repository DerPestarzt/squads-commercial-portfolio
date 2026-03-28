---
task: reviewSynthesis()
responsavel: "Riva"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: product_name
    tipo: string
    obrigatorio: true
  - nome: reviews
    tipo: string
    obrigatorio: true
Saida:
  - nome: analysis_report
    tipo: string
    obrigatorio: true
  - nome: response_templates
    tipo: string
    obrigatorio: true
Checklist:
  - Validate product name and review data
  - Analyze sentiment patterns and trends
  - Identify complaint and praise themes
  - Generate response templates
---

# Task: Review Synthesis

## Metadata

| Field        | Value                              |
|--------------|------------------------------------|
| **Task ID**  | ecom-review-synthesis              |
| **Agent**    | @review-analyst (Riva)             |
| **Command**  | `*review-analysis`                |
| **Duration** | 3-5 minutes                        |
| **Mode**     | Interactive                        |

## Description

Analyze customer reviews to extract sentiment patterns, identify complaint
trends, surface product insights, and generate response templates. Transform
unstructured review data into actionable intelligence for product, marketing,
and customer service teams.

## Input Contract

### Required Inputs

| Input              | Type           | Description                              |
|--------------------|----------------|------------------------------------------|
| `product_name`     | string         | Product being reviewed                   |
| `reviews`          | text/array     | Customer reviews (text + optional rating)|

### Optional Inputs

| Input              | Type           | Default       | Description                        |
|--------------------|----------------|---------------|------------------------------------|
| `rating_distribution`| object       | null          | Star rating breakdown              |
| `total_reviews`    | number         | auto-count    | Total review count                 |
| `time_period`      | string         | "all time"    | Period to analyze                  |
| `competitor_reviews`| text/array    | null          | Competitor reviews for comparison  |
| `focus_area`       | string         | "all"         | Specific dimension to focus on     |

### Input Examples

**Simple input:**
```
Analyze reviews for Wireless Headphones Pro:

5 stars: "Amazing sound quality! Best headphones I've ever owned."
4 stars: "Great sound but the ear cushions could be softer."
3 stars: "Decent for the price. Bluetooth drops occasionally."
2 stars: "Sound is OK but they broke after 2 months. Cheap plastic."
1 star: "Terrible! Stopped working after 3 weeks. No response from support."
1 star: "Not as described. Noise cancelling barely works."
4 stars: "Love the battery life. Lasts 2 full days of commuting."
5 stars: "Perfect for work calls. Mic quality is excellent."
2 stars: "Uncomfortable after 1 hour. Too tight on my head."
3 stars: "Good features but the app is buggy and crashes."
```

**Structured input:**
```yaml
product: "Wireless Headphones Pro"
rating_distribution:
  5_star: 45%
  4_star: 25%
  3_star: 12%
  2_star: 10%
  1_star: 8%
total_reviews: 347
reviews:
  - rating: 5
    text: "Amazing sound quality! Best headphones I've ever owned."
    date: "2026-02-15"
  - rating: 1
    text: "Stopped working after 3 weeks. No response from support."
    date: "2026-03-01"
```

## Execution Steps

1. **Classify Sentiment per Review**
   - Score each review on sentiment scale (-1.0 to 1.0)
   - Identify multi-dimensional sentiment (quality, value, service, etc.)
   - Flag priority keywords (from config)

2. **Calculate Aggregate Sentiment**
   - Overall sentiment score (weighted by recency)
   - Sentiment distribution (very positive → very negative)
   - Sentiment trend (if dates available)

3. **Extract Complaint Patterns**
   - Group complaints by category (quality, shipping, listing accuracy, etc.)
   - Count frequency per category
   - Assess severity per category
   - Identify new vs. recurring patterns

4. **Extract Praise Themes**
   - Group positive mentions by theme
   - Count frequency per theme
   - Identify strongest selling points from customer voice

5. **Identify Product Insights**
   - Feature requests hidden in reviews
   - Comparison mentions (what competitors do better/worse)
   - Use case patterns (how customers actually use the product)
   - Expectation gaps (listing vs. reality)

6. **Generate Response Templates**
   - Templates for top 3 complaint categories
   - Templates for positive review engagement
   - Templates for neutral/question reviews

7. **Build Action Items**
   - Product improvement priorities
   - Listing update recommendations
   - Customer service process improvements
   - Marketing messaging opportunities

8. **Format Output**
   - Validate against `checklists/ecom-quality.md`

## Output Contract

### Primary Output: Review Analysis Report

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `product_name`         | string   | Product analyzed                          |
| `overall_sentiment`    | number   | Aggregate sentiment score (-1.0 to 1.0)  |
| `sentiment_label`      | string   | Very Positive to Very Negative            |
| `sentiment_distribution`| object  | Breakdown by sentiment level              |
| `dimension_sentiment`  | object   | Sentiment per dimension (quality, value)  |
| `complaint_patterns`   | array    | Ranked complaint categories with frequency|
| `praise_themes`        | array    | Ranked positive themes with frequency     |
| `product_insights`     | array    | Actionable product intelligence           |
| `response_templates`   | array    | Ready-to-use response templates           |
| `action_items`         | array    | Prioritized improvement actions           |
| `representative_quotes`| object   | Best quotes per finding                   |

### Output Example

```markdown
# Review Analysis: Wireless Headphones Pro

## Sentiment Summary
| Metric             | Value                |
|--------------------|----------------------|
| Overall Sentiment  | 0.42 (Positive)      |
| Total Reviews      | 10                   |
| Average Rating     | 3.2 / 5.0           |
| Trend              | Stable               |

## Sentiment by Dimension
| Dimension          | Score  | Label     | Sample Quote                     |
|--------------------|--------|-----------|----------------------------------|
| Sound Quality      | +0.75  | Positive  | "Amazing sound quality!"         |
| Build Quality      | -0.40  | Negative  | "Cheap plastic, broke in 2 months"|
| Comfort            | -0.20  | Neutral   | "Too tight after 1 hour"         |
| Battery Life       | +0.80  | Positive  | "Lasts 2 full days of commuting" |
| Customer Service   | -0.70  | Negative  | "No response from support"       |

## Top Complaint Patterns
1. **Durability Issues** (3 mentions, CRITICAL)
   - "Broke after 2 months", "Stopped working after 3 weeks"
2. **Comfort Problems** (2 mentions, MEDIUM)
   - "Uncomfortable after 1 hour", "ear cushions could be softer"
3. **Support Responsiveness** (1 mention, HIGH)
   - "No response from support"

## Action Items
1. **[P0]** Investigate durability — 30% of negative reviews cite breakage
2. **[P1]** Improve ear cushion design for extended wear
3. **[P1]** Audit support response times and SLA compliance
4. **[P2]** Update listing to accurately describe noise cancelling capability
```

## Post-Conditions

- Review analysis report generated
- Response templates ready for customer service use
- Action items handed off to @ecom-chief for prioritization

## Error Handling

| Error                          | Resolution                                |
|--------------------------------|-------------------------------------------|
| Fewer than 5 reviews           | Analyze available, note low confidence    |
| No text content, only ratings  | Provide rating analysis only, flag gap    |
| Mixed products in reviews      | Separate by product, analyze individually |
