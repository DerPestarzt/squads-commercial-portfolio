# Workflow: Full Compliance Audit

## Overview

End-to-end compliance audit workflow that assesses an organization's compliance posture, identifies gaps, generates remediation policies, and creates training materials.

**Estimated Duration:** < 15 minutes

---

## Pipeline

```
regulation-analyst → privacy-auditor → gap-analysis → policy-writer → compliance-trainer
```

---

## Phases

### Phase 1: Regulatory Mapping (regulation-analyst) — ~3 min

**Objective:** Identify all applicable regulations and extract obligations.

**Steps:**
1. Analyze organization profile (jurisdiction, industry, data types).
2. Determine applicable regulations from configured list.
3. Extract obligations by article for each applicable regulation.
4. Generate compliance matrix with obligation checklist.

**Output:** Compliance matrix + obligation checklist

**Gate:** Proceed when all applicable regulations are mapped with article-level obligations.

---

### Phase 2: Privacy Audit (privacy-auditor) — ~4 min

**Objective:** Audit data flows, legal bases, consent, and transfers.

**Steps:**
1. Map data collection points and processing activities.
2. Assess legal basis for each processing activity.
3. Evaluate consent mechanisms and withdrawal processes.
4. Identify international data transfers and safeguards.
5. Classify findings by severity.

**Output:** Audit report + risk matrix

**Gate:** Proceed when all processing activities are audited with severity classifications.

---

### Phase 3: Gap Analysis (regulation-analyst + privacy-auditor) — ~3 min

**Objective:** Cross-reference obligations against audit findings to identify gaps.

**Steps:**
1. Map audit findings to regulatory obligations.
2. Identify obligations without adequate controls.
3. Score each gap by risk and penalty exposure.
4. Prioritize gaps into remediation tiers.

**Output:** Gap matrix + risk prioritization

**Gate:** Proceed when all gaps are identified and prioritized.

---

### Phase 4: Policy Remediation (policy-writer) — ~3 min

**Objective:** Generate or update policies to address identified gaps.

**Steps:**
1. Identify which gaps require new or updated policies.
2. Generate policy documents for critical and high-priority gaps.
3. Mark organization-specific sections for completion.
4. Include review and approval workflows.

**Output:** Draft policies addressing critical and high gaps

**Gate:** Proceed when remediation policies are drafted.

---

### Phase 5: Training Plan (compliance-trainer) — ~2 min

**Objective:** Create training materials based on audit findings.

**Steps:**
1. Identify training needs from audit findings and gaps.
2. Generate role-based training modules.
3. Create assessment quizzes.
4. Build awareness calendar.

**Output:** Training plan + materials + awareness calendar

**Gate:** Complete when training materials cover all identified compliance gaps.

---

## Final Output

1. **Compliance Audit Report** — Severity-classified findings
2. **Gap Analysis Matrix** — Prioritized gaps with remediation
3. **Remediation Policies** — Draft policies for critical/high gaps
4. **Training Plan** — Role-based materials and calendar
5. **Executive Summary** — One-page overview for leadership

---

## Quality Gates

- [ ] Mandatory disclaimer appears in every output document
- [ ] All findings cite specific regulatory articles
- [ ] Severity classifications are consistent across documents
- [ ] Remediation recommendations are actionable
- [ ] Training materials align with identified gaps
- [ ] Professional legal review recommended in every document
