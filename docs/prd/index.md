# Squads.sh Commercial Portfolio — PRD Index

**Version:** 0.1 (Draft)
**Author:** Morgan (PM Agent)
**Date:** 2026-03-28
**Status:** Draft

---

## Sharded PRD Structure

Este PRD foi sharded em arquivos individuais por épico para facilitar referência durante o desenvolvimento. O arquivo monolítico original está em `docs/prd.md`.

### Navigation

| File | Content |
|------|---------|
| **index.md** (este) | Goals, Background, Requirements, Technical Assumptions, Pricing Summary |
| **epic-1-foundation.md** | Epic 1: Foundation & First-to-Market (Stories 1.1-1.7) |
| **epic-2-quick-wins.md** | Epic 2: Quick Wins Completion (Stories 2.1-2.4) |
| **epic-3-high-value.md** | Epic 3: High-Value Domains (Stories 3.1-3.4) |
| **epic-4-premium.md** | Epic 4: Premium Specialized (Stories 4.1-4.4) |

### Architecture Reference

- `docs/architecture/index.md` — Architectural decisions and reading order
- `docs/architecture/squad-structure.md` — Canonical squad structure
- `docs/architecture/agent-architecture.md` — Agent prompt patterns
- `docs/architecture/workflow-patterns.md` — Orchestration and task contracts
- `docs/architecture/knowledge-base.md` — Domain knowledge organization
- `docs/architecture/quality-validation.md` — Validation pipeline
- `docs/architecture/coding-standards.md` — Naming and conventions

### Market Research

- `docs/research/market-analysis-squads-sh.md` — Full market analysis report

---

## Goals

- Construir um portfólio de 7 squads comerciais para o marketplace squads.sh que ocupem categorias vazias de alto valor (Sales, Compliance, Customer Success, Finance, E-commerce, SEO, Legal)
- Gerar receita recorrente via vendas de squads pagos ($29.99-$99.99) com revenue split 80/20
- Estabelecer presença dominante nas categorias com maior willingness-to-pay antes da concorrência (first-mover advantage)
- Ganhar visibilidade e XP no marketplace com squads gratuitos estratégicos que sirvam como funnel para squads pagos
- Entregar squads bilíngues (PT-BR + EN) compatíveis com Claude Code, Gemini CLI e Codex CLI para maximizar TAM
- Atingir score >= 80 na validação `squads check` e status SAFE em todos os squads publicados

## Background Context

O mercado de agentes IA está em expansão acelerada, com "agentic AI" como narrativa dominante no enterprise em 2025-2026. Apesar disso, não existe nenhum marketplace dominante para squads/equipes de agentes pré-construídos. O squads.sh se posiciona como o "npm para equipes de agentes IA" com monetização via Stripe e gamificação. A análise do concorrente ExpxAgents (50 squads, ~213 downloads, 100% gratuitos) revela um mercado extremamente early-stage com saturação em Development (40%) e Marketing (30%), mas com categorias de alto valor completamente vazias — HR e Finance têm 0 squads apesar de existirem como categorias. O próprio squads.sh tem ~20 squads focados em DevOps, Dados e Branding, com gaps idênticos nas mesmas categorias premium.

---

## Functional Requirements

- **FR1:** Squads no formato AIOS Squad com estrutura completa (squad.yaml, config.yaml, agents/, tasks/, workflows/, templates/, checklists/, data/, README.md, user-guide.md)
- **FR2:** Agentes especializados com system prompts de alta qualidade, guardrails de segurança, limites de escopo e instruções de fallback
- **FR3:** Tarefas com contratos formais de entrada/saída (inputs tipados, outputs esperados, pré/pós-condições)
- **FR4:** Workflows de orquestração com sequência lógica, checkpoints e indicadores de sucesso
- **FR5:** Documentação bilíngue (PT-BR e EN)
- **FR6:** squad.yaml passa `squads check` com score >= 80 e status SAFE/WARNING
- **FR7:** Compatível com Claude Code, Gemini CLI e Codex CLI
- **FR8:** 3 waves de entrega: Wave 1 (Sales, CS, E-commerce), Wave 2 (Compliance, Finance), Wave 3 (SEO, Legal)
- **FR9:** Checklists de validação de qualidade de outputs
- **FR10:** Compatível com server-gated distribution
- **FR11:** Pelo menos 1 workflow end-to-end demonstrável por squad
- **FR12:** Knowledge base em data/ por domínio
- **FR13:** Relatório de análise de mercado (entregue)
- **FR14:** Roadmap com sprints, épicos e stories
- **FR15:** Estratégia de pricing documentada por squad

## Non-Functional Requirements

- **NFR1:** Tamanho total <= 500KB por squad
- **NFR2:** Max ~4,000 tokens por agent prompt
- **NFR3:** Workflow principal < 15 min
- **NFR4:** Docs compreensíveis por usuário técnico intermediário
- **NFR5:** Sem PII ou dados proprietários
- **NFR6:** Padrão AIOX: guardrails, checklists, KPIs
- **NFR7:** Versionamento semver
- **NFR8:** Sem dependências de APIs externas
- **NFR9:** Kebab-case para nomes de arquivos
- **NFR10:** Tratamento graceful para edge cases

## Technical Assumptions

- **Repository:** Monorepo (`squads/`)
- **Architecture:** Declarative-only (YAML + Markdown, zero código executável)
- **Gold Standard:** `squad-creator-pro` v3.1.0 (score 9.5)
- **Agent Format:** Markdown com YAML frontmatter
- **Prompts:** English | Docs: Bilingual PT-BR/EN
- **Dependencies:** Zero — operam 100% via LLM
- **Testing:** `squads check` + manual functional review

## Portfolio Pricing Summary

| Squad | Wave | Price | Category |
|-------|------|-------|----------|
| sales-pipeline-squad | 1 | $49.99 | Sales & CRM |
| customer-success-squad | 1 | $39.99 | Customer Success |
| ecommerce-ops-squad | 1 | $29.99 | E-commerce |
| compliance-guardian-squad | 2 | $79.99 | Compliance |
| finance-autopilot-squad | 2 | $59.99 | Finance |
| seo-growth-squad | 3 | $34.99 | Marketing/SEO |
| legal-diligence-squad | 3 | $99.99 | Legal |

**Total portfolio:** $394.92 | **Revenue split:** 80% seller / 20% platform

## Epic Overview

| Epic | Title | Stories | Squads | Wave |
|------|-------|---------|--------|------|
| 1 | Foundation & First-to-Market | 1.1-1.7 (7) | sales-pipeline-squad | 1 |
| 2 | Quick Wins Completion | 2.1-2.4 (4) | customer-success, ecommerce-ops | 1 |
| 3 | High-Value Domains | 3.1-3.4 (4) | compliance-guardian, finance-autopilot | 2 |
| 4 | Premium Specialized | 4.1-4.4 (4) | seo-growth, legal-diligence | 3 |
| **Total** | | **19 stories** | **7 squads** | |

---

## Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2026-03-28 | 0.1 | Draft inicial — PRD completo + shard | Morgan (PM) |
