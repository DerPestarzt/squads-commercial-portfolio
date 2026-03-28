# Sales Pipeline Squad -- User Guide

---

## Guia do Usuario (PT-BR)

Este guia cobre tudo o que voce precisa para usar o Sales Pipeline Squad no dia a dia: configuracao, workflows, agentes, boas praticas e resolucao de problemas.

## User Guide (EN)

This guide covers everything you need to use the Sales Pipeline Squad daily: setup, workflows, agents, best practices, and troubleshooting.

---

## Getting Started

### Prerequisites

- Synkra AIOX CLI v2.0+ installed and configured
- Node.js 18+
- Active Squads license
- Internet access (for prospect research)

### Configuration

Edit `config.yaml` in the squad directory to match your sales process:

```yaml
pipeline:
  default_framework: bant        # or "meddic" for enterprise
  stale_threshold_days: 30       # flag deals with no activity
  stages:
    - prospect
    - qualified
    - proposal
    - negotiation
    - closed_won
    - closed_lost

outreach:
  default_tone: professional     # professional | casual | formal
  max_sequence_length: 5
  follow_up_interval_days: 3

qualification:
  hot_threshold: 32              # BANT composite score
  warm_threshold: 24
  cool_threshold: 16

research:
  data_sources:
    - web
    - linkedin
    - crunchbase
  max_contacts: 5
```

### First Run

```bash
# Verify installation
squads list

# Run a quick test
squads run sales-pipeline-squad prospect-research --company "Stripe"
```

You should see a complete prospect report generated in your terminal.

---

## Workflows

### Full Pipeline Workflow

The `full-pipeline` workflow chains all agents in sequence: Research -> Qualify -> Outreach.

**When to use:** New prospect you want to fully evaluate and contact.

**Input:**
```bash
squads run sales-pipeline-squad full-pipeline \
  --company "Acme Corp" \
  --contact "Sarah Chen" \
  --vertical "saas" \
  --framework "bant"
```

**What happens:**
1. **Prospect Researcher** gathers company data, tech stack, pain points, and key contacts
2. **Lead Qualifier** scores the lead using BANT (or MEDDIC), classifies as Hot/Warm/Cool/Cold
3. **Outreach Specialist** generates a personalized cold email using the research and qualification data
4. All outputs are compiled into a single report

**Example output summary:**
```
=== FULL PIPELINE REPORT: Acme Corp ===

RESEARCH:
  Company: Acme Corp | SaaS | 120 employees | $15M ARR
  Pain Points: Manual onboarding (high confidence), churn at 8% (medium)
  Champion: Sarah Chen, VP Sales (active on LinkedIn, posted about scaling challenges)

QUALIFICATION (BANT):
  Budget: 7/10 -- Series B funded, $2M allocated to tooling
  Authority: 8/10 -- Sarah reports to CRO, has purchasing authority up to $50K
  Need: 9/10 -- Posted job listing for 3 SDRs, scaling outbound
  Timeline: 6/10 -- "This quarter" mentioned in LinkedIn post
  Composite: 30/40 -- WARM (close to Hot)

OUTREACH:
  Subject: Quick question about Acme's outbound scaling
  Body: [personalized email using research hooks]
  CTA: 15-minute call on Tuesday or Thursday

NEXT STEPS:
  1. Send email by EOD Monday
  2. Connect with Sarah on LinkedIn (mutual connection: Jake Torres)
  3. If no reply in 5 days, send follow-up #1 (after-silence template)
```

---

### Quick Outreach Workflow

The `quick-outreach` workflow skips deep research and generates an email fast.

**When to use:** You already know the prospect and just need a polished email.

**Input:**
```bash
squads run sales-pipeline-squad quick-outreach \
  --company "TechFlow" \
  --contact "Marcus Rivera" \
  --type "follow-up" \
  --context "Had a demo last Tuesday, they liked the analytics dashboard"
```

**Example output:**
```
=== QUICK OUTREACH: TechFlow ===

Subject: Next steps for TechFlow + our analytics dashboard

Hi Marcus,

Thanks for your time on Tuesday. I enjoyed walking through the analytics
dashboard with you -- your question about real-time filtering was great,
and I wanted to confirm: yes, that's included in the plan we discussed.

Here's a quick recap:
- Challenge: Manual reporting taking your team 6+ hours/week
- Solution: Automated dashboards with the real-time filtering you asked about
- Next step: Share the proposal with your team by Friday

I've attached the case study from Convoy (similar size, similar use case)
as promised. Happy to jump on a call with your team if they have questions.

Talk soon,
[Your name]
```

---

## Agent Deep Dives

### :mag: Prospect Researcher

**What it does:** Gathers comprehensive intelligence on a target company.

**Outputs:**
- Company overview (size, revenue, funding, tech stack)
- Key contacts with titles and roles in the buying decision
- Pain point analysis with evidence and confidence levels
- Buying signals (job postings, news, funding rounds)
- Competitive landscape (current solutions, likely gaps)

**Best used when:** Starting outreach to a new company you have not researched.

**Command:**
```bash
squads run sales-pipeline-squad prospect-research \
  --company "DataVault" \
  --vertical "saas"
```

---

### :dart: Lead Qualifier

**What it does:** Scores and classifies leads using established sales frameworks.

**Frameworks supported:**
- **BANT** (default) -- 4 dimensions, 1-10 each, composite out of 40
- **MEDDIC** -- 6 dimensions, qualitative evaluation, enterprise deals

**Outputs:**
- Dimension-by-dimension scores with written justification
- Composite score and classification (Hot/Warm/Cool/Cold)
- Evidence sources for each score
- Recommended next action based on classification

**Command:**
```bash
squads run sales-pipeline-squad qualify-lead \
  --company "DataVault" \
  --framework "meddic"
```

---

### :envelope: Outreach Specialist

**What it does:** Generates personalized sales emails based on research and qualification data.

**Email types:**
- `cold` -- First touch, cold outreach by vertical
- `follow-up` -- After demo, after proposal, or after silence
- `break-up` -- Final email in a sequence

**Outputs:**
- Subject line (under 50 characters)
- Email body with personalization hooks
- CTA with specific next step
- Anti-spam compliance check

**Command:**
```bash
squads run sales-pipeline-squad craft-outreach \
  --company "DataVault" \
  --contact "Lisa Park" \
  --type "cold" \
  --vertical "saas"
```

---

### :bar_chart: Pipeline Manager

**What it does:** Analyzes your sales pipeline and generates health reports.

**Outputs:**
- Pipeline funnel with stage-to-stage conversion rates
- Deal breakdown by stage, source, and vertical
- Stale deal alerts (configurable threshold)
- Velocity metrics (deals entering/closing per week)
- Revenue forecast (conservative, expected, optimistic)
- Actionable recommendations

**Command:**
```bash
squads run sales-pipeline-squad pipeline-report \
  --period "Q1-2026" \
  --format "detailed"
```

---

### :handshake: Deal Strategist

**What it does:** Builds closing strategies for deals in negotiation or late-stage.

**Outputs:**
- Stakeholder map with influence and sentiment
- Objection-response matrix
- Negotiation playbook (anchoring, concessions, walk-away points)
- Risk assessment and mitigation plan
- Recommended close timeline with milestones

**Command:**
```bash
squads run sales-pipeline-squad deal-strategy \
  --company "DataVault" \
  --stage "negotiation" \
  --deal-value "48000"
```

---

## Best Practices

### 1. Start with research, always

Even for "quick" outreach, running `prospect-research` first dramatically improves email quality. The 2 minutes of research saves you from sending generic emails that get ignored.

### 2. Use MEDDIC for deals over $25K

BANT is fast and effective for SMB deals. For enterprise deals with multiple stakeholders and long cycles, switch to MEDDIC -- it forces you to map the decision process and find a champion.

### 3. Review and personalize AI output

The agents generate strong drafts, but the best results come from adding your own touch. Review every email before sending. Add a personal observation, a shared connection, or a detail only you would know.

### 4. Run pipeline reports weekly

Set a cadence of running `pipeline-report` every Monday morning. It takes 30 seconds and gives you a clear picture of where to focus your week. Stale deal alerts alone will save you from losing winnable deals.

---

## FAQ

### Does this replace my sales team?

No. The Sales Pipeline Squad automates the research-heavy, repetitive parts of the sales process -- prospect research, initial qualification, email drafting, and pipeline analysis. Your sales team focuses on what humans do best: building relationships, running demos, negotiating, and closing. Think of it as giving each rep a tireless research assistant.

### Can I customize the qualification frameworks?

Yes. The scoring thresholds in `config.yaml` control how leads are classified (Hot/Warm/Cool/Cold). For deeper customization, edit the framework definitions in `data/sales-frameworks.md` to match your specific criteria. You can also add custom dimensions to the scoring.

### What data sources does prospect research use?

The Prospect Researcher agent uses web search, publicly available company data (websites, press releases, job postings), and any configured integrations (LinkedIn, Crunchbase). It does not access private databases or scrape behind login walls. All data is sourced ethically and from public information.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| `Error: Squad not found` | Squad not installed or wrong directory | Run `squads list` to verify installation. Re-install with `squads install sales-pipeline-squad` |
| `Error: No research data returned` | Network issue or rate limiting | Check internet connection. Wait 60 seconds and retry. If persistent, check `research.data_sources` in config.yaml |
| `Qualification scores seem too high/low` | Threshold misconfiguration | Review `qualification.hot_threshold`, `warm_threshold`, and `cool_threshold` in config.yaml. Defaults are 32/24/16 on a 40-point scale |
| `Email output is generic` | Missing prospect research data | Run `prospect-research` before `craft-outreach`. The outreach agent uses research output for personalization hooks |
| `Pipeline report is empty` | No pipeline data available | Ensure you have run qualification on at least a few leads. The pipeline manager analyzes existing qualification outputs |

---

## Practical Examples

### Example 1: Researching a SaaS Company

**Input:**
```bash
squads run sales-pipeline-squad prospect-research \
  --company "Notion" \
  --vertical "saas"
```

**Expected output:**
```
=== PROSPECT REPORT: Notion ===

Company: Notion Labs, Inc.
Website: notion.so
Industry: SaaS / Productivity
Employees: ~800
Revenue: ~$250M ARR (estimated)
Funding: Series C, $275M raised
HQ: San Francisco, CA

Key Contacts:
  - Akshay Kothari, COO (Decision Maker)
  - Kate Taylor, VP Sales (Champion potential)

Tech Stack: AWS, React, Electron, Segment, Amplitude

Pain Points:
  1. Enterprise adoption outpacing sales team capacity (High confidence)
     Evidence: 15 open SDR/AE positions on careers page
  2. PLG-to-enterprise conversion optimization (Medium confidence)
     Evidence: Recent blog post on enterprise strategy

Buying Signals:
  - Hiring 15 sales roles (Strong)
  - Launched enterprise tier last quarter (Medium)

ICP Fit: 7.2/10 -- Strong fit
```

### Example 2: Full Pipeline for a Mid-Market Lead

**Input:**
```bash
squads run sales-pipeline-squad full-pipeline \
  --company "Buildkite" \
  --contact "Keith Pitt" \
  --vertical "tech"
```

**Expected output includes:**
- Research report with CI/CD pain points identified
- BANT score: Budget 7, Authority 9 (founder/CEO), Need 6, Timeline 5 = 27/40 (Warm)
- Personalized cold email referencing their recent developer conference talk
- Next steps: Send email, follow up in 5 days, connect on LinkedIn

### Example 3: Re-engaging a Silent Prospect

**Input:**
```bash
squads run sales-pipeline-squad craft-outreach \
  --company "Loom" \
  --contact "Joe Thomas" \
  --type "follow-up" \
  --context "Sent proposal 2 weeks ago, no response. They were excited about async video analytics."
```

**Expected output:**
```
Subject: Did I lose you, Joe?

Hi Joe,

I haven't heard back since I sent over the proposal two weeks ago,
so I wanted to check in.

Three possibilities:
1. You're swamped with the product launch (totally get it)
2. You went a different direction (no hard feelings, feedback is welcome)
3. The async video analytics piece needs more detail before you can move forward

If it's #3, I can send a deeper breakdown or jump on a 10-minute call
to walk through it. Which one is closest?

Best,
[Your name]
```

---

*Sales Pipeline Squad v1.0.0 -- Synkra AIOX*
