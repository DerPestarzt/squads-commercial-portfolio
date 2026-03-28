---

# Quick Contract Review Workflow

> **DISCLAIMER: All outputs from this workflow are for DECISION SUPPORT only and do NOT constitute legal advice, legal opinion, or professional counsel. ALL findings MUST be validated by a qualified attorney in the relevant jurisdiction.**

## Purpose

Fast single-contract analysis with risk highlights. Analyze one contract with clause-by-clause risk assessment, market standard comparison, and priority negotiation points.

## Prerequisites

- Legal Diligence Squad agents available: @contract-reviewer
- Input: contract text, clause descriptions, or contract summary

## Duration Target

**Target:** < 8 minutes total

| Step | Target Duration | Agent |
|------|----------------|-------|
| Context Gathering | 1-2 min | @contract-reviewer |
| Clause Analysis | 3-4 min | @contract-reviewer |
| Risk Summary | 1-2 min | @contract-reviewer |

---

## Workflow Steps

### Step 1: Contract Context (1-2 min)
- Collect contract text or description from user
- Identify contract type (SPA, SHA, NDA, licensing, etc.)
- Confirm governing law and client side (buyer/seller)

### Step 2: Clause-by-Clause Analysis (3-4 min)
- Activate @contract-reviewer
- Execute `tasks/contract-deep-analysis.md`
- Analyze each material clause:
  - Risk level (CRITICAL / HIGH / MEDIUM / LOW / ACCEPTABLE)
  - Market standard comparison
  - Negotiation suggestions

### Step 3: Risk Summary and Delivery (1-2 min)
- Compile clause-level risks into contract-level assessment
- Prioritize negotiation points
- Deliver analysis with mandatory disclaimers

---

## Output

Contract analysis following `templates/contract-analysis-tmpl.md` with:
- Mandatory disclaimer (top and bottom)
- Contract overview
- Clause-by-clause risk table
- Cross-clause interaction issues
- Priority negotiation points
- Explicit limitations of analysis

**ALL outputs include the mandatory disclaimer that this is for DECISION SUPPORT only and does NOT constitute legal advice.**
