# Epic 3: High-Value Domains

**Wave:** 2 | **Stories:** 3.1-3.4 (4 stories) | **Squads:** compliance-guardian-squad ($79.99), finance-autopilot-squad ($59.99)

---

## Epic Goal

Desenvolver `compliance-guardian-squad` (LGPD/GDPR/SOX) e `finance-autopilot-squad` (conciliação, forecast, relatórios). Estes squads exigem base de conhecimento regulatória/técnica mais profunda e guardrails mais rigorosos (Tier 2-3 per `docs/architecture/agent-architecture.md`). São os squads de maior pricing justificável do portfólio.

## Dependencies

- **Epic 1 (Story 1.1):** Templates reutilizáveis
- **Epic 1 (Story 1.7):** Pipeline de publicação validado
- **Architecture:** Guardrail Tier 2 (Finance) e Tier 3 (Compliance) — `docs/architecture/agent-architecture.md`

---

## Story 3.1 — Compliance Guardian Squad: Core Development

> As a **DPO, GRC professional or compliance officer**,
> I want an **AI agent squad that audits regulatory compliance, identifies gaps and generates mandatory documentation**,
> so that **I maintain compliance, reduce fine risk and automate regulatory report production**.

### Acceptance Criteria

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
12. GUARDRAILS TIER 3: disclaimer "não substitui consultoria jurídica", não gerar pareceres, citar artigos, recomendar DPO/advogado, não solicitar PII
13. data/lgpd-reference.md, data/gdpr-reference.md, data/compliance-templates.md
14. checklists/compliance-quality.md

---

## Story 3.2 — Compliance Guardian Squad: Docs, Validation & Publication

> As a **potential buyer (DPO, GRC professional, CTO)**,
> I want **professional bilingual docs with practical compliance examples**,
> so that **I understand how the squad helps maintain compliance and can justify the purchase**.

### Acceptance Criteria

1. README.md bilíngue com Legal Disclaimer proeminente, Quick Start (gap analysis < 10 min)
2. user-guide.md bilíngue com 3+ exemplos (LGPD startup, DPIA para RH, GDPR e-commerce)
3. Disclaimer em README, user-guide E greeting do compliance-chief
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $79.99
6. Publicado e verificado
7. Templates para audit-report, gap-analysis, dpia, privacy-policy, incident-response-plan

---

## Story 3.3 — Finance Autopilot Squad: Core Development

> As a **controller, financial analyst or CFO**,
> I want an **AI agent squad that automates reconciliation, generates forecasts, produces financial reports and detects anomalies**,
> so that **I accelerate month-end close, improve forecast accuracy and reduce manual work**.

### Acceptance Criteria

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
12. GUARDRAILS TIER 2: disclaimer "não substitui auditoria contábil", confidence intervals obrigatórios, não aconselhamento tributário
13. data/finance-frameworks.md, data/reporting-standards.md, data/kpi-library.md
14. checklists/finance-quality.md

---

## Story 3.4 — Finance Autopilot Squad: Docs, Validation & Publication

> As a **potential buyer (CFO, controller, financial analyst)**,
> I want **professional bilingual docs with practical financial examples**,
> so that **I understand how the squad accelerates my work and can justify the purchase**.

### Acceptance Criteria

1. README.md bilíngue com Financial Disclaimer, Quick Start (forecast < 5 min)
2. user-guide.md bilíngue com 3+ exemplos numéricos (reconciliação, forecast, DRE)
3. Disclaimer em README, user-guide E greeting do finance-chief
4. `squads check` score >= 80, status SAFE/WARNING
5. Pricing: PAID $59.99
6. Publicado e verificado
7. Templates para reconciliation-report, forecast, income-statement, balance-sheet, cash-flow, anomaly-report
