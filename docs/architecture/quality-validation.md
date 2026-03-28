# Quality Validation — Pipeline, Scoring & Publication

**Source:** FR6, FR9, NFR6
**Reference:** `squad-creator-pro/config/quality-gates.yaml`, `squad-creator-pro/checklists/`

---

## Validation Pipeline

```
Development → Self-Check → squads check → Manual Review → Publication
```

| Stage | Type | Blocking | Who |
|-------|------|----------|-----|
| **Self-Check** | Internal quality checklist | Soft | @dev during development |
| **squads check** | CLI validation tool | Hard (score >= 80) | @dev or @qa |
| **Manual Review** | Functional test + doc review | Hard | @qa or stakeholder |
| **Publication** | Marketplace submission | Hard | @devops |

---

## Squad Quality Checklist (Self-Check)

### Structure Completeness

- [ ] squad.yaml exists with ALL required fields (name, version, description, author, entry_agent, slashPrefix)
- [ ] config.yaml exists with sensible defaults for all fields
- [ ] README.md exists and is bilingual (PT-BR + EN)
- [ ] user-guide.md exists and is bilingual (PT-BR + EN)
- [ ] agents/ directory contains entry_agent + at least 2 specialists
- [ ] tasks/ directory contains at least 3 task files
- [ ] workflows/ directory contains exactly 2 workflows (main + quick)
- [ ] All filenames follow kebab-case convention
- [ ] No files > 100KB individually

### Agent Quality

- [ ] Every agent has: Role, Core Principles, Commands, Guardrails, Interaction Style
- [ ] Entry agent has command routing table
- [ ] Entry agent has greeting/activation section
- [ ] No agent prompt exceeds 4,000 tokens
- [ ] Guardrails appropriate for domain tier (Standard/Elevated/Maximum)
- [ ] No references to specific LLM tools, MCPs, or proprietary features

### Task Quality

- [ ] Every task has: Input table, Output table, Process steps, Quality Criteria, Error Handling
- [ ] Inputs are typed with required/optional markers
- [ ] At least 1 task references a framework from data/
- [ ] Tasks are agent-agnostic (no hardcoded agent references in task body)

### Workflow Quality

- [ ] Main workflow covers end-to-end use case
- [ ] Quick workflow delivers value in < 5 minutes
- [ ] All workflows have checkpoints between phases
- [ ] Success criteria defined with checkboxes
- [ ] Error handling section present
- [ ] All referenced tasks exist in tasks/
- [ ] All referenced agents exist in agents/

### Documentation Quality

- [ ] README Quick Start is executable in < 5 minutes (main) or < 10 minutes (compliance/legal)
- [ ] README Features section lists all agents with descriptions
- [ ] README Configuration section documents all config.yaml fields
- [ ] user-guide has at least 3 practical examples with inputs and outputs
- [ ] Disclaimers present where required (Tier 2/3 domains)
- [ ] No broken internal references

### Knowledge Base Quality

- [ ] data/ contains at least 2 framework/reference files
- [ ] No copyrighted full texts (summaries only)
- [ ] No PII or real company data
- [ ] Source attribution present
- [ ] Content is actionable (agents can apply it), not encyclopedic

### Cross-CLI Compatibility

- [ ] No proprietary XML tags or system prompt hacks
- [ ] Standard Markdown only (no runtime-specific features)
- [ ] YAML is valid YAML 1.2
- [ ] Slash commands use slashPrefix pattern
- [ ] No external API or MCP dependencies

---

## squads check Expectations

### Score Breakdown (estimated)

| Category | Weight | Target |
|----------|--------|--------|
| Structure completeness | 25% | All required files present |
| Manifest validity | 20% | squad.yaml parseable, all required fields |
| Documentation | 20% | README + user-guide present and non-empty |
| Security | 20% | No executable code, no secrets, no PII |
| Metadata | 15% | Version, author, description quality |

### Score Targets

| Score | Status | Action |
|-------|--------|--------|
| >= 90 | SAFE | Publish immediately |
| 80-89 | SAFE/WARNING | Publish, address warnings iteratively |
| 70-79 | WARNING | Fix issues before publishing |
| < 70 | CRITICAL | Major rework required |

### Common Issues to Avoid

| Issue | Impact | Fix |
|-------|--------|-----|
| Missing squad.yaml fields | -10 to -20 points | Fill all required fields |
| No README.md | -20 points | Create with template |
| Executable scripts (.js, .py, .sh) | CRITICAL status | Remove, use declarative only |
| Secrets/API keys in files | CRITICAL status | Remove immediately |
| Empty directories | -5 points | Add content or remove directory |
| Version mismatch (squad.yaml vs metadata) | -5 points | Sync versions |

---

## Manual Review Checklist

### Functional Validation (per squad)

```
1. ACTIVATION TEST
   - [ ] Run: /{slashPrefix}:{entry_agent}
   - [ ] Greeting displays correctly
   - [ ] Commands list appears
   - [ ] Help command works

2. COMMAND TEST (each command)
   - [ ] Command activates correct agent
   - [ ] Output follows expected format
   - [ ] Guardrails respected (try to trigger them)

3. WORKFLOW TEST (main workflow)
   - [ ] Start main workflow with sample input
   - [ ] Each phase produces expected output
   - [ ] Checkpoints pause for user input
   - [ ] Final output is complete and useful
   - [ ] Duration within target (< 15 min)

4. QUICK WORKFLOW TEST
   - [ ] Start quick workflow with minimal input
   - [ ] Produces useful output in < 5 min
   - [ ] Error handling works (try empty input)

5. EDGE CASE TESTS
   - [ ] Empty input: Agent asks for clarification (not crash)
   - [ ] Non-English input: Handles gracefully
   - [ ] Very long input: Processes without truncation issues
   - [ ] Off-topic input: Agent redirects to capabilities
```

### Documentation Validation

```
1. README REVIEW
   - [ ] Quick Start actually works when followed step-by-step
   - [ ] All listed commands exist and function
   - [ ] Configuration section matches actual config.yaml
   - [ ] Bilingual sections are consistent (PT-BR matches EN)

2. USER GUIDE REVIEW
   - [ ] Examples are executable and produce similar outputs
   - [ ] Workflow guides match actual workflow behavior
   - [ ] FAQ addresses likely user questions
   - [ ] Troubleshooting covers common issues
```

---

## Publication Readiness Gate

### Pre-Publication Checklist

- [ ] Self-check: All items passed
- [ ] `squads check`: Score >= 80, status SAFE or WARNING
- [ ] Manual review: Activation, commands, main workflow, quick workflow all pass
- [ ] Documentation: README + user-guide validated
- [ ] Pricing: Strategy documented and configured
- [ ] Guardrails: Tested (attempted to trigger, confirmed they work)
- [ ] Disclaimers: Present in all required locations (per guardrail tier)

### Post-Publication Verification

- [ ] Squad appears in marketplace listing
- [ ] Detail page shows correct description, pricing, metadata
- [ ] Installation/purchase flow works
- [ ] Installed squad activates correctly
- [ ] First command produces expected output

---

*Source: FR6, FR9, NFR6, squad-creator-pro quality patterns (simplified for commercial squads)*
