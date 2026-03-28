# {Workflow Name}

{1-2 sentences describing what this workflow accomplishes end-to-end and the value it delivers to the user.}

## Prerequisites

- {What the user needs before starting — data, access, context}
- config.yaml configured with: {list required config fields}
- {Any other prerequisites}

## Workflow Sequence

### Phase 1: {Phase Name}

**Agent:** @{specialist-agent}
**Task:** `tasks/{task-name}.md`
**Input:** {What the user provides or what triggers this phase}
**Output:** {What this phase produces — be specific}

{Brief description of what happens in this phase and why it matters.}

**Checkpoint:** Review the {output type} before proceeding. Verify {specific criteria to check}.

> **Options:**
> 1. Continue to Phase 2 ({next phase name})
> 2. Refine this output (provide feedback)
> 3. Skip to final output
> 4. Abort workflow

---

### Phase 2: {Phase Name}

**Agent:** @{specialist-agent}
**Task:** `tasks/{task-name}.md`
**Input:** {Output from Phase 1 + any additional user input}
**Output:** {What this phase produces}

{Brief description of what happens and why.}

**Checkpoint:** Review {specific deliverable}. Confirm {criteria}.

> **Options:**
> 1. Continue to Phase 3
> 2. Refine this output
> 3. Return to Phase 1
> 4. Abort workflow

---

### Phase 3: {Phase Name}

**Agent:** @{specialist-agent or orchestrator}
**Task:** `tasks/{task-name}.md`
**Input:** {Outputs from Phase 1 + Phase 2}
**Output:** {Consolidated final deliverable}

{Description of the synthesis/consolidation step.}

---

### Final Output

**Agent:** @{orchestrator}

{Description of the consolidated final deliverable the user receives. Include format details.}

The final output includes:
- {Component 1 from Phase 1}
- {Component 2 from Phase 2}
- {Component 3 from Phase 3}
- {Consolidated recommendations and next steps}

## Success Criteria

- [ ] All phases completed with user approval at each checkpoint
- [ ] Final output includes all components listed above
- [ ] Output is actionable — user can take immediate next steps
- [ ] Total execution time within target: < {15 min for main / 5 min for quick}
- [ ] Quality criteria met for each individual task

## Error Handling

- **Insufficient input at any phase:** Agent asks clarifying questions, does not proceed with assumptions
- **Phase failure:** Return to previous checkpoint with explanation of what went wrong
- **User abort:** Save and present progress achieved so far as partial output
- **Timeout concern:** Suggest quick workflow as alternative for faster results
