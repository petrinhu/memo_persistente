# memo_persistente

![License](https://img.shields.io/badge/license-AGPL--3.0-blue)
![Type](https://img.shields.io/badge/type-Claude%20Code%20Skill-blue)
![Status](https://img.shields.io/badge/status-stable-brightgreen)
![Language](https://img.shields.io/badge/lang-pt--br%20%2F%20en-lightgrey)
![Trigger](https://img.shields.io/badge/trigger-pre--clear%20%2F%20model--switch-orange)

---

## Português (pt-br)

Skill do Claude Code que congela o estado da sessão atual em memória persistente, de forma que **qualquer sessão subsequente** (após `/clear`, troca de modelo Opus↔Sonnet, ou retomada dias depois) possa continuar o trabalho sem perder contexto.

### Instalação

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/petrinhu/memo_persistente.git
```

Auto-discovered pelo Claude Code. Trigger automático em frases como "salvar contexto", "checkpoint", "snapshot da sessão", "vou dar /clear", "vou trocar de modelo", "handoff", "registrar onde paramos".

Manual via tool `Skill`:
```
Skill: memo_persistente
```

Ou comando slash: `/memo_persistente [nota opcional do momento]`

### Princípio central

Uma sessão tem dois tipos de informação:

| Tipo | Destino | Padrão de escrita |
|---|---|---|
| **Fatos estáveis** (válidos por semanas) | arquivos tipados `user` / `feedback` / `project` / `reference` em `~/.claude/projects/<slug>/memory/` | adicionar/atualizar |
| **Estado efêmero** (onde o trabalho parou *agora*) | arquivo único `project_session_atual.md` | **sobrescrever** a cada snapshot |
| **Preferência cross-project** | `~/.claude/CLAUDE.md` | apêndice em seção `## Extensible appendix` |

Ignorar essa distinção é o erro mais caro: ou acumula lixo em memória durável, ou perde o fio da meada na retomada.

### O que a skill faz (passo a passo)

1. **Varre a conversa** e extrai 4 blocos: decisões irrevogáveis, arquivos tocados, próximo passo imediato, preferências reveladas.
2. **Atualiza memórias tipadas** (fatos estáveis): cria/atualiza arquivos `.md` por tipo, mantém `MEMORY.md` como índice.
3. **Sobrescreve snapshot efêmero** com template: data/hora ISO, modelo, nota do user, objetivo, decisões, próximo passo imediato, plano restante, arquivos tocados, armadilhas, handoff.
4. **Registra preferências universais** em `~/.claude/CLAUDE.md` (só se realmente cross-project).
5. **Responde curto**, no molde da skill, confirmando o snapshot.

### Anti-patterns evitados

- Narrar a conversa (snapshot é briefing, não log)
- Repetir fatos em múltiplos arquivos
- Salvar segredos (tokens/senhas/keys)
- Inventar certezas sobre o próximo passo
- Acumular snapshots antigos (sobrescreve sempre)

### Licença

[AGPL-3.0](LICENSE) — uso, modificação e distribuição livres, inclusive comerciais, desde que o código derivado permaneça sob a mesma licença. Uso em rede também obriga a disponibilizar o fonte.

### Autor

Petrus Silva Costa.

---

## English (en-intl)

Claude Code skill that freezes current session state into persistent memory, so **any subsequent session** (after `/clear`, Opus↔Sonnet model switch, or resume days later) can continue work without losing context.

### Installation

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/petrinhu/memo_persistente.git
```

Auto-discovered by Claude Code. Auto-triggers on phrases like "save context", "checkpoint", "session snapshot", "going to /clear", "switching model", "handoff", "where we stopped".

Manual via `Skill` tool:
```
Skill: memo_persistente
```

Or slash command: `/memo_persistente [optional note about the moment]`

### Core principle

A session has two kinds of information:

| Kind | Destination | Write pattern |
|---|---|---|
| **Stable facts** (valid for weeks) | typed files `user` / `feedback` / `project` / `reference` in `~/.claude/projects/<slug>/memory/` | add/update |
| **Ephemeral state** (where work stopped *right now*) | single file `project_session_atual.md` | **overwrite** every snapshot |
| **Cross-project preference** | `~/.claude/CLAUDE.md` | append to `## Extensible appendix` section |

Ignoring this distinction is the most expensive mistake: either accumulates noise in durable memory, or loses the thread on resume.

### What the skill does (step by step)

1. **Scans the conversation** and extracts 4 blocks: irrevocable decisions, touched files, immediate next step, revealed preferences.
2. **Updates typed memories** (stable facts): creates/updates `.md` files per type, maintains `MEMORY.md` as index.
3. **Overwrites ephemeral snapshot** with template: ISO timestamp, model, user note, objective, decisions, immediate next step, remaining plan, touched files, pitfalls, handoff.
4. **Records universal preferences** in `~/.claude/CLAUDE.md` (only if genuinely cross-project).
5. **Responds short**, following the skill's template, confirming the snapshot.

### Anti-patterns avoided

- Narrating the conversation (snapshot is briefing, not log)
- Repeating facts across multiple files
- Saving secrets (tokens/passwords/keys)
- Inventing certainty about next step
- Accumulating old snapshots (always overwrites)

### License

[AGPL-3.0](LICENSE) — use, modification, and distribution are free, including commercially, provided derivative code stays under the same license. Network use also requires making the source available.

### Author

Petrus Silva Costa.
