# Epic 4: Premium Specialized

**Wave:** 3 | **Stories:** 4.1-4.4 (4 stories) | **Squads:** seo-growth-squad ($34.99), legal-diligence-squad ($99.99)

---

## Epic Goal

Entregar `seo-growth-squad` e `legal-diligence-squad`, os squads mais especializados do portfólio. O SEO squad captura mercado amplo de marketing digital. O Legal squad é o de maior WTP ($99.99) e diferenciação competitiva máxima. Ao final deste epic, o portfólio completo de 7 squads estará publicado.

## Dependencies

- **Epic 1 (Story 1.1):** Templates reutilizáveis
- **Epic 1-3:** Pipeline de publicação e lições aprendidas acumuladas
- **Architecture:** Guardrail Tier 1 (SEO) e Tier 3 (Legal) — `docs/architecture/agent-architecture.md`

---

## Story 4.1 — SEO Growth Squad: Core Development

> As an **SEO professional, content marketer or digital agency**,
> I want an **AI agent squad that audits technical SEO, defines content strategy, optimizes pages and monitors organic performance**,
> so that **I increase organic traffic, improve rankings and scale optimized content production**.

### Acceptance Criteria

1. Diretório `squads/seo-growth-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=seoGrowth, entry_agent=seo-chief, pricing $34.99
3. config.yaml: website_url, industry, target_market, content_language, competitors, focus_keywords
4. seo-chief.md com comandos (*site-audit, *keyword-strategy, *content-plan, *page-optimize, *competitor-seo, *performance-report, *help)
5. technical-auditor.md: crawlability, speed, mobile, structured data, Core Web Vitals
6. keyword-strategist.md: clusters por intent, topic maps, content gaps, long-tail
7. content-optimizer.md: title tags, meta, headings, internal linking, content briefs
8. performance-analyst.md: traffic trends, rankings, CTR, cannibalization, content decay
9. Tasks: site-audit, keyword-research, content-brief, page-optimization, seo-report
10. Workflow full-seo-strategy.md: audit → keywords → content-plan → optimization
11. Workflow quick-optimize.md: 1 página ou 1 content brief
12. Guardrails Tier 1: não garantir rankings, não black-hat, disclaimer de resultados
13. data/seo-frameworks.md, data/on-page-checklist.md, data/content-templates.md
14. checklists/seo-quality.md

---

## Story 4.2 — SEO Growth Squad: Docs, Validation & Publication

> As a **potential buyer (SEO professional, marketing manager, agency)**,
> I want **bilingual documentation showing how the squad accelerates SEO work**,
> so that **I understand the ROI and can use it immediately**.

### Acceptance Criteria

1. README.md bilíngue com Quick Start (audit < 5 min), SEO Disclaimer
2. user-guide.md bilíngue com 3+ exemplos (blog audit, SaaS keyword strategy, pillar page brief)
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $34.99
5. Publicado e verificado
6. Templates para site-audit, keyword-plan, content-brief, page-optimization, seo-dashboard

---

## Story 4.3 — Legal Diligence Squad: Core Development

> As a **lawyer, M&A analyst, or corporate development professional**,
> I want an **AI agent squad that accelerates due diligence, analyzes complex contracts, assesses IP risks and supports M&A processes**,
> so that **I reduce analysis time, uncover hidden risks and produce high-quality diligence reports**.

### Acceptance Criteria

1. Diretório `squads/legal-diligence-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=legalDiligence, entry_agent=legal-chief, pricing $99.99
3. config.yaml: jurisdiction, practice_area, deal_type, document_language, analysis_depth
4. legal-chief.md com comandos (*due-diligence, *contract-analysis, *ip-review, *risk-assessment, *deal-summary, *checklist-generate, *help)
5. due-diligence-analyst.md: data room review, categorização, red flags, DD report
6. contract-reviewer.md: clause-by-clause risk analysis, negotiation points
7. ip-analyst.md: patent/trademark/copyright assessment, open source compliance, freedom-to-operate
8. risk-assessor.md: unified risk register, deal-breaker identification, go/no-go framework
9. Tasks: due-diligence-review, contract-deep-analysis, ip-portfolio-review, risk-consolidation, dd-checklist-generator
10. Workflow full-due-diligence.md: checklist → document-review → contract → IP → risk → summary
11. Workflow quick-contract-review.md: análise de 1 contrato
12. GUARDRAILS TIER 3 (MAIS RIGOROSOS): disclaimer proeminente "não constitui parecer jurídico", não emitir opinião sobre legalidade, não gerar docs para assinatura, recusar litígio ativo
13. data/dd-frameworks.md, data/contract-patterns.md, data/ip-reference.md, data/risk-matrices.md
14. checklists/legal-quality.md

---

## Story 4.4 — Legal Diligence Squad: Docs, Validation & Publication

> As a **potential buyer (lawyer, M&A analyst, corporate dev)**,
> I want **professional bilingual docs with due diligence examples**,
> so that **I understand how the squad accelerates my work and trust the analysis quality**.

### Acceptance Criteria

1. README.md bilíngue com Legal Disclaimer NO TOPO, Quick Start (NDA review < 10 min)
2. user-guide.md bilíngue com 3+ exemplos (DD de startup SaaS, NDA review, IP assessment)
3. Disclaimer em README (topo), user-guide (topo), legal-chief greeting, CADA output de task
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $99.99 (highest do portfólio)
6. Publicado e verificado — último squad do portfólio
7. Templates para dd-report, contract-analysis, ip-assessment, risk-register, deal-summary
8. Portfolio completion report em docs/research/portfolio-completion-report.md
