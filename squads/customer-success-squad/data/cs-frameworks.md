# Customer Success Frameworks — Knowledge Base

## 1. Health Scoring Model

### Weighted Dimensions Model

The health score is a composite of five dimensions, each scored 0-100 and
weighted to reflect its predictive value for retention and expansion.

| Dimension          | Weight | What It Measures                           | Data Sources              |
|--------------------|--------|--------------------------------------------|---------------------------|
| Usage Frequency    | 25%    | How often and deeply the product is used   | DAU/MAU, session count    |
| Feature Adoption   | 20%    | Breadth of product capabilities utilized   | Feature flags, module use |
| Support Tickets    | 20%    | Health of support relationship             | Ticket volume, severity   |
| NPS/CSAT           | 15%    | Direct customer sentiment                  | Surveys, feedback         |
| Engagement Trend   | 20%    | Direction of the relationship              | 30/60/90-day trajectory   |

### Scoring Calibration

**Usage Frequency benchmarks (SaaS):**
- Enterprise: DAU/MAU > 0.5 is healthy
- Mid-Market: DAU/MAU > 0.35 is healthy
- SMB: DAU/MAU > 0.25 is healthy

**Feature Adoption benchmarks:**
- > 70% adoption = strong value realization
- 40-70% = opportunity for enablement
- < 40% = significant underutilization risk

**Support scoring inversion:**
Support is scored inversely — fewer and lower-severity tickets score higher.
- 0 tickets in 90 days = 95 (not 100, to allow for measurement noise)
- 1-2 low-severity = 80-90
- 3-5 mixed severity = 60-75
- Escalations present = automatic cap at 50
- Unresolved P1s = automatic cap at 30

### Zone Thresholds

| Zone   | Range | Meaning                | Response                    |
|--------|-------|------------------------|-----------------------------|
| Green  | 71-100| Customer is thriving   | Nurture, expand, advocate   |
| Yellow | 31-70 | Warning signals present| Proactive outreach needed   |
| Red    | 0-30  | Critical risk detected | Immediate intervention      |

---

## 2. Customer Segmentation Model

### Segmentation Matrix

| Segment     | ARR Range        | Touch Model | CSM Ratio   | QBR Cadence  |
|-------------|------------------|-------------|-------------|--------------|
| Enterprise  | $100K+           | High-Touch  | 1:10-15     | Quarterly    |
| Mid-Market  | $25K-$99K        | Mid-Touch   | 1:25-40     | Semi-Annual  |
| SMB         | < $25K           | Tech-Touch  | 1:100+      | Annual       |

### High-Touch Characteristics
- Named CSM with deep account knowledge
- Executive sponsor alignment
- Custom success plans
- Quarterly strategic reviews
- Proactive feature adoption guidance

### Mid-Touch Characteristics
- Named CSM with portfolio approach
- Templated success plans with customization
- Semi-annual business reviews
- Triggered outreach based on health signals
- Group enablement sessions

### Tech-Touch Characteristics
- Pooled CSM support
- Automated onboarding sequences
- In-app guidance and tutorials
- Digital-first communication
- Trigger-based human intervention

---

## 3. Customer Success Maturity Model

### Five Stages of CS Maturity

| Stage | Name        | Focus                    | Key Metric               |
|-------|-------------|--------------------------|--------------------------|
| 1     | Reactive    | Firefighting churn       | Gross churn rate         |
| 2     | Informed    | Health monitoring        | Health score coverage    |
| 3     | Proactive   | Predictive intervention  | Time to intervention     |
| 4     | Optimized   | Expansion-driven CS      | Net Revenue Retention    |
| 5     | Strategic   | Customer-led growth      | Customer lifetime value  |

### Stage Progression Indicators

**Stage 1 → 2:** Health scores implemented for >80% of accounts
**Stage 2 → 3:** Automated alerts trigger CSM action within 48 hours
**Stage 3 → 4:** Expansion revenue equals or exceeds new business
**Stage 4 → 5:** Customer advocacy drives >30% of pipeline

---

## 4. Gainsight Methodology Reference

### Customer Outcomes Framework
1. **Define desired outcomes** — What does success look like for this customer?
2. **Map to product capabilities** — Which features deliver those outcomes?
3. **Measure realization** — Are they achieving the outcomes?
4. **Close the gap** — What actions bridge the gap?

### Time to Value (TTV) Framework
- **First Value:** Customer experiences initial "aha" moment
- **Recurring Value:** Customer achieves ongoing outcomes
- **Expanding Value:** Customer discovers new use cases
- **Strategic Value:** Product is embedded in customer's strategy

### Risk Framework (DEAR)
- **D** — Deployment risk (technical implementation issues)
- **E** — Engagement risk (declining interaction and usage)
- **A** — Adoption risk (features not being used)
- **R** — ROI risk (value not being realized)

---

## 5. Key CS Metrics Reference

| Metric                    | Formula                                        | Benchmark     |
|---------------------------|------------------------------------------------|---------------|
| Gross Revenue Retention   | (Starting MRR - Churn MRR) / Starting MRR     | > 90%         |
| Net Revenue Retention     | (Starting + Expansion - Contraction - Churn) / Starting | > 110% |
| Logo Retention            | (Starting Logos - Churned) / Starting Logos    | > 85%         |
| Time to First Value       | Days from contract to first outcome            | < 30 days     |
| Health Score Coverage     | Accounts scored / Total accounts               | > 95%         |
| CSM Response Time         | Avg time from alert to first action            | < 24 hours    |
| QBR Completion Rate       | QBRs delivered / QBRs scheduled                | > 90%         |
| Expansion Rate            | Accounts expanded / Total renewals             | > 25%         |

---

## 6. Churn Prediction Signals

### Leading Indicators (predict future churn)
1. Usage decline > 20% over 60 days
2. Champion/sponsor departure
3. Executive escalation
4. Competitor evaluation
5. Missed QBR or review meetings
6. Decreased API/integration usage
7. Reduced seat count
8. Support satisfaction decline
9. Payment delays
10. No engagement with CSM for 30+ days

### Lagging Indicators (confirm churn risk)
1. Formal downgrade request
2. Data export requests
3. Cancellation inquiry
4. Non-renewal notice
5. Budget reallocation announcement
