# Skils-IA

Repositório pessoal de estudos sobre Inteligência Artificial: guias de consulta rápida sobre **como desenvolver com IA**, quais ferramentas usar e aprendizados práticos registrados ao longo do tempo.

> **Última atualização:** 2026-11-21

---

## Documentos

| Documento | Responde a dúvida | Última revisão |
|---|---|---|
| [Chats de IA](docs/chats.md) | Qual chat de IA usar para cada tarefa e como trabalhar com ele | 2026-11-21 |
| [Dicas para trabalhar com IA](docs/dicas.md) | Como pedir as coisas para uma IA: dicas gerais, dicas por IA e guias oficiais de prompt engineering | 2026-11-21 |
| [Regras para IAs](docs/regras-ia.md) | O que toda IA deve (e não deve) fazer nos meus projetos e como aplicar essas regras | 2026-11-21 |
| [IDEs e agentes de código](docs/ides-e-agentes.md) | Qual IDE com IA ou agente de código usar e como trabalhar com cada um | 2026-11-21 |
| [IAs para protótipos e MVPs](docs/prototipos-e-mvps.md) | Quando e como usar IAs que criam aplicações do zero sem olhar o código | 2026-11-21 |
| [Ferramentas de IA para desenvolvimento](docs/ferramentas.md) | Para que servem n8n, Dify, frameworks de agentes, MCP, revisão de código, observabilidade, gateways, bancos vetoriais e modelos locais | 2026-11-21 |

> As regras de [docs/regras-ia.md](docs/regras-ia.md) valem para todas as IAs que trabalham neste repositório, via [AGENTS.md](AGENTS.md).

### Planejados

Ideias de próximos documentos (mover para a tabela acima quando forem criados):

- **Engenharia de prompt avançada** — técnicas e modelos de prompt reutilizáveis (o básico já está em [Dicas](docs/dicas.md)).
- **APIs e modelos** — como integrar IA em aplicações, custos e escolha de modelo.
- **IA local** — rodar modelos abertos (Ollama, LM Studio).

---

## Estrutura do repositório

```
.
├── README.md          # Este índice (sempre atualizado)
├── AGENTS.md          # Instruções lidas por todas as IAs (aponta para regras-ia.md)
├── CLAUDE.md          # Importa o AGENTS.md para o Claude Code
└── docs/
    ├── _modelo.md     # Modelo para criar novos documentos
    ├── chats.md       # Chats de IA: em que cada um é bom e como usar
    ├── dicas.md           # Dicas gerais e por IA + guias de prompt engineering
    ├── ferramentas.md     # Automação, agentes, MCP, revisão, observabilidade, RAG e modelos locais
    ├── ides-e-agentes.md     # IDEs com IA, extensões, agentes CLI e na nuvem
    ├── prototipos-e-mvps.md  # IAs que criam apps do zero para protótipos e MVPs
    └── regras-ia.md          # Regras universais, por IA e preferências pessoais
```

---

## Como adicionar um documento

1. Copie [docs/_modelo.md](docs/_modelo.md) para `docs/<tema>.md` (nome em minúsculas, com hífen).
2. Preencha objetivo, conteúdo e a data de revisão.
3. Atualize este README: tabela de **Documentos**, **Estrutura do repositório**, **Última atualização** e **Histórico**.

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-11-21 | [Regras para IAs](docs/regras-ia.md): preferências pessoais passam a ser documentadas no `AGENTS.md` de cada projeto. |
| 2026-11-21 | Criação do documento [Ferramentas de IA para desenvolvimento](docs/ferramentas.md). |
| 2026-11-21 | Criação do documento [IAs para protótipos e MVPs](docs/prototipos-e-mvps.md). |
| 2026-11-21 | Criação do documento [IDEs e agentes de código](docs/ides-e-agentes.md); atualização das tabelas de arquivos de regras em Dicas e Regras (Gemini CLI → Antigravity CLI). |
| 2026-11-21 | Criação dos documentos [Dicas para trabalhar com IA](docs/dicas.md) e [Regras para IAs](docs/regras-ia.md); adição do `AGENTS.md` e `CLAUDE.md` passou a importá-lo. |
| 2026-11-21 | Criação da estrutura de documentação e do documento [Chats de IA](docs/chats.md). |
