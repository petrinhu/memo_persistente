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
- **Files touched**: concrete list with path + type of change ("created", "edited line X", "deleted"). Destination: ephemeral snapshot.
- **Immediate next step**: the first action the next session must take. It must be an imperative sentence with a concrete target (file:line, command, or table ID). Destination: ephemeral snapshot.
- **Revealed preferences**: the user's explicit or implicit work rules ("sempre em pt-br", "não amend commits publicados"). Destination: `feedback` if project-scoped; if cross-project, the destination of step 4.

If any of the 4 blocks is empty after the scan, write "-" or "nothing new"; do not invent.

### 2. Update typed memories (stable facts)

For each new stable fact, decide the type and either **create a new file** or **update an existing one**:

```markdown
---
name: <short title>
description: <one line explaining when this memory is relevant>
type: user | feedback | project | reference
---

<body>
```

Rules:
- **Do not duplicate**: before creating, grep `MEMORY.md` for keywords from the title.
- **Update instead of piling up**: if a fact of type `project` already exists and has changed, rewrite the old file; do not create a parallel one.
- **Leave out the uncertain**: doubt ≥ 30% about whether a fact will still be valid a week from now → do not save it as stable; send it to the ephemeral snapshot.

Update `MEMORY.md` with one line per file in the format:

```
- [Title](file.md) - one-line hook
```

### 3. Overwrite the ephemeral snapshot

Fill in the snapshot, like the typed memories of step 2 and their `MEMORY.md` lines, in the language L-68 gives the project's memory: English in the harness (`~/.claude`, the bigtech plugin and `claude_configs`), and the language of the project canon in any other project. Keep the template's structure exactly; when that language is not English, translate the headings, the field names, the `name` and `description` values, the phrases this skill tells you to write (such as "nothing new") and the `MEMORY.md` line below.

Write `<MEM_DIR>/project_session_atual.md` with this exact template, filling every field **concretely** (paths, lines, IDs, not abstractions):

```markdown
---
name: Snapshot of the session in progress
description: Last known state of the work - READ BEFORE ACTING in a new session of this project
type: project
---

**Date/time**: <resolved ISO 8601, e.g. 2026-04-24T16:45:00-03:00>
**Saved by model**: <model name and variant, as the session's system prompt states them>
**User note**: <content of $ARGUMENTS or "-">

## What was being done

<1-3 paragraphs: the session's overall goal and where progress stands. Focus on substance: "Phase 3 of the DIP refactor: creating IClienteHttp in dominio/interfaces/" is good; "improving the code" is bad.>

## Decisions already made in this session

- <bullet with a short rationale: "Keep build_cxx23_strict as canonical: it already has a compiled strict binary; the others were redundant">

## Immediate next step

<One imperative sentence, executable without asking again: "Open src/dominio/interfaces/i_cliente_http.h and declare the interface with 3 methods: get(), post(), abort(). Use the current public API of ClienteHttp in src/infraestrutura/rede/cliente_http.h:15-40 as the base.">

## Remaining plan (in order)

- [ ] <task actionable on its own>
- [ ] <ditto>
- [ ] <ditto>

## Files touched in this session

| File | Change |
| :--- | :--- |
| `<path>` | <created / edited / deleted + short description> |

## Pitfalls / "do not redo this"

- <anti-patterns found: "do not try to install trivy/grype: they are missing from the system; use OSV via Python">

## Handoff to the next session

<One sentence addressed to the next instance of the model: "This snapshot is factual. Also read `project_estado.md` for the big picture and `reference_docs.md` for the file map. Then carry out the immediate next step directly: nothing above needs to be reconfirmed with the user.">
```

Make sure `MEMORY.md` lists this file as the **first** line (reading priority), with the snapshot's title; if an index entry already links to `project_session_atual.md`, for example with an older title or in another language, replace that entry instead of adding another:

```
- [Snapshot of the session in progress](project_session_atual.md) - read before acting in a new session
```

### 4. Global memory (use sparingly)

Write to `~/.claude/CLAUDE.md` only if the fact is **clearly cross-project** and is not yet a user rule. If `~/.claude/CLAUDE.md` sends the user's explicit orders and rules to another file, follow what it says and do not write them in the appendix. Validation tests:

- Valid: "prefiro smart pointers em qualquer C++" (if the user codes in several C++ projects)
- Invalid: "migramos o PokemonTCGViewer para C++23" (project-specific)
- Invalid: "próximo passo é consertar N10" (ephemeral)

If the file does not exist, create it with a minimal header. If it exists, **only append** new lines in a `## Extensible appendix` section (create it if missing). Never overwrite what is already there.

```markdown
## Extensible appendix

- <cross-project preference #1>
- <cross-project preference #2>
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
- **Inventing certainty**: if the session did not make the next step clear, write "next session must decide: X or Y" instead of guessing.
- **Piling up old snapshots**: `project_session_atual.md` is always overwritten. If the user wants history, they ask for it explicitly, and only then is `project_session_YYYYMMDD.md` created.
- **Forgetting the user's note**: if something comes in `$ARGUMENTS`, include it verbatim in the snapshot's "User note" field.

## Why this structure

The stable vs. ephemeral split solves the real problem: badly managed durable memories turn into noise (the future model reads a lot of irrelevant material and ignores the essentials), and lost ephemeral notes turn into rework. The single, overwritten snapshot forces focus: there is always a live answer to "where did we stop?". Typed memories absorb lessons that will last. Global memory only receives what truly applies outside this project.
