---
name: bootstrap-agencia
description: Inicializa um Segundo Cérebro mínimo para uma agência de marketing — estrutura do vault Obsidian, CLAUDE.md preenchido com contexto da agência, memória inicial e skill de rotina matinal. Use quando uma agência parceira quer começar do zero. Triggers, "iniciar segundo cérebro", "bootstrap agência", "novo vault de agência", "/bootstrap-agencia".
---

# Skill · Bootstrap Agência

Quando esta skill é invocada, monte um Segundo Cérebro mínimo viável para uma agência de marketing. O objetivo é ter o vault rodando em ~30 minutos, com estrutura de pastas, CLAUDE.md preenchido com o contexto real da agência, memória inicializada e a skill de rotina matinal pronta para uso.

Siga **rigorosamente** os passos abaixo, na ordem.

---

## Passo 1 · Coletar o contexto da agência

Pergunte ao usuário, em uma única mensagem (ele responde tudo de uma vez ou em rodadas):

1. **Nome da agência** — usado no CLAUDE.md e em referências
2. **Posicionamento curto** — uma frase ("agência de performance para clínicas", "branding para SaaS B2B", etc.)
3. **Tom de voz padrão** — formal, irreverente, técnico, próximo, etc.
4. **Lista de clientes ativos** — formato livre: nome + 1 linha de contexto cada
5. **Áreas de operação** — escolher entre: copy, tráfego, branding, social media, automação, vídeo, SEO, BI/relatórios (pode marcar várias)
6. **Caminho onde criar o vault** — sugira `~/Documents/<nome-agencia>` mas aceite qualquer caminho absoluto
7. **Integrações iniciais** (opcional) — ClickUp? Meta Ads? Telegram? (apenas registrar, não configurar agora)

Se o usuário não souber alguma resposta, dê um exemplo e siga em frente. **Nunca** trave esperando a resposta perfeita — preencher pode ser feito depois.

---

## Passo 2 · Criar a estrutura de pastas

Use `mkdir -p` para criar tudo de uma vez. A estrutura é fixa:

```
{VAULT}/
├── .claude/
│   ├── memory/
│   └── skills/
├── Notes/
│   ├── Daily/
│   ├── Clientes/
│   ├── Projects/
│   ├── Areas/
│   ├── Resources/
│   └── Inbox/
└── Templates/
```

Comando exato:

```bash
VAULT="<caminho-fornecido>"
mkdir -p "$VAULT/.claude/memory" "$VAULT/.claude/skills" \
  "$VAULT/Notes/Daily" "$VAULT/Notes/Clientes" "$VAULT/Notes/Projects" \
  "$VAULT/Notes/Areas" "$VAULT/Notes/Resources" "$VAULT/Notes/Inbox" \
  "$VAULT/Templates"
```

---

## Passo 3 · Gerar `.claude/CLAUDE.md`

Crie o arquivo com este template, **substituindo** os placeholders entre chaves pelos dados coletados no Passo 1:

```markdown
# CLAUDE.md — {NOME_AGENCIA}

Arquivo de contexto carregado pelo Claude Code no início de cada sessão.

---

## Identidade

**Agência:** {NOME_AGENCIA}
**Posicionamento:** {POSICIONAMENTO}
**Tom de voz padrão:** {TOM_DE_VOZ}

Idioma padrão: pt-br. Responda sempre em português, exceto quando o usuário escrever em outro idioma.

---

## Estrutura do Vault

```
{NOME_AGENCIA}/
├── .claude/         ← config, skills e memória
├── Notes/
│   ├── Daily/       ← notas diárias (YYYY-MM-DD.md)
│   ├── Clientes/    ← uma nota por cliente
│   ├── Projects/    ← projetos ativos
│   ├── Areas/       ← áreas contínuas (ex: financeiro, RH)
│   ├── Resources/   ← conhecimento permanente
│   └── Inbox/       ← capturas para classificar
└── Templates/       ← modelos de notas
```

---

## Áreas de Operação

A agência atua em:
{LISTA_AREAS_FORMATADA — ex: - Copy\n- Tráfego pago\n- Branding}

---

## Clientes Ativos

{PARA_CADA_CLIENTE — formato:
### {NOME_CLIENTE}
{CONTEXTO_CLIENTE}
Nota: [[Notes/Clientes/{nome-cliente}]]
}

---

## Convenções

- Notas diárias: `YYYY-MM-DD.md` em `Notes/Daily/`
- Use **wikilinks** `[[Nome]]` para conectar notas
- YAML frontmatter mínimo:
  ```yaml
  ---
  type: [daily-note | client | project | resource]
  status: [active | archived]
  date: YYYY-MM-DD
  tags: []
  ---
  ```
- Antes de criar uma nota, verifique se já existe similar
- Capturas brutas vão em `Notes/Inbox/` e são classificadas depois

---

## Skills Disponíveis

| Trigger | Arquivo |
|---|---|
| "rotina matinal", "bom dia" | `.claude/skills/rotina-matinal.md` |

(Skills adicionais — squads, integrações, NotebookLM — são adicionadas na Etapa 4 do roadmap.)

---

## Integrações Pretendidas

{LISTA_INTEGRACOES — ex: ClickUp, Meta Ads, Telegram. Marcar como "não configurada ainda" se for o caso.}

---

## Memória

Preferências dinâmicas ficam em `.claude/memory/`. Consulte `MEMORY.md` para o índice.
```

---

## Passo 4 · Inicializar a memória

Crie `.claude/memory/MEMORY.md`:

```markdown
# Memory Index

(Memórias serão adicionadas conforme o usuário trabalha. Cada item aponta para um arquivo `.md` neste diretório.)
```

E uma memória inicial em `.claude/memory/user_agencia.md` com o que foi coletado:

```markdown
---
name: contexto da agência
description: Identidade, clientes ativos e áreas de operação da {NOME_AGENCIA}, capturados no setup inicial
type: project
---

**Agência:** {NOME_AGENCIA}
**Posicionamento:** {POSICIONAMENTO}
**Tom de voz:** {TOM_DE_VOZ}
**Áreas:** {LISTA_AREAS}
**Clientes ativos:** {LISTA_CLIENTES_NOMES}

**Why:** Contexto base usado por todas as skills e agentes para gerar output já calibrado.
**How to apply:** Antes de gerar copy, briefing ou análise, releia este arquivo e o CLAUDE.md.
```

Adicione no `MEMORY.md`:
```markdown
- [user_agencia.md](user_agencia.md) — Identidade, clientes e áreas de operação
```

---

## Passo 5 · Criar a skill de rotina matinal

Crie `.claude/skills/rotina-matinal.md`:

```markdown
---
name: rotina-matinal
description: Cria a nota diária do dia, lê os últimos 3 dias para identificar padrões, lista projetos ativos e sugere foco. Triggers, "bom dia", "rotina matinal", "morning routine", "/rotina-matinal".
---

# Skill · Rotina Matinal

Quando esta skill é invocada, faça em ordem:

## 1. Criar a nota do dia

Caminho: `Notes/Daily/{YYYY-MM-DD}.md` (data de hoje no fuso local).

Se já existir, não sobrescreva — apenas abra para leitura.

Se não existir, use o template em `Templates/daily-note.md` e preencha:
- `date`: data de hoje
- Campos de energia, humor e intenção: deixe em branco para o usuário preencher
- Seção "Capturas": vazia
- Seção "Tarefas": preenchida no passo 3

## 2. Ler os últimos 3 dias

Liste e resuma as últimas 3 notas em `Notes/Daily/` (ordenadas por data desc).

Identifique:
- O que ficou pendente (tarefas marcadas mas não concluídas)
- Padrões de energia/humor
- Projetos que estão se repetindo

## 3. Listar projetos ativos e tarefas

Procure em `Notes/Projects/` arquivos com `status: active` no frontmatter.

Procure em `Notes/Clientes/` notas de clientes que apareceram nas últimas 3 dailies.

Liste numa seção "Em aberto" da nota do dia, com cliente associado e prioridade percebida.

## 4. Sugerir foco do dia

Baseado nos padrões e na carga, sugira 1-3 focos prioritários para o dia. Justifique brevemente cada um.

## 5. Devolver para o usuário

Mostre:
- ✓ Nota criada em `Notes/Daily/{data}.md`
- 📊 Padrões dos últimos 3 dias (resumo curto)
- 📋 X tarefas/projetos em aberto
- 🎯 Foco sugerido: ...
```

---

## Passo 6 · Criar templates

`Templates/daily-note.md`:

```markdown
---
type: daily-note
status: active
date: 
tags: []
---

# {{date}}

## Como estou hoje
- **Energia:** /10
- **Humor:** 
- **Intenção do dia:** 

## Capturas

(coloque aqui qualquer ideia, link, observação que vier ao longo do dia)

## Em aberto

(preenchido pela rotina matinal)

## Foco sugerido

(preenchido pela rotina matinal)

## O que fechei hoje

(preencher ao final do dia)
```

`Templates/briefing-cliente.md`:

```markdown
---
type: client
status: active
date: 
tags: [cliente]
---

# {{nome-cliente}}

## Contexto

- **Nicho:**
- **Oferta principal:**
- **Ticket médio:**
- **Público-alvo:**

## Tom de voz

(específico do cliente, se difere do padrão da agência)

## Histórico relevante

- Campanhas anteriores
- O que funcionou / não funcionou
- Restrições conhecidas (compliance, palavras proibidas, etc.)

## Integrações ativas

- [ ] Meta Ads
- [ ] Google Ads
- [ ] ClickUp
- [ ] Outras:

## Links

- [[]]
```

---

## Passo 7 · Criar uma nota base para cada cliente

Para cada cliente coletado no Passo 1, crie `Notes/Clientes/{slug-do-cliente}.md` usando `Templates/briefing-cliente.md` como base, e preencha o campo "Contexto" com a linha que o usuário informou.

Slug = nome do cliente em minúsculas, espaços viram hífens, sem acentos.

---

## Passo 8 · Confirmar e listar próximos passos

Mostre uma mensagem final:

```
✓ Vault criado em: {CAMINHO_VAULT}
✓ {N} clientes cadastrados em Notes/Clientes/
✓ Rotina matinal disponível — comando: "bom dia" ou "/rotina-matinal"
✓ Memória inicial registrada

Próximos passos sugeridos:

1. Abra o vault no Obsidian: `obsidian://open?path={CAMINHO_VAULT}`
2. Rode "bom dia" agora pra criar a primeira nota diária
3. Edite Notes/Clientes/<cliente>.md e enriqueça os contextos (templates Etapa 2)
4. Quando estiver confortável, peça pra adicionar squads de agentes (Etapa 4 do roadmap)
```

---

## Erros comuns e como tratar

- **Caminho inválido**: peça novamente, valide com `test -d`.
- **Vault já existe** com conteúdo: pergunte se é pra usar como base (não sobrescrever) ou criar em outro lugar.
- **Cliente sem contexto**: criar nota com o template em branco e marcar como `status: pending` no frontmatter.
- **Sem áreas selecionadas**: usar default `copy, tráfego, branding`.

---

## Princípios

- **Não invente clientes ou números.** Se o usuário não forneceu, pergunte ou deixe em branco com TODO.
- **Nunca sobrescreva arquivos existentes** — sempre cheque com `test -f` antes de criar.
- **Comente o porquê** das decisões críticas no CLAUDE.md (ex: "tom irreverente porque o público é Gen Z").
- **Encoraje preenchimento gradual** — Etapa 2 (contexto) é a parte demorada e o usuário pode ir refinando ao longo da semana.
