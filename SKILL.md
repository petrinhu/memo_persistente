---
name: memo_persistente
description: Persiste o contexto da sessão em memórias locais (e globais se cross-project) antes de /clear ou troca de modelo Opus ↔ Sonnet, para que uma nova sessão retome o trabalho sem perdas. Use IMEDIATAMENTE quando o usuário invocar /memo_persistente, ou disser "salvar memória", "salvar contexto", "checkpoint", "snapshot da sessão", "vou dar /clear", "vou trocar de modelo", "persistir a sessão", "vou pausar", "continuar depois", "handoff", "registrar onde paramos". Não pedir confirmação — extrair o estado da conversa e escrever os arquivos imediatamente. Sempre preferir esta skill a apenas "anotar" no chat.
argument-hint: [nota opcional do usuário descrevendo o momento do snapshot]
allowed-tools: [Read, Write, Edit, Bash, Glob]
---

# memo_persistente

Skill para congelar o estado da sessão atual em memória persistente de forma que **qualquer sessão subsequente** — após `/clear`, depois de trocar modelo Opus ↔ Sonnet, ou dias depois com um modelo diferente — consiga retomar o trabalho sem perder contexto.

O usuário pode ter passado uma nota curta via `$ARGUMENTS` descrevendo o momento (ex.: "antes de trocar pra sonnet", "pausando o almoço"). Usar como contexto extra no snapshot, mas não esperar que exista.

## Princípio central

Uma sessão tem dois tipos de informação: **fatos estáveis** (válidos por semanas) e **estado efêmero** (onde o trabalho parou *agora*). Ignorar essa distinção é o erro mais caro — ou acumula lixo em memória durável, ou perde o fio da meada na retomada. Tratar cada tipo com um destino próprio:

| Tipo | Destino | Padrão |
| :--- | :--- | :--- |
| Fatos estáveis | arquivos tipados `user` / `feedback` / `project` / `reference` | adicionar/atualizar entradas no formato do sistema de auto-memória |
| Estado efêmero | arquivo único `project_session_atual.md` | **sobrescrever** a cada snapshot |
| Preferência verdadeiramente cross-project | `~/.claude/CLAUDE.md` | **apêndice** sob seção `## Extensible appendix` |

## Localizar o diretório de memória do projeto

A memória por projeto vive em `~/.claude/projects/<slug>/memory/` onde `<slug>` é o caminho absoluto do cwd com **ambos** `/` e `_` substituídos por `-` (o `/` inicial também vira `-`). Exemplo: `/home/ana/trab/meu_app` → `-home-ana-trab-meu-app`.

Derivar assim:

```bash
MEM_DIR="$HOME/.claude/projects/$(pwd | sed 's:[/_]:-:g')/memory"
mkdir -p "$MEM_DIR"
```

Verifique o diretório antes de escrever — se o diretório derivado não existir mas outro muito parecido existir em `~/.claude/projects/`, preferir o que já tem conteúdo (`ls ~/.claude/projects/ | grep <palavra-chave>`). Se o diretório já tem arquivos, **ler** `MEMORY.md` antes de escrever — serve para evitar duplicatas e para já saber o que é novidade vs. atualização.

## Passo a passo

### 1. Varrer a conversa e extrair 4 blocos

Ler mentalmente toda a conversa ativa e separar em:

- **Decisões irrevogáveis**: escolhas que já foram feitas e não devem ser rediscutidas (ex.: "migramos para C++23", "PENDENCIAS.md foi apagado"). Destino: `project` se específicas do projeto, `feedback` se revelam preferência.
- **Arquivos tocados**: lista concreta com caminho + tipo de mudança ("criado", "editado linha X", "deletado"). Destino: snapshot efêmero.
- **Próximo passo imediato**: a primeira ação que a próxima sessão deve tomar. Precisa ser uma frase imperativa com alvo concreto (arquivo:linha, comando, ou ID da tabela). Destino: snapshot efêmero.
- **Preferências reveladas**: regras de trabalho explícitas ou implícitas do usuário ("sempre em pt-br", "não amend commits publicados"). Destino: `feedback` se project-scoped; se cross-project, o destino do passo 4.

Se algum dos 4 blocos estiver vazio após a varredura, escrever "—" ou "nenhum novo" — não inventar.

### 2. Atualizar memórias tipadas (fatos estáveis)

Para cada fato estável novo, decidir o tipo e ou **criar novo arquivo** ou **atualizar existente**:

```markdown
---
name: <título curto>
description: <uma linha explicando quando esta memória é relevante>
type: user | feedback | project | reference
---

<corpo>
```

Regras:
- **Não duplicar** — antes de criar, grep no `MEMORY.md` por palavras-chave do título.
- **Atualizar em vez de acumular** — se um fato do tipo `project` já existe e mudou, reescrever o arquivo antigo, não criar um paralelo.
- **Omitir o incerto** — dúvida ≥ 30 % sobre se um fato continuará válido daqui a uma semana → não salvar como estável; mandar pro snapshot efêmero.

Atualizar `MEMORY.md` com uma linha por arquivo no formato:

```
- [Título](arquivo.md) — gancho de uma linha
```

### 3. Sobrescrever o snapshot efêmero

Escrever `<MEM_DIR>/project_session_atual.md` com este template exato, preenchendo todos os campos de forma **concreta** (caminhos, linhas, IDs — não abstrações):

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

Garantir que `MEMORY.md` tem este arquivo listado como **primeira** linha (prioridade de leitura):

```
- [Snapshot da sessão em andamento](project_session_atual.md) — leia antes de agir em nova sessão
```

### 4. Memória global (usar com parcimônia)

Só escrever em `~/.claude/CLAUDE.md` se o fato é **claramente cross-project** e ainda não é regra do usuário. Se o `~/.claude/CLAUDE.md` mandar ordens e regras explícitas do usuário para outro arquivo, siga o que ele diz e não as grave no apêndice. Testes de validação:

- ✅ Válido: "prefiro smart pointers em qualquer C++" (se o usuário programa vários projetos C++)
- ❌ Inválido: "migramos o PokemonTCGViewer para C++23" (específico do projeto)
- ❌ Inválido: "próximo passo é consertar N10" (efêmero)

Se o arquivo não existir, criar com cabeçalho mínimo. Se existir, **apenas acrescentar** linhas novas em seção `## Extensible appendix` (criar se não houver). Nunca sobrescrever o que já estiver lá.

```markdown
## Extensible appendix

- <preferência cross-project #1>
- <preferência cross-project #2>
```

Antes de escrever uma linha, grep por palavras-chave para evitar duplicata.

### 5. Responder ao usuário — curto

Formato de resposta, curto, neste molde:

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

## Anti-patterns a evitar

- **Narrar a conversa** — o snapshot não é log; é briefing. Se o leitor não conseguir executar o próximo passo após ler, o snapshot falhou.
- **Repetir fatos em múltiplos arquivos** — se já está em `project_estado.md`, basta citar no snapshot, não reescrever.
- **Salvar segredos** — nunca escrever tokens, senhas, chaves de API em nenhum arquivo de memória.
- **Inventar certezas** — se a sessão não deixou claro qual é o próximo passo, escrever "próxima sessão deve decidir: X ou Y" em vez de chutar.
- **Acumular snapshots antigos** — `project_session_atual.md` é sempre sobrescrito. Se o usuário quiser histórico, ele pede explicitamente e aí cria `project_session_YYYYMMDD.md`.
- **Esquecer a nota do usuário** — se vier algo em `$ARGUMENTS`, incluir literalmente no campo "Nota do usuário" do snapshot.

## Por que esta estrutura

A separação estável vs. efêmero resolve o problema real: memórias duráveis mal-geridas viram ruído (o modelo futuro lê um monte de coisa irrelevante e ignora o essencial), e anotações efêmeras perdidas viram retrabalho. O snapshot único e sobrescrito força foco — sempre há uma resposta viva para "onde paramos?". As memórias tipadas absorvem aprendizados que sobreviverão. A memória global só recebe o que realmente se aplica fora deste projeto.
