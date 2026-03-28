# DPIA Document Template

---

```markdown
---
Document: Data Protection Impact Assessment (DPIA)
Version: [X.Y]
Date: [YYYY-MM-DD]
Author: Compliance Guardian Squad (AI-Generated)
Review Status: DRAFT — Requires DPO and Legal Review
Applicable Regulations: [LGPD / GDPR / Both]
Organization: [TO BE COMPLETED]
Project/System: [Name]
---

> **DISCLAIMER:** This squad provides educational and operational guidance.
> It does NOT replace professional legal counsel. All findings must be
> validated by a qualified attorney.

# Data Protection Impact Assessment

## Project: [Project/System Name]

---

## 1. Project Description

### 1.1 Overview
- **Project Name:** [Name]
- **Project Owner:** [TO BE COMPLETED]
- **Start Date:** [Date]
- **Description:** [What the project does]

### 1.2 Data Controller
- **Name:** [Organization]
- **Contact:** [TO BE COMPLETED]
- **Registration:** [TO BE COMPLETED]

### 1.3 Data Protection Officer
- **Name:** [TO BE COMPLETED]
- **Contact:** [TO BE COMPLETED]
- **Consultation Date:** [TO BE COMPLETED]

---

## 2. Data Processing Description

### 2.1 Nature of Processing
[Describe what processing operations are performed]

### 2.2 Scope
- **Data Subjects:** [Categories — employees, customers, etc.]
- **Volume:** [Estimated number of data subjects]
- **Geographic Scope:** [Jurisdictions]

### 2.3 Context
[Business context and relationship with data subjects]

### 2.4 Purpose
| # | Purpose | Description |
|---|---------|-------------|
| P1 | [Purpose] | [Detail] |

### 2.5 Personal Data Categories

| Category | Examples | Sensitive? | Source |
|----------|---------|-----------|--------|
| [Category] | [Examples] | YES/NO | [Direct/Indirect/Third party] |

### 2.6 Data Flow

```
[Collection] → [Processing] → [Storage] → [Sharing] → [Deletion]
```

| Stage | Description | System | Location |
|-------|-----------|--------|----------|
| Collection | [How data is collected] | [System] | [Country] |
| Processing | [Operations performed] | [System] | [Country] |
| Storage | [Where data is stored] | [System] | [Country] |
| Sharing | [Recipients] | [System] | [Country] |
| Deletion | [Destruction method] | [System] | [Country] |

### 2.7 Retention Periods

| Data Category | Retention Period | Justification |
|--------------|-----------------|---------------|
| [Category] | [Period] | [Legal basis / business need] |

---

## 3. Necessity and Proportionality Assessment

### 3.1 Legal Basis (LGPD Art. 7 / GDPR Art. 6)

| Purpose | Legal Basis | Justification |
|---------|------------|---------------|
| P1 | [Art. reference] | [Why this basis applies] |

### 3.2 Purpose Limitation (LGPD Art. 6, I / GDPR Art. 5(1)(b))
[Assessment of whether processing is limited to stated purposes]

### 3.3 Data Minimisation (LGPD Art. 6, III / GDPR Art. 5(1)(c))
[Assessment of whether data collected is adequate, relevant, and limited]

### 3.4 Accuracy (LGPD Art. 6, V / GDPR Art. 5(1)(d))
[Measures to ensure data accuracy]

### 3.5 Storage Limitation (LGPD Art. 6 / GDPR Art. 5(1)(e))
[Assessment of retention periods]

### 3.6 Data Subject Rights
[How data subject rights are fulfilled — LGPD Art. 18 / GDPR Arts. 15-22]

---

## 4. Risk Assessment

### 4.1 Risk Scoring Methodology

- **Likelihood:** 1 (Rare) to 5 (Almost Certain)
- **Severity:** 1 (Negligible) to 5 (Critical)
- **Risk Score:** Likelihood x Severity

| Score Range | Risk Level |
|------------|------------|
| 1-4 | LOW |
| 5-9 | MEDIUM |
| 10-16 | HIGH |
| 17-25 | CRITICAL |

### 4.2 Identified Risks

| ID | Risk | Description | Likelihood | Severity | Score | Level |
|----|------|-----------|-----------|----------|-------|-------|
| R1 | [Risk name] | [Description of risk to data subjects] | [1-5] | [1-5] | [Score] | [Level] |
| R2 | | | | | | |

---

## 5. Mitigation Measures

| Risk ID | Measure | Type | Reduces | Residual Likelihood | Residual Severity | Residual Score | Status |
|---------|---------|------|---------|-------------------|-------------------|---------------|--------|
| R1 | [Measure description] | Technical / Organizational | Likelihood / Severity / Both | [1-5] | [1-5] | [Score] | Planned / In Progress / Implemented |

---

## 6. Residual Risk Summary

| Risk ID | Original Score | Residual Score | Residual Level | Acceptable? |
|---------|---------------|---------------|---------------|-------------|
| R1 | [Score] | [Score] | [Level] | YES / NO |

**Overall Residual Risk:** [LOW / MEDIUM / HIGH / CRITICAL]

---

## 7. DPO Consultation

**DPO Opinion:** [TO BE COMPLETED by DPO]

**Date of Consultation:** [TO BE COMPLETED]

**Supervisory Authority Consultation Required?**
- [ ] YES — Residual risk remains HIGH/CRITICAL after mitigation (GDPR Art. 36)
- [ ] NO — Residual risk adequately mitigated

---

## 8. Decision and Sign-off

| Role | Name | Decision | Date | Signature |
|------|------|----------|------|-----------|
| Project Owner | [TO BE COMPLETED] | APPROVE / REJECT | | |
| DPO | [TO BE COMPLETED] | APPROVE / REJECT | | |
| Legal | [TO BE COMPLETED] | APPROVE / REJECT | | |

**Next Review Date:** [TO BE COMPLETED]

---

> **This document requires review by qualified legal counsel before adoption.**
```
