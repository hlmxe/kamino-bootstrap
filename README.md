# Skill · `bootstrap-agencia`

Inicializa um Segundo Cérebro mínimo para uma agência de marketing em ~30 minutos. Gera estrutura de vault Obsidian, CLAUDE.md preenchido com o contexto real da agência, memória inicial e a skill de rotina matinal.

Este pacote é o entregável da **Etapa 1** do roadmap de implementação.

---

## Instalação rápida

```bash
# na pasta onde o vault da sua agência vai morar:
mkdir -p .claude/skills
curl -fsSL https://raw.githubusercontent.com/hlmxe/kamino-bootstrap/main/bootstrap-agencia.md \
  > .claude/skills/bootstrap-agencia.md

claude
```

Dentro do Claude Code, dispare:

```
/bootstrap-agencia
```

ou diga: *"iniciar segundo cérebro para minha agência"*.

---

## Pré-requisitos

1. **Obsidian** — [obsidian.md](https://obsidian.md) (gratuito)
2. **Claude Code** — CLI da Anthropic. Instalação:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```
3. **Conta Anthropic** com créditos ativos — [console.anthropic.com](https://console.anthropic.com)

---

## Instalação alternativa · git clone

Se preferir clonar o repo inteiro:

```bash
git clone https://github.com/hlmxe/kamino-bootstrap.git
mkdir -p <vault-da-sua-agencia>/.claude/skills
cp kamino-bootstrap/bootstrap-agencia.md <vault-da-sua-agencia>/.claude/skills/
cd <vault-da-sua-agencia>
claude
```

## Vault já existente

Se você já tem um vault Obsidian e quer adicionar a estrutura de agência:

1. Faça backup do vault antes (a skill não sobrescreve, mas backup nunca é demais).
2. Use o **install rápido** acima na raiz do vault existente.
3. Quando perguntado pelo caminho, informe o vault atual. A skill **adiciona** estrutura sem mexer no que já existe.

---

## O que é gerado

```
seu-vault/
├── .claude/
│   ├── CLAUDE.md                  ← contexto da agência (gerado)
│   ├── memory/
│   │   ├── MEMORY.md
│   │   └── user_agencia.md
│   └── skills/
│       ├── bootstrap-agencia.md   ← (já estava)
│       └── rotina-matinal.md      ← skill instalada
├── Notes/
│   ├── Daily/
│   ├── Clientes/                  ← uma nota por cliente
│   │   ├── cliente-1.md
│   │   └── cliente-2.md
│   ├── Projects/
│   ├── Areas/
│   ├── Resources/
│   └── Inbox/
└── Templates/
    ├── daily-note.md
    └── briefing-cliente.md
```

---

## Como usar depois do bootstrap

### Rotina matinal (Etapa 3 do roadmap)

```
bom dia
```

ou

```
/rotina-matinal
```

Cria a daily note do dia, lê os últimos 3 dias e sugere foco.

### Adicionar mais skills (Etapa 4 do roadmap)

A operação completa inclui squads de agentes (copy, tráfego, branding), integrações (ClickUp, Telegram, Meta Ads) e NotebookLM. Estes são adicionados progressivamente — uma frente por semana.

Para receber esses módulos, fale com o time da Kamino.

---

## Conferência rápida

Depois do bootstrap, valide:

- [ ] `cat .claude/CLAUDE.md` mostra o nome da sua agência e os clientes
- [ ] `ls Notes/Clientes/` lista uma `.md` por cliente
- [ ] `cat .claude/memory/MEMORY.md` lista pelo menos 1 memória
- [ ] `claude` + comando `bom dia` cria uma nota em `Notes/Daily/`

Se algum desses falhar, remova o vault e rode de novo, ou abra um chamado.

---

## Privacidade

- O vault é **local na sua máquina**. Briefings, dados de clientes e estratégias não saem do seu disco.
- O Claude Code envia apenas o contexto da sessão atual à API da Anthropic, conforme a [política de privacidade da Anthropic](https://www.anthropic.com/legal/privacy).
- Por padrão, **nada vira treino de modelo**. Conversas via API não são usadas para treinar.

---

## Suporte

- **Como personalizar**: edite `.claude/CLAUDE.md` a qualquer momento. O Claude relê a cada sessão.
- **Como adicionar memória manualmente**: crie um arquivo em `.claude/memory/` e referencie no `MEMORY.md`.
- **Como expandir**: peça ao time da Kamino os pacotes de squads e integrações.

---

## Versão

`bootstrap-agencia v1.0` · Mínimo Viável

Próximas versões adicionarão:
- Squad de copy e tráfego pré-instalados
- Integração ClickUp pronta
- Templates por nicho (clínicas, SaaS, e-commerce)
