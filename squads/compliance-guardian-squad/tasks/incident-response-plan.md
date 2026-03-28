---
task: incidentResponsePlan()
responsavel: "Penelope"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: organization_type
    tipo: string
    obrigatorio: true
  - nome: data_treated
    tipo: string
    obrigatorio: true
Saida:
  - nome: incident_response_plan
    tipo: string
    obrigatorio: true
Checklist:
  - Validate organization type and data categories
  - Define incident classification and escalation procedures
  - Include 72-hour GDPR notification workflow
  - Verify LGPD ANPD notification procedures included
---

# Task: Incident Response Plan

## Overview

Generate a comprehensive data breach incident response plan with the 72-hour GDPR notification workflow and LGPD ANPD notification procedures.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `organization_type` | YES | Type and size of organization |
| `data_treated` | YES | Types of personal data processed by the organization |
| `systems` | NO | Key systems and infrastructure |
| `team_structure` | NO | Available incident response team roles |
| `existing_procedures` | NO | Current incident response procedures |
| `third_party_processors` | NO | Third parties involved in data processing |

---

## Execution Steps

1. **Context Assessment** — Understand the organization's data landscape and risk profile.
2. **Regulatory Requirements** — Map notification obligations by regulation and jurisdiction.
3. **Team Structure** — Define incident response team roles and responsibilities.
4. **Phase Definition** — Build out each incident response phase.
5. **Notification Workflows** — Create 72-hour GDPR and LGPD notification procedures.
6. **Communication Templates** — Draft notification templates for all audiences.
7. **Testing Plan** — Define tabletop exercise and drill schedule.
8. **Document Assembly** — Compile the complete incident response plan.

---

## Output

### Incident Response Plan

1. **Purpose and Scope**
   - Objectives of the plan
   - Definition of a personal data breach (GDPR Art. 4(12) / LGPD Art. 46)
   - Types of incidents covered
   - Applicable regulations

2. **Incident Response Team**
   - Roles: Incident Lead, DPO, Legal, IT Security, Communications, Management
   - Contact details: [TO BE COMPLETED]
   - Escalation matrix
   - External contacts (regulators, law enforcement, forensics)

3. **Phase 1: Detection and Identification** (0-4 hours)
   - Detection sources (monitoring, reports, third-party notification)
   - Initial triage checklist
   - Severity classification (P1/P2/P3/P4)
   - Incident logging requirements

4. **Phase 2: Assessment and Containment** (4-24 hours)
   - Impact assessment framework
   - Data subjects affected estimation
   - Containment actions by incident type
   - Evidence preservation procedures
   - Risk-to-rights assessment (GDPR Art. 33(1))

5. **Phase 3: Notification** (24-72 hours)

   **72-Hour GDPR Notification Workflow:**
   - Hour 0-24: Assessment and documentation
   - Hour 24-48: Supervisory authority notification preparation (GDPR Art. 33)
   - Hour 48-72: Supervisory authority notification submission
   - Data subject notification assessment (GDPR Art. 34 — high risk to rights)
   - Content requirements per Art. 33(3): nature, DPO contact, consequences, measures

   **LGPD ANPD Notification:**
   - Notification to ANPD within reasonable timeframe (LGPD Art. 48)
   - Content: nature of data, affected subjects, measures taken, risks
   - Data subject notification (LGPD Art. 48, Section 1)

   **Other Regulatory Notifications:**
   - HIPAA: 60-day notification to HHS (45 CFR 164.408)
   - PCI-DSS: Card brand notification requirements
   - SOX: Material weakness reporting

6. **Phase 4: Eradication and Recovery** (72+ hours)
   - Root cause analysis
   - System remediation
   - Service restoration
   - Monitoring for recurrence

7. **Phase 5: Post-Incident Review** (within 30 days)
   - Lessons learned meeting
   - Plan update requirements
   - Documentation and record-keeping (GDPR Art. 33(5))
   - Regulatory follow-up

8. **Communication Templates**
   - Supervisory authority notification template
   - Data subject notification template
   - Internal communication template
   - Media statement template (if applicable)

9. **Testing and Maintenance**
   - Tabletop exercise schedule (minimum: annually)
   - Plan review and update triggers
   - Training requirements for incident response team

---

## Quality Criteria

- [ ] Mandatory disclaimer present at top and bottom
- [ ] 72-hour GDPR notification workflow clearly defined
- [ ] LGPD ANPD notification procedures included
- [ ] All phases have clear timelines and responsibilities
- [ ] Communication templates provided for all audiences
- [ ] Severity classification system defined
- [ ] Escalation matrix included
- [ ] Testing and maintenance schedule included
- [ ] Regulatory articles cited for each obligation
- [ ] Professional legal review recommended
