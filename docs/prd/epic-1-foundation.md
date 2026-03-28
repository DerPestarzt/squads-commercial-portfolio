# Epic 1: Foundation & First-to-Market

**Wave:** 1 | **Stories:** 1.1-1.7 (7 stories) | **Squad:** sales-pipeline-squad ($49.99)

---

## Epic Goal

Estabelecer o Squad Development Kit (templates reutilizáveis, checklists, padrões de qualidade) e entregar o primeiro squad publicável — `sales-pipeline-squad` — validando o pipeline completo de desenvolvimento → validação → publicação no marketplace squads.sh. Os templates criados aqui serão reutilizados em todos os squads subsequentes, acelerando o delivery em ~40%.

## Architecture References

- Squad structure: `docs/architecture/squad-structure.md`
- Agent patterns: `docs/architecture/agent-architecture.md`
- Workflow patterns: `docs/architecture/workflow-patterns.md`
- Quality validation: `docs/architecture/quality-validation.md`
- Coding standards: `docs/architecture/coding-standards.md`

---

## Story 1.1 — Squad Development Kit (Foundation)

> As a **squad developer**,
> I want **reusable templates, checklists and conventions for squad creation**,
> so that **all squads follow the same quality standard and I can develop them faster**.

### Acceptance Criteria

1. Template de squad.yaml base em `squads/_templates/squad-yaml-tmpl.yaml` com campos obrigatórios pré-preenchidos
2. Template de agent em `squads/_templates/agent-tmpl.md` com estrutura padrão (YAML frontmatter + Role, Core Principles, Commands, Guardrails, Interaction Style)
3. Template de task em `squads/_templates/task-tmpl.md` com contrato de I/O (inputs, outputs, pré/pós-condições, error handling)
4. Template de workflow em `squads/_templates/workflow-tmpl.md` com orquestração (sequence, agents, checkpoints, success criteria)
5. Checklist de qualidade em `squads/_templates/squad-quality-checklist.md` para publicação
6. Template de README.md bilíngue em `squads/_templates/readme-tmpl.md`
7. Template de user-guide.md bilíngue em `squads/_templates/user-guide-tmpl.md`
8. Documento de convenções em `squads/_templates/CONVENTIONS.md` (naming, estrutura, slashPrefix, versionamento, idiomas)
9. Templates validáveis seguindo padrão do squad-creator-pro

---

## Story 1.2 — Sales Pipeline Squad: Core Structure & Entry Agent

> As a **sales professional or RevOps manager**,
> I want an **AI agent squad that orchestrates my sales pipeline (prospecting → qualification → follow-up → CRM)**,
> so that **I increase conversion and reduce manual time on repetitive sales tasks**.

### Acceptance Criteria

1. Diretório `squads/sales-pipeline-squad/` com estrutura completa AIOS
2. squad.yaml com: name=sales-pipeline-squad, version=1.0.0, slashPrefix=salesPipeline, entry_agent=sales-chief
3. config.yaml com configurações customizáveis: industry, target_market, pipeline_stages, language, output_format
4. Agente sales-chief.md como orquestrador com comandos (*prospect, *qualify, *followup, *pipeline-report, *help)
5. Guardrails: não gerar dados falsos, não enviar comunicações sem aprovação, não acessar APIs externas
6. Greeting com status do pipeline e comandos disponíveis

---

## Story 1.3 — Sales Pipeline Squad: Specialist Agents

> As a **sales-pipeline-squad user**,
> I want **specialist agents for each pipeline phase**,
> so that **each stage has dedicated expertise and high-quality outputs**.

### Acceptance Criteria

1. prospector.md: pesquisa de mercado, perfis ICP, outputs estruturados (empresa, contato, cargo, fit score)
2. qualifier.md: qualificação BANT/MEDDIC, score 1-10, recomendação (pursue/nurture/disqualify)
3. follow-up-writer.md: emails personalizados por estágio, tom configurável
4. pipeline-analyst.md: relatórios de funil, conversion rates, bottleneck analysis, forecast
5. Guardrails em todos: não inventar dados reais, disclaimers
6. Todos seguem template da Story 1.1
7. Max ~3,500 tokens por agent prompt

---

## Story 1.4 — Sales Pipeline Squad: Tasks & Workflows

> As a **sales-pipeline-squad user**,
> I want **tasks with clear contracts and orchestration workflows**,
> so that **I can run end-to-end sales flows with predictable results**.

### Acceptance Criteria

1. prospect-research.md com contrato I/O formal
2. qualify-lead.md com framework configurável
3. write-followup.md com templates por estágio
4. pipeline-report.md com métricas e ASCII funnel
5. Workflow full-pipeline.md: prospect → qualify → follow-up → report com checkpoints
6. Workflow quick-outreach.md: versão simplificada em sessão única
7. Tasks seguem template da Story 1.1
8. Error handling para inputs insuficientes

---

## Story 1.5 — Sales Pipeline Squad: Knowledge Base & Quality Assets

> As a **sales-pipeline-squad user**,
> I want **a knowledge base with proven sales frameworks and quality checklists**,
> so that **agents apply proven methodologies and I can validate output quality**.

### Acceptance Criteria

1. data/sales-frameworks.md com BANT, MEDDIC, SPIN Selling
2. data/email-templates.md com 5+ templates cold outreach por vertical, 3+ follow-up
3. data/icp-templates.md com templates ICP por vertical, buyer personas
4. templates/prospect-report-tmpl.md e templates/pipeline-report-tmpl.md
5. checklists/outreach-quality.md e checklists/qualification-quality.md

---

## Story 1.6 — Sales Pipeline Squad: Bilingual Documentation

> As a **potential marketplace buyer**,
> I want **professional bilingual documentation**,
> so that **I quickly understand what I'm buying and can use it immediately**.

### Acceptance Criteria

1. README.md bilíngue: Overview, Features, Installation, Quick Start (< 5 min), Agents, Commands, Config, Pricing
2. Quick Start com exemplo end-to-end executável
3. Features lista cada agente com emoji
4. Configuration documenta todos campos de config.yaml
5. user-guide.md bilíngue: Getting Started, Workflows, Agent Deep Dives, Best Practices, FAQ, Troubleshooting
6. 3+ exemplos práticos com inputs e outputs
7. Seguem templates da Story 1.1
8. Linguagem profissional orientada a benefícios

---

## Story 1.7 — Sales Pipeline Squad: Validation & Publication

> As a **marketplace publisher**,
> I want to **validate, price and publish the sales-pipeline-squad**,
> so that **the first squad is available for purchase and we start generating revenue**.

### Acceptance Criteria

1. `squads check` score >= 80, status SAFE/WARNING
2. WARNINGs documentados com justificativa
3. Pricing: PAID $49.99, documentado
4. squad.yaml atualizado com metadata final
5. Squad publicado no marketplace
6. Verificação pós-publicação (listagem, detalhes, compra funciona)
7. Lições aprendidas em docs/research/lessons-learned-wave1.md
