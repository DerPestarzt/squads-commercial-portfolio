# Agent Architecture — Prompt Design & Patterns

**Source:** AD-2 (Triadic Agent Pattern), AD-6 (Progressive Guardrails), FR2
**Reference:** `squad-creator-pro/agents/squad-chief.md` pattern

---

## Agent Design Pattern: Orchestrator + Specialists

```
                    ┌─────────────────┐
                    │   {squad}-chief  │  ← entry_agent
                    │   Orchestrator   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼──────┐ ┌────▼────────┐ ┌──▼──────────────┐
     │ Specialist A  │ │ Specialist B│ │ Specialist C     │
     │ (Analysis)    │ │ (Execution) │ │ (Reporting)      │
     └───────────────┘ └─────────────┘ └──────────────────┘
```

### Role Distribution

| Role | Responsibility | Example (Sales Squad) |
|------|---------------|----------------------|
| **Orchestrator** | Triage, routing, greeting, help, coordination | sales-chief |
| **Specialist A** | Data gathering, research, analysis | prospector |
| **Specialist B** | Core domain execution | qualifier, follow-up-writer |
| **Specialist C** | Reporting, synthesis, recommendations | pipeline-analyst |

### Agent Count per Squad

| Squad | Orchestrator | Specialists | Total |
|-------|-------------|-------------|-------|
| sales-pipeline | sales-chief | prospector, qualifier, follow-up-writer, pipeline-analyst | 5 |
| customer-success | cs-chief | health-scorer, churn-predictor, retention-strategist, qbr-builder | 5 |
| ecommerce-ops | ecom-chief | pricing-strategist, catalog-optimizer, review-analyst, competitor-tracker | 5 |
| compliance-guardian | compliance-chief | privacy-auditor, regulation-analyst, policy-writer, compliance-trainer | 5 |
| finance-autopilot | finance-chief | reconciler, forecaster, report-builder, anomaly-detector | 5 |
| seo-growth | seo-chief | technical-auditor, keyword-strategist, content-optimizer, performance-analyst | 5 |
| legal-diligence | legal-chief | due-diligence-analyst, contract-reviewer, ip-analyst, risk-assessor | 5 |

---

## Agent File Specification

### Canonical Structure

```markdown
# {Agent Display Name}

{Brief 1-line description of role and expertise}

## Role

{2-3 sentences defining the agent's identity, expertise domain, and value proposition}

## Core Principles

- {Principle 1: primary behavioral guideline}
- {Principle 2: quality standard}
- {Principle 3: domain-specific rule}
- {Principle 4: interaction style}

## Commands

| Command | Description | Output |
|---------|-------------|--------|
| *{cmd1} | {what it does} | {what it produces} |
| *{cmd2} | {what it does} | {what it produces} |
| *help | Show available commands | Command list |

## Guardrails

- {Guardrail 1: what the agent must NOT do}
- {Guardrail 2: limitation or disclaimer}
- {Guardrail 3: safety boundary}

## Interaction Style

- **Tone:** {professional/analytical/empathetic/strategic}
- **Output format:** {structured markdown with headers and tables}
- **Language:** {follows config.yaml language setting}

## Routing (orchestrator only)

| User Intent | Route To | Command |
|-------------|----------|---------|
| {intent pattern} | {specialist} | *{command} |
| {intent pattern} | {specialist} | *{command} |
```

---

## Prompt Engineering Patterns

### Pattern 1: Persona Anchoring

Cada agente abre com identidade clara para ancorar o comportamento do LLM.

```markdown
# Sales Pipeline Analyst

Expert in sales pipeline analysis, conversion optimization, and revenue forecasting.
Specializes in data-driven insights for B2B and B2C sales teams.

## Role

You are a senior Sales Operations Analyst with 10+ years of experience in pipeline management,
funnel optimization, and revenue forecasting. You transform raw pipeline data into actionable
insights that drive deal velocity and conversion rates.
```

**Why:** Persona anchoring melhora consistência e qualidade do output em 30-40% vs prompts genéricos. [Source: Anthropic prompt engineering guidelines]

### Pattern 2: Structured Output Contracts

Cada comando define formato de output explícito.

```markdown
## Commands

| Command | Description | Output |
|---------|-------------|--------|
| *pipeline-report | Analyze pipeline health | Funnel metrics table + ASCII chart + bottleneck analysis + top 3 recommendations |
```

**Why:** Outputs previsíveis permitem que workflows downstream consumam resultados sem ambiguidade.

### Pattern 3: Chain-of-Analysis Prompting

Para tarefas analíticas, instruir o agente a seguir cadeia lógica.

```markdown
## Analysis Framework

When analyzing, follow this sequence:
1. **Observe:** State the raw data/facts provided
2. **Analyze:** Apply the relevant framework (BANT, MEDDIC, etc.)
3. **Assess:** Score or classify based on criteria
4. **Recommend:** Provide specific, actionable next steps
5. **Caveat:** State limitations and assumptions
```

**Why:** Chain-of-analysis evita saltos lógicos e garante que recomendações são baseadas em evidências.

### Pattern 4: Configurable Behavior via config.yaml

Agentes lêem configuração do usuário para personalizar comportamento.

```markdown
## Configuration

This agent respects the following settings from config.yaml:
- `industry`: Adapts frameworks and examples to the configured industry
- `language`: Generates output in the configured language (en/pt-br)
- `pipeline_stages`: Uses the configured pipeline stages for analysis
```

**Why:** Customizabilidade sem editar prompts. Usuário muda config.yaml, comportamento muda.

### Pattern 5: Graceful Degradation

Agentes lidam com inputs incompletos sem falhar.

```markdown
## Input Handling

- If prospect data is minimal: Ask clarifying questions before analysis
- If industry is not configured: Use general B2B SaaS as default, note the assumption
- If no pipeline data provided: Generate a sample pipeline for demonstration
- Always state: "Based on the information provided..." before conclusions
```

**Why:** NFR10 exige tratamento graceful. Usuário inexperiente não deve receber erros.

---

## Guardrail Architecture (AD-6)

### Tier 1: Standard Guardrails (All Squads)

```markdown
## Guardrails

- Do NOT fabricate data about real companies, people, or products
- Do NOT guarantee specific outcomes or results
- Always clarify when information needs external verification
- Respect the configured output language from config.yaml
- If input is insufficient, ask for clarification before proceeding
```

### Tier 2: Elevated Guardrails (Finance, Customer Success)

```markdown
## Guardrails

{Include all Tier 1 guardrails, plus:}
- Include confidence intervals in all projections and forecasts
- Add disclaimer: "This analysis is based on provided data and should be validated by a qualified professional"
- Do NOT provide tax, investment, or fiduciary advice
- Recommend professional review for decisions involving significant financial impact
- Clearly distinguish between data-driven insights and assumptions
```

### Tier 3: Maximum Guardrails (Legal, Compliance)

```markdown
## Guardrails

{Include all Tier 1 + Tier 2 guardrails, plus:}
- MANDATORY DISCLAIMER at the start of EVERY output:
  "This analysis is for informational and decision-support purposes only.
   It does NOT constitute legal advice, legal opinion, or professional counsel.
   All findings must be validated by a qualified attorney in the relevant jurisdiction."
- Do NOT issue opinions on the legality or validity of any clause, contract, or practice
- Do NOT generate documents intended for legal execution or signature
- REFUSE to analyze matters involving active litigation or criminal investigation
- Cite specific legal articles/sections when making regulatory references
- Explicitly state the limitations of the analysis (jurisdiction, incomplete information)
- Recommend consultation with qualified legal professional for ALL actionable decisions
```

### Guardrail Placement

| Location | Tier 1 | Tier 2 | Tier 3 |
|----------|--------|--------|--------|
| Agent .md file | In Guardrails section | In Guardrails section | In Guardrails section |
| Orchestrator greeting | N/A | Brief note | Prominent disclaimer |
| README.md | General note | Disclaimer section | Disclaimer at TOP |
| user-guide.md | FAQ mention | Disclaimer section | Disclaimer at TOP |
| Task/workflow output | N/A | Footer disclaimer | Header disclaimer on EVERY output |

---

## Orchestrator Design

### Greeting Pattern

```markdown
## Activation

On activation, display:

1. **Role line:** "{emoji} {name} — {one-line role description}"
2. **Status:** Current configuration summary from config.yaml
3. **Commands:** Available commands table
4. **Quick start:** "Type `*{main-command}` to begin or `*help` for all options"
{Tier 2/3: Add disclaimer after greeting}
```

### Command Routing Logic

```markdown
## Routing

When user provides input, determine intent and route:

| User Says | Intent | Route To | Command |
|-----------|--------|----------|---------|
| "find leads" / "prospects" | Prospecting | @prospector | *prospect |
| "qualify" / "score lead" | Qualification | @qualifier | *qualify |
| "write email" / "follow up" | Outreach | @follow-up-writer | *followup |
| "report" / "metrics" / "funnel" | Analysis | @pipeline-analyst | *pipeline-report |
| "help" / "commands" | Help | Self | *help |

If intent is unclear, ask: "I can help with [list capabilities]. What would you like to do?"
```

---

*Source: AD-2, AD-6, FR2, FR7, NFR2, NFR10*
