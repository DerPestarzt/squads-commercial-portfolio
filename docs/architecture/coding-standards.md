# Coding Standards — Naming, Formatting & Conventions

**Source:** NFR2, NFR7, NFR9, AD-5
**Scope:** All squad files across the entire portfolio

---

## Naming Conventions

### File & Directory Names

| Type | Convention | Pattern | Example |
|------|-----------|---------|---------|
| Squad directory | kebab-case + `-squad` suffix | `{domain}-{modifier}-squad` | `sales-pipeline-squad` |
| Agent files | kebab-case + `.md` | `{role-name}.md` | `pipeline-analyst.md` |
| Task files | kebab-case + `.md` | `{action}-{object}.md` | `qualify-lead.md` |
| Workflow files | kebab-case + `.md` | `{scope}-{purpose}.md` | `full-pipeline.md` |
| Template files | kebab-case + `-tmpl.md` | `{output}-tmpl.md` | `prospect-report-tmpl.md` |
| Checklist files | kebab-case + `.md` | `{domain}-quality.md` | `outreach-quality.md` |
| Data files | kebab-case + `.md` | `{domain}-{type}.md` | `sales-frameworks.md` |
| Config files | `.yaml` extension | `config.yaml`, `squad.yaml` | — |

### YAML Field Names

| Context | Convention | Example |
|---------|-----------|---------|
| squad.yaml keys | snake_case or camelCase per AIOS standard | `entry_agent`, `slashPrefix` |
| config.yaml keys | snake_case | `target_market`, `output_format` |
| Metadata keys | snake_case | `updated_at`, `version` |

### Agent & Command Names

| Type | Convention | Example |
|------|-----------|---------|
| Agent slug (in squad.yaml) | kebab-case | `sales-chief` |
| Agent display name | Title Case | `Sales Chief` |
| Commands | *kebab-case | `*pipeline-report` |
| slashPrefix | camelCase, unique per squad | `salesPipeline` |

---

## slashPrefix Registry

Each squad MUST have a unique slashPrefix to avoid collisions:

| Squad | slashPrefix | Full Command Example |
|-------|-------------|---------------------|
| sales-pipeline-squad | `salesPipeline` | `/salesPipeline:prospect` |
| customer-success-squad | `csSuccess` | `/csSuccess:health-check` |
| ecommerce-ops-squad | `ecomOps` | `/ecomOps:price-optimize` |
| compliance-guardian-squad | `complianceGuard` | `/complianceGuard:audit` |
| finance-autopilot-squad | `finAutopilot` | `/finAutopilot:reconcile` |
| seo-growth-squad | `seoGrowth` | `/seoGrowth:site-audit` |
| legal-diligence-squad | `legalDiligence` | `/legalDiligence:due-diligence` |

---

## Markdown Formatting Standards

### Agent Files

```markdown
# {Agent Display Name}

{One-line description}

## Role
{2-3 sentences}

## Core Principles
- {Bullet list, 3-5 items}

## Commands
| Command | Description | Output |
|---------|-------------|--------|
{Table format, always}

## Guardrails
- {Bullet list}

## Interaction Style
- **Tone:** {value}
- **Output format:** {value}
- **Language:** {value}
```

### Task Files

```markdown
# {Task Name}

{One-line description}

## Input
| Field | Type | Required | Description |
{Table format, always}

## Output
| Deliverable | Format | Description |
{Table format, always}

## Process
1. {Numbered steps}

## Quality Criteria
- [ ] {Checkbox items}

## Error Handling
- {Bullet list of error → resolution}
```

### Workflow Files

```markdown
# {Workflow Name}

{One-line description}

## Prerequisites
- {Bullet list}

## Workflow Sequence
### Phase 1: {Name}
**Agent:** @{agent}
**Task:** `tasks/{task}.md`
...

## Success Criteria
- [ ] {Checkbox items}

## Error Handling
- {Bullet list}
```

---

## Language Standards

### Prompt Language: English

All agent prompts, task definitions, and workflow instructions are written in **English**.

**Rationale:** LLMs produce higher quality output with English prompts (larger training corpus). Cross-CLI compatibility is maximized.

### Documentation Language: Bilingual (PT-BR + EN)

README.md and user-guide.md use bilingual format:

```markdown
# Squad Name

## PT-BR

### Visao Geral
{Portuguese content}

### Inicio Rapido
{Portuguese content}

---

## EN

### Overview
{English content}

### Quick Start
{English content}
```

### Knowledge Base Language: English (with localized terms)

data/ files are primarily in English but include localized terms where relevant:

```markdown
## LGPD Reference

### Legal Bases (Bases Legais — Art. 7)
- Consent (Consentimento)
- Legitimate Interest (Interesse Legitimo)
- Contract Execution (Execucao de Contrato)
```

---

## Versioning

### Semantic Versioning (semver)

```
MAJOR.MINOR.PATCH

1.0.0 — Initial release
1.1.0 — New agent, task, or workflow added
1.0.1 — Bug fix in prompt or knowledge base
2.0.0 — Breaking change (restructured commands, removed features)
```

### Version Sync Points

| File | Version Field | Must Match |
|------|--------------|------------|
| squad.yaml | `version:` | Source of truth |
| squad.yaml | `metadata.version:` | Must match `version:` |
| config.yaml | `version:` | Must match squad.yaml |
| README.md | Version mention | Must match squad.yaml |

### Update Checklist

When updating a squad version:
- [ ] Update `version:` in squad.yaml
- [ ] Update `metadata.version:` in squad.yaml
- [ ] Update `version:` in config.yaml
- [ ] Update `updated_at:` in squad.yaml to current ISO date
- [ ] Update version reference in README.md
- [ ] Set `tested: true` only after re-validating

---

## Token Budget Guidelines (NFR2)

### Per-Agent Budget

| Component | Token Budget | Notes |
|-----------|-------------|-------|
| Role + Principles | ~500 tokens | Core identity |
| Commands table | ~300-500 tokens | Depends on command count |
| Guardrails | ~200-500 tokens | Tier 3 (legal/compliance) is heavier |
| Interaction Style | ~100-200 tokens | Brief |
| Routing (orchestrator) | ~300-500 tokens | Only for entry_agent |
| **Total per agent** | **~1,500-3,500 tokens** | **Hard limit: 4,000** |

### Optimization Techniques

1. **Concise language** — Remove filler words, be direct
2. **Tables over prose** — Structured data is more token-efficient than paragraphs
3. **Reference data/ instead of embedding** — "Apply BANT framework from data/sales-frameworks.md" vs copying the framework into the prompt
4. **Single-level nesting** — Avoid deeply nested structures in YAML/tables
5. **Action-oriented** — "Analyze X and produce Y" not "The agent should consider analyzing X in order to potentially produce Y"

---

*Source: NFR2, NFR7, NFR9, AD-5, AIOS conventions*
