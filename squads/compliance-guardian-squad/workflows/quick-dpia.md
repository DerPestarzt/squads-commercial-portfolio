# Workflow: Quick DPIA

## Overview

Generate a Data Protection Impact Assessment for a single specific project or system.

**Estimated Duration:** < 8 minutes

---

## Pipeline

```
privacy-auditor (data flow) → regulation-analyst (legal basis) → policy-writer (DPIA document)
```

---

## Phases

### Phase 1: Data Flow Analysis (privacy-auditor) — ~3 min

**Objective:** Map the project's data processing activities.

**Steps:**
1. Identify personal data categories collected by the project.
2. Map data flows: collection, processing, storage, sharing, deletion.
3. Identify data subjects and recipients.
4. Document international transfers if applicable.
5. Assess current security measures.

**Output:** Data flow map + processing inventory

**Gate:** Proceed when all data flows are mapped.

---

### Phase 2: Legal Basis and Risk (regulation-analyst) — ~2 min

**Objective:** Determine legal bases and assess regulatory risk.

**Steps:**
1. Identify legal basis for each processing activity.
2. Assess necessity and proportionality.
3. Determine if DPIA is mandatory (GDPR Art. 35 / LGPD high-risk criteria).
4. Identify specific risks to data subjects' rights and freedoms.

**Output:** Legal basis mapping + risk identification

**Gate:** Proceed when legal bases are established and risks identified.

---

### Phase 3: DPIA Document (policy-writer) — ~3 min

**Objective:** Compile the complete DPIA document.

**Steps:**
1. Assemble project description and processing details.
2. Document necessity and proportionality assessment.
3. Complete risk assessment with likelihood and severity scoring.
4. Define mitigation measures for each identified risk.
5. Calculate residual risk after mitigation.
6. Include DPO consultation section.
7. Add sign-off and review sections.

**Output:** Complete DPIA document following ANPD/ICO model

**Gate:** Complete when DPIA has all mandatory sections.

---

## Final Output

1. **Complete DPIA Document** — Ready for DPO and legal review
2. **Risk Summary** — One-page risk overview with mitigation status

---

## Quality Gates

- [ ] Mandatory disclaimer present
- [ ] ANPD/ICO methodology followed
- [ ] All processing activities documented with legal basis
- [ ] Risk scoring uses consistent methodology
- [ ] Mitigation measures are specific and actionable
- [ ] DPO consultation section included
- [ ] Professional legal review recommended
