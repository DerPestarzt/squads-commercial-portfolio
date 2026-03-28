---
task: catalogAudit()
responsavel: "Cleo"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: product
    tipo: string
    obrigatorio: true
  - nome: current_title
    tipo: string
    obrigatorio: false
Saida:
  - nome: audit_report
    tipo: string
    obrigatorio: true
  - nome: optimized_copy
    tipo: string
    obrigatorio: true
Checklist:
  - Validate product listing data
  - Score each quality dimension
  - Generate optimized title and description
  - Verify SEO optimization in output
---

# Task: Catalog Audit

## Metadata

| Field        | Value                              |
|--------------|------------------------------------|
| **Task ID**  | ecom-catalog-audit                 |
| **Agent**    | @catalog-optimizer (Cleo)          |
| **Command**  | `*catalog-audit`                  |
| **Duration** | 3-5 minutes                        |
| **Mode**     | Interactive                        |

## Description

Audit product listings for SEO quality, description effectiveness, taxonomy
accuracy, image completeness, and cross-sell mapping. Produce an audit report
with per-product quality scores, specific improvement recommendations with
rewritten copy, and a priority-ranked action list.

## Input Contract

### Required Inputs

| Input              | Type           | Description                              |
|--------------------|----------------|------------------------------------------|
| `product`          | text/structured| Product name and listing details         |

### Optional Inputs

| Input              | Type           | Default       | Description                        |
|--------------------|----------------|---------------|------------------------------------|
| `current_title`    | string         | null          | Existing product title             |
| `current_desc`     | string         | null          | Existing product description       |
| `category`         | string         | null          | Product category                   |
| `images`           | number/text    | null          | Image count or descriptions        |
| `target_keywords`  | array          | null          | Desired SEO keywords               |
| `competitor_listing`| text          | null          | Competitor listing for comparison  |
| `attributes`       | object         | null          | Product attributes (size, color)   |

### Input Examples

**Single product:**
```
Audit this listing:
Product: Bluetooth Headphones
Title: "headphones bluetooth wireless"
Description: "Good headphones. Wireless. Bluetooth 5.0. Black color."
Category: Electronics > Audio
Images: 2 images
Price: $59.99
```

**Batch mode:**
```yaml
products:
  - name: "Bluetooth Headphones"
    title: "headphones bluetooth wireless"
    description: "Good headphones. Wireless. Bluetooth 5.0. Black color."
    category: "Electronics > Audio"
    images: 2
    attributes: { color: "Black", connectivity: "Bluetooth 5.0" }
  - name: "Yoga Mat Premium"
    title: "yoga mat"
    description: "Yoga mat for exercise."
    category: "Sports"
    images: 1
    attributes: { material: "TPE", thickness: "6mm" }
```

## Execution Steps

1. **Assess Title Quality**
   - Check length (30-70 chars per config)
   - Evaluate keyword placement (primary keyword first)
   - Check structure (Brand + Product + Key Feature + Variant)
   - Score 0-100

2. **Assess Description Quality**
   - Check length (150-500 chars per config)
   - Evaluate persuasion elements (benefits, not just features)
   - Check keyword integration (natural, not stuffed)
   - Evaluate scannability (bullet points, structure)
   - Score 0-100

3. **Audit Images**
   - Check image count vs. minimum requirement (3)
   - Evaluate completeness (primary, lifestyle, detail)
   - Check for alt text presence
   - Score 0-100

4. **Verify Attributes**
   - Check required attributes completeness
   - Validate attribute accuracy
   - Identify missing attributes
   - Score 0-100

5. **Evaluate Categorization**
   - Verify category accuracy
   - Check breadcrumb logic
   - Validate tag consistency
   - Score 0-100

6. **Assess Cross-Sell Mapping**
   - Identify complementary products
   - Suggest upsell alternatives
   - Recommend bundle opportunities
   - Score 0-100

7. **Calculate Composite Quality Score**
   ```
   quality = (title * 0.20) + (desc * 0.20) + (images * 0.20)
           + (attributes * 0.15) + (category * 0.15) + (cross_sell * 0.10)
   ```

8. **Generate Improvements**
   - Rewrite title with SEO optimization
   - Rewrite description with persuasion and SEO
   - Specify missing images needed
   - List missing attributes
   - Suggest category corrections
   - Recommend cross-sell products

9. **Format Output**
   - Use `templates/catalog-audit-tmpl.md`
   - Validate against `checklists/ecom-quality.md`

## Output Contract

### Primary Output: Catalog Audit Report

| Field                  | Type     | Description                               |
|------------------------|----------|-------------------------------------------|
| `product_name`         | string   | Product identifier                        |
| `quality_score`        | number   | Overall quality score (0-100)             |
| `dimension_scores`     | object   | Per-dimension scores                      |
| `current_title`        | string   | Current title                             |
| `optimized_title`      | string   | Recommended title rewrite                 |
| `current_description`  | string   | Current description                       |
| `optimized_description`| string   | Recommended description rewrite           |
| `image_gaps`           | array    | Missing or needed images                  |
| `attribute_gaps`       | array    | Missing required attributes               |
| `category_corrections` | array    | Category/taxonomy fixes                   |
| `cross_sell_suggestions`| array   | Recommended related products              |
| `priority_actions`     | array    | Ranked improvement actions                |

### Output Example

```markdown
# Catalog Audit: Bluetooth Headphones

**Quality Score: 32/100** — Needs Significant Improvement

## Dimension Breakdown
| Dimension      | Score | Issue                              |
|----------------|-------|------------------------------------|
| Title          | 25    | No brand, poor keyword structure   |
| Description    | 20    | Too short, no benefits, no SEO     |
| Images         | 40    | Below minimum (2/3 required)       |
| Attributes     | 50    | Partial — missing weight, battery  |
| Categorization | 60    | Correct category, missing tags     |
| Cross-Sell     | 0     | No related products configured     |

## Recommended Title
**Current:** "headphones bluetooth wireless"
**Optimized:** "ProSound Wireless Bluetooth 5.0 Headphones — Active Noise Cancelling, 40hr Battery, Black"

## Recommended Description
**Current:** "Good headphones. Wireless. Bluetooth 5.0. Black color."
**Optimized:**
"Experience crystal-clear audio with ProSound Wireless Headphones featuring
Bluetooth 5.0 for seamless connectivity. Active noise cancelling blocks
distractions while the 40-hour battery keeps your music going all day.

- Bluetooth 5.0 with 30ft range
- Active Noise Cancelling (ANC)
- 40-hour battery life
- Lightweight comfort design (250g)
- Foldable with carrying case included"

## Priority Actions
1. **[P0]** Rewrite title with brand and key features
2. **[P0]** Expand description with benefits and SEO keywords
3. **[P1]** Add minimum 1 more product image
4. **[P1]** Complete missing attributes (weight, battery life)
5. **[P2]** Add cross-sell products (case, cable, ear tips)
```

## Post-Conditions

- Audit report generated with actionable improvements
- Optimized copy provided (ready to use)
- Handed off to @ecom-chief for prioritization

## Error Handling

| Error                          | Resolution                                |
|--------------------------------|-------------------------------------------|
| No listing data provided       | Request product name + current title      |
| Only product name given        | Provide template-based recommendations    |
| Cannot determine category      | Suggest most likely category, flag for review |
