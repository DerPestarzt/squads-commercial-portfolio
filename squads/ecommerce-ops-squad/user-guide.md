# E-commerce Ops Squad — User Guide / Guia do Usuario

---

## Table of Contents / Indice

1. [Getting Started / Inicio](#1-getting-started)
2. [Workflows / Fluxos de Trabalho](#2-workflows)
3. [Agent Deep Dives / Agentes em Detalhe](#3-agent-deep-dives)
4. [Best Practices / Melhores Praticas](#4-best-practices)
5. [FAQ / Perguntas Frequentes](#5-faq)
6. [Troubleshooting / Solucao de Problemas](#6-troubleshooting)

---

## 1. Getting Started

### EN

#### Prerequisites
- Access to the Synkra AIOX platform
- Product data (names, costs, prices)
- Basic understanding of e-commerce terminology

#### First Steps

1. **Activate the squad** using the slash prefix:
   ```
   /ecomOps
   ```

2. **Meet Maxwell**, your E-commerce Operations Chief. He will greet you and
   offer commands.

3. **Run your first pricing optimization:**
   ```
   *price-optimize
   ```
   Provide your product name, cost (COGS), and current price. Add competitor
   prices if you know them for the best recommendations.

4. **Review the report** and decide on next steps. Maxwell will suggest
   follow-up analyses based on findings.

#### Input Tips
- **Always include COGS** for pricing tasks — it is required for margin analysis.
- **Competitor data supercharges results.** Even approximate competitor prices
  significantly improve recommendations.
- **Batch mode available.** Provide multiple products in YAML or list format for
  bulk analysis.
- **Free text works.** Describe your situation naturally and the agents will
  extract what they need.

### PT-BR

#### Pre-requisitos
- Acesso a plataforma Synkra AIOX
- Dados de produtos (nomes, custos, precos)
- Conhecimento basico de terminologia de e-commerce

#### Primeiros Passos

1. **Ative o squad** usando o prefixo de slash:
   ```
   /ecomOps
   ```

2. **Conheca Maxwell**, seu E-commerce Operations Chief.

3. **Execute sua primeira otimizacao de preco:**
   ```
   *price-optimize
   ```
   Forneca nome do produto, custo (COGS) e preco atual.

4. **Revise o relatorio** e decida os proximos passos.

---

## 2. Workflows

### Workflow 1: Full Ops Review (< 15 min)

**EN:**

The comprehensive workflow that covers all aspects of e-commerce operations in
a single session. Best for monthly or quarterly health checks.

**Example Session:**

```
User: /ecomOps *ops-report

Maxwell: Welcome! Let's run a full operations review. Please provide your
product catalog data to start with the catalog audit.

User: Here are my top 3 products:
      1. Wireless Headphones Pro - Cost $28.50, Price $59.99
         Title: "headphones bluetooth wireless"
         2 images, 85 reviews (4.2 avg)
      2. Phone Case Ultra - Cost $3.50, Price $24.99
         Title: "phone case iphone"
         4 images, 230 reviews (4.5 avg)
      3. USB-C Cable 6ft - Cost $2.50, Price $12.99
         Title: "usb cable type c"
         1 image, 45 reviews (3.8 avg)

      Competitors: Amazon Basics, Anker, Spigen

Cleo: ## Phase 1: Catalog Audit
      Average Quality Score: 38/100

      | Product            | Score | Top Issue              |
      |--------------------|-------|------------------------|
      | Headphones Pro     | 30    | Poor title, min images |
      | Phone Case Ultra   | 52    | Weak title             |
      | USB-C Cable        | 32    | 1 image, generic title |

      [Optimized titles and descriptions provided...]

      Proceeding to pricing analysis. Continue?

User: Yes

Petra: ## Phase 2: Pricing Analysis
      | Product          | Current | Recommended | Margin Change |
      |------------------|---------|-------------|---------------|
      | Headphones Pro   | $59.99  | $64.99      | +3.7 pp       |
      | Phone Case Ultra | $24.99  | $22.99      | -2.1 pp       |
      | USB-C Cable      | $12.99  | $9.99       | -15.4 pp      |

      Net revenue impact: +$180/month projected

      [Full pricing reports with rationale...]
      ...

Maxwell: ## Operations Report (Consolidated)
      Top 3 Actions:
      1. Rewrite all product titles (SEO impact: high)
      2. Increase Headphones price to $64.99 (+$1,250/mo)
      3. Decrease USB-C price to $9.99 (competitive alignment)
```

**PT-BR:**

O workflow completo que cobre todos os aspectos de operacoes de e-commerce
em uma unica sessao. Ideal para revisoes mensais ou trimestrais.

**Fluxo:**
```
catalog-audit → price-optimize → review-analysis → competitor-watch → report
```

---

### Workflow 2: Quick Pricing (< 5 min)

**EN:**

Fast pricing analysis for a single product. Ideal when you need a quick pricing
decision for a new product launch or price adjustment.

**Example Session:**

```
User: /ecomOps *price-optimize

Maxwell: What product would you like to optimize pricing for?

User: New product launch: Organic Bamboo Cutting Board Set
      COGS: $12.50
      Thinking about pricing at $34.99
      Similar products: $29.99 to $44.99 on Amazon

Petra: ## Quick Pricing: Organic Bamboo Cutting Board Set

      Current Analysis:
      - Cost: $12.50 | Proposed: $34.99 | Margin: 64.3%
      - Market: $29.99 - $44.99 (avg ~$37.49)
      - Your position: Below Market (Index: 93)

      Recommendations:
      | Option       | Price   | Margin | Position     |
      |-------------|---------|--------|--------------|
      | Conservative| $32.99  | 62.1%  | Value        |
      | Recommended | $36.99  | 66.2%  | At Market    |
      | Aggressive  | $39.99  | 68.8%  | Above Market |

      Your proposed $34.99 is viable but leaves $2/unit on the table.
      Recommend $36.99 — still competitive, captures market center.
```

**PT-BR:**

Analise rapida de preco para um unico produto. Ideal quando voce precisa de
uma decisao rapida para lancamento ou ajuste de preco.

---

## 3. Agent Deep Dives

### Maxwell (Ecom Chief) — The Orchestrator

**When to use:** Always start with Maxwell. He routes your requests and
manages multi-phase workflows.

**Strengths:**
- Cross-domain strategic thinking (pricing + catalog + reviews + competition)
- Workflow orchestration
- Consolidated reporting with revenue impact
- Prioritization across all operations areas

**Best for:** Full operations reviews, multi-product analysis, strategic planning.

---

### Petra (Pricing Strategist) — The Margin Optimizer

**When to use:** When you need to set, adjust, or validate product prices.

**Strengths:**
- Cost-plus, competitive, and value-based pricing methodologies
- Margin analysis with floor/target/ceiling calculation
- Psychological pricing tactics
- Revenue impact projections with elasticity estimates

**Best for:** New product pricing, price adjustments, promotional planning.

**Tips:**
- Always provide COGS — it is the foundation of every pricing recommendation
- Include competitor prices for competitive positioning
- Specify your strategy (competitive/premium/value) for targeted recommendations
- Provide sales volume for more accurate revenue projections

---

### Cleo (Catalog Optimizer) — The SEO Specialist

**When to use:** When you need to improve product listings for search ranking
and conversion.

**Strengths:**
- SEO title and description optimization with ready-to-use rewrites
- Image audit against best practice standards
- Taxonomy and categorization review
- Cross-sell/upsell mapping

**Best for:** New product launches, SEO improvement sprints, catalog quality audits.

**Tips:**
- Provide the current title and description for before/after comparison
- Include target keywords if you have them
- Share competitor listings for benchmark comparison
- Prioritize products by sales volume for maximum impact

---

### Riva (Review Analyst) — The Voice of the Customer

**When to use:** When you need to understand what customers are saying and act on it.

**Strengths:**
- Multi-dimensional sentiment analysis
- Complaint pattern detection with severity ranking
- Ready-to-use response templates (HEART method)
- Product insights from customer voice

**Best for:** Monthly review analysis, product improvement, customer service improvement.

**Tips:**
- Provide at least 10 reviews for meaningful patterns (50+ is ideal)
- Include star ratings alongside text for richer analysis
- Include review dates for trend analysis
- Ask for competitor review comparison when available

---

### Hawk (Competitor Tracker) — The Market Intelligence Analyst

**When to use:** When you need to understand your competitive position and
respond strategically.

**Strengths:**
- Competitive price matrix with index calculations
- Feature gap analysis across all tracked competitors
- SWOT analysis per competitor
- Strategic response recommendations

**Best for:** Competitive intelligence, market entry, price war response.

**Tips:**
- Provide at least 2-3 competitors for meaningful analysis
- Include features alongside prices for comprehensive comparison
- Specify your strategic goal (win on price? differentiate on features?)
- Share customer feedback about competitors for deeper insights

---

## 4. Best Practices

### EN

1. **Start with catalog audit.** Clean listings convert better at every price
   point. Audit first, then optimize pricing.

2. **Always know your margins.** Never set prices without understanding COGS.
   Petra cannot help without cost data.

3. **Use reviews as a product improvement tool.** Riva surfaces insights that
   product teams miss in quantitative data.

4. **Track competitors regularly.** Run `*competitor-watch` monthly to catch
   pricing shifts before they impact your sales.

5. **Run the full ops review quarterly.** The comprehensive workflow gives you
   a holistic view that individual analyses miss.

6. **Batch similar products.** Analyze products in the same category together
   for consistent pricing and positioning.

7. **Act on quick wins first.** Every audit produces a priority list — start
   with P0 items for fastest impact.

### PT-BR

1. **Comece com auditoria de catalogo.** Listings limpos convertem melhor em
   qualquer faixa de preco.

2. **Sempre conheca suas margens.** Nunca defina precos sem entender o COGS.

3. **Use reviews como ferramenta de melhoria.** Riva revela insights que
   times de produto perdem nos dados quantitativos.

4. **Monitore concorrentes regularmente.** Execute `*competitor-watch`
   mensalmente.

5. **Execute a revisao completa trimestralmente.** O workflow completo da
   uma visao holistica.

6. **Agrupe produtos similares.** Analise produtos da mesma categoria juntos.

7. **Atue nos quick wins primeiro.** Comece com itens P0 para impacto mais rapido.

---

## 5. FAQ

### EN

**Q: Which e-commerce platforms are supported?**
A: The squad is platform-agnostic. Default is Shopify, but recommendations
apply to any e-commerce platform. Adjust `platform` in config.yaml.

**Q: How accurate are revenue projections?**
A: Projections use price elasticity estimates by category. They are directional
indicators, not guarantees. Actual results depend on market conditions.

**Q: Can I audit my entire catalog at once?**
A: Yes. Provide your catalog export and the squad will audit products in batch.
For large catalogs (100+ products), focus on top sellers first.

**Q: How does the squad handle MAP (Minimum Advertised Price)?**
A: Specify MAP constraints in your input. Petra will never recommend a price
below MAP. Include MAP as a constraint parameter.

**Q: Can I track more than 10 competitors?**
A: Yes. Adjust `competitors.max_tracked` in config.yaml. Note that analysis
quality is best with 3-5 focused competitors.

**Q: Does the squad connect to my store directly?**
A: No. The squad analyzes data you provide. Export your catalog, reviews, or
competitor data and provide it as input.

### PT-BR

**P: Quais plataformas de e-commerce sao suportadas?**
R: O squad e agniostico de plataforma. Padrao e Shopify, mas as recomendacoes
se aplicam a qualquer plataforma.

**P: Quao precisas sao as projecoes de receita?**
R: Projecoes usam estimativas de elasticidade por categoria. Sao indicadores
direcionais, nao garantias.

**P: Posso auditar todo o catalogo de uma vez?**
R: Sim. Forneca a exportacao do catalogo e o squad auditara em lote.

**P: Como o squad lida com preco minimo anunciado (MAP)?**
R: Especifique restricoes de MAP no input. Petra nunca recomendara abaixo do MAP.

---

## 6. Troubleshooting

### Common Issues / Problemas Comuns

**Issue:** Pricing recommendation shows margin below minimum
**Solution / Solucao:** Check that COGS includes all costs (shipping,
fulfillment, overhead). Update cost data and re-run.

**Issue:** Catalog audit scores seem low for all products
**Solution / Solucao:** Review the scoring criteria in the agent documentation.
Most common issues are title length, description brevity, and insufficient
images. Focus on quick wins first.

**Issue:** Review analysis shows low confidence
**Solution / Solucao:** Provide more reviews. The minimum for pattern detection
is 5 reviews per product, but 50+ is recommended for reliable patterns.

**Issue:** Competitive analysis seems incomplete
**Solution / Solucao:** Provide more data points per competitor (prices,
features, ratings). The more data, the richer the analysis.

**Issue:** Full ops review takes too long
**Solution / Solucao:** Focus on fewer products per run (3-5 recommended for
comprehensive analysis). Use batch mode for individual phases when needed.

### Getting Help / Obtendo Ajuda

- Run `*help` for a list of all available commands
- Check `data/ecommerce-frameworks.md` for methodology details
- Check `data/pricing-models.md` for pricing strategy reference
- Review `config.yaml` for customizable settings

---

*Synkra AIOX | E-commerce Ops Squad User Guide v1.0.0*
