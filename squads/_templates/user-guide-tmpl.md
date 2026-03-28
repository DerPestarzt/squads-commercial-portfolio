# {Squad Display Name} — User Guide

---

## PT-BR

### Primeiros Passos

#### Pre-requisitos

- CLI compativel instalado (Claude Code, Gemini CLI, ou Codex CLI)
- Squad instalado via `squads install {squad-name}`

#### Configuracao Inicial

Edite `config.yaml` para personalizar o comportamento do squad:

```yaml
{config_field_1}: {default}    # {descricao}
{config_field_2}: {default}    # {descricao}
language: en                    # Idioma dos outputs
```

> Todos os campos tem defaults sensiveis — voce pode usar o squad sem configurar nada.

#### Primeira Execucao

1. Ative: `/{slashPrefix}:{entry_agent}`
2. O agente se apresenta e mostra comandos disponiveis
3. Execute: `*{main-command}`
4. Forneca os dados solicitados
5. Revise o resultado e siga as recomendacoes

### Workflows

#### {Main Workflow Name} (Completo)

**Duracao estimada:** ~{N} minutos
**O que faz:** {Descricao do fluxo end-to-end}

**Fases:**
1. **{Phase 1}** — {O que acontece, qual agente}
2. **{Phase 2}** — {O que acontece, qual agente}
3. **{Phase 3}** — {O que acontece, qual agente}

**Como executar:**
```
*{workflow-command}
```

**Exemplo de input:**
```
{Exemplo realista de input que o usuario forneceria}
```

**Exemplo de output (resumido):**
```
{Exemplo resumido do output esperado}
```

#### {Quick Workflow Name} (Rapido)

**Duracao estimada:** ~{N} minutos
**O que faz:** {Descricao da versao simplificada}

**Como executar:**
```
*{quick-command}
```

### Agentes em Detalhe

#### {emoji} {Agent 1 — Orchestrator}

**Funcao:** {Descricao detalhada}
**Comandos:** `*{cmd1}`, `*{cmd2}`, `*{cmd3}`
**Quando usar:** {Cenarios de uso}

#### {emoji} {Agent 2 — Specialist}

**Funcao:** {Descricao detalhada}
**Especialidade:** {Area de expertise}
**Output tipico:** {O que produz}

#### {emoji} {Agent 3 — Specialist}

**Funcao:** {Descricao detalhada}
**Especialidade:** {Area de expertise}
**Output tipico:** {O que produz}

#### {emoji} {Agent 4 — Specialist}

**Funcao:** {Descricao detalhada}
**Especialidade:** {Area de expertise}
**Output tipico:** {O que produz}

### Melhores Praticas

- {Dica 1: Como fornecer inputs de qualidade para melhores resultados}
- {Dica 2: Quando usar o workflow completo vs rapido}
- {Dica 3: Como personalizar via config.yaml para seu caso de uso}
- {Dica 4: Frequencia recomendada de uso}

### FAQ

**P: {Pergunta frequente 1}**
R: {Resposta}

**P: {Pergunta frequente 2}**
R: {Resposta}

**P: {Pergunta frequente 3 — "Este squad substitui um profissional?"}**
R: {Nao. O squad auxilia e acelera o trabalho, mas decisoes criticas devem ser validadas por um profissional qualificado.}

### Solucao de Problemas

| Problema | Causa Provavel | Solucao |
|----------|---------------|---------|
| {Problema 1} | {Causa} | {Solucao} |
| {Problema 2} | {Causa} | {Solucao} |
| {Problema 3} | {Causa} | {Solucao} |

---

## EN

### Getting Started

#### Prerequisites

- Compatible CLI installed (Claude Code, Gemini CLI, or Codex CLI)
- Squad installed via `squads install {squad-name}`

#### Initial Configuration

Edit `config.yaml` to customize squad behavior:

```yaml
{config_field_1}: {default}    # {description}
{config_field_2}: {default}    # {description}
language: en                    # Output language
```

> All fields have sensible defaults — you can use the squad without configuring anything.

#### First Run

1. Activate: `/{slashPrefix}:{entry_agent}`
2. The agent introduces itself and shows available commands
3. Run: `*{main-command}`
4. Provide the requested data
5. Review the output and follow recommendations

### Workflows

#### {Main Workflow Name} (Full)

**Estimated duration:** ~{N} minutes
**What it does:** {End-to-end flow description}

**Phases:**
1. **{Phase 1}** — {What happens, which agent}
2. **{Phase 2}** — {What happens, which agent}
3. **{Phase 3}** — {What happens, which agent}

**How to run:**
```
*{workflow-command}
```

**Example input:**
```
{Realistic example of user input}
```

**Example output (summarized):**
```
{Summarized expected output}
```

#### {Quick Workflow Name} (Quick)

**Estimated duration:** ~{N} minutes
**What it does:** {Simplified version description}

**How to run:**
```
*{quick-command}
```

### Agent Deep Dives

#### {emoji} {Agent 1 — Orchestrator}

**Function:** {Detailed description}
**Commands:** `*{cmd1}`, `*{cmd2}`, `*{cmd3}`
**When to use:** {Usage scenarios}

#### {emoji} {Agent 2 — Specialist}

**Function:** {Detailed description}
**Expertise:** {Area of expertise}
**Typical output:** {What it produces}

#### {emoji} {Agent 3 — Specialist}

**Function:** {Detailed description}
**Expertise:** {Area of expertise}
**Typical output:** {What it produces}

#### {emoji} {Agent 4 — Specialist}

**Function:** {Detailed description}
**Expertise:** {Area of expertise}
**Typical output:** {What it produces}

### Best Practices

- {Tip 1: How to provide quality inputs for best results}
- {Tip 2: When to use full workflow vs quick workflow}
- {Tip 3: How to customize via config.yaml for your use case}
- {Tip 4: Recommended frequency of use}

### FAQ

**Q: {Frequent question 1}**
A: {Answer}

**Q: {Frequent question 2}**
A: {Answer}

**Q: {Frequent question 3 — "Does this squad replace a professional?"}**
A: {No. The squad assists and accelerates work, but critical decisions should be validated by a qualified professional.}

### Troubleshooting

| Problem | Likely Cause | Solution |
|---------|-------------|---------|
| {Problem 1} | {Cause} | {Solution} |
| {Problem 2} | {Cause} | {Solution} |
| {Problem 3} | {Cause} | {Solution} |
