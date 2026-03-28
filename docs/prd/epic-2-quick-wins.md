# Epic 2: Quick Wins Completion

**Wave:** 1 | **Stories:** 2.1-2.4 (4 stories) | **Squads:** customer-success-squad ($39.99), ecommerce-ops-squad ($29.99)

---

## Epic Goal

Completar Wave 1 com `customer-success-squad` e `ecommerce-ops-squad`, reutilizando templates e padrões do Epic 1 para acelerar delivery. Ao final, 3 squads publicados cobrindo Sales, Customer Success e E-commerce — três categorias com gap total nos marketplaces analisados.

## Dependencies

- **Epic 1 (Stories 1.1):** Templates reutilizáveis em `squads/_templates/`
- **Epic 1 (Story 1.7):** Lições aprendidas do pipeline de publicação

---

## Story 2.1 — Customer Success Squad: Core Development

> As a **Customer Success Manager or VP of CS**,
> I want an **AI agent squad that monitors customer health, predicts churn and generates retention playbooks**,
> so that **I increase net revenue retention and reduce churn with proactive data-driven actions**.

### Acceptance Criteria

1. Diretório `squads/customer-success-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=csSuccess, entry_agent=cs-chief, pricing $39.99
3. config.yaml: product_type, health_score_model, churn_thresholds, language
4. cs-chief.md com comandos (*health-check, *churn-analysis, *retention-playbook, *qbr-report, *onboarding-plan, *help)
5. health-scorer.md: score 0-100 multidimensional (usage, adoption, support, NPS, engagement)
6. churn-predictor.md: risk levels, early warning signals, predicted timeline
7. retention-strategist.md: playbooks personalizados por risk level e segmento
8. qbr-builder.md: Quarterly Business Reviews com ROI, expansion, risk mitigation
9. Tasks: health-assessment, churn-risk-analysis, retention-playbook, qbr-generation
10. Workflow proactive-cs.md: health → churn → retention com checkpoints
11. Workflow qbr-prep.md: contexto → métricas → QBR completa
12. Guardrails: não fabricar métricas, disclaimer em previsões
13. data/cs-frameworks.md e data/retention-playbooks.md
14. checklists/cs-quality.md

---

## Story 2.2 — Customer Success Squad: Docs, Validation & Publication

> As a **potential marketplace buyer**,
> I want **professional bilingual docs and a validated published squad**,
> so that **I understand the value and can buy with confidence**.

### Acceptance Criteria

1. README.md bilíngue com Quick Start (health check < 5 min)
2. user-guide.md bilíngue com 3+ exemplos práticos
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $39.99
5. Publicado e verificado no marketplace
6. Templates de output para health-scorecard, churn-report, retention-playbook, qbr

---

## Story 2.3 — E-commerce Ops Squad: Core Development

> As an **e-commerce manager or marketplace operator**,
> I want an **AI agent squad that optimizes pricing, manages catalog, analyzes reviews and streamlines operations**,
> so that **I increase margins, improve customer experience and reduce manual operational work**.

### Acceptance Criteria

1. Diretório `squads/ecommerce-ops-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=ecomOps, entry_agent=ecom-chief, pricing $29.99
3. config.yaml: platform, currency, categories, pricing_strategy, language
4. ecom-chief.md com comandos (*price-optimize, *catalog-audit, *review-analysis, *competitor-watch, *ops-report, *help)
5. pricing-strategist.md: pricing dinâmico, price elasticity, margin optimization
6. catalog-optimizer.md: SEO descriptions, taxonomy, cross-sell, inventory
7. review-analyst.md: sentiment analysis, padrões de reclamação, response templates
8. competitor-tracker.md: price comparison, feature gap, market positioning
9. Tasks: price-optimization, catalog-audit, review-synthesis, competitive-analysis
10. Workflow full-ops-review.md: audit → pricing → reviews → competitors → report
11. Workflow quick-pricing.md: otimização rápida de 1 produto/categoria
12. Guardrails: não garantir vendas, warning se pricing < custo, não fabricar dados
13. data/ecommerce-frameworks.md e data/pricing-models.md
14. checklists/ecom-quality.md

---

## Story 2.4 — E-commerce Ops Squad: Docs, Validation & Publication

> As a **potential marketplace buyer**,
> I want **professional bilingual docs and a validated published squad**,
> so that **I understand the value and can use it immediately after purchase**.

### Acceptance Criteria

1. README.md bilíngue com Quick Start (pricing audit < 5 min)
2. user-guide.md bilíngue com 3+ exemplos práticos
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $29.99
5. Publicado e verificado no marketplace
6. Templates de output para pricing-report, catalog-audit, review-analysis, competitive-matrix
