# Squad Development Conventions

Reference document for all naming, formatting, versioning, language, and size rules.
All squads in the portfolio MUST follow these conventions.

**Source:** `docs/architecture/coding-standards.md`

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
| Config files | `.yaml` extension | fixed names | `squad.yaml`, `config.yaml` |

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

## Directory Structure (Canonical)

```
{squad-name}/
├── squad.yaml              # REQUIRED — Squad manifest
├── config.yaml             # REQUIRED — User configuration
├── README.md               # REQUIRED — Bilingual docs
├── user-guide.md           # REQUIRED — Bilingual guide
├── agents/                 # REQUIRED — Agent definitions
│   ├── {chief}.md          # Entry agent (orchestrator)
│   └── {specialist}.md     # Domain specialists (3-4)
├── tasks/                  # REQUIRED — Task definitions
│   └── {task}.md           # Min 3 tasks
├── workflows/              # REQUIRED — Orchestration
│   ├── {main}.md           # Full workflow
│   └── {quick}.md          # Quick workflow
├── templates/              # RECOMMENDED — Output templates
├── checklists/             # RECOMMENDED — Quality validation
└── data/                   # RECOMMENDED — Knowledge base
```

---

## slashPrefix Registry

Each squad has a unique, reserved slashPrefix:

| Squad | slashPrefix | Example Command |
|-------|-------------|-----------------|
| sales-pipeline-squad | `salesPipeline` | `/salesPipeline:prospect` |
| customer-success-squad | `csSuccess` | `/csSuccess:health-check` |
| ecommerce-ops-squad | `ecomOps` | `/ecomOps:price-optimize` |
| compliance-guardian-squad | `complianceGuard` | `/complianceGuard:audit` |
| finance-autopilot-squad | `finAutopilot` | `/finAutopilot:reconcile` |
| seo-growth-squad | `seoGrowth` | `/seoGrowth:site-audit` |
| legal-diligence-squad | `legalDiligence` | `/legalDiligence:due-diligence` |

---

## Versioning Rules

### Semantic Versioning (semver)

```
MAJOR.MINOR.PATCH

1.0.0 — Initial release
1.1.0 — New agent, task, or workflow added
1.0.1 — Bug fix in prompt or knowledge base
2.0.0 — Breaking change (restructured commands, removed features)
```

### Version Sync Points

These fields MUST always match:

| File | Field | Must Match |
|------|-------|------------|
| squad.yaml | `version:` | Source of truth |
| squad.yaml | `metadata.version:` | Must match `version:` |
| config.yaml | `version:` | Must match squad.yaml |
| README.md | Version mention | Must match squad.yaml |

---

## Language Rules

### Agent Prompts: English

All agent definitions, task files, and workflow instructions are written in English.
Rationale: LLMs produce higher quality output with English prompts.

### Documentation: Bilingual (PT-BR + EN)

README.md and user-guide.md use bilingual format with section headers:

```markdown
## PT-BR
{Portuguese content}

---

## EN
{English content}
```

PT-BR comes first (primary market), EN second (global reach).

### Knowledge Base: English with Localized Terms

data/ files primarily in English, with localized terms in parentheses:

```markdown
### Legal Bases (Bases Legais)
- Consent (Consentimento)
```

---

## Token Budgets

| Component | Budget | Hard Limit |
|-----------|--------|------------|
| Individual agent prompt | ~1,500-3,500 tokens | 4,000 tokens |
| Agent Role + Principles | ~500 tokens | — |
| Agent Commands table | ~300-500 tokens | — |
| Agent Guardrails | ~200-500 tokens | — |
| Agent Interaction Style | ~100-200 tokens | — |
| Orchestrator Routing | ~300-500 tokens | — |

### Optimization Techniques

1. Concise language — remove filler words
2. Tables over prose — more token-efficient
3. Reference data/ instead of embedding frameworks in prompts
4. Single-level nesting in structures
5. Action-oriented phrasing: "Analyze X, produce Y"

---

## Size Constraints

| Metric | Target | Hard Limit |
|--------|--------|------------|
| Squad without data/ | < 200KB | 300KB |
| Squad total (with data/) | < 500KB | 750KB |
| Individual file | < 50KB | 100KB |
| Individual data/ file | < 50KB | 100KB |
| Total files in data/ | 2-5 files | 8 files |

---

## Guardrail Tiers

| Tier | Applies To | Key Requirements |
|------|-----------|-----------------|
| **Standard** | Sales, E-commerce, SEO | No fabricated data, generic disclaimer, verify info |
| **Elevated** | Finance, Customer Success | + Confidence intervals, recommend professional, no tax advice |
| **Maximum** | Legal, Compliance | + Mandatory disclaimer on EVERY output, no legal opinions, cite articles, refuse litigation |

### Disclaimer Placement by Tier

| Location | Standard | Elevated | Maximum |
|----------|----------|----------|---------|
| Agent file (Guardrails section) | Yes | Yes | Yes |
| Orchestrator greeting | No | Brief note | Prominent |
| README.md | General note | Section | TOP of document |
| user-guide.md | FAQ mention | Section | TOP of document |
| Task/workflow output | No | Footer | Header on EVERY output |

---

## Placeholder Format

All templates use `{placeholder_name}` format with curly braces:

```
{squad-name}          — kebab-case identifier
{Agent Display Name}  — Title Case display name
{slashPrefix}         — camelCase prefix
{config_field_1}      — snake_case config field
{N}                   — numeric value
{YYYY-MM-DD}          — date format
```

Placeholders in comments use descriptive text after `#`:

```yaml
name: {squad-name}    # kebab-case, unique identifier
```
