# Compliance Guardian Squad — User Guide

---

> **LEGAL DISCLAIMER / AVISO LEGAL**
>
> **EN:** This squad provides educational and operational guidance only. It does NOT replace professional legal counsel. All findings, policies, and documents generated must be validated by a qualified attorney before adoption or regulatory submission. The authors and Synkra assume no liability for decisions made based on this squad's outputs.
>
> **PT-BR:** Este squad fornece orientacao educacional e operacional apenas. Ele NAO substitui aconselhamento juridico profissional. Todos os achados, politicas e documentos gerados devem ser validados por um advogado qualificado antes da adocao ou submissao regulatoria. Os autores e a Synkra nao assumem responsabilidade por decisoes tomadas com base nas saidas deste squad.

---

## Getting Started / Comecando

### Prerequisites / Pre-requisitos

**EN:** No special setup required. The squad works with natural language descriptions of your organization, data practices, and systems.

**PT-BR:** Nenhuma configuracao especial necessaria. O squad trabalha com descricoes em linguagem natural da sua organizacao, praticas de dados e sistemas.

### Activation / Ativacao

```bash
/complianceGuard *help
```

---

## Example 1: LGPD Compliance for a Brazilian Startup

### Exemplo 1: Conformidade LGPD para uma Startup Brasileira

**EN:** A SaaS startup based in Sao Paulo that collects customer names, emails, and usage data needs to assess its LGPD compliance.

**PT-BR:** Uma startup SaaS baseada em Sao Paulo que coleta nomes, emails e dados de uso de clientes precisa avaliar sua conformidade com a LGPD.

#### Step 1: Run the audit / Execute a auditoria

```
/complianceGuard *audit
```

When prompted, provide:

```
Organization: TechStart Ltda, a B2B SaaS startup with 25 employees based
in Sao Paulo, Brazil. We provide project management software.

Data treated: Customer names, email addresses, phone numbers, company names,
project data, usage analytics, IP addresses, browser cookies.

Systems: Web application (AWS us-east-1), PostgreSQL database (AWS),
Google Analytics, Mailchimp for marketing emails, Stripe for payments.
```

#### Expected Output / Saida Esperada

The squad will produce:

1. **Compliance Matrix** — All applicable LGPD articles mapped to your operations
2. **Audit Report** — Findings such as:
   - [CRITICAL] No DPO appointed (LGPD Art. 41)
   - [HIGH] No ROPA maintained (LGPD Art. 37)
   - [HIGH] International transfer to US without adequate safeguards (LGPD Art. 33)
   - [MEDIUM] Privacy policy missing mandatory sections (LGPD Art. 9)
   - [MEDIUM] No consent mechanism for marketing emails (LGPD Art. 7, I)
3. **Remediation Roadmap** — Prioritized actions with timelines
4. **Draft Policies** — Privacy policy and cookie policy drafts

#### Step 2: Generate gap analysis / Gerar analise de gaps

```
/complianceGuard *gap-analysis
```

Provide:
```
Target regulation: LGPD
Current state: We have a basic privacy policy on our website but no DPO,
no ROPA, no formal consent mechanism, and no incident response plan.
```

---

## Example 2: DPIA for an HR System

### Exemplo 2: DPIA para um Sistema de RH

**EN:** A company is implementing a new HR system that processes employee sensitive data including health information and biometrics for access control.

**PT-BR:** Uma empresa esta implementando um novo sistema de RH que processa dados sensiveis de funcionarios incluindo informacoes de saude e biometria para controle de acesso.

#### Step 1: Generate the DPIA / Gerar o DPIA

```
/complianceGuard *generate-dpia
```

When prompted, provide:

```
Project: New HR Management System "PeopleHub"

Data types: Employee names, addresses, CPF/tax IDs, salary information,
bank account details, health certificates, medical leave records,
fingerprint data for building access, performance reviews, disciplinary records.

Processing purposes:
- Payroll processing
- Benefits administration
- Building access control (biometric)
- Performance management
- Legal compliance (labor law records)

Data subjects: ~500 employees, ~50 contractors

Technologies: Cloud-based SaaS (hosted in Brazil), biometric readers at
office entrances, integration with payroll provider and health insurance.

Third parties: Payroll provider (ADP), health insurance (SulAmerica),
building security system vendor.

Existing safeguards: Role-based access control, encrypted database,
VPN for remote access.
```

#### Expected Output / Saida Esperada

A complete DPIA document including:

1. **Project Description** — Full system overview with data flows
2. **Necessity Assessment** — Legal basis for each processing purpose:
   - Payroll: Legal obligation (LGPD Art. 7, II — labor law)
   - Biometrics: Consent (LGPD Art. 11, I — sensitive data)
   - Performance: Legitimate interest (LGPD Art. 7, IX)
3. **Risk Assessment** — Scored risks such as:
   - R1: Unauthorized access to health data (Likelihood: 3, Severity: 5, Score: 15 HIGH)
   - R2: Biometric data breach (Likelihood: 2, Severity: 5, Score: 10 HIGH)
   - R3: Excessive data collection (Likelihood: 3, Severity: 3, Score: 9 MEDIUM)
4. **Mitigation Measures** — Specific controls for each risk
5. **Residual Risk Summary** — Post-mitigation risk levels
6. **DPO Consultation Section** — Ready for DPO sign-off

---

## Example 3: GDPR Compliance for E-commerce

### Exemplo 3: Conformidade GDPR para E-commerce

**EN:** A Brazilian e-commerce company expanding to the EU needs to understand GDPR obligations and generate required documentation.

**PT-BR:** Uma empresa brasileira de e-commerce expandindo para a UE precisa entender as obrigacoes do GDPR e gerar a documentacao necessaria.

#### Step 1: Run cross-regulation gap analysis / Analise de gaps entre regulacoes

```
/complianceGuard *gap-analysis
```

When prompted, provide:

```
Target regulation: GDPR
Current compliance state: We are LGPD-compliant with DPO appointed,
ROPA maintained, privacy policy in place, and consent mechanism for marketing.
We now need to understand additional GDPR obligations for EU expansion.

Organization: Brazilian e-commerce with 200 employees, selling physical
products to EU consumers through our website. Processing EU customer
names, addresses, payment data, purchase history, browsing behavior.
```

#### Expected Output / Saida Esperada

1. **Gap Matrix** showing LGPD-to-GDPR gaps:

   | Obligation | LGPD Status | GDPR Requirement | Gap |
   |-----------|-------------|-------------------|-----|
   | EU Representative | N/A | Art. 27 — Required | YES — Must appoint EU representative |
   | Lead Supervisory Authority | N/A | Art. 56 — Required | YES — Must identify lead DPA |
   | Right to portability format | Partial | Art. 20 — Machine-readable | PARTIAL — Verify format |
   | Cookie consent (ePrivacy) | Basic | Directive 2002/58/EC | YES — Granular consent needed |
   | Transfer mechanism (BR→EU→BR) | SCCs in place | Art. 46(2)(c) — SCCs | VERIFY — Ensure updated SCCs |

2. **Pending Obligations** — Prioritized by risk
3. **Remediation Plan** — Specific actions for EU compliance

#### Step 2: Generate required policies / Gerar politicas necessarias

```
/complianceGuard *policy-draft
```

Provide:
```
Policy type: privacy
Organization: E-commerce company operating in Brazil and EU
Target audience: External (EU customers)
Applicable regulations: GDPR, LGPD
```

The squad will generate a dual-jurisdiction privacy policy covering both LGPD and GDPR requirements.

#### Step 3: Create training plan / Criar plano de treinamento

```
/complianceGuard *training-plan
```

Provide:
```
Target audience: Customer service team handling EU customer data
Topics: GDPR data subject rights, consent management, data breach reporting
```

---

## Tips / Dicas

**EN:**
- Be as specific as possible about your data practices — more detail leads to better findings.
- Run a full audit first, then use gap analysis for specific regulations.
- Always have generated policies reviewed by your legal team before publishing.
- Use the training materials to prepare your team, but customize examples to your context.
- Re-run audits periodically as your data practices evolve.

**PT-BR:**
- Seja o mais especifico possivel sobre suas praticas de dados — mais detalhes levam a melhores achados.
- Execute uma auditoria completa primeiro, depois use gap analysis para regulacoes especificas.
- Sempre tenha as politicas geradas revisadas pela sua equipe juridica antes de publicar.
- Use os materiais de treinamento para preparar sua equipe, mas personalize os exemplos ao seu contexto.
- Reexecute auditorias periodicamente conforme suas praticas de dados evoluem.

---

## Command Reference / Referencia de Comandos

| Command | Description / Descricao |
|---------|------------------------|
| `*audit` | Full compliance audit / Auditoria completa |
| `*gap-analysis` | Gap analysis for a regulation / Analise de gaps |
| `*generate-dpia` | Generate DPIA / Gerar DPIA |
| `*policy-draft` | Draft a policy / Redigir politica |
| `*incident-response` | Incident response plan / Plano de resposta |
| `*training-plan` | Training materials / Materiais de treinamento |
| `*help` | Show help / Mostrar ajuda |

---

> **REMINDER / LEMBRETE:** All outputs from this squad must be reviewed by qualified legal counsel before adoption. / Todas as saidas deste squad devem ser revisadas por um advogado qualificado antes da adocao.
