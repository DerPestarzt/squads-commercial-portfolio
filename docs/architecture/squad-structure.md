# Squad Structure — Canonical Architecture

**Source:** AD-1 (Declarative-Only), AD-3 (Template-First), FR1, FR10
**Reference:** `squad-creator-pro` directory layout

---

## Canonical Directory Structure

```
{squad-name}/
├── squad.yaml              # REQUIRED — Squad manifest (entry point for CLI)
├── config.yaml             # REQUIRED — User-customizable configuration
├── README.md               # REQUIRED — Bilingual documentation (PT-BR + EN)
├── user-guide.md           # REQUIRED — Bilingual usage guide
│
├── agents/                 # REQUIRED — Agent definitions
│   ├── {chief}.md          # Entry agent (orchestrator)
│   ├── {specialist-1}.md   # Domain specialist
│   ├── {specialist-2}.md   # Domain specialist
│   └── {specialist-3}.md   # Domain specialist (optional 4th)
│
├── tasks/                  # REQUIRED — Executable task definitions
│   ├── {task-1}.md         # Task with I/O contract
│   ├── {task-2}.md         # Task with I/O contract
│   └── ...
│
├── workflows/              # REQUIRED — Multi-agent orchestration
│   ├── {main-workflow}.md  # Primary end-to-end workflow
│   └── {quick-workflow}.md # Simplified quick-run workflow
│
├── templates/              # RECOMMENDED — Output templates
│   ├── {output-1}-tmpl.md  # Report/document template
│   └── ...
│
├── checklists/             # RECOMMENDED — Quality validation
│   ├── {domain}-quality.md # Output quality checklist
│   └── ...
│
└── data/                   # RECOMMENDED — Domain knowledge base
    ├── {frameworks}.md     # Methodologies and frameworks
    ├── {reference}.md      # Domain reference material
    └── ...
```

---

## squad.yaml — Manifest Anatomy

```yaml
# REQUIRED FIELDS
name: {kebab-case-squad-name}        # Unique identifier
version: 1.0.0                        # Semver
description: >-                       # 1-3 sentences, value-focused
  {What the squad does and who it's for.
  Key capabilities. Value proposition.}
author: {publisher-name}              # Display name
entry_agent: {chief-agent-slug}       # Filename without .md
slashPrefix: {camelCasePrefix}        # Unique CLI namespace

# RECOMMENDED FIELDS
short-title: {Display Name}          # For marketplace listing
tested: true                          # Manual validation passed
updated_at: "{ISO-8601}"             # Last update timestamp

# OPTIONAL FIELDS
settings:
  activation:
    show_greeting: true
    show_quick_commands: true

metadata:
  version: "{semver}"
  score: {squads-check-score}         # Populated after validation
```

### Naming Conventions (from CONVENTIONS.md)

| Element | Convention | Example |
|---------|-----------|---------|
| Squad directory | kebab-case | `sales-pipeline-squad` |
| Agent files | kebab-case.md | `pipeline-analyst.md` |
| Task files | kebab-case.md | `qualify-lead.md` |
| Workflow files | kebab-case.md | `full-pipeline.md` |
| Template files | kebab-case-tmpl.md | `prospect-report-tmpl.md` |
| slashPrefix | camelCase | `salesPipeline` |
| entry_agent | kebab-case (no .md) | `sales-chief` |
| Data files | kebab-case.md | `sales-frameworks.md` |

### Size Constraints (NFR1)

| Component | Target | Hard Limit |
|-----------|--------|------------|
| Individual agent prompt | ~3,500 tokens | 4,000 tokens |
| Squad without data/ | < 200KB | 300KB |
| Squad total | < 500KB | 750KB |
| Individual data file | < 50KB | 100KB |

---

## config.yaml — User Configuration Anatomy

```yaml
# REQUIRED
name: {squad-name}
version: {version}

# DOMAIN-SPECIFIC (varies per squad)
{domain_setting_1}: {default_value}    # With inline comment explaining
{domain_setting_2}: {default_value}

# COMMON ACROSS ALL SQUADS
language: en                            # Output language (en/pt-br)
output_format: markdown                 # Output format
```

**Design Principles:**
- Every config field MUST have a sensible default
- User should be able to run squad with zero config changes
- Domain-specific fields come first, common fields last
- Inline comments explain each field's purpose and valid values

---

## Cross-CLI Compatibility (FR7)

### Supported Runtimes

| CLI | Support Level | Notes |
|-----|--------------|-------|
| Claude Code | Full | Primary target, all features |
| Gemini CLI | Compatible | Standard markdown, no Claude-specific features |
| Codex CLI | Compatible | Standard markdown, no Claude-specific features |

### Compatibility Rules

1. **No proprietary XML tags** — Avoid `<antThinking>`, `<artifact>`, or any runtime-specific tags
2. **Standard Markdown only** — Headers, lists, tables, code blocks, bold, italic
3. **YAML frontmatter parseable** — Standard YAML 1.2 in agent files
4. **No tool_use references** — Agents must not reference specific tool names
5. **No MCP dependencies** — Squads operate via LLM prompting, not external tools
6. **Slash commands via slashPrefix** — `/salesPipeline:prospect` format works across CLIs
7. **No system prompt injection** — Agents define behavior via instruction, not system-level hacks

### Testing Cross-CLI Compatibility

```
1. Parse test: squad.yaml loads without error in target CLI
2. Agent test: entry_agent activates and shows greeting
3. Command test: at least 1 command executes and produces output
4. Workflow test: main workflow runs through first checkpoint
```

---

## File Anatomy Reference

### Agent File (.md)

See `agent-architecture.md` for full specification.

### Task File (.md)

See `workflow-patterns.md` (Section: Task Contract Specification).

### Workflow File (.md)

See `workflow-patterns.md` (Section: Orchestration Patterns).

---

*Source: AD-1, AD-3, FR1, FR7, FR10, NFR1, NFR9*
