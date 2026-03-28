# Architecture Documentation — squads.sh Commercial Portfolio

**Version:** 1.0
**Author:** Aria (Architect Agent)
**Date:** 2026-03-28
**Source:** PRD v0.1 (`docs/prd.md`), Market Research (`docs/research/market-analysis-squads-sh.md`)
**Gold Standard:** `squad-creator-pro` v3.1.0 (score 9.5)

---

## Reading Order

| # | Document | Purpose |
|---|----------|---------|
| 1 | **index.md** (este) | Overview, decisões arquiteturais, reading order |
| 2 | **squad-structure.md** | Estrutura canônica de um squad, convenções, file anatomy |
| 3 | **agent-architecture.md** | Padrões de prompt, persona design, guardrails, command routing |
| 4 | **workflow-patterns.md** | Orquestração multi-agente, state management, checkpoints |
| 5 | **knowledge-base.md** | Organização de data/, cross-squad sharing, domain expertise |
| 6 | **quality-validation.md** | Pipeline de validação, scoring, publication checklist |
| 7 | **coding-standards.md** | Naming, formatting, cross-CLI compatibility rules |

---

## Architectural Decisions

### AD-1: Declarative-Only Architecture

**Decision:** Squads são pacotes 100% declarativos (YAML + Markdown). Nenhum código executável (JS, Python, Shell).

**Rationale:**
- Segurança: status SAFE na auditoria do marketplace (código executável eleva risco)
- Portabilidade: funciona em qualquer CLI que parse Markdown (Claude Code, Gemini, Codex)
- Simplicidade: sem runtime, sem dependências, sem build step
- Custo: zero infraestrutura de execução

**Trade-off:** Sem automação programática (scripts, validators). Toda lógica vive nos prompts dos agentes.

### AD-2: Triadic Agent Pattern (Orchestrator + Specialists)

**Decision:** Cada squad segue o padrão de 1 orchestrator (entry_agent) + 3-4 specialist agents.

**Rationale:**
- Proven pattern no `squad-creator-pro` (squad-chief + 3 specialists)
- Separation of concerns: cada agente tem expertise focada
- Escalabilidade: adicionar especialista não requer reescrever o orchestrator
- UX: usuário interage com 1 ponto de entrada, routing é transparente

**Trade-off:** Overhead de coordenação entre agentes. Mitigation: workflows com sequência explícita.

### AD-3: Template-First Development

**Decision:** Criar templates reutilizáveis (Story 1.1) ANTES de qualquer squad.

**Rationale:**
- Templates do squad-creator-pro validam o pattern (20+ templates)
- Consistência: todos os 7 squads seguem mesma estrutura
- Velocidade: reutilização reduz esforço em ~40% para squads 2-7
- Qualidade: patterns validados uma vez, aplicados N vezes

### AD-4: Knowledge Base Isolation with Shared Patterns

**Decision:** Cada squad tem data/ independente, mas segue patterns compartilhados de organização.

**Rationale:**
- Isolamento: comprador instala 1 squad, recebe tudo que precisa
- Sem dependências cross-squad: cada squad é autônomo
- Patterns compartilhados: mesma estrutura de frameworks, templates, checklists

**Trade-off:** Duplicação de patterns genéricos (ex: BANT aparece em Sales e CS). Aceitável porque: squads são vendidos separadamente, e duplicação < 5% do conteúdo total.

### AD-5: Bilingual Documentation Strategy

**Decision:** Docs em seções bilíngues (PT-BR primeiro, EN segundo) no mesmo arquivo.

**Rationale:**
- 1 arquivo vs 2: simplifica manutenção e versionamento
- PT-BR primeiro: mercado primário (análise ExpxAgents confirma dominância BR)
- EN segundo: captura mercado global sem arquivo separado
- Separação clara com headers `## PT-BR` / `## EN`

**Alternative considerada:** Arquivos separados (README-pt.md, README-en.md). Rejeitado: aumenta file count, complica `squads check`.

### AD-6: Progressive Guardrail Intensity

**Decision:** Guardrails variam por domínio — mais rigorosos em Legal/Compliance, standard em Sales/SEO.

**Rationale:**

| Tier | Squads | Guardrails |
|------|--------|-----------|
| Standard | Sales, E-commerce, SEO | Não fabricar dados, disclaimer genérico |
| Elevated | Customer Success, Finance | Disclaimer financeiro, confidence intervals, recomendar profissional |
| Maximum | Compliance, Legal | Disclaimer legal em 4+ locais, recusar litígio ativo, nunca opinar sobre legalidade |

**Rationale:** Risco legal real em domínios regulados. Over-guardrailing em Sales seria friction desnecessário.

---

## Portfolio Architecture Overview

```
squads/
├── _templates/                    # Story 1.1 — Shared Development Kit
│   ├── squad-yaml-tmpl.yaml      # Squad manifest template
│   ├── agent-tmpl.md             # Agent persona template
│   ├── task-tmpl.md              # Task I/O contract template
│   ├── workflow-tmpl.md          # Orchestration template
│   ├── readme-tmpl.md            # Bilingual README template
│   ├── user-guide-tmpl.md        # Bilingual user guide template
│   ├── squad-quality-checklist.md # Publication checklist
│   └── CONVENTIONS.md            # Naming, structure, standards
│
├── sales-pipeline-squad/          # Wave 1 — $49.99
├── customer-success-squad/        # Wave 1 — $39.99
├── ecommerce-ops-squad/           # Wave 1 — $29.99
├── compliance-guardian-squad/     # Wave 2 — $79.99
├── finance-autopilot-squad/       # Wave 2 — $59.99
├── seo-growth-squad/              # Wave 3 — $34.99
└── legal-diligence-squad/         # Wave 3 — $99.99
```

---

## Cross-References

- **PRD:** `docs/prd.md` — Requirements, epics, stories
- **Market Research:** `docs/research/market-analysis-squads-sh.md` — Competitive analysis, WTP data
- **Gold Standard:** `squads/squad-creator-pro/` — Reference implementation
- **Story Flow:** Epic 1 (Stories 1.1-1.7) → Epic 2 (2.1-2.4) → Epic 3 (3.1-3.4) → Epic 4 (4.1-4.4)

---

*Architecture v1.0 — Aria (Architect Agent)*
