# Skills-IA

Base de conhecimento sobre **como desenvolver com IA**: um modelo de desenvolvimento, regras para agentes, modelos prontos para copiar e guias de quais ferramentas usar.

O objetivo é que **pessoas e agentes de IA** que chegam aqui consigam seguir as práticas e montar o próprio projeto sem refazer a pesquisa e a construção de contexto do zero.

**Princípio:** a IA faz e sugere, **as decisões são minhas**.

> **Última atualização:** 2026-12-08

---

## Por onde começar

| Quero... | Caminho |
|---|---|
| **Começar um projeto com IA** | [Fluxo de desenvolvimento](docs/fluxo-desenvolvimento.md) → [modelo de especificação](modelos/especificacao.md) → [modelo de AGENTS.md](modelos/AGENTS.md) |
| **Validar uma ideia rápido** (protótipo/MVP) | [Protótipos e MVPs](docs/prototipos-e-mvps.md) → [modelo de prompt](modelos/prompt-prototipo.md) |
| **Dar identidade visual** às aplicações (não genéricas) | [Design e identidade](docs/design-e-identidade.md) → [modelo de DESIGN.md](modelos/DESIGN.md) |
| **Definir regras para as IAs** num projeto | [Regras para IAs](docs/regras-ia.md) → [modelo de AGENTS.md](modelos/AGENTS.md) |
| **Escolher ferramentas** | [Chats](docs/chats.md) · [IDEs e agentes](docs/ides-e-agentes.md) · [Ferramentas de apoio](docs/ferramentas.md) |
| **Pedir melhor para a IA** | [Dicas para trabalhar com IA](docs/dicas.md) |
| **Entender um termo** | [Glossário](docs/glossario.md) |

**Agentes de IA:** comecem pelo [AGENTS.md](AGENTS.md), que traz o mapa de qual documento ler para cada tarefa.

---

## Documentos

| Documento | Responde a dúvida | Última revisão | Revisar a cada |
|---|---|---|---|
| [Fluxo de desenvolvimento com IA](docs/fluxo-desenvolvimento.md) | Qual o passo a passo para construir um projeto com IA, da ideia à entrega | 2026-12-08 | 6 meses |
| [Regras para IAs](docs/regras-ia.md) | O que toda IA deve (e não deve) fazer nos meus projetos e como aplicar essas regras | 2026-12-08 | 6 meses |
| [Design e identidade visual com IA](docs/design-e-identidade.md) | Como fazer a IA criar interfaces com a identidade do projeto, e quais skills e ferramentas usar para gerar, conferir e revisar | 2026-12-08 | 3 meses |
| [Dicas para trabalhar com IA](docs/dicas.md) | Como pedir as coisas para uma IA: dicas gerais, dicas por IA e guias oficiais de prompt engineering | 2026-11-21 | 6 meses |
| [Chats de IA](docs/chats.md) | Qual chat de IA usar para cada tarefa e como trabalhar com ele | 2026-11-21 | 3 meses |
| [IDEs e agentes de código](docs/ides-e-agentes.md) | Qual IDE com IA ou agente de código usar e como trabalhar com cada um | 2026-11-21 | 3 meses |
| [IAs para protótipos e MVPs](docs/prototipos-e-mvps.md) | Quando e como usar IAs que criam aplicações do zero sem olhar o código | 2026-11-21 | 3 meses |
| [Ferramentas de IA para desenvolvimento](docs/ferramentas.md) | Para que servem n8n, Dify, frameworks de agentes, MCP, skills e Playwright CLI, revisão de código, observabilidade, gateways, bancos vetoriais e modelos locais | 2026-12-08 | 3 meses |
| [Glossário](docs/glossario.md) | O que significam os termos usados nos documentos | 2026-12-08 | 12 meses |

Itens marcados com ⚠️ **não verificado** nos documentos ainda precisam ser confirmados em fonte oficial.

### Planejados

Ideias de próximos documentos (mover para a tabela acima quando forem criados):

- **Engenharia de prompt avançada** — modelos de prompt reutilizáveis por tarefa (o básico já está em [Dicas](docs/dicas.md)).
- **IA dentro de aplicações** — como integrar LLMs via API, escolha de modelo e custos (as ferramentas já estão em [Ferramentas](docs/ferramentas.md)).

---

## Modelos

Arquivos prontos para copiar para os seus projetos.

| Modelo | Para que serve |
|---|---|
| [modelos/AGENTS.md](modelos/AGENTS.md) | Instruções e regras para todas as IAs de um projeto (stack, comandos, regras, definição de pronto, preferências) |
| [modelos/DESIGN.md](modelos/DESIGN.md) | Identidade visual do projeto para as IAs seguirem (cores, tipografia, componentes, o que não fazer) |
| [modelos/especificacao.md](modelos/especificacao.md) | Especificação de projeto ou funcionalidade para entregar à IA |
| [modelos/prompt-prototipo.md](modelos/prompt-prototipo.md) | Pedido para ferramentas que criam protótipos e MVPs |
| [modelos/documento.md](modelos/documento.md) | Modelo para criar um novo documento neste repositório |

---

## Estrutura do repositório

```
.
├── README.md                     # Este índice (sempre atualizado)
├── AGENTS.md                     # Instruções e mapa para agentes de IA
├── CLAUDE.md                     # Importa o AGENTS.md para o Claude Code
├── docs/
│   ├── fluxo-desenvolvimento.md  # Passo a passo de um projeto com IA (ponto de partida)
│   ├── regras-ia.md              # Regras universais e por IA; como aplicar
│   ├── design-e-identidade.md    # Identidade visual: DESIGN.md e skills de design
│   ├── dicas.md                  # Dicas gerais e por IA + guias de prompt engineering
│   ├── chats.md                  # Chats de IA: em que cada um é bom e como usar
│   ├── ides-e-agentes.md         # IDEs com IA, extensões, agentes CLI e na nuvem
│   ├── prototipos-e-mvps.md      # IAs que criam apps do zero para protótipos e MVPs
│   ├── ferramentas.md            # Automação, agentes, MCP, skills/CLIs, revisão, observabilidade, RAG, modelos locais
│   └── glossario.md              # Termos usados nos documentos
└── modelos/
    ├── AGENTS.md                 # Modelo de AGENTS.md para projetos
    ├── DESIGN.md                 # Modelo de identidade visual para projetos
    ├── especificacao.md          # Modelo de especificação
    ├── prompt-prototipo.md       # Modelo de pedido de protótipo
    └── documento.md              # Modelo de novo documento deste repositório
```

---

## Como adicionar um documento

1. Copie [modelos/documento.md](modelos/documento.md) para `docs/<tema>.md` (nome em minúsculas, com hífen).
2. Preencha objetivo, conteúdo, fontes, a data de revisão e o "Revisar a cada".
3. Se a informação já existe em outro documento, aponte para ela com link em vez de repetir.
4. Atualize este README (**Documentos**, **Por onde começar** se necessário, **Estrutura**, **Última atualização** e **Histórico**) e o mapa do [AGENTS.md](AGENTS.md).

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Novo documento [Design e identidade visual](docs/design-e-identidade.md) e [modelo de DESIGN.md](modelos/DESIGN.md); categoria Skills e CLIs (Playwright CLI) em [Ferramentas](docs/ferramentas.md); identidade visual no fluxo, nas regras, nos modelos e no glossário. |
| 2026-11-21 | Repositório renomeado de "Skils-IA" para "Skills-IA". |
| 2026-11-21 | Revisão geral: novo [Fluxo de desenvolvimento](docs/fluxo-desenvolvimento.md) e [Glossário](docs/glossario.md); pasta `modelos/` (AGENTS.md, especificação, prompt de protótipo e modelo de documento); "Por onde começar"; mapa para agentes no AGENTS.md; fontes e "Revisar a cada" em todos os documentos; conteúdo duplicado centralizado. |
| 2026-11-21 | [Regras para IAs](docs/regras-ia.md): preferências pessoais passam a ser documentadas no `AGENTS.md` de cada projeto. |
| 2026-11-21 | Criação do documento [Ferramentas de IA para desenvolvimento](docs/ferramentas.md). |
| 2026-11-21 | Criação do documento [IAs para protótipos e MVPs](docs/prototipos-e-mvps.md). |
| 2026-11-21 | Criação do documento [IDEs e agentes de código](docs/ides-e-agentes.md); atualização das tabelas de arquivos de regras em Dicas e Regras (Gemini CLI → Antigravity CLI). |
| 2026-11-21 | Criação dos documentos [Dicas para trabalhar com IA](docs/dicas.md) e [Regras para IAs](docs/regras-ia.md); adição do `AGENTS.md` e `CLAUDE.md` passou a importá-lo. |
| 2026-11-21 | Criação da estrutura de documentação e do documento [Chats de IA](docs/chats.md). |
