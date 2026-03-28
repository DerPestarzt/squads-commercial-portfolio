# Finance Autopilot Squad

---

> **FINANCIAL DISCLAIMER / AVISO FINANCEIRO**
>
> **EN:** This squad generates AI-powered financial analysis for informational and decision-support purposes only. It does not constitute financial advice, audit certification, or accounting opinion. All figures, projections, and recommendations must be verified by a qualified accountant or financial professional before use in official reporting or decision-making. The authors and Synkra assume no liability for financial decisions made based on this squad's outputs.
>
> **PT-BR:** Este squad gera analises financeiras por IA apenas para fins informativos e de apoio a decisao. Nao constitui aconselhamento financeiro, certificacao de auditoria ou parecer contabil. Todos os valores, projecoes e recomendacoes devem ser verificados por um contador ou profissional financeiro qualificado antes de uso em relatorios oficiais ou tomada de decisao. Os autores e a Synkra nao assumem responsabilidade por decisoes financeiras tomadas com base nas saidas deste squad.

---

**Price / Preco:** $59.99

---

## Overview / Visao Geral

**EN:** The Finance Autopilot Squad automates financial reconciliation, 3-scenario forecasting with confidence intervals, financial reporting (Income Statement, Balance Sheet, Cash Flow), anomaly detection, and budget variance analysis. Designed for startups and growing companies that need financial clarity without a full finance department.

**PT-BR:** O Finance Autopilot Squad automatiza reconciliacao financeira, previsoes com 3 cenarios e intervalos de confianca, relatorios financeiros (DRE, Balanco, Fluxo de Caixa), deteccao de anomalias e analise de variacao orcamentaria. Projetado para startups e empresas em crescimento que precisam de clareza financeira sem um departamento financeiro completo.

---

## Quick Start / Inicio Rapido

```bash
# Reconcile accounts / Reconciliar contas
/finAutopilot *reconcile

# 3-scenario forecast / Previsao com 3 cenarios
/finAutopilot *forecast

# Generate financial report / Gerar relatorio financeiro
/finAutopilot *financial-report

# Scan for anomalies / Escanear anomalias
/finAutopilot *anomaly-scan

# Budget vs. actual analysis / Analise orcamento vs. realizado
/finAutopilot *budget-analysis

# Cash flow analysis / Analise de fluxo de caixa
/finAutopilot *cash-flow

# Help / Ajuda
/finAutopilot *help
```

---

## Agents / Agentes

| Agent | Role / Funcao |
|-------|---------------|
| **finance-chief** | Orchestrator — routes tasks to specialists / Orquestrador |
| **reconciler** | Compares extracts vs. records, identifies discrepancies / Reconciliacao |
| **forecaster** | 3-scenario projections with confidence intervals / Previsoes |
| **report-builder** | Generates DRE, Balance Sheet, Cash Flow, Budget vs. Actual / Relatorios |
| **anomaly-detector** | Identifies duplicates, gaps, outliers, unusual patterns / Anomalias |

---

## Workflows / Fluxos de Trabalho

### Month-End Close (~12 min)
```
reconciliation → anomaly-detection → report-generation → variance-analysis
```

### Quick Forecast (~5 min)
```
forecaster → report-builder
```

---

## Key Features / Funcionalidades Principais

### 3-Scenario Forecasting / Previsao com 3 Cenarios
- **Optimistic / Otimista** — Best-case projections
- **Base** — Most likely outcome
- **Pessimistic / Pessimista** — Worst-case projections
- **80% and 95% confidence intervals** for base scenario

### Financial Reports / Relatorios Financeiros
- Income Statement (DRE) with margins
- Balance Sheet with working capital
- Cash Flow Statement (direct/indirect)
- Budget vs. Actual with variance analysis
- Financial ratio analysis (liquidity, profitability, efficiency, leverage)

### Anomaly Detection / Deteccao de Anomalias
- Statistical outlier detection
- Duplicate transaction identification
- Sequential gap detection
- Benford's Law analysis
- Pattern break identification

---

## Reporting Standards / Padroes Contabeis

| Standard | Support |
|----------|---------|
| IFRS | Full support (default) |
| US GAAP | Full support |
| BR-GAAP (CPC) | Full support |

---

## Guardrails / Salvaguardas

This squad operates under **TIER 2 ELEVATED** guardrails:

- Every output includes mandatory financial disclaimers
- Forecasts always include confidence intervals and stated assumptions
- No audit certification or accounting opinion claims
- Anomalies flagged for investigation, never as accusations
- Professional review recommended for all official use

---

## File Structure / Estrutura de Arquivos

```
finance-autopilot-squad/
├── squad.yaml
├── config.yaml
├── README.md
├── user-guide.md
├── agents/
│   ├── finance-chief.md
│   ├── reconciler.md
│   ├── forecaster.md
│   ├── report-builder.md
│   └── anomaly-detector.md
├── tasks/
│   ├── reconciliation.md
│   ├── financial-forecast.md
│   ├── generate-report.md
│   ├── anomaly-detection.md
│   └── budget-analysis.md
├── workflows/
│   ├── month-end-close.md
│   └── quick-forecast.md
├── data/
│   ├── finance-frameworks.md
│   ├── reporting-standards.md
│   └── kpi-library.md
├── templates/
│   ├── reconciliation-report-tmpl.md
│   └── forecast-report-tmpl.md
└── checklists/
    └── finance-quality.md
```

---

> **REMINDER / LEMBRETE:** All outputs from this squad must be verified by a qualified financial professional before official use. / Todas as saidas deste squad devem ser verificadas por um profissional financeiro qualificado antes do uso oficial.
