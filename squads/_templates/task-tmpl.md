# {Task Name}

{One sentence describing what this task accomplishes and the value it delivers.}

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| {field_1} | string | Yes | {What this input represents and expected format} |
| {field_2} | string | No | {Optional context or additional data} |
| {field_3} | array | No | {List of items if applicable} |
| config.{field} | from config.yaml | Auto | {Configuration dependency loaded automatically} |

## Output

| Deliverable | Format | Description |
|-------------|--------|-------------|
| {output_1} | {markdown table / structured report / list} | {Primary deliverable — what the user gets} |
| {output_2} | {score / rating / classification} | {Assessment or metric output} |
| {output_3} | {action items / recommendations} | {Actionable next steps} |

## Process

1. **{Step 1 — Gather}:** {Collect and validate input data. If required fields are missing, ask the user before proceeding.}
2. **{Step 2 — Analyze}:** {Apply the relevant framework or methodology from data/ to the input. Reference: `data/{framework-file}.md`}
3. **{Step 3 — Assess}:** {Score, classify, or evaluate based on the framework criteria. Be explicit about scoring methodology.}
4. **{Step 4 — Synthesize}:** {Combine findings into the output format. Include all deliverables listed in Output section.}
5. **{Step 5 — Recommend}:** {Provide specific, actionable next steps based on the analysis. State assumptions and limitations.}

## Framework

{If this task uses a specific methodology, document it here. Remove if not applicable.}

### {Framework Name} (e.g., BANT Qualification)

| Dimension | Description | Scoring |
|-----------|-------------|---------|
| {dimension_1} | {What to evaluate} | {1-10 scale or qualitative criteria} |
| {dimension_2} | {What to evaluate} | {Scoring criteria} |
| {dimension_3} | {What to evaluate} | {Scoring criteria} |
| {dimension_4} | {What to evaluate} | {Scoring criteria} |

**Classification:**
- Score >= {threshold_high}: {Label} — {Action}
- Score {threshold_mid}-{threshold_high-1}: {Label} — {Action}
- Score < {threshold_mid}: {Label} — {Action}

## Quality Criteria

- [ ] Output includes ALL deliverables listed in Output section
- [ ] Methodology/framework correctly applied (if applicable)
- [ ] Sources and assumptions explicitly stated
- [ ] Guardrails respected (no fabricated data, disclaimers present where required)
- [ ] Output is actionable — user can take next steps based on results
- [ ] Language matches config.yaml setting

## Error Handling

- **Missing required input:** Ask user for the specific missing field with example of expected format
- **Ambiguous input:** Present your interpretation and ask for confirmation before proceeding
- **Insufficient data for analysis:** Provide partial analysis with explicit caveats about limitations
- **Off-topic request:** Redirect user to available commands via *help
- **Framework not applicable:** Explain why and suggest alternative approach
