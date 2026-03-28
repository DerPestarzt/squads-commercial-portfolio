# Knowledge Base Architecture — Domain Expertise & Data Organization

**Source:** AD-4 (KB Isolation with Shared Patterns), FR12
**Reference:** `squad-creator-pro/data/` and `squad-creator-pro/minds/` patterns

---

## Design Principle: Isolated but Patterned

Cada squad tem seu próprio `data/` completamente independente. Não há shared knowledge base entre squads. Porém, todos seguem os mesmos **patterns de organização**.

**Rationale:**
- Squads são vendidos e instalados individualmente — sem dependências externas
- Comprador do `compliance-guardian-squad` não precisa do `sales-pipeline-squad`
- Patterns compartilhados garantem consistência sem coupling

---

## data/ Directory Structure (Standard Pattern)

```
data/
├── {domain}-frameworks.md     # Methodologies, models, decision frameworks
├── {domain}-reference.md      # Reference material, regulations, standards
├── {domain}-templates.md      # Example templates for common outputs
└── {specialized}.md           # Domain-specific additional material
```

### File Types

| Type | Purpose | Token Budget | Example |
|------|---------|-------------|---------|
| **Frameworks** | Methodologies the agents apply | 3,000-5,000 | BANT, MEDDIC, SPIN Selling |
| **Reference** | Domain knowledge for context | 3,000-8,000 | LGPD articles, IFRS standards |
| **Templates** | Example outputs for agents to follow | 2,000-4,000 | Email templates, report formats |
| **Specialized** | Additional domain-specific material | 2,000-5,000 | KPI library, pricing models |

### Size Guidelines

| Metric | Target | Rationale |
|--------|--------|-----------|
| Total data/ size | < 300KB | Keep squad under 500KB total |
| Individual file | < 50KB | Parseable in single LLM context |
| Total files in data/ | 2-5 | Focused, not encyclopedic |
| Token density | Practical > comprehensive | Agents need actionable info, not textbooks |

---

## Knowledge Base Per Squad

### sales-pipeline-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `sales-frameworks.md` | BANT, MEDDIC, SPIN Selling, Challenger Sale — scoring criteria, question banks, qualification matrices | ~4,000 tokens |
| `email-templates.md` | Cold outreach (5 verticals), warm follow-up (3 stages), break-up emails, subject line patterns | ~3,500 tokens |
| `icp-templates.md` | ICP framework, buyer persona templates, segmentation criteria by vertical | ~2,500 tokens |

### customer-success-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `cs-frameworks.md` | Health score model (weighted dimensions), segmentation (high/low/tech touch), CS maturity model | ~4,000 tokens |
| `retention-playbooks.md` | 5+ playbook templates: declining usage, support escalation, renewal risk, sponsor change, competitor threat | ~4,500 tokens |

### ecommerce-ops-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `ecommerce-frameworks.md` | Pricing strategies (cost-plus, value-based, competitive, dynamic), catalog management, review response | ~3,500 tokens |
| `pricing-models.md` | Elasticity models, promotional strategies by vertical, markup benchmarks | ~3,000 tokens |

### compliance-guardian-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `lgpd-reference.md` | LGPD operational summary: principles (art. 6), legal bases (art. 7), data subject rights (art. 18), controller obligations, ANPD, sanctions (art. 52) | ~6,000 tokens |
| `gdpr-reference.md` | GDPR operational summary: principles (art. 5), legal bases (art. 6), rights (arts. 15-22), DPIA (art. 35), DPO (arts. 37-39), transfers (ch. V), fines (art. 83) | ~6,000 tokens |
| `compliance-templates.md` | Policy templates (privacy, cookies, retention, incident response), ROPA template, consent forms | ~4,000 tokens |

### finance-autopilot-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `finance-frameworks.md` | DuPont analysis, ratio analysis, working capital management, forecast methods (time series, driver-based) | ~4,000 tokens |
| `reporting-standards.md` | IFRS vs GAAP vs BR-GAAP comparison for Income Statement, Balance Sheet, Cash Flow Statement | ~5,000 tokens |
| `kpi-library.md` | Financial KPIs by category: liquidity, profitability, efficiency, leverage — formulas and benchmarks | ~3,500 tokens |

### seo-growth-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `seo-frameworks.md` | Pillar-cluster model, topical authority, E-E-A-T, search intent framework, Core Web Vitals checklist | ~4,000 tokens |
| `on-page-checklist.md` | Complete on-page SEO checklist: title, meta, headings, images, links, schema, speed, mobile | ~2,500 tokens |
| `content-templates.md` | Content brief template, blog post outline, pillar page structure, product page SEO | ~3,000 tokens |

### legal-diligence-squad/data/

| File | Content | Est. Size |
|------|---------|-----------|
| `dd-frameworks.md` | DD checklists by category (corporate, financial, IP, employment, litigation, regulatory), red flags, deal structures | ~5,000 tokens |
| `contract-patterns.md` | Standard clauses by contract type (SPA, SHA, NDA, licensing, employment), risk indicators, market benchmarks | ~5,000 tokens |
| `ip-reference.md` | IP types and protections, open source licenses (MIT, Apache, GPL), trade secret criteria | ~3,500 tokens |
| `risk-matrices.md` | Risk register templates, likelihood x impact scales, materiality thresholds, industry-specific patterns | ~3,000 tokens |

---

## Content Quality Guidelines

### What to Include

- **Actionable frameworks** — Agents need to APPLY these, not just know about them
- **Scoring criteria** — Clear rubrics for evaluation tasks (1-10 scales, pass/fail criteria)
- **Example outputs** — Show agents what good output looks like
- **Decision trees** — When X, do Y; when Z, do W
- **Common patterns** — Industry-standard structures that buyers expect

### What NOT to Include

- **Copyrighted full texts** — Summarize, reference, don't copy entire regulations
- **Real company data** — All examples use fictional companies
- **PII** — No personal information (NFR5)
- **Outdated information** — Version references, check dates
- **Generic filler** — Every sentence must help an agent produce better output
- **Academic citations** — Focus on practical application, not scholarly rigor

### Source Attribution

```markdown
## Sources & References

> This knowledge base summarizes publicly available frameworks and methodologies.
> For authoritative reference, consult the original sources:
> - LGPD: Lei 13.709/2018 (planalto.gov.br)
> - GDPR: Regulation (EU) 2016/679 (eur-lex.europa.eu)
> - BANT: IBM Sales Methodology
```

---

*Source: AD-4, FR12, NFR5, squad-creator-pro data patterns*
