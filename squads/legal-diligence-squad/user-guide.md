# Legal Diligence Squad -- User Guide

---

> ## LEGAL DISCLAIMER
>
> **IMPORTANT -- READ BEFORE USE:**
>
> This squad provides structured analysis for **DECISION SUPPORT only**. It does **NOT** constitute legal advice, legal opinion, or professional counsel of any kind. **No attorney-client relationship** is created by the use of this tool.
>
> **ALL findings, assessments, risk ratings, and recommendations MUST be validated by a qualified attorney licensed in the relevant jurisdiction.**
>
> This tool does **NOT** replace professional legal due diligence or licensed legal services. Users assume **full responsibility** for verifying all outputs with qualified legal professionals.

---

## Guia do Usuario (PT-BR)

Este guia cobre tudo o que voce precisa para usar o Legal Diligence Squad: configuracao, workflows, agentes, exemplos praticos e resolucao de problemas.

> **AVISO LEGAL:** Este squad fornece analise estruturada para SUPORTE A DECISAO apenas. NAO constitui aconselhamento juridico. Todos os resultados DEVEM ser validados por advogado qualificado.

## User Guide (EN)

This guide covers everything you need to use the Legal Diligence Squad: setup, workflows, agents, practical examples, and troubleshooting.

> **LEGAL DISCLAIMER:** This squad provides structured analysis for DECISION SUPPORT only. It does NOT constitute legal advice. All outputs MUST be validated by qualified legal counsel.

---

## Getting Started

### Prerequisites

- Synkra AIOX CLI v2.0+ installed and configured
- Node.js 18+
- Active Squads license

### Configuration

Edit `config.yaml` in the squad directory:

```yaml
jurisdiction: BR              # Primary jurisdiction
practice_area: corporate      # Practice area focus
deal_type: M&A                # Default deal type
document_language: en          # Document language
industry: technology           # Target industry
analysis_depth: standard       # standard or comprehensive
output_format: markdown
```

---

## Examples

### Example 1: Due Diligence of SaaS Startup Acquisition

**Scenario:** Your company is acquiring a B2B SaaS startup. You need to perform preliminary due diligence on the target.

```bash
# Step 1: Generate a customized DD checklist
squads run legal-diligence-squad dd-checklist-generator \
  --deal-type "M&A" \
  --jurisdiction "BR" \
  --industry "technology"

# Step 2: Run the due diligence review
squads run legal-diligence-squad due-diligence-review \
  --deal-context "Acquisition of B2B SaaS startup, 50 employees, BR jurisdiction"

# Step 3: Consolidate risks
squads run legal-diligence-squad risk-consolidation
```

**What you get:**
- Customized DD checklist with 80+ items across 10 categories
- Findings by category with severity classification
- Red flag identification (e.g., incomplete IP assignments, key person dependencies)
- Unified risk register with likelihood x impact scoring
- PRELIMINARY go/no-go assessment

**Sample output excerpt:**
```
DISCLAIMER: This analysis is for DECISION SUPPORT only...

Overall Risk Rating: MEDIUM
Data Room Completeness: 72%

CRITICAL Findings (1):
  1. Software IP assignment chain incomplete -- 3 early contractors
     have no IP assignment agreements. [Corporate/IP]

HIGH Findings (3):
  1. Key person dependency -- CTO and 2 lead engineers have no
     non-compete or retention agreements. [Employment]
  2. Open source compliance -- GPL v3 component detected in
     proprietary codebase, copyleft contamination risk. [IP]
  3. Customer concentration -- Top 3 customers represent 68% of
     annual recurring revenue. [Financial]

PRELIMINARY ASSESSMENT: CONDITIONAL GO
  Conditions: IP assignment remediation, key person retention,
  open source audit required before closing.

DISCLAIMER: This analysis is for DECISION SUPPORT only...
```

---

### Example 2: NDA Review with Red Flags

**Scenario:** You received an NDA from a potential partner and want to identify risk areas before signing.

```bash
squads run legal-diligence-squad contract-deep-analysis \
  --contract-type "NDA" \
  --client-side "receiving party"
```

**What you get:**
- Clause-by-clause risk analysis
- Market standard comparison for each clause
- Priority negotiation points

**Sample output excerpt:**
```
DISCLAIMER: This analysis is for DECISION SUPPORT only...

Contract Risk Level: HIGH
Clauses Analyzed: 12

CRITICAL Clauses (1):
  Non-Solicitation (Section 7):
    Risk: 3-year non-solicitation of employees extends beyond
    confidentiality purpose. May restrict normal business operations.
    Market Standard: Non-solicitation is atypical in standard NDAs.
    Suggestion: Remove or limit to 12 months for directly involved personnel.

HIGH Clauses (2):
  Definition of Confidential Information (Section 1):
    Risk: Definition includes "all information disclosed in any form"
    with no standard exclusions (public domain, prior knowledge).
    Market Standard: Standard NDAs include 4-5 carve-outs.
    Suggestion: Add standard exclusions per market practice.

  Remedies (Section 9):
    Risk: Liquidated damages of $500K per breach without basis.
    Market Standard: Injunctive relief + actual damages is standard.
    Suggestion: Remove liquidated damages, retain injunctive relief.

Priority Negotiation Points:
  1. [MUST-HAVE] Remove non-solicitation clause
  2. [MUST-HAVE] Add standard confidentiality exclusions
  3. [MUST-HAVE] Remove liquidated damages provision
  4. [NICE-TO-HAVE] Reduce term from 5 years to 3 years

DISCLAIMER: This analysis is for DECISION SUPPORT only...
```

---

### Example 3: IP Portfolio Assessment for Tech Acquisition

**Scenario:** You are evaluating the IP portfolio of a target company in a potential acquisition.

```bash
squads run legal-diligence-squad ip-portfolio-review \
  --industry "technology" \
  --transaction-context "acquisition"
```

**What you get:**
- Complete IP portfolio inventory by type
- Patent, trademark, copyright, and trade secret assessments
- Open source compliance review
- Risk summary with qualitative valuation indicators

**Sample output excerpt:**
```
DISCLAIMER: This analysis is for DECISION SUPPORT only...

IP Portfolio Summary:
  Patents: 8 (5 granted, 3 pending)
  Trademarks: 12 (10 registered, 2 pending)
  Copyrights: Software codebase (no registration)
  Trade Secrets: 3 identified processes
  Open Source: 47 components identified

CRITICAL Findings:
  1. Patent #3 (core algorithm): Continuation application rejected;
     appeal window closing in 45 days. Requires immediate attention.

HIGH Findings:
  1. Open Source: 2 AGPL v3 components found in server-side code.
     AGPL triggers source disclosure for network use (SaaS risk).
  2. Trade Secrets: No formal trade secret inventory or protection
     policy documented. Employee NDAs do not reference trade secrets.
  3. Copyright: No copyright assignment for 5 contractors who
     contributed to core codebase in years 1-2.

Valuation Indicators (Qualitative):
  - Patent portfolio covers core technology differentiator
  - Trademark portfolio has good geographic coverage
  - Open source risk requires remediation before deal close
  - Copyright chain has gaps requiring assignment remediation

DISCLAIMER: This analysis is for DECISION SUPPORT only...
```

---

## Workflows

### Full Due Diligence (< 15 min)

The complete workflow runs six phases:

1. **DD Checklist** (1-2 min) -- Customized checklist generation
2. **Document Review** (3-5 min) -- Systematic document analysis
3. **Contract Analysis** (3-4 min) -- Material contract review
4. **IP Review** (2-3 min) -- IP portfolio assessment
5. **Risk Consolidation** (2-3 min) -- Unified risk register
6. **Deal Summary** (1-2 min) -- Executive summary with PRELIMINARY go/no-go

```bash
squads run legal-diligence-squad full-due-diligence \
  --deal-type "M&A" --jurisdiction "BR" --industry "technology"
```

### Quick Contract Review (< 8 min)

Fast single-contract analysis:

```bash
squads run legal-diligence-squad quick-contract-review --contract-type "NDA"
```

---

## FAQ

### Does this replace my lawyer?

**ABSOLUTELY NOT.** This squad provides structured analysis to help you organize information, identify potential risk areas, and prepare for discussions with your legal counsel. It does NOT provide legal advice, legal opinions, or any form of professional legal counsel. Every output from this squad MUST be reviewed and validated by a qualified attorney licensed in the relevant jurisdiction.

### Can I use the outputs in a legal proceeding?

**No.** The outputs are preliminary analysis tools for decision support. They have no legal standing and should not be presented as legal analysis or opinions.

### How reliable are the risk ratings?

Risk ratings are based on pattern matching against established frameworks and market standards. They are indicative, not definitive. Confidence levels are stated for all assessments. A qualified attorney must validate all risk assessments in the context of the specific transaction and jurisdiction.

### Can I use this for active litigation?

**No.** This squad will REFUSE to analyze matters involving active litigation or criminal investigations. If you are dealing with active legal proceedings, consult a qualified attorney immediately.

### What jurisdictions does this cover?

The squad can analyze deals in any jurisdiction using general corporate and commercial principles. However, jurisdiction-specific legal requirements vary significantly. The squad will identify jurisdictional considerations and ALWAYS recommend engaging local counsel for jurisdiction-specific validation.

---

## Troubleshooting

### "The analysis seems too conservative"
The squad is designed to err on the side of flagging potential risks. It is better to flag a non-issue for attorney review than to miss a material risk. Your attorney can determine which flags require action.

### "I need more detailed analysis on a specific clause"
Use the `*contract-analysis` command with specific focus on the clause in question. Provide as much context as possible about the clause language and your concerns.

### "The DD checklist has too many items for my deal"
The checklist is comprehensive by design. Work with your legal team to identify which categories and items are relevant to your specific transaction.

---

> **DISCLAIMER: This squad provides structured analysis for DECISION SUPPORT only. It does NOT constitute legal advice, legal opinion, or professional counsel. ALL findings MUST be validated by a qualified attorney in the relevant jurisdiction.**

*Legal Diligence Squad v1.0.0*
