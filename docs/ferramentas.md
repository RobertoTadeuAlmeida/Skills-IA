# Ferramentas de IA para desenvolvimento

> **Objetivo:** conhecer as ferramentas do mercado que ajudam a desenvolver com IA ou a construir soluções com IA, e saber para que serve cada uma.
> **Última revisão:** 2026-12-08
> **Revisar a cada:** 3 meses

Este documento cobre o que fica **em volta** dos chats e agentes de código: automação, construção de agentes, revisão de código, MCP, skills, observabilidade, gateways, bancos vetoriais e modelos locais. Os chats estão em [Chats de IA](chats.md), e as IDEs e os agentes de código em [IDEs e agentes de código](ides-e-agentes.md).

---

## Índice

- [Mapa das categorias](#mapa-das-categorias)
- [Automação de fluxos](#automação-de-fluxos)
- [Construtores visuais de apps e agentes com LLM](#construtores-visuais-de-apps-e-agentes-com-llm)
- [Frameworks e SDKs de agentes](#frameworks-e-sdks-de-agentes)
- [Servidores MCP](#servidores-mcp)
- [Skills e CLIs para agentes](#skills-e-clis-para-agentes)
- [Revisão de código com IA](#revisão-de-código-com-ia)
- [Observabilidade e avaliação de LLM](#observabilidade-e-avaliação-de-llm)
- [Gateways de LLM](#gateways-de-llm)
- [Bancos vetoriais e RAG](#bancos-vetoriais-e-rag)
- [Modelos locais](#modelos-locais)
- [Combinações sugeridas](#combinações-sugeridas)
- [Minhas experiências](#minhas-experiências)
- [Fontes](#fontes)
- [Histórico](#histórico)

---

## Mapa das categorias

| Categoria | Para que serve | Exemplos |
|---|---|---|
| Automação de fluxos | Ligar sistemas e automatizar tarefas, com etapas de IA no meio | n8n, Make, Zapier |
| Construtores visuais de LLM | Montar chatbots, RAG e agentes arrastando blocos | Dify, Langflow, Flowise |
| Frameworks de agentes | Construir agentes em código, com controle total | LangGraph, OpenAI Agents SDK, Claude Agent SDK, Mastra |
| Servidores MCP | Dar ao agente acesso a ferramentas e dados externos | GitHub, Playwright, Context7 |
| Skills e CLIs para agentes | Ensinar o agente a fazer uma tarefa bem, ou dar a ele uma ferramenta de terminal | Playwright CLI, skills de design ([Design e identidade](design-e-identidade.md)) |
| Revisão de código | IA que revisa pull requests | CodeRabbit, Greptile, Qodo |
| Observabilidade | Ver o que o LLM recebeu e respondeu, custo, latência e qualidade | Langfuse, LangSmith, Helicone |
| Gateways de LLM | Uma API única para vários modelos e provedores | OpenRouter, LiteLLM, Portkey |
| Bancos vetoriais | Guardar embeddings para busca semântica e RAG | pgvector, Qdrant, Pinecone |
| Modelos locais | Rodar modelos abertos no próprio computador | Ollama, LM Studio |

**Para entender as categorias**

- **Low-code ou código?** Automação e construtores visuais são rápidos para começar, mas têm limites. Frameworks dão controle total e encaixam nas boas práticas (git, testes, revisão).
- **Open source e self-hosted?** Várias ferramentas (n8n, Dify, Langflow, Langfuse, LiteLLM, Qdrant) podem rodar no seu servidor, o que ajuda em custo e privacidade.

---

## Automação de fluxos

Ferramentas para criar fluxos do tipo "quando X acontecer, faça Y". Hoje todas têm etapas de IA: chamar um LLM, classificar, resumir, agir como agente.

### n8n

**Link:** https://n8n.io

- **Em que é bom:** automação com editor visual e **código quando precisar** (JavaScript/Python nos nós). Tem nós de IA e agentes, centenas de integrações e webhooks. É **open source e self-hosted**.
- **Uso em desenvolvimento:**
  - Automatizar o fluxo do time: issue criada → IA classifica → notifica no Slack ou Teams.
  - Backend rápido para MVPs: webhook → lógica → banco → resposta.
  - Orquestrar agentes que chamam APIs internas.
  - Rotinas: relatórios, monitoramento, sincronização entre sistemas.
- **Cuidados:** fluxos grandes ficam difíceis de manter e versionar. Exporte os fluxos (JSON) para o git. A observabilidade específica de LLM é limitada; combine com Langfuse se precisar.

### Make

**Link:** https://www.make.com

- **Em que é bom:** automação visual muito amigável, com muitas integrações e módulos de IA.
- **Uso em desenvolvimento:** integrações rápidas entre SaaS sem escrever código.
- **Cuidados:** só na nuvem; o custo cresce com o volume de operações.

### Zapier

**Link:** https://zapier.com

- **Em que é bom:** o maior catálogo de integrações e o mais fácil de usar. Tem agentes de IA e servidor MCP.
- **Uso em desenvolvimento:** dar a um agente de IA acesso a milhares de apps pelo MCP do Zapier.
- **Cuidados:** é o mais caro em volume alto e o menos flexível para lógica complexa.

---

## Construtores visuais de apps e agentes com LLM

Plataformas focadas em **aplicações de IA**: chatbots, RAG (perguntas sobre documentos) e agentes, montados visualmente e expostos como API.

### Dify

**Link:** https://dify.ai

- **Em que é bom:** plataforma completa de apps de LLM, com fluxos, RAG, agentes, gestão de prompts e API pronta. Suporta muitos provedores de modelo. Open source.
- **Uso em desenvolvimento:** criar rápido um chatbot sobre a documentação da empresa e consumir via API no seu sistema.
- **Cuidados:** lógica muito específica pode esbarrar nos limites da plataforma e precisar sair para código.

### Langflow

**Link:** https://www.langflow.org

- **Em que é bom:** editor visual de fluxos de IA, em Python, com exportação para código e integração com LangSmith para rastrear execuções. Open source.
- **Uso em desenvolvimento:** prototipar pipelines de RAG e agentes antes de implementar em código.

### Flowise

**Link:** https://flowiseai.com

- **Em que é bom:** construtor visual leve, em Node.js, para chatbots e agentes. Open source.
- **Uso em desenvolvimento:** costuma ser usado como a "camada de IA" chamada por um fluxo do n8n.

---

## Frameworks e SDKs de agentes

Para construir agentes **em código**, com testes, versionamento e revisão. É o caminho para projetos escaláveis, em que [as decisões são suas](prototipos-e-mvps.md#meu-ponto-de-vista).

| Framework | Linguagem | Quando usar |
|---|---|---|
| [LangGraph](https://www.langchain.com/langgraph) | Python, TS | Fluxos complexos com estado, etapas e retomada; o mais usado em produção |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) | Python, TS | Agentes simples e leves com modelos OpenAI; handoffs entre agentes |
| [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) | Python, TS | O mesmo motor do Claude Code (ferramentas, arquivos, MCP) para criar seus agentes |
| [Google ADK](https://google.github.io/adk-docs/) | Python, Java, TS | Agentes no ecossistema Google / Gemini |
| [CrewAI](https://www.crewai.com) | Python | Equipes de agentes com papéis definidos (pesquisador, redator, revisor) |
| [Pydantic AI](https://ai.pydantic.dev) | Python | Agentes com tipagem forte e saídas validadas |
| [Mastra](https://mastra.ai) | TypeScript | Agentes e fluxos em projetos TypeScript/Node |
| [Vercel AI SDK](https://ai-sdk.dev) | TypeScript | Integrar LLMs em apps web (streaming, tools, UI de chat) |
| [LlamaIndex](https://www.llamaindex.ai) | Python, TS | Foco em RAG e dados: ingestão, indexação e consulta de documentos |

**Dicas**
- Comece com o **SDK do provedor** que você já usa. Use LangGraph quando o fluxo ficar complexo.
- Evite abstrações demais no começo; um loop simples de agente resolve muitos casos.

---

## Servidores MCP

O **MCP (Model Context Protocol)** é o padrão que conecta agentes de IA a ferramentas e dados externos. Um servidor MCP instalado no Claude Code, Cursor, Copilot etc. dá ao agente novas capacidades.

| Servidor | O que dá ao agente |
|---|---|
| GitHub (oficial) | Ler e criar issues, PRs, revisar código, consultar repositórios |
| Playwright (Microsoft) | Abrir o navegador, navegar, clicar e testar a aplicação. Em agentes com terminal, prefira o [Playwright CLI](#playwright-cli) |
| Chrome DevTools | Inspecionar páginas, console, rede e desempenho no Chrome |
| Context7 | Documentação **atualizada** de bibliotecas, em vez do que o modelo "lembra" |
| Banco de dados (Postgres etc.) | Consultar o banco; use **somente leitura** |
| Filesystem / Git | Ler e editar arquivos e consultar o histórico (já embutido na maioria dos agentes de código) |

**Dicas**
- Instale **poucos** servidores; muitos poluem o contexto do agente.
- Prefira servidores **oficiais** ou mantidos pelo fornecedor. Em 2026 foram publicadas dezenas de vulnerabilidades em servidores MCP populares.
- Dê o **menor acesso possível**: token de leitura, banco somente leitura.
- Catálogo: https://github.com/modelcontextprotocol/servers

---

## Skills e CLIs para agentes

Uma **skill** é um pacote de instruções (um `SKILL.md`, às vezes com scripts) que o agente carrega **só quando a tarefa pede**. Um **CLI para agentes** é uma ferramenta de terminal feita para o agente chamar com comandos curtos. Os dois gastam menos contexto que um servidor MCP, porque nada fica carregado o tempo todo.

**Como instalar skills**

| Forma | Comando | Onde fica |
|---|---|---|
| CLI `skills` (Vercel), no projeto | `npx skills add <repositório> --skill "<nome>"` | `.claude/skills/` do projeto |
| CLI `skills`, para todos os projetos | `npx skills add <repositório> --skill "<nome>" -g -a claude-code` | `~/.claude/skills/` |
| Plugin do Claude Code | `/plugin marketplace add <repositório>` e `/plugin install <plugin>` | Gerenciado pelo Claude Code |
| Manual | Copiar o `SKILL.md` para `.claude/skills/<nome>/` | Onde você copiar |

Outros agentes (Cursor, Codex, Copilot) também leem skills; o CLI `skills` instala para eles com a opção `-a`.

**Dicas**
- **Leia o `SKILL.md` antes de instalar.** É texto que o agente segue com as suas permissões, e pode mandar rodar scripts.
- Prefira skills **oficiais** ou de fornecedores conhecidos; trate as da comunidade como código de terceiros.
- Instale **por projeto** quando a skill só faz sentido ali.
- Skills de design (Taste Skill, Image to Code, Web Design Guidelines) estão em [Design e identidade](design-e-identidade.md).

### Playwright CLI

**Link:** https://playwright.dev/agent-cli/introduction · repositório: https://github.com/microsoft/playwright-cli

- **Em que é bom:** dá ao agente um navegador. Ele abre a aplicação, clica, preenche formulários, tira prints, grava vídeo e rastreamento, e conversa com testes do Playwright. É da Microsoft e foi feito para agentes de código: os comandos são curtos e os dados (prints, snapshots) ficam em arquivos, não no contexto.
- **CLI ou MCP?** Se o agente tem terminal (Claude Code, Codex, Copilot), use o **CLI**: gasta bem menos contexto. Se o agente não tem terminal (chats, ambientes isolados), use o [servidor MCP](#servidores-mcp).
- **Instalar** (requer Node.js 20 ou mais recente):

```bash
npm install -g @playwright/cli@latest
playwright-cli install --skills -g   # instala a skill para todos os projetos
```

Ou como plugin no Claude Code: `/plugin marketplace add microsoft/playwright-cli` e `/plugin install playwright-cli`.

- **Uso em desenvolvimento:**
  - Conferir telas: "abra http://localhost:3000 com o playwright-cli e tire prints do fluxo de login, em desktop e celular".
  - Testar fluxos e reproduzir bugs antes de corrigir.
  - Gerar ou consertar testes do Playwright a partir do que o agente fez no navegador.
- **Cuidados:** roda sem janela por padrão (use o modo com janela para acompanhar). Não use com contas e dados reais de produção; prefira ambiente local ou de testes.

---

## Revisão de código com IA

Ferramentas que comentam automaticamente nos pull requests, apontando bugs, problemas de segurança e melhorias.

| Ferramenta | Destaque |
|---|---|
| [CodeRabbit](https://www.coderabbit.ai) | A mais adotada; funciona com GitHub, GitLab, Azure DevOps e Bitbucket |
| [Greptile](https://www.greptile.com) | Indexa o repositório inteiro e acha bugs que envolvem vários arquivos |
| [Qodo](https://www.qodo.ai) | Revisão e geração de testes; base open source (PR-Agent) |
| GitHub Copilot code review | Já integrado ao GitHub para quem usa Copilot |
| Claude Code | Revisão local ou em PR via GitHub Actions |

**Dicas**
- A revisão por IA **complementa** a revisão humana; não substitui.
- Configure as regras do projeto na ferramenta (a maioria aceita um arquivo de instruções) para reduzir comentários inúteis.

---

## Observabilidade e avaliação de LLM

Quando você coloca IA **dentro** de uma aplicação, precisa ver o que entrou e saiu de cada chamada, quanto custou, quanto demorou e se a resposta foi boa.

| Ferramenta | Destaque |
|---|---|
| [Langfuse](https://langfuse.com) | Open source, self-hosted, a escolha geral mais citada: rastreamento, prompts, avaliações e custo |
| [LangSmith](https://www.langchain.com/langsmith) | Melhor integração com LangChain/LangGraph |
| [Helicone](https://www.helicone.ai) | Funciona como proxy: setup em minutos, foco em custo e cache |
| [Arize Phoenix](https://phoenix.arize.com) | Open source; avaliação e monitoramento em produção |

**Dicas**
- Coloque observabilidade **desde o primeiro deploy**; sem ela, é difícil depurar respostas ruins.
- Monte um conjunto de **casos de teste (evals)** e rode a cada mudança de prompt ou de modelo.

---

## Gateways de LLM

Uma API única para chamar modelos de vários provedores, com troca de modelo, fallback, controle de custo e limites.

| Ferramenta | Quando usar |
|---|---|
| [OpenRouter](https://openrouter.ai) | Serviço gerenciado: uma chave para centenas de modelos, sem servidor |
| [LiteLLM](https://www.litellm.ai) | Open source e self-hosted: proxy compatível com a API da OpenAI |
| [Portkey](https://portkey.ai) | Governança, guardrails e controle para empresas |

**Dicas**
- Útil para **comparar modelos** no mesmo código e para não ficar preso a um provedor.
- Um gateway é mais um ponto de falha; tenha um plano para quando ele cair.

---

## Bancos vetoriais e RAG

Guardam **embeddings** (representações numéricas de textos) para buscar por significado. É a base do **RAG**: buscar trechos relevantes e enviar ao LLM junto com a pergunta.

| Ferramenta | Quando usar |
|---|---|
| [pgvector](https://github.com/pgvector/pgvector) | Já usa Postgres; volume pequeno ou médio; junta vetores com dados relacionais |
| [Qdrant](https://qdrant.tech) | Volume maior, filtros avançados, ótimo custo-benefício; open source |
| [Pinecone](https://www.pinecone.io) | Totalmente gerenciado, sem operação, pago |
| [Chroma](https://www.trychroma.com) | Protótipos e uso local; muito simples de começar |

**Dica:** comece com **pgvector** se já usa Postgres e troque só quando medir que precisa.

---

## Modelos locais

Rodar modelos abertos no seu computador: sem custo por uso, funciona offline e os dados não saem da máquina.

| Ferramenta | Destaque |
|---|---|
| [Ollama](https://ollama.com) | Linha de comando e API local compatível com a da OpenAI; o mais usado por devs |
| [LM Studio](https://lmstudio.ai) | Interface gráfica para baixar, testar e servir modelos |

**Uso em desenvolvimento:** testar apps de IA sem gastar com API, processar dados sensíveis e usar com agentes que aceitam modelo local (Cline, Aider, OpenCode, Zed).

**Cuidados:** a qualidade depende do tamanho do modelo e do seu hardware (memória da GPU ou RAM).

---

## Combinações sugeridas

| Objetivo | Combinação |
|---|---|
| Automatizar o fluxo do time com IA | n8n (self-hosted) + LLM via API + Slack/Teams |
| Chatbot sobre documentos da empresa (rápido) | Dify ou Flowise + pgvector |
| Agente em produção, do jeito escalável | LangGraph ou SDK do provedor + Langfuse + LiteLLM + testes/evals |
| Turbinar o agente de código | Claude Code / Cursor + MCP do GitHub e Context7 + Playwright CLI |
| Interface com a identidade do projeto | `DESIGN.md` + Taste Skill + Playwright CLI + Web Design Guidelines ([Design e identidade](design-e-identidade.md)) |
| Qualidade nos PRs | CodeRabbit ou Qodo + revisão humana + [regras](regras-ia.md) |
| Experimentar sem custo e com privacidade | Ollama + Open WebUI ou um agente que aceite modelo local |

---

## Minhas experiências

> **AAAA-MM-DD — Ferramenta — Uso**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Fontes

Consultadas em 2026-11-21. Os rankings variam entre fontes; aqui só a utilidade de cada ferramenta foi usada. Notícias de aquisição não confirmadas (Langfuse/ClickHouse, Arize/Dynatrace, Flowise/Workday) ficaram de fora.

- [n8n — Relatório 2026 de ferramentas de agentes](https://n8n.io/reports/2026-ai-agent-development-tools/) — fornecedor
- [Langflow vs n8n vs Flowise vs Dify (2026)](https://baeseokjae.github.io/posts/langflow-vs-n8n-vs-flowise-vs-dify-4way-2026/) — terceiro
- [dev.to — Flowise, Dify e n8n em 30 clientes](https://dev.to/jahanzaibai/i-tested-flowise-dify-and-n8n-across-30-client-deployments-here-is-my-verdict-447) — terceiro
- [LangChain — Frameworks de agentes 2026](https://www.langchain.com/resources/ai-agent-frameworks) — fornecedor
- [Scrimba — Melhores servidores MCP 2026](https://scrimba.com/articles/best-mcp-servers-for-developers-2026/) — terceiro
- [Builder.io — Servidores MCP 2026](https://www.builder.io/blog/best-mcp-servers-2026) — terceiro
- [CodeRabbit vs Greptile vs Qodo (2026)](https://tech-insider.org/coderabbit-vs-greptile-vs-qodo-2026/) — terceiro
- [Firecrawl — Ferramentas de observabilidade de LLM](https://www.firecrawl.dev/blog/best-llm-observability-tools) — terceiro
- [dev.to — Gateways de LLM 2026](https://dev.to/moksh/llm-gateways-in-2026-openrouter-litellm-portkey-and-cloudflare-compared-4le) — terceiro
- [OpenRouter — OpenRouter vs LiteLLM](https://openrouter.ai/blog/insights/openrouter-vs-litellm/) — fornecedor
- [Playwright — Playwright CLI para agentes](https://playwright.dev/agent-cli/introduction) — oficial · consultado em 2026-12-08
- [Playwright — Instalação do CLI](https://playwright.dev/agent-cli/installation) — oficial · consultado em 2026-12-08
- [Microsoft — playwright-cli (README)](https://github.com/microsoft/playwright-cli) — oficial · consultado em 2026-12-08

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Nova categoria [Skills e CLIs para agentes](#skills-e-clis-para-agentes) com o Playwright CLI; combinação para interface com identidade. |
| 2026-11-21 | Revisão: fontes e campo de revisão. |
| 2026-11-21 | Criação do documento com 9 categorias de ferramentas e combinações sugeridas. |
