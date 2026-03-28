# Customer Success Squad — User Guide / Guia do Usuario

---

## Table of Contents / Indice

1. [Getting Started / Inicio](#1-getting-started)
2. [Workflows / Fluxos de Trabalho](#2-workflows)
3. [Agent Deep Dives / Agentes em Detalhe](#3-agent-deep-dives)
4. [Best Practices / Melhores Praticas](#4-best-practices)
5. [FAQ / Perguntas Frequentes](#5-faq)
6. [Troubleshooting / Solucao de Problemas](#6-troubleshooting)

---

## 1. Getting Started

### EN

#### Prerequisites
- Access to the Synkra AIOX platform
- Customer data available (usage metrics, support history, survey scores)
- Basic understanding of Customer Success terminology

#### First Steps

1. **Activate the squad** using the slash prefix:
   ```
   /csSuccess
   ```

2. **Meet Sierra**, your CS Chief. She will greet you and offer commands.

3. **Run your first health check:**
   ```
   *health-check
   ```
   Provide customer information when prompted. You can give structured data
   (metrics, scores) or a free-text description of the customer's situation.

4. **Review the scorecard** and decide on next steps. Sierra will recommend
   follow-up actions based on the health score zone.

#### Input Tips
- **More data = better scores.** Include usage metrics, support history, and
  survey scores when available.
- **Free text works.** You can describe the customer situation in natural
  language and the agents will extract what they need.
- **Batch mode available.** For portfolio analysis, provide multiple customer
  records to `*churn-analysis`.

### PT-BR

#### Pre-requisitos
- Acesso a plataforma Synkra AIOX
- Dados do cliente disponiveis (metricas de uso, historico de suporte, scores de pesquisa)
- Conhecimento basico de terminologia de Customer Success

#### Primeiros Passos

1. **Ative o squad** usando o prefixo de slash:
   ```
   /csSuccess
   ```

2. **Conheca Sierra**, sua CS Chief. Ela vai cumprimentar e oferecer comandos.

3. **Execute seu primeiro health check:**
   ```
   *health-check
   ```
   Forneca informacoes do cliente quando solicitado. Voce pode dar dados
   estruturados (metricas, scores) ou uma descricao em texto livre.

4. **Revise o scorecard** e decida os proximos passos. Sierra recomendara
   acoes de follow-up baseadas na zona do health score.

---

## 2. Workflows

### Workflow 1: Proactive CS (< 10 min)

**EN:**

This is the primary workflow for identifying and addressing at-risk customers.
It chains three phases automatically based on results.

**Example Session:**

```
User: /csSuccess *health-check

Sierra: Welcome! Please provide customer data for the health assessment.

User: Customer: DataFlow Systems
      - 450 users, down from 500 last quarter
      - Feature adoption: 45% (was 55%)
      - 5 support tickets, 1 P1 escalation
      - NPS: 5 (was 7)
      - They mentioned looking at competitors

Halo: ## Health Scorecard: DataFlow Systems
      **Overall Score: 38/100** | Zone: YELLOW (At Risk)
      **Trend:** Declining (-15 pts from last quarter)

      [Full scorecard with dimension breakdown...]

      Would you like me to run a churn risk analysis? (Recommended)

User: Yes, proceed

Cassandra: ## Churn Risk Analysis: DataFlow Systems
           **Risk Level: HIGH** | Confidence: 72%
           **Predicted Timeline:** Churn within 60 days

           Detected Signals:
           1. Usage decline (450→500, -10%)
           2. Feature adoption regression (55%→45%)
           3. Competitor evaluation initiated
           4. NPS decline (7→5)

           Shall I generate a retention playbook?

User: Yes

Remy: ## Retention Playbook: DataFlow Systems
      **Template:** Competitive Defense + Declining Usage (hybrid)

      Phase 1 (Days 1-3): Executive outreach + competitive positioning
      Phase 2 (Days 4-14): Value demonstration + adoption workshop
      Phase 3 (Days 15-30): Lock-in strategy + renewal discussion

      [Full playbook with talking points, actions, success metrics...]
```

**PT-BR:**

Este e o workflow principal para identificar e abordar clientes em risco.
Encadeia tres fases automaticamente baseado nos resultados.

**Fluxo:**
```
*health-check → [se amarelo/vermelho] → *churn-analysis → [se alto/critico] → *retention-playbook
```

---

### Workflow 2: QBR Prep (< 8 min)

**EN:**

Generates a complete Quarterly Business Review document from context and metrics.

**Example Session:**

```
User: /csSuccess *qbr-report

Sierra: Let's prepare a QBR. Please provide customer details and metrics.

User: QBR for CloudNative Corp, Q1 2026
      Enterprise customer, $180K ARR, 18 months in
      450/500 active users, 75% feature adoption
      12 support tickets (3 P1), avg resolution 24h
      NPS: 7, CSAT: 82%
      Goals: reduce deployment time 40%, improve dev productivity
      Last QBR: agreed on analytics adoption plan, 3/5 milestones met

Quinn: ## Quarterly Business Review: CloudNative Corp
       **Q1 2026 | Enterprise | $180K ARR**

       ### Executive Summary
       CloudNative Corp had a productive Q1 with strong utilization (90%)...

       ### Value Delivered
       - Deployment time reduced 28% (target: 40%) — on track
       - 3 of 5 milestones from last QBR achieved
       [...]

       ### ROI Analysis
       Estimated ROI: 185% based on time savings and productivity gains
       [...]

       [Full 8-section QBR document...]
```

**PT-BR:**

Gera um documento completo de QBR a partir de contexto e metricas.

**Modos de apresentacao:**
- **full** — QBR completo com todas as 8 secoes
- **executive** — Resumo executivo de 1 pagina
- **data** — Tabelas de metricas detalhadas
- **talking** — Guia de conversa em bullet points

---

## 3. Agent Deep Dives

### Sierra (CS Chief) — The Orchestrator

**When to use:** Always start with Sierra. She routes your requests to the
right specialist and manages workflow transitions.

**Strengths:**
- Portfolio-level strategic thinking
- Workflow orchestration and sequencing
- Executive-level communication
- Triage and prioritization

**Best for:** Initial requests, multi-step workflows, when unsure which
agent to use.

---

### Halo (Health Scorer) — The Analyst

**When to use:** When you need a quantified health assessment for any customer.

**Strengths:**
- Multidimensional scoring with weighted methodology
- Trend analysis across 30/60/90-day windows
- Benchmark comparison against segment averages
- Graceful handling of incomplete data

**Best for:** Regular health check-ins, portfolio reviews, pre-QBR metrics.

**Tips:**
- Provide as many data points as possible for higher confidence scoring
- Include time-series data for better trend analysis
- Specify the customer segment for benchmark comparisons

---

### Cassandra (Churn Predictor) — The Early Warning System

**When to use:** When health scores indicate risk, or when you suspect a
customer may be trending toward churn.

**Strengths:**
- Pattern recognition across 15+ churn signals
- Probability-based risk scoring with confidence levels
- Timeline prediction for intervention planning
- Portfolio mode for bulk risk analysis

**Best for:** At-risk account triage, portfolio risk review, renewal prep.

**Tips:**
- Feed health scorecard results for highest accuracy
- Include qualitative signals (competitor mentions, sponsor changes)
- Use portfolio mode quarterly for proactive risk scanning

---

### Remy (Retention Strategist) — The Relationship Builder

**When to use:** When a customer is at medium, high, or critical churn risk.

**Strengths:**
- 5 battle-tested playbook templates
- Personalized talking points and scripts
- Tiered concession frameworks
- Measurable success criteria

**Best for:** At-risk intervention planning, renewal rescue, competitive defense.

**Tips:**
- Always provide risk level and drivers for best playbook selection
- Include stakeholder information for relationship-aware strategies
- Mention previous retention attempts to avoid repeating tactics

---

### Quinn (QBR Builder) — The Storyteller

**When to use:** When preparing for a quarterly business review meeting.

**Strengths:**
- 8-section comprehensive QBR structure
- Transparent ROI calculation methodology
- Expansion opportunity identification
- 4 presentation modes for different audiences

**Best for:** QBR preparation, value documentation, executive presentations.

**Tips:**
- Provide customer goals to tie value back to their priorities
- Include previous QBR outcomes for continuity
- Specify presentation mode based on your audience

---

## 4. Best Practices

### EN

1. **Start with health scoring.** Always assess health before jumping to
   churn analysis. The health score provides essential context.

2. **Use the full workflow.** The proactive-cs workflow chains agents
   intelligently. Let it guide you through the right sequence.

3. **Provide rich context.** The more data you provide, the more accurate
   and actionable the outputs will be.

4. **Review and customize.** Agent outputs are drafts. Always add your
   personal knowledge of the customer before presenting.

5. **Run regular portfolio scans.** Use `*churn-analysis` in portfolio mode
   quarterly to catch risks early.

6. **Prepare QBRs early.** Run `*qbr-report` at least a week before the
   meeting to allow time for customization.

7. **Track playbook execution.** Use success metrics from retention playbooks
   to measure effectiveness.

### PT-BR

1. **Comece com health scoring.** Sempre avalie a saude antes de pular para
   analise de churn.

2. **Use o workflow completo.** O workflow proactive-cs encadeia agentes
   inteligentemente.

3. **Forneca contexto rico.** Mais dados = resultados mais precisos e acionaveis.

4. **Revise e personalize.** Outputs dos agentes sao rascunhos. Adicione seu
   conhecimento pessoal do cliente.

5. **Execute scans de portfolio regularmente.** Use `*churn-analysis` em modo
   portfolio trimestralmente.

6. **Prepare QBRs com antecedencia.** Execute `*qbr-report` pelo menos uma
   semana antes da reuniao.

7. **Acompanhe execucao de playbooks.** Use metricas de sucesso para medir
   efetividade.

---

## 5. FAQ

### EN

**Q: How accurate is the health score?**
A: Accuracy depends on data quality. With all 5 dimensions populated, the
score has high predictive value. With partial data, confidence is adjusted
and flagged transparently.

**Q: Can I use this for non-SaaS products?**
A: Yes. Adjust the `product_type` in config.yaml. The scoring methodology
adapts to different business models, though SaaS is the default optimization.

**Q: How often should I run health checks?**
A: Monthly for enterprise accounts, quarterly for mid-market, and quarterly
portfolio scans for SMB.

**Q: Can I customize the health score weights?**
A: Yes. Edit the `health_dimensions` weights in config.yaml. Ensure weights
sum to 1.0.

**Q: What if I don't have NPS/CSAT data?**
A: The system adjusts weights proportionally across available dimensions and
marks NPS/CSAT as a data gap.

**Q: Can multiple team members use the squad?**
A: Yes. The squad is workspace-wide. All CSMs can run commands independently.

### PT-BR

**P: Quao preciso e o health score?**
R: A precisao depende da qualidade dos dados. Com todas as 5 dimensoes
preenchidas, o score tem alto valor preditivo.

**P: Posso usar para produtos nao-SaaS?**
R: Sim. Ajuste o `product_type` no config.yaml. A metodologia se adapta a
diferentes modelos de negocio.

**P: Com que frequencia devo rodar health checks?**
R: Mensalmente para enterprise, trimestralmente para mid-market, e scans
de portfolio trimestrais para SMB.

**P: Posso customizar os pesos do health score?**
R: Sim. Edite os pesos em `health_dimensions` no config.yaml. Garanta que
a soma dos pesos seja 1.0.

---

## 6. Troubleshooting

### Common Issues / Problemas Comuns

**Issue:** Health score shows "insufficient data" for all dimensions
**Solution / Solucao:** Provide at least customer name and a description of
usage patterns. The minimum viable input is a qualitative description.

**Issue:** Churn analysis confidence is very low (< 30%)
**Solution / Solucao:** Feed the health scorecard output into the churn
analysis. Run `*health-check` first, then `*churn-analysis`.

**Issue:** Retention playbook seems generic
**Solution / Solucao:** Provide more context: stakeholder names and roles,
specific risk drivers, relationship history, previous retention attempts.

**Issue:** QBR ROI section shows "cannot calculate"
**Solution / Solucao:** Provide either quantified benefits or a description
of value the customer has received. Quinn can estimate ROI from qualitative
descriptions but needs some value data.

**Issue:** Portfolio analysis takes too long
**Solution / Solucao:** Reduce the number of accounts per batch. Recommended:
20-30 accounts per portfolio analysis run.

### Getting Help / Obtendo Ajuda

- Run `*help` for a list of all available commands
- Check `data/cs-frameworks.md` for methodology details
- Review `config.yaml` for customizable settings

---

*Synkra AIOX | Customer Success Squad User Guide v1.0.0*
