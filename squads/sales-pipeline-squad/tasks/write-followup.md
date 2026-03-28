---
task: writeFollowup()
responsavel: "Copysmith"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - nome: prospect_context
    tipo: string
    obrigatorio: true
  - nome: stage
    tipo: string
    obrigatorio: true
Saida:
  - nome: email_draft
    tipo: string
    obrigatorio: true
  - nome: quality_checks
    tipo: string
    obrigatorio: true
Checklist:
  - Validate prospect context and pipeline stage
  - Draft personalized email with appropriate tone
  - Include compelling subject line and CTA
  - Run quality checks on draft
---

## Execution Modes

**Choose your execution mode:**

### 1. YOLO Mode - Fast, Autonomous (0-1 prompts)
- Autonomous email drafting with logged decisions
- Minimal user interaction
- **Best for:** Standard follow-ups with clear context

### 2. Interactive Mode - Balanced, Educational (5-10 prompts) **[DEFAULT]**
- Guided drafting with tone and personalization checkpoints
- Educational tips on email best practices
- **Best for:** Important prospects, personalized outreach

### 3. Pre-Flight Planning - Comprehensive Upfront Planning
- Full context gathering before drafting
- All personalization data collected upfront
- **Best for:** Executive-level outreach, high-value deals

**Parameter:** `mode` (optional, default: `interactive`)

---

## Task Definition (AIOX Task Format V1.0)

```yaml
task: writeFollowup()
responsável: @follow-up-writer (Faye)
responsavel_type: Agente
atomic_layer: Runtime

**Entrada:**
- campo: prospect_context
  tipo: object
  origem: Pipeline context / User Input
  obrigatório: true
  validação: Must contain at least company_name and contact_name or role

- campo: stage
  tipo: string
  origem: User Input
  obrigatório: true
  validação: Must be one of "cold", "warm", "proposal", "closing", "breakup"

- campo: previous_interactions
  tipo: array
  origem: Pipeline context / User Input
  obrigatório: false
  validação: Array of interaction summaries (dates, topics, outcomes)

- campo: value_proposition
  tipo: string
  origem: User Input
  obrigatório: false
  validação: Key value prop to emphasize. Defaults to general product value.

- campo: tone
  tipo: string
  origem: User Input
  obrigatório: false
  validação: "professional", "casual", "urgent", "empathetic". Default: "professional"

**Saída:**
- campo: email_draft
  tipo: object
  destino: User output
  persistido: false

- campo: subject_line
  tipo: string
  destino: User output (part of email_draft)
  persistido: false

- campo: body
  tipo: string
  destino: User output (part of email_draft)
  persistido: false

- campo: cta
  tipo: string
  destino: User output (part of email_draft)
  persistido: false

- campo: quality_checks
  tipo: object
  destino: Pipeline context
  persistido: false
```

---

## Pre-Conditions

**Purpose:** Validate prerequisites BEFORE task execution (blocking)

**Checklist:**

```yaml
pre-conditions:
  - [ ] prospect_context and stage are provided
    tipo: pre-condition
    blocker: true
    validação: |
      Verify prospect_context is non-null with at least company_name, and stage is a valid value
    error_message: "Pre-condition failed: prospect_context (with company_name) and stage are required"
  - [ ] Stage is a recognized value
    tipo: pre-condition
    blocker: true
    validação: |
      Verify stage is one of: cold, warm, proposal, closing, breakup
    error_message: "Pre-condition failed: stage must be one of cold/warm/proposal/closing/breakup"
```

---

## Post-Conditions

**Purpose:** Validate execution success AFTER task completes

**Checklist:**

```yaml
post-conditions:
  - [ ] Email draft contains subject, body, and CTA
    tipo: post-condition
    blocker: true
    validação: |
      Verify email_draft has non-empty subject_line, body, and cta fields
    error_message: "Post-condition failed: Email draft incomplete — missing subject, body, or CTA"
  - [ ] No spam trigger words detected in subject line
    tipo: post-condition
    blocker: true
    validação: |
      Verify subject_line does not contain known spam triggers (FREE, URGENT, ACT NOW, etc.)
    error_message: "Post-condition failed: Subject line contains spam trigger words"
```

---

## Acceptance Criteria

**Purpose:** Definitive pass/fail criteria for task completion

**Checklist:**

```yaml
acceptance-criteria:
  - [ ] Email is personalized with prospect-specific details
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert body contains at least one reference to prospect's company, name, or situation
    error_message: "Acceptance criterion not met: Email is not personalized"
  - [ ] CTA is clear, specific, and low-friction
    tipo: acceptance-criterion
    blocker: true
    validação: |
      Assert cta contains a specific ask (meeting, call, reply) with suggested timeframe
    error_message: "Acceptance criterion not met: CTA is vague or missing"
  - [ ] Email length is appropriate for stage
    tipo: acceptance-criterion
    blocker: false
    validação: |
      Cold: 50-150 words, Warm: 100-200, Proposal: 150-300, Closing: 100-200, Breakup: 50-100
    error_message: "Warning: Email length may not be optimal for this stage"
```

---

# Write Follow-Up Email

## Purpose

Draft personalized, stage-appropriate follow-up emails that drive prospect engagement. Each email is tailored to the sales stage, incorporates previous interaction context, and includes an optimized subject line and clear call-to-action.

## Prerequisites

- Prospect context (company, contact, situation)
- Sales stage identified (cold/warm/proposal/closing/breakup)
- Previous interaction history (optional but recommended)
- Email templates available in `data/email-templates.md` (optional, built-in fallback)

## Process

### Step 1: Analyze Context

Parse prospect context and interaction history to identify:

1. **Personalization hooks** — company news, shared connections, specific pain points
2. **Conversation continuity** — reference previous discussions or commitments
3. **Engagement signals** — email opens, link clicks, meeting attendance
4. **Objections raised** — address concerns proactively
5. **Stage-specific priorities:**

| Stage | Priority | Tone | Length |
|-------|----------|------|--------|
| Cold | Spark curiosity, establish relevance | Professional, concise | 50-150 words |
| Warm | Deepen relationship, provide value | Friendly, helpful | 100-200 words |
| Proposal | Reinforce value, address objections | Confident, data-driven | 150-300 words |
| Closing | Create urgency, simplify decision | Decisive, supportive | 100-200 words |
| Breakup | Final touchpoint, leave door open | Respectful, brief | 50-100 words |

### Step 2: Select Template

1. Load templates from `data/email-templates.md`
2. Select the template matching the current `stage`
3. If no template found, use built-in stage patterns:

**Cold Template Structure:**
```
Subject: {hook} for {company}
Opening: Relevance statement (why reaching out)
Value: One key benefit tied to their pain
Social proof: Brief credibility point
CTA: Low-commitment ask (15-min call, resource share)
```

**Warm Template Structure:**
```
Subject: Re: {previous topic} + {new value}
Opening: Reference last interaction
Value: New insight or resource
Bridge: Connect to their goals
CTA: Next meeting or demo
```

**Proposal Template Structure:**
```
Subject: {company} + {your company}: Next steps
Opening: Recap proposal highlights
Value: ROI/impact reinforcement
Objection handling: Address known concerns
CTA: Decision meeting or contract review
```

**Closing Template Structure:**
```
Subject: Quick question about {company}'s timeline
Opening: Acknowledge process stage
Urgency: Time-sensitive element (offer, availability, quarter-end)
Simplify: Remove friction from next step
CTA: Specific action with date
```

**Breakup Template Structure:**
```
Subject: Should I close your file?
Opening: Acknowledge lack of response
Value: Final insight or resource
Door open: "No hard feelings" language
CTA: Simple yes/no reply
```

### Step 3: Personalize

Transform the template into a personalized email:

1. Replace all placeholders with prospect-specific data
2. Add personalization hooks from Step 1
3. Reference specific pain points or goals mentioned in interactions
4. Match the prospect's communication style if known
5. Ensure the email reads as human-written, not templated

**Personalization Checklist:**
- [ ] Company name used naturally (not just in greeting)
- [ ] Specific reference to their situation or industry
- [ ] Previous interaction referenced (if warm+ stage)
- [ ] Value proposition tied to THEIR pain, not generic features
- [ ] Sender's personality comes through

### Step 4: Optimize Subject Line

Apply subject line best practices:

| Rule | Description |
|------|-------------|
| Length | 4-9 words (30-50 characters) |
| Personalization | Include company name or prospect name |
| No spam triggers | Avoid: FREE, URGENT, ACT NOW, !!!, ALL CAPS |
| Curiosity | Create desire to open without clickbait |
| Relevance | Signal the email is relevant to them |
| No misleading Re:/Fwd: | Only use if genuinely replying/forwarding |

Generate 2-3 subject line options, recommend the best one.

### Step 5: Add Call-to-Action

CTA requirements by stage:

| Stage | CTA Type | Example |
|-------|----------|---------|
| Cold | Low-commitment | "Worth a 15-min chat this week?" |
| Warm | Medium-commitment | "Can I show you a quick demo Thursday?" |
| Proposal | High-commitment | "Shall I send the contract for review?" |
| Closing | Decision | "Can we confirm by Friday to lock in Q2 pricing?" |
| Breakup | Binary | "Should I close your file, or is there still interest?" |

**CTA Rules:**
- One CTA per email (not multiple asks)
- Specific timeframe suggested
- Easy to say yes to
- Clear next step for both parties

**Output Format:**

```
## Follow-Up Email Draft

**Prospect:** {company_name} / {contact_name}
**Stage:** {stage}
**Tone:** {tone}

### Subject Line Options
1. {recommended} <-- RECOMMENDED
2. {alternative 1}
3. {alternative 2}

### Email Body

---
Subject: {selected subject}

Hi {contact_name},

{body}

{cta}

Best,
{sender_name}
---

### Quality Checks
- [ ] Personalized: Yes/No
- [ ] Spam triggers: None detected
- [ ] Word count: {count} (target: {range})
- [ ] CTA clarity: Clear/Vague
- [ ] Stage-appropriate tone: Yes/No
```

## Quality Criteria

- [ ] Email is personalized with at least 2 prospect-specific references
- [ ] Subject line is 4-9 words with no spam triggers
- [ ] Body length matches stage guidelines
- [ ] Single, clear CTA with specific timeframe
- [ ] Tone matches the selected stage and prospect relationship
- [ ] Previous interactions referenced (when available)
- [ ] No generic filler phrases ("I hope this email finds you well")
- [ ] Email reads naturally, not like a template

## Error Handling

**Strategy:** graceful-fallback

**Common Errors:**

1. **Error:** Missing Prospect Context
   - **Cause:** prospect_context is empty or missing company_name
   - **Resolution:** Prompt user for minimum required info
   - **Recovery:** "Please provide at least: company name, contact name/role, and why you are reaching out"

2. **Error:** Invalid Stage
   - **Cause:** Stage value not in allowed list
   - **Resolution:** Show available stages with descriptions
   - **Recovery:** Default to "warm" if unclear, confirm with user

3. **Error:** Email Templates Not Found
   - **Cause:** `data/email-templates.md` does not exist
   - **Resolution:** Use built-in template structures (defined in Step 2)
   - **Recovery:** Warn user, proceed with built-in templates

4. **Error:** Spam Trigger Detected
   - **Cause:** Subject line or body contains known spam trigger words
   - **Resolution:** Auto-replace with safer alternatives
   - **Recovery:** Flag replacements for user review

5. **Error:** No Previous Interactions for Warm+ Stage
   - **Cause:** warm/proposal/closing stage but no interaction history
   - **Resolution:** Ask user for brief summary of previous contact
   - **Recovery:** Draft with general reference if user cannot provide details

---

## Performance

**Expected Metrics:**

```yaml
duration_expected: 1-3 min
cost_estimated: $0.001-0.006
token_usage: ~800-2,500 tokens
```

**Optimization Notes:**
- Pre-load templates on task init
- Cache personalization hooks across multiple emails to same prospect
- Generate subject line variants in parallel

---

## Metadata

```yaml
story: N/A
version: 1.0.0
squad: sales-pipeline-squad
agent: follow-up-writer
dependencies:
  - data/email-templates.md
tags:
  - email
  - follow-up
  - outreach
  - copywriting
updated_at: 2026-03-28
```
