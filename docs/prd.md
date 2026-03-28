# Squads.sh Commercial Portfolio — Product Requirements Document (PRD)

**Version:** 0.1 (Draft)
**Author:** Morgan (PM Agent)
**Date:** 2026-03-28
**Status:** Draft — Pending Checklist Validation

---

## Goals and Background Context

### Goals

- Construir um portfólio de 7 squads comerciais para o marketplace squads.sh que ocupem categorias vazias de alto valor (Sales, Compliance, Customer Success, Finance, E-commerce, SEO, Legal)
- Gerar receita recorrente via vendas de squads pagos ($29.99-$99.99) com revenue split 80/20
- Estabelecer presença dominante nas categorias com maior willingness-to-pay antes da concorrência (first-mover advantage)
- Ganhar visibilidade e XP no marketplace com squads gratuitos estratégicos que sirvam como funnel para squads pagos
- Entregar squads bilíngues (PT-BR + EN) compatíveis com Claude Code, Gemini CLI e Codex CLI para maximizar TAM
- Atingir score >= 80 na validação `squads check` e status SAFE em todos os squads publicados

### Background Context

O mercado de agentes IA está em expansão acelerada, com "agentic AI" como narrativa dominante no enterprise em 2025-2026. Apesar disso, não existe nenhum marketplace dominante para squads/equipes de agentes pré-construídos. O squads.sh se posiciona como o "npm para equipes de agentes IA" com monetização via Stripe e gamificação. A análise do concorrente ExpxAgents (50 squads, ~213 downloads, 100% gratuitos) revela um mercado extremamente early-stage com saturação em Development (40%) e Marketing (30%), mas com categorias de alto valor completamente vazias — HR e Finance têm 0 squads apesar de existirem como categorias. O próprio squads.sh tem ~20 squads focados em DevOps, Dados e Branding, com gaps idênticos nas mesmas categorias premium. A oportunidade é clara: ocupar categorias como Compliance (WTP $2K-20K/mo), Legal (WTP $5K-50K/mo), Sales (WTP $200-2K/user/mo) e Finance (WTP $1K-10K/mo) com squads de qualidade AIOX.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2026-03-28 | 0.1 | Draft inicial baseado em pesquisa de mercado | Morgan (PM) |

---

## Requirements

### Functional Requirements

- **FR1:** O sistema deve produzir squads no formato AIOS Squad com estrutura completa (squad.yaml, config.yaml, agents/, tasks/, workflows/, templates/, checklists/, data/, README.md, user-guide.md)
- **FR2:** Cada squad deve conter agentes especializados com system prompts de alta qualidade, incluindo guardrails de segurança, limites de escopo e instruções de fallback
- **FR3:** Cada squad deve definir tarefas com contratos formais de entrada/saída (inputs tipados, outputs esperados, pré/pós-condições)
- **FR4:** Cada squad deve incluir workflows de orquestração que coordenem agentes em sequência lógica com checkpoints e indicadores de sucesso
- **FR5:** Toda documentação (README.md e user-guide.md) deve ser bilíngue (PT-BR e EN) com seções claramente separadas ou arquivos dedicados por idioma
- **FR6:** O squad.yaml deve passar na validação `squads check` com score >= 80 e status SAFE ou WARNING (nunca CRITICAL)
- **FR7:** Cada squad deve ser compatível com Claude Code (suporte completo), Gemini CLI e Codex CLI, usando apenas features de prompt que funcionem cross-platform
- **FR8:** O portfólio deve incluir squads em 3 waves de entrega: Wave 1 (quick wins — Sales, Customer Success, E-commerce), Wave 2 (high value — Compliance, Finance), Wave 3 (premium — SEO, Legal)
- **FR9:** Cada squad deve incluir checklists de validação que o usuário possa executar para verificar a qualidade dos outputs dos agentes
- **FR10:** Squads pagos devem ter estrutura compatível com server-gated distribution (código protegido, sem dependências externas não autorizadas)
- **FR11:** Cada squad deve incluir pelo menos 1 workflow end-to-end demonstrável que o comprador possa executar imediatamente após instalação
- **FR12:** Squads devem incluir seção de data/ com base de conhecimento relevante ao domínio (frameworks, melhores práticas, referências regulatórias quando aplicável)
- **FR13:** O projeto deve produzir um relatório de análise de mercado com recomendações priorizadas (já entregue)
- **FR14:** O projeto deve produzir um roadmap de desenvolvimento com sprints definidos e backlog completo com épicos e stories
- **FR15:** Cada squad deve definir estratégia de pricing documentada (FREE para tração ou PAID com justificativa de valor)

### Non-Functional Requirements

- **NFR1:** Squads devem manter tamanho total <= 500KB para distribuição rápida via marketplace (excluindo data/ que pode ser maior)
- **NFR2:** Prompts de agentes devem ser otimizados para consumo de tokens — máximo ~4,000 tokens por agent prompt para manter custo operacional baixo
- **NFR3:** Tempo de execução do workflow principal de cada squad deve completar em < 15 minutos para tasks típicas
- **NFR4:** Documentação deve ser compreensível por um usuário técnico intermediário sem necessidade de suporte adicional
- **NFR5:** Squads não devem conter informação sensível, PII, ou dados proprietários de terceiros na base de conhecimento
- **NFR6:** Todos os squads devem seguir padrão de qualidade AIOX: agentes com guardrails, tarefas com checklists, workflows com KPIs mensuráveis
- **NFR7:** Squads devem ser versionados semanticamente (semver) e preparados para updates iterativos pós-publicação
- **NFR8:** Nenhum squad deve depender de APIs externas pagas ou serviços proprietários para funcionar — devem operar 100% via LLM do usuário
- **NFR9:** Estrutura de arquivos deve seguir convenção kebab-case para nomes de diretórios e arquivos
- **NFR10:** Squads devem incluir tratamento graceful para edge cases — instruções claras ao usuário quando inputs são insuficientes ou inválidos

---

## Technical Assumptions

### Repository Structure: Monorepo

Todos os squads desenvolvidos dentro do monorepo existente em `squads/`, seguindo padrão do `squad-creator-pro`.

### Service Architecture

Não aplicável. Squads são pacotes declarativos (YAML + Markdown), não serviços. Cada squad é autocontido e executado pelo runtime do CLI host.

### Testing Requirements

- Validação estrutural: `squads check` (score >= 80, status SAFE)
- Teste funcional manual: executar workflow principal em Claude Code
- Teste de compatibilidade: verificar squad.yaml parseable por Gemini CLI e Codex CLI
- Review de qualidade: checklist AIOX antes de publicação

### Additional Technical Assumptions

- Padrão de referência: `squad-creator-pro` (v3.1.0, score 9.5) como gold standard
- Formato de agentes: Markdown com YAML frontmatter (padrão AIOS)
- slashPrefix único por squad para evitar conflitos
- Todos iniciam em v1.0.0 com semver
- Prompts de agentes em inglês, documentação bilíngue PT-BR/EN
- Sem dependências externas — operam 100% via LLM
- entry_agent obrigatório como ponto de entrada
- Tamanho alvo: < 200KB por squad (sem data/), < 500KB total

---

## Epic List

| Epic | Título | Goal | Squads | Wave |
|------|--------|------|--------|------|
| 1 | Foundation & First-to-Market | Estabelecer padrões e publicar primeiro squad (sales-pipeline) | 1 | Wave 1 |
| 2 | Quick Wins Completion | Completar Wave 1 com customer-success e ecommerce-ops | 2 | Wave 1 |
| 3 | High-Value Domains | Squads de compliance e finance com knowledge base profunda | 2 | Wave 2 |
| 4 | Premium Specialized | Squads premium de SEO e legal diligence | 2 | Wave 3 |

---

## Epic 1: Foundation & First-to-Market

**Goal:** Estabelecer o Squad Development Kit (templates reutilizáveis, checklists, padrões de qualidade) e entregar o primeiro squad publicável — sales-pipeline-squad — validando o pipeline completo de desenvolvimento, validação e publicação no marketplace squads.sh.

### Story 1.1 — Squad Development Kit (Foundation)

> As a **squad developer**,
> I want **reusable templates, checklists and conventions for squad creation**,
> so that **all squads follow the same quality standard and I can develop them faster**.

**Acceptance Criteria:**

1. Template de squad.yaml base em `squads/_templates/squad-yaml-tmpl.yaml` com campos obrigatórios pré-preenchidos
2. Template de agent em `squads/_templates/agent-tmpl.md` com estrutura padrão (YAML frontmatter + Role, Core Principles, Commands, Guardrails, Interaction Style)
3. Template de task em `squads/_templates/task-tmpl.md` com contrato de I/O (inputs, outputs, pré/pós-condições, error handling)
4. Template de workflow em `squads/_templates/workflow-tmpl.md` com orquestração (sequence, agents, checkpoints, success criteria)
5. Checklist de qualidade em `squads/_templates/squad-quality-checklist.md` para publicação
6. Template de README.md bilíngue em `squads/_templates/readme-tmpl.md`
7. Template de user-guide.md bilíngue em `squads/_templates/user-guide-tmpl.md`
8. Documento de convenções em `squads/_templates/CONVENTIONS.md` (naming, estrutura, slashPrefix, versionamento, idiomas)
9. Templates validáveis seguindo padrão do squad-creator-pro

### Story 1.2 — Sales Pipeline Squad: Core Structure & Entry Agent

> As a **sales professional or RevOps manager**,
> I want an **AI agent squad that orchestrates my sales pipeline (prospecting → qualification → follow-up → CRM)**,
> so that **I increase conversion and reduce manual time on repetitive sales tasks**.

**Acceptance Criteria:**

1. Diretório `squads/sales-pipeline-squad/` com estrutura completa AIOS
2. squad.yaml com: name=sales-pipeline-squad, version=1.0.0, slashPrefix=salesPipeline, entry_agent=sales-chief
3. config.yaml com configurações customizáveis: industry, target_market, pipeline_stages, language, output_format
4. Agente sales-chief.md como orquestrador com comandos (*prospect, *qualify, *followup, *pipeline-report, *help)
5. Guardrails: não gerar dados falsos, não enviar comunicações sem aprovação, não acessar APIs externas
6. Greeting com status do pipeline e comandos disponíveis

### Story 1.3 — Sales Pipeline Squad: Specialist Agents

> As a **sales-pipeline-squad user**,
> I want **specialist agents for each pipeline phase**,
> so that **each stage has dedicated expertise and high-quality outputs**.

**Acceptance Criteria:**

1. prospector.md: pesquisa de mercado, perfis ICP, outputs estruturados (empresa, contato, cargo, fit score)
2. qualifier.md: qualificação BANT/MEDDIC, score 1-10, recomendação (pursue/nurture/disqualify)
3. follow-up-writer.md: emails personalizados por estágio, tom configurável
4. pipeline-analyst.md: relatórios de funil, conversion rates, bottleneck analysis, forecast
5. Guardrails em todos: não inventar dados reais, disclaimers
6. Todos seguem template da Story 1.1
7. Max ~3,500 tokens por agent prompt

### Story 1.4 — Sales Pipeline Squad: Tasks & Workflows

> As a **sales-pipeline-squad user**,
> I want **tasks with clear contracts and orchestration workflows**,
> so that **I can run end-to-end sales flows with predictable results**.

**Acceptance Criteria:**

1. prospect-research.md com contrato I/O formal
2. qualify-lead.md com framework configurável
3. write-followup.md com templates por estágio
4. pipeline-report.md com métricas e ASCII funnel
5. Workflow full-pipeline.md: prospect → qualify → follow-up → report com checkpoints
6. Workflow quick-outreach.md: versão simplificada em sessão única
7. Tasks seguem template da Story 1.1
8. Error handling para inputs insuficientes

### Story 1.5 — Sales Pipeline Squad: Knowledge Base & Quality Assets

> As a **sales-pipeline-squad user**,
> I want **a knowledge base with proven sales frameworks and quality checklists**,
> so that **agents apply proven methodologies and I can validate output quality**.

**Acceptance Criteria:**

1. data/sales-frameworks.md com BANT, MEDDIC, SPIN Selling
2. data/email-templates.md com 5+ templates cold outreach por vertical, 3+ follow-up
3. data/icp-templates.md com templates ICP por vertical, buyer personas
4. templates/prospect-report-tmpl.md e templates/pipeline-report-tmpl.md
5. checklists/outreach-quality.md e checklists/qualification-quality.md

### Story 1.6 — Sales Pipeline Squad: Bilingual Documentation

> As a **potential marketplace buyer**,
> I want **professional bilingual documentation**,
> so that **I quickly understand what I'm buying and can use it immediately**.

**Acceptance Criteria:**

1. README.md bilíngue: Overview, Features, Installation, Quick Start (< 5 min), Agents, Commands, Config, Pricing
2. Quick Start com exemplo end-to-end executável
3. Features lista cada agente com emoji
4. Configuration documenta todos campos de config.yaml
5. user-guide.md bilíngue: Getting Started, Workflows, Agent Deep Dives, Best Practices, FAQ, Troubleshooting
6. 3+ exemplos práticos com inputs e outputs
7. Seguem templates da Story 1.1
8. Linguagem profissional orientada a benefícios

### Story 1.7 — Sales Pipeline Squad: Validation & Publication

> As a **marketplace publisher**,
> I want to **validate, price and publish the sales-pipeline-squad**,
> so that **the first squad is available for purchase and we start generating revenue**.

**Acceptance Criteria:**

1. `squads check` score >= 80, status SAFE/WARNING
2. WARNINGs documentados com justificativa
3. Pricing: PAID $49.99, documentado
4. squad.yaml atualizado com metadata final
5. Squad publicado no marketplace
6. Verificação pós-publicação (listagem, detalhes, compra funciona)
7. Lições aprendidas em docs/research/lessons-learned-wave1.md

---

## Epic 2: Quick Wins Completion

**Goal:** Completar Wave 1 com customer-success-squad e ecommerce-ops-squad, reutilizando templates do Epic 1. Ao final, 3 squads publicados cobrindo Sales, CS e E-commerce.

### Story 2.1 — Customer Success Squad: Core Development

> As a **Customer Success Manager or VP of CS**,
> I want an **AI agent squad that monitors customer health, predicts churn and generates retention playbooks**,
> so that **I increase net revenue retention and reduce churn with proactive data-driven actions**.

**Acceptance Criteria:**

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

### Story 2.2 — Customer Success Squad: Docs, Validation & Publication

> As a **potential marketplace buyer**,
> I want **professional bilingual docs and a validated published squad**,
> so that **I understand the value and can buy with confidence**.

**Acceptance Criteria:**

1. README.md bilíngue com Quick Start (health check < 5 min)
2. user-guide.md bilíngue com 3+ exemplos práticos
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $39.99
5. Publicado e verificado no marketplace
6. Templates de output para health-scorecard, churn-report, retention-playbook, qbr

### Story 2.3 — E-commerce Ops Squad: Core Development

> As an **e-commerce manager or marketplace operator**,
> I want an **AI agent squad that optimizes pricing, manages catalog, analyzes reviews and streamlines operations**,
> so that **I increase margins, improve customer experience and reduce manual operational work**.

**Acceptance Criteria:**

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

### Story 2.4 — E-commerce Ops Squad: Docs, Validation & Publication

> As a **potential marketplace buyer**,
> I want **professional bilingual docs and a validated published squad**,
> so that **I understand the value and can use it immediately after purchase**.

**Acceptance Criteria:**

1. README.md bilíngue com Quick Start (pricing audit < 5 min)
2. user-guide.md bilíngue com 3+ exemplos práticos
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $29.99
5. Publicado e verificado no marketplace
6. Templates de output para pricing-report, catalog-audit, review-analysis, competitive-matrix

---

## Epic 3: High-Value Domains

**Goal:** Desenvolver compliance-guardian-squad (LGPD/GDPR/SOX) e finance-autopilot-squad (conciliação, forecast, relatórios). Base de conhecimento mais profunda, guardrails mais rigorosos. Maior pricing do portfólio ($79.99 e $59.99).

### Story 3.1 — Compliance Guardian Squad: Core Development

> As a **DPO, GRC professional or compliance officer**,
> I want an **AI agent squad that audits regulatory compliance, identifies gaps and generates mandatory documentation**,
> so that **I maintain compliance, reduce fine risk and automate regulatory report production**.

**Acceptance Criteria:**

1. Diretório `squads/compliance-guardian-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=complianceGuard, entry_agent=compliance-chief, pricing $79.99
3. config.yaml: regulations array (LGPD/GDPR/SOX/HIPAA/PCI-DSS), organization_type, industry, jurisdiction
4. compliance-chief.md com comandos (*audit, *gap-analysis, *generate-dpia, *policy-draft, *incident-response, *training-plan, *help)
5. privacy-auditor.md: auditoria de privacidade, fluxos de dados, bases legais, risk matrix
6. regulation-analyst.md: análise comparativa, obrigações por artigo, compliance matrix
7. policy-writer.md: políticas de privacidade, DPIA, ROPA, planos de resposta a incidentes
8. compliance-trainer.md: materiais de treinamento, quizzes, calendário
9. Tasks: compliance-audit, gap-analysis, generate-dpia, policy-generation, incident-response-plan
10. Workflow full-compliance-audit.md com checkpoints entre fases
11. Workflow quick-dpia.md para DPIA de projeto específico
12. GUARDRAILS CRÍTICOS: disclaimer "não substitui consultoria jurídica", não gerar pareceres, citar artigos, recomendar DPO/advogado, não solicitar PII
13. data/lgpd-reference.md, data/gdpr-reference.md, data/compliance-templates.md
14. checklists/compliance-quality.md

### Story 3.2 — Compliance Guardian Squad: Docs, Validation & Publication

> As a **potential buyer (DPO, GRC professional, CTO)**,
> I want **professional bilingual docs with practical compliance examples**,
> so that **I understand how the squad helps maintain compliance and can justify the purchase**.

**Acceptance Criteria:**

1. README.md bilíngue com Legal Disclaimer proeminente, Quick Start (gap analysis < 10 min)
2. user-guide.md bilíngue com 3+ exemplos (LGPD startup, DPIA para RH, GDPR e-commerce)
3. Disclaimer em README, user-guide E greeting do compliance-chief
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $79.99
6. Publicado e verificado
7. Templates para audit-report, gap-analysis, dpia, privacy-policy, incident-response-plan

### Story 3.3 — Finance Autopilot Squad: Core Development

> As a **controller, financial analyst or CFO**,
> I want an **AI agent squad that automates reconciliation, generates forecasts, produces financial reports and detects anomalies**,
> so that **I accelerate month-end close, improve forecast accuracy and reduce manual work**.

**Acceptance Criteria:**

1. Diretório `squads/finance-autopilot-squad/` com estrutura AIOS
2. squad.yaml: slashPrefix=finAutopilot, entry_agent=finance-chief, pricing $59.99
3. config.yaml: currency, fiscal_year_start, reporting_standard (IFRS/GAAP/BR-GAAP), company_size, modules_enabled
4. finance-chief.md com comandos (*reconcile, *forecast, *financial-report, *anomaly-scan, *budget-analysis, *cash-flow, *help)
5. reconciler.md: conciliação, discrepâncias, exception list, suggested adjustments
6. forecaster.md: projeção com cenários (optimistic/base/pessimistic), confidence intervals
7. report-builder.md: DRE, Balanço, Cash Flow, Budget vs Actual por norma contábil
8. anomaly-detector.md: anomalias, duplicatas, gaps em sequência, severity classification
9. Tasks: reconciliation, financial-forecast, generate-report, anomaly-detection, budget-analysis
10. Workflow month-end-close.md: reconciliation → anomaly → report → variance
11. Workflow quick-forecast.md: forecast rápido de 1 métrica
12. GUARDRAILS: disclaimer "não substitui auditoria contábil", confidence intervals obrigatórios, não aconselhamento tributário
13. data/finance-frameworks.md, data/reporting-standards.md, data/kpi-library.md
14. checklists/finance-quality.md

### Story 3.4 — Finance Autopilot Squad: Docs, Validation & Publication

> As a **potential buyer (CFO, controller, financial analyst)**,
> I want **professional bilingual docs with practical financial examples**,
> so that **I understand how the squad accelerates my work and can justify the purchase**.

**Acceptance Criteria:**

1. README.md bilíngue com Financial Disclaimer, Quick Start (forecast < 5 min)
2. user-guide.md bilíngue com 3+ exemplos numéricos (reconciliação, forecast, DRE)
3. Disclaimer em README, user-guide E greeting do finance-chief
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $59.99
6. Publicado e verificado
7. Templates para reconciliation-report, forecast, income-statement, balance-sheet, cash-flow, anomaly-report

---

## Epic 4: Premium Specialized

**Goal:** Entregar seo-growth-squad e legal-diligence-squad. SEO captura mercado amplo, Legal é o de maior WTP ($99.99). Ao final, portfólio completo de 7 squads publicado.

### Story 4.1 — SEO Growth Squad: Core Development

> As an **SEO professional, content marketer or digital agency**,
> I want an **AI agent squad that audits technical SEO, defines content strategy, optimizes pages and monitors organic performance**,
> so that **I increase organic traffic, improve rankings and scale optimized content production**.

**Acceptance Criteria:**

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
12. Guardrails: não garantir rankings, não black-hat, disclaimer de resultados
13. data/seo-frameworks.md, data/on-page-checklist.md, data/content-templates.md
14. checklists/seo-quality.md

### Story 4.2 — SEO Growth Squad: Docs, Validation & Publication

> As a **potential buyer (SEO professional, marketing manager, agency)**,
> I want **bilingual documentation showing how the squad accelerates SEO work**,
> so that **I understand the ROI and can use it immediately**.

**Acceptance Criteria:**

1. README.md bilíngue com Quick Start (audit < 5 min), SEO Disclaimer
2. user-guide.md bilíngue com 3+ exemplos (blog audit, SaaS keyword strategy, pillar page brief)
3. `squads check` score >= 80, status SAFE/WARNING
4. Pricing: PAID $34.99
5. Publicado e verificado
6. Templates para site-audit, keyword-plan, content-brief, page-optimization, seo-dashboard

### Story 4.3 — Legal Diligence Squad: Core Development

> As a **lawyer, M&A analyst, or corporate development professional**,
> I want an **AI agent squad that accelerates due diligence, analyzes complex contracts, assesses IP risks and supports M&A processes**,
> so that **I reduce analysis time, uncover hidden risks and produce high-quality diligence reports**.

**Acceptance Criteria:**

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
12. GUARDRAILS MAIS RIGOROSOS: disclaimer proeminente "não constitui parecer jurídico", não emitir opinião sobre legalidade, não gerar docs para assinatura, recusar litígio ativo
13. data/dd-frameworks.md, data/contract-patterns.md, data/ip-reference.md, data/risk-matrices.md
14. checklists/legal-quality.md

### Story 4.4 — Legal Diligence Squad: Docs, Validation & Publication

> As a **potential buyer (lawyer, M&A analyst, corporate dev)**,
> I want **professional bilingual docs with due diligence examples**,
> so that **I understand how the squad accelerates my work and trust the analysis quality**.

**Acceptance Criteria:**

1. README.md bilíngue com Legal Disclaimer NO TOPO, Quick Start (NDA review < 10 min)
2. user-guide.md bilíngue com 3+ exemplos (DD de startup SaaS, NDA review, IP assessment)
3. Disclaimer em README (topo), user-guide (topo), legal-chief greeting, CADA output de task
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $99.99 (highest do portfólio)
6. Publicado e verificado — último squad do portfólio
7. Templates para dd-report, contract-analysis, ip-assessment, risk-register, deal-summary
8. Portfolio completion report em docs/research/portfolio-completion-report.md

---

## Portfolio Pricing Summary

| Squad | Wave | Price | Tier | Category |
|-------|------|-------|------|----------|
| sales-pipeline-squad | 1 | $49.99 | Professional | Sales & CRM |
| customer-success-squad | 1 | $39.99 | Professional | Customer Success |
| ecommerce-ops-squad | 1 | $29.99 | Starter-Professional | E-commerce |
| compliance-guardian-squad | 2 | $79.99 | Professional-Enterprise | Compliance |
| finance-autopilot-squad | 2 | $59.99 | Professional | Finance |
| seo-growth-squad | 3 | $34.99 | Starter-Professional | Marketing/SEO |
| legal-diligence-squad | 3 | $99.99 | Enterprise | Legal |

**Total revenue potential (1st year, estimated):** $394.92 per complete portfolio sale
**Revenue split:** 80% seller ($315.94) / 20% platform ($78.98)

---

## Next Steps

### Architect Prompt

> @architect — Review this PRD for the squads.sh commercial portfolio project. The project produces 7 AIOS Squad packages (YAML + Markdown, no executable code). Focus on: squad structure conventions, agent prompt architecture patterns, cross-squad reusability, knowledge base organization, and quality validation strategy. Use `squad-creator-pro` as the gold standard reference. Output: Architecture document at `docs/architecture/`.

### UX Expert Prompt

> Not applicable — This project produces CLI agent packages, not UI applications.

---

*Squads.sh Commercial Portfolio PRD v0.1 — Morgan (PM Agent)*
