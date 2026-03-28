---
task: generateDpia()
responsavel: "Penelope"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: project_description
    tipo: string
    obrigatorio: true
  - nome: data_types
    tipo: string
    obrigatorio: true
  - nome: processing_purposes
    tipo: string
    obrigatorio: true
Saida:
  - nome: dpia_document
    tipo: string
    obrigatorio: true
Checklist:
  - Validate project description and data types
  - Assess necessity and proportionality
  - Identify and evaluate risks to data subjects
  - Generate complete DPIA following ANPD/ICO methodology
---

# Task: Generate DPIA

## Overview

Generate a complete Data Protection Impact Assessment (DPIA) following the ANPD/ICO model for a project or system that processes personal data.

---

## Input

| Field | Required | Description |
|-------|----------|-------------|
| `project_description` | YES | Description of the project or system treating personal data |
| `data_types` | YES | Types of personal data processed |
| `processing_purposes` | YES | Purposes of data processing |
| `data_subjects` | NO | Categories of data subjects (employees, customers, etc.) |
| `technologies` | NO | Technologies and platforms used |
| `third_parties` | NO | Third parties involved in processing |
| `existing_safeguards` | NO | Current security and privacy measures |

---

## Execution Steps

1. **Context Gathering** — Collect all relevant information about the project/system.
2. **Data Flow Mapping** — Route to privacy-auditor to map data flows within the project.
3. **Necessity Assessment** — Evaluate whether processing is necessary and proportionate.
4. **Risk Identification** — Identify risks to data subjects' rights and freedoms.
5. **Risk Assessment** — Score risks by likelihood and severity.
6. **Mitigation Measures** — Define measures to address identified risks.
7. **Residual Risk Evaluation** — Assess remaining risk after mitigation.
8. **DPO Consultation** — Include DPO consultation section.
9. **Document Assembly** — Compile the complete DPIA document.

---

## Output

### Complete DPIA Document

Following ANPD/ICO methodology:

1. **Project Description**
   - Name and nature of the project
   - Data controller and processor identification
   - DPO contact information

2. **Data Processing Description**
   - Nature of processing
   - Scope and context
   - Purposes
   - Categories of personal data
   - Categories of data subjects
   - Recipients
   - Retention periods
   - Data flow diagram

3. **Necessity and Proportionality Assessment**
   - Legal basis for processing (LGPD Art. 7 / GDPR Art. 6)
   - Purpose limitation compliance
   - Data minimization assessment
   - Accuracy measures
   - Storage limitation compliance

4. **Risk Assessment**

   | Risk | Description | Likelihood | Severity | Risk Level |
   |------|-----------|-----------|----------|------------|
   | R1   | ...       | 1-5       | 1-5      | Score      |

5. **Mitigation Measures**

   | Risk | Measure | Type | Residual Risk | Status |
   |------|---------|------|--------------|--------|
   | R1   | ...     | Technical/Organizational | Score | Planned/Implemented |

6. **DPO Consultation**
   - DPO opinion section: [TO BE COMPLETED]
   - Supervisory authority consultation required: YES/NO (with justification)

7. **Decision and Sign-off**
   - Approval section: [TO BE COMPLETED]
   - Review date: [TO BE COMPLETED]

---

## Quality Criteria

- [ ] Mandatory disclaimer present at top and bottom
- [ ] ANPD/ICO methodology followed
- [ ] All processing activities documented
- [ ] Legal basis cited for each processing activity
- [ ] Risk assessment uses consistent scoring methodology
- [ ] Mitigation measures are specific and actionable
- [ ] Residual risks evaluated
- [ ] DPO consultation section included
- [ ] Sign-off and review sections present
- [ ] Professional legal review recommended
