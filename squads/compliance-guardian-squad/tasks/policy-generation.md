---
task: policyGeneration()
responsavel: "Penelope"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: policy_type
    tipo: string
    obrigatorio: true
  - nome: organization_context
    tipo: string
    obrigatorio: true
Saida:
  - nome: policy_document
    tipo: string
    obrigatorio: true
Checklist:
  - Validate policy type and organization context
  - Include all mandatory regulatory sections
  - Adapt language to jurisdiction requirements
  - Verify completeness against policy template
---

# Task: Policy Generation

## Overview

Generate a professional compliance policy document with all mandatory sections required by applicable regulations.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `policy_type` | YES | Type of policy (privacy, cookies, retention, data-sharing, acceptable-use, incident-response) |
| `organization_context` | YES | Organization name, industry, size, jurisdiction |
| `applicable_regulations` | NO | Regulations to comply with (default: all configured) |
| `target_audience` | NO | Internal, external, or both |
| `existing_policy` | NO | Current policy to update/replace |
| `specific_requirements` | NO | Additional requirements to incorporate |

---

## Execution Steps

1. **Requirements Gathering** — Identify mandatory sections for the policy type and applicable regulations.
2. **Regulatory Check** — Route to regulation-analyst for applicable article requirements.
3. **Template Selection** — Select the appropriate policy template.
4. **Content Generation** — Draft all sections with regulatory citations.
5. **Completeness Check** — Verify all mandatory sections are present.
6. **Review Markers** — Flag sections requiring organization-specific customization.
7. **Metadata Addition** — Add version control, review dates, and approval workflow.

---

## Output

### Professional Policy Document

Includes:

1. **Document Metadata**
   - Title, version, effective date, review date
   - Author, reviewer, approver fields
   - Applicable regulations
   - Review status: DRAFT

2. **Mandatory Sections** (vary by policy type)

   **Privacy Policy:**
   - Identity and contact details of the controller (LGPD Art. 9 / GDPR Art. 13)
   - DPO contact information (LGPD Art. 41 / GDPR Art. 37)
   - Purposes of processing (LGPD Art. 9, I / GDPR Art. 13(1)(c))
   - Legal bases for processing (LGPD Art. 7 / GDPR Art. 6)
   - Categories of personal data processed
   - Data subject rights (LGPD Art. 18 / GDPR Arts. 15-22)
   - Data retention periods (LGPD Art. 16 / GDPR Art. 13(2)(a))
   - International transfers (LGPD Art. 33 / GDPR Ch. V)
   - Security measures (LGPD Art. 46 / GDPR Art. 32)
   - Cookie usage and consent
   - Policy update procedures
   - Contact information and complaints

   **Other policy types** follow their respective regulatory requirements.

3. **Action Items** — Sections marked [ACTION REQUIRED] or [TO BE COMPLETED]
4. **Review and Approval Workflow** — Sign-off blocks

---

## Quality Criteria

- [ ] Mandatory disclaimer present at top and bottom
- [ ] All mandatory sections present for the policy type
- [ ] Every section cites the regulatory article requiring it
- [ ] Organization-specific fields marked [TO BE COMPLETED]
- [ ] Version control metadata complete
- [ ] Review and approval workflow included
- [ ] Professional legal format maintained
- [ ] Professional legal review recommended
