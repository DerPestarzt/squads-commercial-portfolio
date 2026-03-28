# Squad Quality Checklist — Pre-Publication Validation

Use this checklist before publishing any squad to the marketplace.
All items must pass for publication readiness.

**Source:** `docs/architecture/quality-validation.md`

---

## 1. Structure Completeness

- [ ] squad.yaml exists with ALL required fields (name, version, description, author, entry_agent, slashPrefix)
- [ ] config.yaml exists with sensible defaults for all fields
- [ ] README.md exists and is bilingual (PT-BR + EN)
- [ ] user-guide.md exists and is bilingual (PT-BR + EN)
- [ ] agents/ directory contains entry_agent + at least 2 specialists
- [ ] tasks/ directory contains at least 3 task files
- [ ] workflows/ directory contains exactly 2 workflows (main + quick)
- [ ] All filenames follow kebab-case convention
- [ ] No files > 100KB individually

## 2. Agent Quality

- [ ] Every agent has: Role, Core Principles, Commands, Guardrails, Interaction Style
- [ ] Entry agent has command routing table
- [ ] Entry agent has greeting/activation section
- [ ] No agent prompt exceeds 4,000 tokens
- [ ] Guardrails appropriate for domain tier (Standard/Elevated/Maximum)
- [ ] No references to specific LLM tools, MCPs, or proprietary features

## 3. Task Quality

- [ ] Every task has: Input table, Output table, Process steps, Quality Criteria, Error Handling
- [ ] Inputs are typed with required/optional markers
- [ ] At least 1 task references a framework from data/

## 4. Workflow Quality

- [ ] Main workflow covers end-to-end use case
- [ ] Quick workflow delivers value in < 5 minutes
- [ ] All workflows have checkpoints between phases
- [ ] Success criteria defined with checkboxes
- [ ] Error handling section present
- [ ] All referenced tasks exist in tasks/
- [ ] All referenced agents exist in agents/

## 5. Documentation Quality

- [ ] README Quick Start is executable in < 5 minutes (main) or < 10 minutes (compliance/legal)
- [ ] README Features section lists all agents with descriptions
- [ ] README Configuration section documents all config.yaml fields
- [ ] user-guide has at least 3 practical examples with inputs and outputs
- [ ] Disclaimers present where required (Tier 2/3 domains)
- [ ] No broken internal references

## 6. Knowledge Base Quality

- [ ] data/ contains at least 2 framework/reference files
- [ ] No copyrighted full texts (summaries only)
- [ ] No PII or real company data
- [ ] Source attribution present
- [ ] Content is actionable (agents can apply it), not encyclopedic

## 7. Cross-CLI Compatibility

- [ ] No proprietary XML tags or system prompt hacks
- [ ] Standard Markdown only (no runtime-specific features)
- [ ] YAML is valid YAML 1.2
- [ ] Slash commands use slashPrefix pattern
- [ ] No external API or MCP dependencies
- [ ] Squad operates 100% via LLM prompting
- [ ] Tested activation in at least 1 CLI (Claude Code, Gemini, or Codex)

---

## Validation Summary

| Category | Items | Passed | Status |
|----------|-------|--------|--------|
| Structure Completeness | 9 | _/9 | |
| Agent Quality | 6 | _/6 | |
| Task Quality | 3 | _/3 | |
| Workflow Quality | 7 | _/7 | |
| Documentation Quality | 6 | _/6 | |
| Knowledge Base Quality | 5 | _/5 | |
| Cross-CLI Compatibility | 7 | _/7 | |
| **TOTAL** | **43** | **_/43** | |

**Publication Decision:**
- 43/43: Publish immediately
- 38-42/43: Publish, address remaining items post-publication
- 30-37/43: Fix critical items before publishing
- < 30/43: Major rework required

**Validated by:** {agent/person}
**Date:** {YYYY-MM-DD}
**squads check score:** {score}/100
**squads check status:** {SAFE/WARNING/CRITICAL}
