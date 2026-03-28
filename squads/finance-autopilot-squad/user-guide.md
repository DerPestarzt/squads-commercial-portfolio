# Finance Autopilot Squad — User Guide

---

> **FINANCIAL DISCLAIMER / AVISO FINANCEIRO**
>
> **EN:** This squad generates AI-powered financial analysis for informational and decision-support purposes only. It does not constitute financial advice, audit certification, or accounting opinion. All figures, projections, and recommendations must be verified by a qualified accountant or financial professional before use in official reporting or decision-making.
>
> **PT-BR:** Este squad gera analises financeiras por IA apenas para fins informativos e de apoio a decisao. Nao constitui aconselhamento financeiro, certificacao de auditoria ou parecer contabil. Todos os valores, projecoes e recomendacoes devem ser verificados por um contador ou profissional financeiro qualificado.

---

## Getting Started / Comecando

### Prerequisites / Pre-requisitos

**EN:** No special setup required. Provide your financial data in natural language or structured format (tables, CSV descriptions). The squad works with whatever level of detail you can provide.

**PT-BR:** Nenhuma configuracao especial necessaria. Forneca seus dados financeiros em linguagem natural ou formato estruturado (tabelas, descricoes CSV). O squad trabalha com qualquer nivel de detalhe que voce possa fornecer.

### Activation / Ativacao

```bash
/finAutopilot *help
```

---

## Example 1: Monthly Reconciliation for a Startup

### Exemplo 1: Reconciliacao Mensal para uma Startup

**EN:** A tech startup needs to reconcile its bank statement against its accounting records for March 2026.

**PT-BR:** Uma startup de tecnologia precisa reconciliar seu extrato bancario com seus registros contabeis de marco de 2026.

#### Step 1: Run reconciliation / Execute a reconciliacao

```
/finAutopilot *reconcile
```

When prompted, provide:

```
Bank Extract (March 2026):
- Mar 01: Opening balance R$ 150,000.00
- Mar 03: Client payment - Invoice 1045 +R$ 25,000.00
- Mar 05: AWS hosting -R$ 3,200.00
- Mar 10: Client payment - Invoice 1046 +R$ 18,500.00
- Mar 12: Payroll -R$ 45,000.00
- Mar 15: Office rent -R$ 8,000.00
- Mar 18: Client payment - Invoice 1048 +R$ 32,000.00
- Mar 20: Software licenses -R$ 2,800.00
- Mar 25: Tax payment -R$ 12,500.00
- Mar 28: Bank fee -R$ 150.00
- Mar 31: Closing balance R$ 153,850.00

Book Records (March 2026):
- Mar 03: Invoice 1045 - Client Alpha +R$ 25,000.00
- Mar 05: AWS March -R$ 3,200.00
- Mar 10: Invoice 1046 - Client Beta +R$ 18,500.00
- Mar 12: Payroll March -R$ 45,000.00
- Mar 14: Invoice 1047 - Client Gamma +R$ 15,000.00  [NOT IN EXTRACT]
- Mar 15: Office rent -R$ 8,000.00
- Mar 18: Invoice 1048 - Client Delta +R$ 32,000.00
- Mar 20: Software licenses -R$ 2,750.00  [AMOUNT DIFFERS: R$ 50 less]
- Mar 25: Tax payment -R$ 12,500.00
```

#### Expected Output / Saida Esperada

The squad will produce a reconciliation report showing:

- **Matched:** 7 transactions (R$ 144,200.00)
- **Unmatched — Extract:** Bank fee R$ 150.00 (not in books — needs journal entry)
- **Unmatched — Book:** Invoice 1047 R$ 15,000.00 (payment not yet received or in transit)
- **Amount Discrepancy:** Software licenses R$ 50.00 difference (extract R$ 2,800 vs. book R$ 2,750)
- **Reconciliation Statement:**
  - Book balance: R$ 168,050.00
  - Less: Outstanding deposit (Inv 1047) in transit: -R$ 15,000.00
  - Plus: Unrecorded bank fee: +R$ 150.00
  - Plus: Software license adjustment: +R$ 50.00
  - Adjusted: R$ 153,850.00 (matches extract)

---

## Example 2: Revenue Forecast with 3 Scenarios

### Exemplo 2: Previsao de Receita com 3 Cenarios

**EN:** The same startup wants to forecast revenue for the next 6 months based on the last 6 months of MRR data.

**PT-BR:** A mesma startup quer prever receita para os proximos 6 meses com base nos ultimos 6 meses de dados de MRR.

#### Step 1: Generate forecast / Gerar previsao

```
/finAutopilot *forecast
```

When prompted, provide:

```
Metric: Monthly Recurring Revenue (MRR)
Historical data:
- Oct 2025: R$ 85,000
- Nov 2025: R$ 91,000
- Dec 2025: R$ 94,500
- Jan 2026: R$ 102,000
- Feb 2026: R$ 108,000
- Mar 2026: R$ 115,000

Projection period: 6 months (Apr-Sep 2026)

Known events:
- New enterprise client onboarding in May (est. R$ 15,000 MRR)
- Price increase of 10% planned for July
- Seasonal dip expected in June (historical pattern)

Current churn rate: 3% monthly
```

#### Expected Output / Saida Esperada

The squad will produce a forecast report including:

**3-Scenario Projections:**

| Month | Pessimistic | Base | Optimistic |
|-------|-----------|------|-----------|
| Apr 2026 | R$ 117,500 | R$ 122,000 | R$ 127,000 |
| May 2026 | R$ 128,000 | R$ 136,500 | R$ 145,000 |
| Jun 2026 | R$ 122,000 | R$ 132,000 | R$ 143,000 |
| Jul 2026 | R$ 130,000 | R$ 144,500 | R$ 160,000 |
| Aug 2026 | R$ 135,000 | R$ 152,000 | R$ 170,000 |
| Sep 2026 | R$ 139,000 | R$ 159,000 | R$ 180,000 |

**Base Scenario 95% Confidence Interval (Sep 2026):** R$ 142,000 — R$ 176,000

**Sensitivity Analysis:** Revenue most sensitive to churn rate (1% change = R$ 8,500 impact by Sep)

---

## Example 3: Budget vs. Actual Variance Analysis

### Exemplo 3: Analise de Variacao Orcamento vs. Realizado

**EN:** Analyze Q1 2026 budget performance for the startup.

**PT-BR:** Analisar o desempenho orcamentario do Q1 2026 para a startup.

#### Step 1: Run budget analysis / Execute analise orcamentaria

```
/finAutopilot *budget-analysis
```

When prompted, provide:

```
Period: Q1 2026 (Jan-Mar)

Budget:
- Revenue: R$ 300,000
- COGS (hosting, infrastructure): R$ 30,000
- Payroll: R$ 135,000
- Marketing: R$ 45,000
- Office & Admin: R$ 27,000
- Software & Tools: R$ 9,000
- Total Expenses: R$ 246,000
- Net Income: R$ 54,000

Actual:
- Revenue: R$ 325,000
- COGS: R$ 32,500
- Payroll: R$ 135,000
- Marketing: R$ 38,000
- Office & Admin: R$ 25,500
- Software & Tools: R$ 8,350
- Total Expenses: R$ 239,350
- Net Income: R$ 85,650
```

#### Expected Output / Saida Esperada

The squad will produce a variance analysis showing:

| Line Item | Budget (R$) | Actual (R$) | Variance (R$) | Var % | F/U |
|-----------|------------|-------------|---------------|-------|-----|
| Revenue | 300,000 | 325,000 | +25,000 | +8.3% | F |
| COGS | 30,000 | 32,500 | -2,500 | -8.3% | U |
| Gross Profit | 270,000 | 292,500 | +22,500 | +8.3% | F |
| Payroll | 135,000 | 135,000 | 0 | 0% | - |
| Marketing | 45,000 | 38,000 | +7,000 | +15.6% | F |
| Office & Admin | 27,000 | 25,500 | +1,500 | +5.6% | F |
| Software | 9,000 | 8,350 | +650 | +7.2% | F |
| **Net Income** | **54,000** | **85,650** | **+31,650** | **+58.6%** | **F** |

**Key Insights:**
- Revenue exceeded budget by 8.3% — driven by faster-than-expected client acquisition
- Marketing underspend of 15.6% — investigate if campaigns were delayed or more efficient
- Net income 58.6% above budget — strong operational leverage

---

## Tips / Dicas

**EN:**
- Provide as much historical data as possible for better forecasts — 6+ months minimum.
- For reconciliation, include transaction references for accurate matching.
- Run anomaly detection before generating official reports.
- Use the month-end close workflow for a complete monthly financial review.
- Always have a qualified accountant review outputs before official use.

**PT-BR:**
- Forneca o maximo de dados historicos possivel para melhores previsoes — minimo 6 meses.
- Para reconciliacao, inclua referencias de transacao para matching preciso.
- Execute deteccao de anomalias antes de gerar relatorios oficiais.
- Use o workflow de fechamento mensal para uma revisao financeira mensal completa.
- Sempre tenha um contador qualificado revisando as saidas antes do uso oficial.

---

## Command Reference / Referencia de Comandos

| Command | Description / Descricao |
|---------|------------------------|
| `*reconcile` | Reconcile records / Reconciliar registros |
| `*forecast` | 3-scenario forecast / Previsao com 3 cenarios |
| `*financial-report` | Generate report / Gerar relatorio |
| `*anomaly-scan` | Detect anomalies / Detectar anomalias |
| `*budget-analysis` | Budget vs. actual / Orcamento vs. realizado |
| `*cash-flow` | Cash flow analysis / Analise de fluxo de caixa |
| `*help` | Show help / Mostrar ajuda |

---

> **REMINDER / LEMBRETE:** All outputs from this squad must be verified by a qualified financial professional before official use. / Todas as saidas deste squad devem ser verificadas por um profissional financeiro qualificado antes do uso oficial.
