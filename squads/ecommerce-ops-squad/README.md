# E-commerce Ops Squad

> **Optimize pricing. Perfect your catalog. Outpace competitors.**

> **Otimize precos. Aperfei-coe seu catalogo. Supere concorrentes.**

---

## Overview / Visao Geral

**EN:** The E-commerce Ops Squad is an AI-powered team of 5 specialized agents that helps e-commerce teams make data-driven decisions across pricing, catalog management, customer reviews, and competitive intelligence. It transforms hours of manual analysis into minutes of actionable insights — optimizing margins, improving SEO, understanding customer sentiment, and tracking the competitive landscape.

**PT-BR:** O E-commerce Ops Squad e uma equipe de 5 agentes especializados com IA que ajuda times de e-commerce a tomar decisoes orientadas a dados em precos, gestao de catalogo, reviews de clientes e inteligencia competitiva. Transforma horas de analise manual em minutos de insights acionaveis — otimizando margens, melhorando SEO, entendendo sentimento do cliente e monitorando o cenario competitivo.

---

## :busts_in_silhouette: Agents / Agentes

| Agent | Name | Role / Funcao |
|-------|------|---------------|
| :crown: **ecom-chief** | Maxwell | Orchestrator — routes requests, manages workflows / Orquestrador — roteia requests, gerencia workflows |
| :moneybag: **pricing-strategist** | Petra | Dynamic pricing and margin optimization / Precos dinamicos e otimizacao de margem |
| :mag: **catalog-optimizer** | Cleo | SEO, descriptions, taxonomy, cross-sell / SEO, descricoes, taxonomia, cross-sell |
| :speech_balloon: **review-analyst** | Riva | Sentiment analysis and complaint patterns / Analise de sentimento e padroes de reclamacao |
| :eyes: **competitor-tracker** | Hawk | Price comparison and market positioning / Comparacao de precos e posicionamento de mercado |

---

## :zap: Quick Start (< 5 min) / Inicio Rapido

### Quick Pricing Optimization / Otimizacao Rapida de Precos

**EN:**
```
/ecomOps *price-optimize

Provide product data:
> Product: Bamboo Cutting Board Set
> Cost: $12.50
> Current price: $34.99
> Competitors: $29.99-$39.99 range
```

**PT-BR:**
```
/ecomOps *price-optimize

Forneca dados do produto:
> Produto: Kit de Tabuas de Bambu
> Custo: $12.50
> Preco atual: $34.99
> Concorrentes: faixa de $29.99-$39.99
```

The squad will produce a pricing recommendation with margin analysis,
competitive positioning, and three price options (conservative, recommended,
aggressive).

O squad produzira uma recomendacao de preco com analise de margem,
posicionamento competitivo e tres opcoes de preco (conservador, recomendado,
agressivo).

---

## :computer: Commands / Comandos

| Command / Comando | Description / Descricao |
|-------------------|------------------------|
| `*price-optimize` | Optimize product pricing / Otimizar preco de produto |
| `*catalog-audit` | Audit catalog for SEO and quality / Auditar catalogo para SEO e qualidade |
| `*review-analysis` | Analyze customer reviews / Analisar reviews de clientes |
| `*competitor-watch` | Monitor competitive landscape / Monitorar cenario competitivo |
| `*ops-report` | Full operations review / Revisao completa de operacoes |
| `*help` | Show all commands / Mostrar todos os comandos |

---

## :gear: Workflows

### Full Ops Review (< 15 min)
**EN:** Comprehensive five-phase operations review covering catalog quality,
pricing optimization, customer reviews, competitive landscape, and a
consolidated action report.

**PT-BR:** Revisao operacional completa em cinco fases cobrindo qualidade de
catalogo, otimizacao de precos, reviews de clientes, cenario competitivo e
relatorio consolidado de acoes.

```
catalog-audit → price-optimize → review-analysis → competitor-watch → ops-report
```

### Quick Pricing (< 5 min)
**EN:** Rapid pricing analysis for a single product. Input product cost and
competitor context, get three pricing options with margin impact.

**PT-BR:** Analise rapida de preco para um unico produto. Insira custo e
contexto competitivo, receba tres opcoes de preco com impacto na margem.

```
product data → pricing analysis → recommendation
```

---

## :wrench: Configuration / Configuracao

Key settings in `config.yaml`:

| Setting | Default | Description / Descricao |
|---------|---------|------------------------|
| `platform` | shopify | E-commerce platform / Plataforma de e-commerce |
| `currency` | USD | Store currency / Moeda da loja |
| `pricing_strategy` | competitive | Pricing approach / Abordagem de precos |
| `pricing_rules.min_margin_pct` | 15% | Minimum margin floor / Piso minimo de margem |
| `pricing_rules.rounding` | psychological | Price rounding / Arredondamento de preco |
| `catalog.seo_min_title_length` | 30 | Min SEO title length / Comprimento min titulo SEO |
| `competitors.max_tracked` | 10 | Max competitors / Max concorrentes |

---

## :open_file_folder: Structure / Estrutura

```
ecommerce-ops-squad/
├── squad.yaml              # Squad definition / Definicao do squad
├── config.yaml             # Configuration / Configuracao
├── agents/                 # Agent definitions / Definicoes dos agentes
│   ├── ecom-chief.md
│   ├── pricing-strategist.md
│   ├── catalog-optimizer.md
│   ├── review-analyst.md
│   └── competitor-tracker.md
├── tasks/                  # Task contracts / Contratos de tasks
│   ├── price-optimization.md
│   ├── catalog-audit.md
│   ├── review-synthesis.md
│   └── competitive-analysis.md
├── workflows/              # Workflow definitions / Definicoes de workflows
│   ├── full-ops-review.md
│   └── quick-pricing.md
├── data/                   # Knowledge base / Base de conhecimento
│   ├── ecommerce-frameworks.md
│   └── pricing-models.md
├── templates/              # Output templates / Templates de saida
│   ├── pricing-report-tmpl.md
│   └── catalog-audit-tmpl.md
├── checklists/             # Quality checklists / Checklists de qualidade
│   └── ecom-quality.md
├── README.md               # This file / Este arquivo
└── user-guide.md           # Detailed guide / Guia detalhado
```

---

## :moneybag: Pricing / Preco

**$29.99/month** per workspace.

Includes all 5 agents, unlimited pricing optimizations, catalog audits,
review analyses, and competitive reports.

Inclui todos os 5 agentes, otimizacoes de preco ilimitadas, auditorias de
catalogo, analises de reviews e relatorios competitivos ilimitados.

---

## :book: Documentation / Documentacao

- **User Guide / Guia do Usuario:** [user-guide.md](user-guide.md)
- **E-commerce Frameworks:** [data/ecommerce-frameworks.md](data/ecommerce-frameworks.md)
- **Pricing Models / Modelos de Preco:** [data/pricing-models.md](data/pricing-models.md)

---

*Synkra AIOX | E-commerce Ops Squad v1.0.0*
