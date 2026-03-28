# Legal Diligence Squad

---

> ## LEGAL DISCLAIMER
>
> **IMPORTANT -- READ BEFORE USE:**
>
> This squad provides structured analysis for **DECISION SUPPORT only**. It does **NOT** constitute legal advice, legal opinion, or professional counsel of any kind. **No attorney-client relationship** is created by the use of this tool.
>
> **ALL findings, assessments, risk ratings, and recommendations produced by this squad MUST be validated by a qualified attorney licensed in the relevant jurisdiction** before any action is taken.
>
> This tool does **NOT** replace professional legal due diligence, professional legal counsel, or any form of licensed legal services. Users assume **full responsibility** for verifying all outputs with qualified legal professionals.
>
> **Do NOT use this tool for:** matters involving active litigation, criminal investigations, or any situation requiring immediate legal advice.

---

## Visao Geral (PT-BR)

O **Legal Diligence Squad** e um squad de agentes de IA especializados em acelerar processos de due diligence, analise de contratos, revisao de propriedade intelectual e avaliacao de riscos em transacoes corporativas (M&A, investimentos, joint ventures).

Cinco agentes trabalham em conjunto para categorizar documentos, analisar clausulas contratuais, avaliar portfolios de PI e consolidar riscos em um registro unificado com framework de go/no-go.

> **AVISO LEGAL:** Este squad fornece analise estruturada para **SUPORTE A DECISAO apenas**. Ele **NAO** constitui aconselhamento juridico, parecer juridico ou orientacao profissional. Todos os resultados **DEVEM** ser validados por um advogado qualificado na jurisdicao relevante.

---

## Overview (EN)

The **Legal Diligence Squad** is a team of 5 AI agents specialized in accelerating due diligence, contract analysis, intellectual property review, and M&A risk assessment. The agents work together to categorize documents, perform clause-by-clause contract analysis, assess IP portfolios, and consolidate risks into a unified register with a go/no-go framework.

Built for deal teams, corporate development professionals, and M&A advisors who need to accelerate preliminary analysis while ensuring all findings are properly flagged for attorney review.

> **LEGAL DISCLAIMER:** This squad provides structured analysis for **DECISION SUPPORT only**. It does **NOT** constitute legal advice. All outputs **MUST** be validated by qualified legal counsel.

---

## Pricing

**$99.99**

---

## Features

| Agent | Role | What It Does |
|-------|------|-------------|
| **Legal Chief** | Orchestrator | Routes tasks, enforces TIER 3 guardrails, ensures disclaimers |
| **Due Diligence Analyst** | DD Review | Data room review, document categorization, red flag identification |
| **Contract Reviewer** | Contract Analysis | Clause-by-clause risk analysis, market standard comparison, negotiation points |
| **IP Analyst** | IP Review | Patent/trademark/copyright assessment, open source compliance, trade secrets |
| **Risk Assessor** | Risk Consolidation | Unified risk register, deal-breaker ID, preliminary go/no-go framework |

---

## Installation

```bash
squads install legal-diligence-squad
```

Requirements:
- Synkra AIOX CLI installed
- Node.js 18+
- Active Squads license

---

## Quick Start (< 5 min)

**1. Install the squad**
```bash
squads install legal-diligence-squad
```

**2. Configure your settings**
```bash
nano squads/legal-diligence-squad/config.yaml
```

**3. Generate a DD checklist**
```bash
squads run legal-diligence-squad dd-checklist-generator --deal-type "M&A" --jurisdiction "BR"
```

**4. Analyze a contract**
```bash
squads run legal-diligence-squad contract-deep-analysis --contract-type "NDA"
```

**5. Run risk consolidation**
```bash
squads run legal-diligence-squad risk-consolidation
```

---

## Commands

| Command | Description | Example |
|---------|-------------|---------|
| `*due-diligence` | Comprehensive DD review | `--deal-type "M&A" --industry "technology"` |
| `*contract-analysis` | Clause-by-clause contract analysis | `--contract-type "SPA" --client-side "buyer"` |
| `*ip-review` | IP portfolio assessment | `--industry "technology"` |
| `*risk-assessment` | Unified risk register | (uses findings from previous analyses) |
| `*deal-summary` | Executive deal summary with go/no-go | (uses all available analyses) |
| `*checklist-generate` | Customized DD checklist | `--deal-type "M&A" --jurisdiction "BR"` |

---

## Workflows

| Workflow | Description | Duration |
|----------|-------------|----------|
| `full-due-diligence` | Checklist + DD review + contracts + IP + risk + summary | < 15 min |
| `quick-contract-review` | Single contract analysis with risk highlights | < 8 min |

---

## Guardrails: TIER 3 MAXIMUM

This squad operates under the **most rigorous guardrails** in the entire Synkra AIOX portfolio:

- Mandatory disclaimer on **EVERY** output (top and bottom)
- **NO** legal opinions or conclusions on legality
- **NO** documents for execution or signature
- **REFUSES** active litigation and criminal investigation analysis
- All go/no-go recommendations labeled **PRELIMINARY**
- All findings require **qualified attorney validation**
- Confidence levels stated on all assessments
- Limitations explicitly stated in every output

---

## Project Structure

```
legal-diligence-squad/
  squad.yaml              # Squad definition
  config.yaml             # Configuration
  README.md               # This file
  user-guide.md           # Detailed user guide
  agents/
    legal-chief.md        # Orchestrator (TIER 3)
    due-diligence-analyst.md  # DD review (TIER 3)
    contract-reviewer.md  # Contract analysis (TIER 3)
    ip-analyst.md         # IP assessment (TIER 3)
    risk-assessor.md      # Risk consolidation (TIER 3)
  tasks/
    due-diligence-review.md
    contract-deep-analysis.md
    ip-portfolio-review.md
    risk-consolidation.md
    dd-checklist-generator.md
  workflows/
    full-due-diligence.md
    quick-contract-review.md
  data/
    dd-frameworks.md
    contract-patterns.md
    ip-reference.md
    risk-matrices.md
  templates/
    dd-report-tmpl.md
    contract-analysis-tmpl.md
  checklists/
    legal-quality.md
```

---

## License

Proprietary -- Synkra AIOX Platform.

> **DISCLAIMER: This squad provides structured analysis for DECISION SUPPORT only. It does NOT constitute legal advice. All outputs MUST be validated by qualified legal counsel in the relevant jurisdiction.**

*Legal Diligence Squad v1.0.0*
