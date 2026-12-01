---
name: memo_persistente
description: Persists session context to local memories (and global ones if cross-project) before /clear or Opus ↔ Sonnet model switch, so new session resumes work without loss. Use IMMEDIATELY when user invokes /memo_persistente or says "salvar memória", "salvar contexto", "checkpoint", "snapshot da sessão", "vou dar /clear", "vou trocar de modelo", "persistir a sessão", "vou pausar", "continuar depois", "handoff", "registrar onde paramos". Do not ask for confirmation; extract conversation state and write files immediately. Always prefer this skill over just "anotar" (jotting notes) in chat. Outputs in pt-br.
argument-hint: [nota opcional do usuário descrevendo o momento do snapshot]
allowed-tools: [Read, Write, Edit, Bash, Glob]
---

# memo_persistente

Skill that freezes the current session state into persistent memory so that **any subsequent session** (after `/clear`, after switching model Opus ↔ Sonnet, or days later with a different model) can resume the work without losing context.

The user may have passed a short note via `$ARGUMENTS` describing the moment (e.g., "antes de trocar pra sonnet", "pausando o almoço"). Use it as extra context in the snapshot, but do not expect it to exist.

## Core principle

A session holds two kinds of information: **stable facts** (valid for weeks) and **ephemeral state** (where the work stopped *right now*). Ignoring this distinction is the most expensive mistake: either junk piles up in durable memory, or the thread is lost on resume. Give each kind its own destination:

| Kind | Destination | Pattern |
| :--- | :--- | :--- |
| Stable facts | typed files `user` / `feedback` / `project` / `reference` | add/update entries in the auto-memory system's format |
| Ephemeral state | single file `project_session_atual.md` | **overwrite** on every snapshot |
| Truly cross-project preference | `~/.claude/CLAUDE.md` | **append** under the `## Extensible appendix` section |

## Locate the project's memory directory

Per-project memory lives in `~/.claude/projects/<slug>/memory/`, where `<slug>` is the cwd's absolute path with **both** `/` and `_` replaced by `-` (the leading `/` also becomes `-`). Example: `/home/ana/trab/meu_app` → `-home-ana-trab-meu-app`.

Derive it like this:

```bash
MEM_DIR="$HOME/.claude/projects/$(pwd | sed 's:[/_]:-:g')/memory"
mkdir -p "$MEM_DIR"
```

Check the directory before writing: if the derived directory does not exist but a very similar one exists in `~/.claude/projects/`, prefer the one that already has content (`ls ~/.claude/projects/ | grep <palavra-chave>`). If the directory already has files, **read** `MEMORY.md` before writing: this avoids duplicates and tells you up front what is new vs. an update.

## Step by step

### 1. Scan the conversation and extract 4 blocks

Mentally read the whole active conversation and split it into:

- **Irrevocable decisions**: choices already made that must not be reopened (e.g., "migramos para C++23", "PENDENCIAS.md foi apagado"). Destination: `project` if project-specific, `feedback` if they reveal a preference.
- **Files touched**: concrete list with path + type of change ("criado", "editado linha X", "deletado"). Destination: ephemeral snapshot.
- **Immediate next step**: the first action the next session must take. It must be an imperative sentence with a concrete target (file:line, command, or table ID). Destination: ephemeral snapshot.
- **Revealed preferences**: the user's explicit or implicit work rules ("sempre em pt-br", "não amend commits publicados"). Destination: `feedback` if project-scoped; if cross-project, the destination of step 4.

If any of the 4 blocks is empty after the scan, write "—" or "nenhum novo"; do not invent.

### 2. Update typed memories (stable facts)

For each new stable fact, decide the type and either **create a new file** or **update an existing one**:

```markdown
---
name: <título curto>
description: <uma linha explicando quando esta memória é relevante>
type: user | feedback | project | reference
---

<corpo>
```

Rules:
- **Do not duplicate**: before creating, grep `MEMORY.md` for keywords from the title.
- **Update instead of piling up**: if a fact of type `project` already exists and has changed, rewrite the old file; do not create a parallel one.
- **Leave out the uncertain**: doubt ≥ 30% about whether a fact will still be valid a week from now → do not save it as stable; send it to the ephemeral snapshot.

Update `MEMORY.md` with one line per file in the format:

```
- [Título](arquivo.md) — gancho de uma linha
```

### 3. Overwrite the ephemeral snapshot

Write `<MEM_DIR>/project_session_atual.md` with this exact template, filling every field **concretely** (paths, lines, IDs, not abstractions):

```markdown
---
name: Snapshot da sessão em andamento
description: Último estado conhecido do trabalho — LEIA ANTES DE AGIR em nova sessão deste projeto
type: project
---

**Data/hora**: <ISO 8601 resolvido: ex. 2026-04-24T16:45:00-03:00>
**Modelo que salvou**: <nome e variante do modelo, como o system prompt da sessão os informa>
**Nota do usuário**: <conteúdo de $ARGUMENTS ou "—">

## O que estava sendo feito

<1–3 parágrafos: objetivo global da sessão e onde está o progresso. Focar em substância — "Fase 3 da refatoração DIP: criando IClienteHttp em dominio/interfaces/" é bom; "melhorando o código" é ruim.>

## Decisões já tomadas nesta sessão

- <bullet com rationale curto: "Manter build_cxx23_strict como canônico — já tem binário estrito compilado; outros eram redundantes">

## Próximo passo imediato

<Uma frase imperativa, executável sem reperguntar: "Abrir src/dominio/interfaces/i_cliente_http.h e declarar a interface com 3 métodos: get(), post(), abort(). Usar como base a API pública atual de ClienteHttp em src/infraestrutura/rede/cliente_http.h:15-40.">

## Plano restante (ordem)

- [ ] <tarefa acionável sozinha>
- [ ] <idem>
- [ ] <idem>

## Arquivos tocados nesta sessão

| Arquivo | Mudança |
| :--- | :--- |
| `<caminho>` | <criado / editado / deletado + breve descrição> |

## Armadilhas / "não refaça isso"

- <anti-padrões descobertos: "não tentar instalar trivy/grype — estão ausentes do sistema; usar OSV via Python">

## Handoff para a próxima sessão

<Uma frase dirigida à próxima instância do modelo: "Este snapshot é factual. Leia também `project_estado.md` para o quadro geral e `reference_docs.md` para mapa de arquivos. Depois execute o próximo passo imediato direto — nada do que está acima precisa ser reconfirmado com o usuário.">
```

Make sure `MEMORY.md` lists this file as the **first** line (reading priority):

```
- [Snapshot da sessão em andamento](project_session_atual.md) — leia antes de agir em nova sessão
```

### 4. Global memory (use sparingly)

Write to `~/.claude/CLAUDE.md` only if the fact is **clearly cross-project** and is not yet a user rule. If `~/.claude/CLAUDE.md` sends the user's explicit orders and rules to another file, follow what it says and do not write them in the appendix. Validation tests:

- Valid: "prefiro smart pointers em qualquer C++" (if the user codes in several C++ projects)
- Invalid: "migramos o PokemonTCGViewer para C++23" (project-specific)
- Invalid: "próximo passo é consertar N10" (ephemeral)

If the file does not exist, create it with a minimal header. If it exists, **only append** new lines in a `## Extensible appendix` section (create it if missing). Never overwrite what is already there.

```markdown
## Extensible appendix

- <preferência cross-project #1>
- <preferência cross-project #2>
```

Before writing a line, grep for keywords to avoid a duplicate.

### 5. Reply to the user, briefly

Reply format, short, following this template:

```
Sessão salva.
- <N> memórias tipadas atualizadas/criadas
- Snapshot efêmero em project_session_atual.md
- <Y> preferências universais adicionadas (ou "nenhuma mudança global")

Principais pontos da sessão:
- <bullet 1>
- <bullet 2>
- <bullet 3>

Próximo passo registrado: <eco da frase imperativa>

Pode dar /clear com segurança.
```

## Anti-patterns to avoid

- **Narrating the conversation**: the snapshot is not a log; it is a briefing. If the reader cannot carry out the next step after reading it, the snapshot failed.
- **Repeating facts across multiple files**: if it is already in `project_estado.md`, just cite it in the snapshot; do not rewrite it.
- **Saving secrets**: never write tokens, passwords or API keys in any memory file.
- **Inventing certainty**: if the session did not make the next step clear, write "próxima sessão deve decidir: X ou Y" instead of guessing.
- **Piling up old snapshots**: `project_session_atual.md` is always overwritten. If the user wants history, they ask for it explicitly, and only then is `project_session_YYYYMMDD.md` created.
- **Forgetting the user's note**: if something comes in `$ARGUMENTS`, include it verbatim in the snapshot's "Nota do usuário" field.

## Why this structure

The stable vs. ephemeral split solves the real problem: badly managed durable memories turn into noise (the future model reads a lot of irrelevant material and ignores the essentials), and lost ephemeral notes turn into rework. The single, overwritten snapshot forces focus: there is always a live answer to "where did we stop?". Typed memories absorb lessons that will last. Global memory only receives what truly applies outside this project.
