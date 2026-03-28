# Sales Pipeline Squad

## Visao Geral (PT-BR)

O **Sales Pipeline Squad** e um squad de agentes de IA especializados em acelerar seu pipeline de vendas B2B. Da pesquisa de prospects ate o fechamento, cinco agentes trabalham em conjunto para qualificar leads, personalizar outreach e gerenciar seu funil -- tudo direto do terminal.

Ideal para fundadores, equipes de vendas enxutas e SDRs que querem escalar outreach sem perder personalizacao.

---

## Overview (EN)

The **Sales Pipeline Squad** is a team of 5 AI agents specialized in accelerating your B2B sales pipeline. From prospect research to deal closing, the agents work together to qualify leads, personalize outreach, and manage your funnel -- all from the terminal.

Built for founders, lean sales teams, and SDRs who want to scale outreach without sacrificing personalization.

---

## Features

| Agent | Role | What It Does |
|-------|------|-------------|
| :mag: **Prospect Researcher** | Research | Deep-dives into companies: tech stack, pain points, key contacts, buying signals |
| :dart: **Lead Qualifier** | Qualification | Scores leads using BANT/MEDDIC frameworks with justified ratings |
| :envelope: **Outreach Specialist** | Email Craft | Generates personalized cold emails, follow-ups, and sequences |
| :bar_chart: **Pipeline Manager** | Analytics | Analyzes your funnel, flags stale deals, forecasts revenue |
| :handshake: **Deal Strategist** | Closing | Builds negotiation strategies, handles objections, plans next steps |

---

## Installation

```bash
squads install sales-pipeline-squad
```

Requirements:
- Synkra AIOX CLI installed
- Node.js 18+
- Active Squads license

---

## Quick Start (< 5 min)

**1. Install the squad**
```bash
squads install sales-pipeline-squad
```

**2. Configure your settings**
```bash
# Edit config with your CRM and preferences
nano squads/sales-pipeline-squad/config.yaml
```

**3. Research your first prospect**
```bash
squads run sales-pipeline-squad prospect-research --company "Acme Corp"
```

**4. Qualify and score the lead**
```bash
squads run sales-pipeline-squad qualify-lead --company "Acme Corp"
```

**5. Generate personalized outreach**
```bash
squads run sales-pipeline-squad craft-outreach --company "Acme Corp" --type cold
```

---

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `prospect-research` | Research a company and generate a prospect report | `--company "Stripe"` |
| `qualify-lead` | Score and qualify a lead using BANT/MEDDIC | `--company "Stripe" --framework bant` |
| `craft-outreach` | Generate personalized email for a prospect | `--company "Stripe" --type cold` |
| `pipeline-report` | Analyze pipeline health and generate report | `--period Q1-2026` |
| `deal-strategy` | Build closing strategy for an active deal | `--company "Stripe" --stage negotiation` |
| `full-pipeline` | Run the complete workflow: research -> qualify -> outreach | `--company "Stripe"` |
| `quick-outreach` | Fast mode: minimal research + email generation | `--company "Stripe" --contact "Jane"` |

---

## Configuration

All settings are in `config.yaml`:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `squad.name` | string | `sales-pipeline-squad` | Squad identifier |
| `squad.version` | string | `1.0.0` | Current version |
| `pipeline.default_framework` | string | `bant` | Default qualification framework (`bant` or `meddic`) |
| `pipeline.stages` | list | `[prospect, qualified, proposal, negotiation, closed_won, closed_lost]` | Pipeline stage names |
| `pipeline.stale_threshold_days` | number | `30` | Days before a deal is flagged as stale |
| `outreach.default_tone` | string | `professional` | Email tone (`professional`, `casual`, `formal`) |
| `outreach.max_sequence_length` | number | `5` | Maximum emails in a sequence |
| `outreach.follow_up_interval_days` | number | `3` | Days between follow-up emails |
| `qualification.hot_threshold` | number | `32` | BANT score threshold for Hot classification |
| `qualification.warm_threshold` | number | `24` | BANT score threshold for Warm classification |
| `qualification.cool_threshold` | number | `16` | BANT score threshold for Cool classification |
| `research.data_sources` | list | `[web, linkedin, crunchbase]` | Enabled research data sources |
| `research.max_contacts` | number | `5` | Maximum contacts to identify per company |

---

## Pricing

**$49.99** (one-time purchase)

What you get:
- 5 specialized AI sales agents
- Sales methodology knowledge base (BANT, MEDDIC, SPIN)
- 10+ email templates by vertical and stage
- ICP and buyer persona frameworks
- Pipeline analytics with funnel visualization
- Prospect research report templates
- Quality checklists for outreach and qualification
- Bilingual documentation (PT-BR / EN)
- Lifetime updates within major version

**ROI justification:** One qualified meeting typically covers the cost. A single SDR spends ~4 hours researching and writing emails per prospect. This squad reduces that to under 5 minutes.

---

## Version and Author

| Field | Value |
|-------|-------|
| Version | 1.0.0 |
| Author | Synkra AIOX |
| License | Commercial |
| Compatibility | AIOX CLI v2.0+ |
| Last Updated | 2026-03-28 |
