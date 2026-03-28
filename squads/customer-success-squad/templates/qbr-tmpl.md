# Quarterly Business Review: {{customer_name}}

**Quarter:** {{quarter}}
**Date:** {{date}}
**Prepared by:** {{csm_name}}
**Segment:** {{segment}} | **ARR:** {{arr}}
**Contract Start:** {{contract_start}} | **Renewal:** {{renewal_date}}

---

## 1. Executive Summary

{{executive_summary}}

| Key Metric              | This Quarter | Last Quarter | Trend   |
|-------------------------|-------------|--------------|---------|
| Health Score            | {{health_current}} | {{health_previous}} | {{health_trend}} |
| Active Users            | {{users_current}} | {{users_previous}} | {{users_trend}} |
| Feature Adoption        | {{adoption_current}} | {{adoption_previous}} | {{adoption_trend}} |
| NPS                     | {{nps_current}} | {{nps_previous}} | {{nps_trend}} |

---

## 2. Value Delivered

### Business Outcomes Achieved

{{#each outcomes}}
#### {{title}}
- **Goal:** {{goal}}
- **Result:** {{result}}
- **Impact:** {{impact}}
{{/each}}

### Milestone Progress

| Milestone                  | Status      | Notes                |
|----------------------------|-------------|----------------------|
{{#each milestones}}
| {{name}}                   | {{status}}  | {{notes}}            |
{{/each}}

### Key Achievements This Quarter
{{#each achievements}}
- {{description}}
{{/each}}

---

## 3. Usage Metrics

### User Engagement

| Metric                | Value       | Benchmark   | Status  |
|-----------------------|-------------|-------------|---------|
| Licensed Users        | {{licensed_users}} | — | — |
| Active Users          | {{active_users}} | — | — |
| Utilization Rate      | {{utilization_pct}}% | {{bench_util}}% | {{util_status}} |
| Avg Sessions/Week     | {{sessions_week}} | {{bench_sessions}} | {{session_status}} |
| Avg Session Duration  | {{session_duration}} | {{bench_duration}} | {{duration_status}} |

### Feature Adoption

| Feature/Module        | Adoption    | Trend       | Opportunity |
|-----------------------|-------------|-------------|-------------|
{{#each features}}
| {{name}}              | {{adoption_pct}}% | {{trend}} | {{opportunity}} |
{{/each}}

### Usage Trend (Monthly)

| Month       | Active Users | Sessions | Key Events           |
|-------------|-------------|----------|----------------------|
| {{month_1}} | {{m1_users}} | {{m1_sessions}} | {{m1_events}} |
| {{month_2}} | {{m2_users}} | {{m2_sessions}} | {{m2_events}} |
| {{month_3}} | {{m3_users}} | {{m3_sessions}} | {{m3_events}} |

---

## 4. ROI Analysis

### Investment Summary

| Component            | Amount       |
|----------------------|-------------|
| License (quarterly)  | {{license_cost}} |
| Implementation       | {{impl_cost}} |
| Training             | {{training_cost}} |
| Internal Resources   | {{internal_cost}} |
| **Total Investment** | **{{total_investment}}** |

### Quantified Benefits

| Benefit Category      | Calculation                  | Value        |
|-----------------------|------------------------------|-------------|
{{#each benefits}}
| {{category}}          | {{calculation}}              | {{value}}   |
{{/each}}
| **Total Benefits**    |                              | **{{total_benefits}}** |

### ROI Calculation

| Metric              | Value                          |
|---------------------|--------------------------------|
| Total Benefits      | {{total_benefits}}             |
| Total Investment    | {{total_investment}}           |
| **Net Value**       | **{{net_value}}**              |
| **ROI**             | **{{roi_pct}}%**               |
| Payback Period      | {{payback_period}}             |

{{roi_commentary}}

---

## 5. Support & Satisfaction

### Ticket Summary

| Metric              | This Quarter | Last Quarter | Trend   |
|---------------------|-------------|--------------|---------|
| Total Tickets       | {{tickets_current}} | {{tickets_previous}} | {{tickets_trend}} |
| P1 (Critical)       | {{p1_current}} | {{p1_previous}} | {{p1_trend}} |
| Avg Resolution Time | {{resolution_current}} | {{resolution_previous}} | {{resolution_trend}} |
| CSAT (Support)      | {{support_csat}}% | {{support_csat_prev}}% | {{csat_trend}} |

### Notable Issues Resolved
{{#each resolved_issues}}
- **{{title}}**: {{resolution}}
{{/each}}

### Open Items
{{#each open_items}}
- **{{title}}** ({{priority}}): {{status}}
{{/each}}

### Satisfaction Scores

| Metric | Score | Benchmark | Status |
|--------|-------|-----------|--------|
| NPS    | {{nps_score}} | {{nps_bench}} | {{nps_status}} |
| CSAT   | {{csat_score}}% | {{csat_bench}}% | {{csat_status}} |

---

## 6. Expansion Opportunities

{{#each expansion_opps}}
### {{title}}
- **Description:** {{description}}
- **Potential Value:** {{value}}
- **Alignment:** {{customer_priority}}
- **Recommended Timeline:** {{timeline}}
- **Next Step:** {{next_step}}
{{/each}}

---

## 7. Risk Mitigation

### Current Health Assessment

| Dimension          | Score | Trend | Action Needed        |
|--------------------|-------|-------|----------------------|
{{#each health_dimensions}}
| {{name}}           | {{score}} | {{trend}} | {{action}} |
{{/each}}

### Active Risks

{{#each risks}}
#### {{title}}
- **Severity:** {{severity}}
- **Impact:** {{impact}}
- **Mitigation:** {{mitigation}}
- **Owner:** {{owner}}
- **Status:** {{status}}
{{/each}}

---

## 8. Next Quarter Plan

### Mutual Success Milestones

| # | Milestone                | Owner    | Target Date | Success Criteria     |
|---|--------------------------|----------|-------------|----------------------|
{{#each next_milestones}}
| {{index}} | {{name}}        | {{owner}} | {{date}}   | {{criteria}}         |
{{/each}}

### Relevant Product Roadmap

{{#each roadmap_items}}
- **{{feature}}** ({{timeline}}): {{description}}
{{/each}}

### Enablement & Training

{{#each training_items}}
- **{{title}}** — {{date}}: {{description}}
{{/each}}

### Meeting Cadence

| Meeting Type        | Frequency    | Attendees           | Next Date    |
|---------------------|-------------|---------------------|-------------|
| Executive Review    | {{exec_freq}} | {{exec_attendees}} | {{exec_next}} |
| Operational Sync    | {{ops_freq}} | {{ops_attendees}} | {{ops_next}} |
| Technical Review    | {{tech_freq}} | {{tech_attendees}} | {{tech_next}} |

---

## Appendix

### Detailed Metrics
{{appendix_content}}

### Glossary
- **ARR:** Annual Recurring Revenue
- **NPS:** Net Promoter Score (-100 to 100)
- **CSAT:** Customer Satisfaction Score (0-100%)
- **DAU/MAU:** Daily Active Users / Monthly Active Users
- **ROI:** Return on Investment

---

*Generated by Customer Success Squad | Synkra AIOX | {{date}}*
