# SEO Growth Squad -- User Guide

---

## Guia do Usuario (PT-BR)

Este guia cobre tudo o que voce precisa para usar o SEO Growth Squad: configuracao, workflows, agentes, exemplos praticos e resolucao de problemas.

> **Aviso:** Resultados de SEO nao sao garantidos. Este squad fornece analise e recomendacoes baseadas em melhores praticas. Fatores externos como algoritmos, concorrencia e autoridade do dominio impactam os resultados.

## User Guide (EN)

This guide covers everything you need to use the SEO Growth Squad: setup, workflows, agents, practical examples, and troubleshooting.

> **Disclaimer:** SEO results are not guaranteed. This squad provides analysis and recommendations based on best practices. External factors like algorithms, competition, and domain authority impact results.

---

## Getting Started

### Prerequisites

- Synkra AIOX CLI v2.0+ installed and configured
- Node.js 18+
- Active Squads license

### Configuration

Edit `config.yaml` in the squad directory:

```yaml
website_url: "https://yoursite.com"
industry: saas                    # your industry
target_market: national           # national, local, global
content_language: en              # content language
competitors: []                   # competitor domains
focus_keywords: []                # seed keywords
content_types:
  - blog
  - landing
  - product
  - pillar
```

---

## Examples

### Example 1: Blog SEO Audit

**Scenario:** You run a tech blog and want to understand your site's technical SEO health.

```bash
# Step 1: Run a full technical audit
squads run seo-growth-squad site-audit --url "https://myblog.com"
```

**What you get:**
- Health score (0-100)
- Issues classified by severity (CRITICAL / WARNING / INFO)
- Core Web Vitals assessment (LCP, INP, CLS)
- Prioritized fix list with effort estimates

**Sample output excerpt:**
```
Overall Health Score: 72/100

CRITICAL Issues (2):
  1. Missing XML sitemap -- Impact: Crawl coverage
  2. 5 pages with noindex that should be indexed

WARNING Issues (4):
  1. LCP at 3.8s (target: < 2.5s) on homepage
  2. Missing structured data on blog posts
  ...

Fix Priority List:
  1. Create and submit XML sitemap [Effort: Low]
  2. Remove noindex from key pages [Effort: Low]
  3. Optimize hero image for LCP improvement [Effort: Medium]
```

---

### Example 2: SaaS Keyword Strategy

**Scenario:** You are launching a SaaS product for project management and need a content strategy.

```bash
# Step 1: Run keyword research
squads run seo-growth-squad keyword-research \
  --niche "project management software" \
  --seed-keywords "project management, task tracking, team collaboration" \
  --competitors "asana.com, monday.com, trello.com"
```

**What you get:**
- 15-20 keyword clusters organized by search intent
- Topic map with pillar-cluster hierarchy
- Content gap analysis vs competitors
- Opportunity list ranked by priority

**Sample output excerpt:**
```
Cluster 1: "Project Management Basics" (Informational)
  - what is project management (Volume: High, Difficulty: High)
  - project management methodology (Volume: Med, Difficulty: Med)
  - project management for small teams (Volume: Med, Difficulty: Low) <-- Quick Win
  Content Type: Pillar Page

Cluster 2: "Tool Comparisons" (Commercial)
  - asana vs monday (Volume: High, Difficulty: Med)
  - best project management tools 2026 (Volume: High, Difficulty: High)
  Content Type: Comparison Blog Posts

Content Gaps vs Competitors:
  - "agile project management for startups" -- None of the 3 competitors rank
  - "project management templates free" -- Only monday.com covers this
```

---

### Example 3: Pillar Page Content Brief

**Scenario:** You want to create a comprehensive pillar page targeting "remote team management."

```bash
# Step 1: Generate a content brief
squads run seo-growth-squad content-brief \
  --keyword "remote team management" \
  --content-type pillar
```

**What you get:**
- 3 title options optimized for SEO and CTR
- Meta description draft
- Full H2/H3 outline with key points per section
- Word count target based on competitor analysis
- Semantic keywords to include
- Internal linking strategy
- Competing pages analysis with strengths/weaknesses

**Sample output excerpt:**
```
Title Options:
  1. Remote Team Management: The Complete Guide (2026) (52 chars)
  2. How to Manage Remote Teams: Strategy, Tools & Tips (51 chars)
  3. Remote Team Management Guide for Growing Companies (51 chars)

Outline:
  H1: Remote Team Management: The Complete Guide
  H2: What is Remote Team Management?
  H2: 7 Challenges of Managing Remote Teams
  H2: Remote Team Management Best Practices
  H2: Essential Tools for Remote Team Management
  H2: How to Build a Remote Team Culture
  H2: Measuring Remote Team Performance
  H2: FAQ

Word Count Target: 4,200 words (competitors average: 3,800)
Competing pages average CLS: 0.08 -- opportunity for technical edge
```

---

## Workflows

### Full SEO Strategy (< 12 min)

The complete workflow runs four phases in sequence:

1. **Technical Audit** (2-4 min) -- Site health assessment
2. **Keyword Research** (3-5 min) -- Clusters, gaps, opportunities
3. **Content Planning** (2-3 min) -- Calendar and briefs
4. **Prioritization** (1-2 min) -- Unified action plan

```bash
squads run seo-growth-squad full-seo-strategy --url "https://yoursite.com"
```

### Quick Optimize (< 5 min)

Fast single-page optimization or content brief:

```bash
# Optimize existing page
squads run seo-growth-squad quick-optimize --mode page --url "https://yoursite.com/blog/post"

# Generate content brief
squads run seo-growth-squad quick-optimize --mode brief --keyword "target keyword"
```

---

## Agent Reference

| Agent | When to Use |
|-------|------------|
| **SEO Chief** | Starting point -- routes to the right specialist |
| **Technical Auditor** | Site health, speed, mobile, crawlability issues |
| **Keyword Strategist** | New content strategy, keyword research, competitor gaps |
| **Content Optimizer** | Improving existing pages, creating content briefs |
| **Performance Analyst** | Tracking progress, identifying declining content |

---

## Troubleshooting

### "My site audit shows too many issues"
Start with CRITICAL issues only. These have the highest impact on rankings. WARNING and INFO items can be addressed incrementally.

### "Keyword volumes seem estimated"
Keyword volume data is directional, not exact. Use it for relative prioritization between keywords, not as absolute traffic predictions.

### "Content brief word count seems high"
Word count targets are based on top-ranking competitors. You don't have to match them exactly -- focus on comprehensiveness and quality. A shorter, better article can outrank a longer, weaker one.

---

*SEO Growth Squad v1.0.0*
