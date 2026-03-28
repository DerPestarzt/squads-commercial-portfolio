# Compliance Guardian Squad

---

> **LEGAL DISCLAIMER / AVISO LEGAL**
>
> **EN:** This squad provides educational and operational guidance only. It does NOT replace professional legal counsel. All findings, policies, and documents generated must be validated by a qualified attorney before adoption or regulatory submission. The authors and Synkra assume no liability for decisions made based on this squad's outputs.
>
> **PT-BR:** Este squad fornece orientacao educacional e operacional apenas. Ele NAO substitui aconselhamento juridico profissional. Todos os achados, politicas e documentos gerados devem ser validados por um advogado qualificado antes da adocao ou submissao regulatoria. Os autores e a Synkra nao assumem responsabilidade por decisoes tomadas com base nas saidas deste squad.

---

**Price / Preco:** $79.99

---

## Overview / Visao Geral

**EN:** The Compliance Guardian Squad audits your organization's compliance posture against LGPD, GDPR, SOX, HIPAA, and PCI-DSS. It identifies regulatory gaps, classifies findings by severity, generates mandatory documentation (DPIAs, privacy policies, ROPA, incident response plans), and creates training materials for your team.

**PT-BR:** O Compliance Guardian Squad audita a postura de conformidade da sua organizacao em relacao a LGPD, GDPR, SOX, HIPAA e PCI-DSS. Ele identifica lacunas regulatorias, classifica achados por severidade, gera documentacao obrigatoria (DPIAs, politicas de privacidade, ROPA, planos de resposta a incidentes) e cria materiais de treinamento para sua equipe.

---

## Quick Start / Inicio Rapido

```bash
# Full compliance audit / Auditoria completa
/complianceGuard *audit

# Gap analysis for a specific regulation / Analise de gaps para regulacao especifica
/complianceGuard *gap-analysis

# Generate a DPIA / Gerar um DPIA
/complianceGuard *generate-dpia

# Draft a policy / Redigir uma politica
/complianceGuard *policy-draft

# Create incident response plan / Criar plano de resposta a incidentes
/complianceGuard *incident-response

# Generate training plan / Gerar plano de treinamento
/complianceGuard *training-plan

# Help / Ajuda
/complianceGuard *help
```

---

## Agents / Agentes

| Agent | Role / Funcao |
|-------|---------------|
| **compliance-chief** | Orchestrator — routes tasks to specialists / Orquestrador |
| **privacy-auditor** | Audits data flows, consent, legal bases, transfers / Audita fluxos de dados |
| **regulation-analyst** | Comparative regulatory analysis, obligation mapping / Analise regulatoria |
| **policy-writer** | Generates policies, DPIAs, ROPA, incident plans / Gera documentos |
| **compliance-trainer** | Training materials, quizzes, awareness calendar / Materiais de treinamento |

---

## Workflows / Fluxos de Trabalho

### Full Compliance Audit (~15 min)
```
regulation-analyst → privacy-auditor → gap-analysis → policy-writer → compliance-trainer
```

### Quick DPIA (~8 min)
```
privacy-auditor → regulation-analyst → policy-writer
```

---

## Supported Regulations / Regulacoes Suportadas

| Regulation | Jurisdiction | Key Focus |
|-----------|-------------|-----------|
| LGPD | Brazil | Data protection, ANPD compliance |
| GDPR | EU/EEA | Data protection, DPA compliance |
| SOX | USA | Financial reporting controls |
| HIPAA | USA | Health data protection |
| PCI-DSS | Global | Payment card data security |

---

## Output Severity Levels / Niveis de Severidade

| Level | Description / Descricao |
|-------|------------------------|
| CRITICAL | Immediate regulatory violation with penalty risk / Violacao imediata |
| HIGH | Significant gap with enforcement exposure / Lacuna significativa |
| MEDIUM | Notable gap with moderate risk / Lacuna notavel |
| LOW | Minor gap with limited risk / Lacuna menor |
| INFORMATIONAL | Best practice recommendation / Recomendacao de melhores praticas |

---

## Guardrails / Salvaguardas

This squad operates under **TIER 3 MAXIMUM** guardrails:

- Every output includes mandatory legal disclaimers
- No definitive legal opinions are provided
- All documents are marked as DRAFT requiring legal review
- Specific regulatory articles are cited for all assertions
- Confidence levels are stated for all findings
- No actual personal data is processed or stored

---

## File Structure / Estrutura de Arquivos

```
compliance-guardian-squad/
├── squad.yaml
├── config.yaml
├── README.md
├── user-guide.md
├── agents/
│   ├── compliance-chief.md
│   ├── privacy-auditor.md
│   ├── regulation-analyst.md
│   ├── policy-writer.md
│   └── compliance-trainer.md
├── tasks/
│   ├── compliance-audit.md
│   ├── gap-analysis.md
│   ├── generate-dpia.md
│   ├── policy-generation.md
│   └── incident-response-plan.md
├── workflows/
│   ├── full-compliance-audit.md
│   └── quick-dpia.md
├── data/
│   ├── lgpd-reference.md
│   ├── gdpr-reference.md
│   └── compliance-templates.md
├── templates/
│   ├── audit-report-tmpl.md
│   └── dpia-tmpl.md
└── checklists/
    └── compliance-quality.md
```

---

> **REMINDER / LEMBRETE:** All outputs from this squad must be reviewed by qualified legal counsel before adoption. / Todas as saidas deste squad devem ser revisadas por um advogado qualificado antes da adocao.
