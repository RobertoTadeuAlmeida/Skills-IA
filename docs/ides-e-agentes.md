# IDEs e agentes de código

> **Objetivo:** saber qual IDE com IA ou agente de código usar para cada situação e como trabalhar com cada um.
> **Última revisão:** 2026-11-21
> **Revisar a cada:** 3 meses

Este mercado muda mais rápido que o de chats: produtos são comprados, renomeados e descontinuados em meses. Por isso o documento evita preços e versões de modelos e foca no **perfil** de cada ferramenta. Antes de assinar algo, confira a página oficial.

---

## Índice

- [Conceitos](#conceitos)
- [Qual usar para quê](#qual-usar-para-quê)
- [IDEs com IA integrada](#ides-com-ia-integrada)
- [Extensões de IA para IDEs](#extensões-de-ia-para-ides)
- [Agentes no terminal (CLI)](#agentes-no-terminal-cli)
- [Agentes na nuvem](#agentes-na-nuvem)
- [Arquivo de regras de cada ferramenta](#arquivo-de-regras-de-cada-ferramenta)
- [Boas práticas](#boas-práticas)
- [Minhas experiências](#minhas-experiências)
- [Fontes](#fontes)
- [Histórico](#histórico)

---

## Conceitos

**Onde a IA roda**

| Tipo | O que é | Exemplos |
|---|---|---|
| IDE com IA integrada | Editor construído em torno da IA | Cursor, Devin Desktop, Antigravity, Kiro, Zed |
| Extensão de IDE | IA adicionada a um editor que você já usa | GitHub Copilot, Claude Code, Cline, JetBrains AI |
| Agente no terminal (CLI) | Agente que roda no terminal e funciona com qualquer editor | Claude Code, Codex CLI, Antigravity CLI, Aider |
| Agente na nuvem | Agente que trabalha sozinho num ambiente remoto e entrega um PR | Copilot coding agent, Codex cloud, Devin, Claude Code na web |

**Nível de autonomia**

1. **Autocomplete:** sugere a próxima linha ou bloco enquanto você digita.
2. **Chat:** você pergunta e copia ou aplica a resposta.
3. **Edição assistida:** a IA altera vários arquivos e você aprova cada mudança.
4. **Agente:** a IA planeja, edita, roda comandos e testes e itera até terminar.
5. **Agente em segundo plano:** recebe uma tarefa (issue) e devolve um PR pronto para revisão.

Quanto maior a autonomia, mais importante é ter [regras escritas](regras-ia.md), testes e git.

---

## Qual usar para quê

| Situação | Primeira opção | Alternativas |
|---|---|---|
| Já uso VS Code e GitHub, quero o menor atrito | VS Code + GitHub Copilot | Claude Code (extensão) |
| Editor focado em IA para o dia a dia | Cursor | Devin Desktop, Antigravity |
| Tarefas grandes, refatorações em muitos arquivos | Claude Code | Codex CLI, Cursor (agente) |
| Planejar antes de codar (especificação primeiro) | Kiro | Claude Code (modo plano) |
| Já uso IntelliJ, PyCharm, WebStorm etc. | JetBrains AI + Junie | Claude Code, Copilot |
| Editor leve e rápido | Zed | — |
| Usar qualquer modelo, inclusive local | Cline, Aider, OpenCode | Zed |
| Delegar issues e receber um PR | Copilot coding agent | Codex cloud, Devin, Claude Code na web |
| Ecossistema Google / Gemini | Antigravity | — |

---

## IDEs com IA integrada

### Cursor

**Link:** https://cursor.com

**Em que é bom**
- Fork do VS Code: extensões, atalhos e configurações funcionam igual.
- Autocomplete muito bom, que prevê a próxima edição, não só a próxima linha.
- Modo agente com vários agentes em paralelo e modelo próprio, além de modelos de outras empresas.

**Como trabalhar com ele**
- Use `@` para anexar arquivos, pastas, documentação e a web ao contexto.
- Coloque regras em `.cursor/rules/` ou num `AGENTS.md`.
- Revise o diff de cada edição do agente antes de aceitar.

**Cuidados**
- Uso intenso do agente consome a cota rápido; acompanhe o consumo.

### Devin Desktop (antigo Windsurf)

**Link:** https://devin.ai

**Em que é bom**
- O Windsurf foi comprado pela Cognition (criadora do Devin) e, em 2026, passou a se chamar **Devin Desktop**.
- Integra o agente local com o **Devin na nuvem**: você pode mandar tarefas para rodar em segundo plano.
- Interface amigável para quem está começando com agentes.

**Como trabalhar com ele**
- Use o agente local para tarefas interativas e o Devin na nuvem para tarefas longas.
- No JetBrains, o Devin funciona como plugin.

**Cuidados**
- Produto em transição: tutoriais antigos do Windsurf e do agente Cascade podem estar desatualizados.

### Google Antigravity

**Link:** https://antigravity.google

**Em que é bom**
- IDE "agent-first": você gerencia vários agentes trabalhando ao mesmo tempo, em vez de editar linha a linha.
- Agentes que usam navegador para testar a aplicação e geram artefatos (planos, capturas de tela) para revisão.
- Integração nativa com os modelos Gemini.
- Tem a versão de terminal, o **Antigravity CLI**, que substituiu o Gemini CLI.

**Como trabalhar com ele**
- Revise os artefatos gerados (plano, lista de tarefas, capturas) antes de aprovar.
- Comece com tarefas isoladas até conhecer o comportamento dos agentes.

**Cuidados**
- Produto novo e em evolução rápida; teste bem antes de usar em produção.
- Há relatos de limites de uso apertados.

### Kiro (AWS)

**Link:** https://kiro.dev

**Em que é bom**
- **Desenvolvimento guiado por especificação:** transforma o pedido em requisitos, design e lista de tarefas antes de escrever código.
- Bom para projetos que precisam de documentação e rastreabilidade.
- **Hooks** que rodam ações automáticas (ex.: atualizar testes ao salvar).

**Como trabalhar com ele**
- Revise e ajuste a especificação gerada; ela vira a fonte da verdade do projeto.
- Coloque regras do projeto nos arquivos de **steering** (`.kiro/steering/`) ⚠️ caminho não verificado.
- Combina muito bem com a [Dica 2 — Inclua documentação](dicas.md#dica-2--inclua-documentação).

**Cuidados**
- O fluxo com especificação é mais lento para tarefas pequenas; use o modo direto nesses casos.

### JetBrains (AI Assistant + Junie)

**Link:** https://www.jetbrains.com/junie

**Em que é bom**
- IA integrada a IntelliJ, PyCharm, WebStorm, Rider e às outras IDEs JetBrains, aproveitando a análise de código delas.
- **Junie** é o agente da JetBrains e também tem versão de terminal (Junie CLI).
- Permite escolher outros agentes (Claude, Codex, Gemini) na mesma assinatura.

**Como trabalhar com ele**
- Coloque regras em `.junie/guidelines.md` ou `AGENTS.md`.
- Use `.aiignore` para impedir a IA de ler arquivos sensíveis.

**Cuidados**
- O agente consome créditos rápido em tarefas grandes.

### Zed

**Link:** https://zed.dev

**Em que é bom**
- Editor muito rápido, escrito em Rust, com colaboração em tempo real.
- Suporta vários modelos, inclusive locais, e conecta agentes externos (ex.: Claude Code) pelo protocolo ACP.

**Como trabalhar com ele**
- Coloque regras num `AGENTS.md` ou `.rules` ⚠️ não verificado.
- Bom para quem quer um editor leve e escolher o próprio modelo.

**Cuidados**
- Ecossistema de extensões menor que o do VS Code.

---

## Extensões de IA para IDEs

### GitHub Copilot

**Link:** https://github.com/features/copilot

**Em que é bom**
- Funciona em VS Code, Visual Studio, JetBrains, Xcode e outros.
- Autocomplete, chat, modo agente e o **coding agent**, que resolve issues e abre PRs.
- Integração total com GitHub: issues, PRs, code review e Actions.
- Permite escolher entre modelos de várias empresas.

**Como trabalhar com ele**
- Regras em `.github/copilot-instructions.md` ou `AGENTS.md`.
- No chat, use `#` para anexar arquivos e `@` para participantes como `@workspace`.
- Atribua issues bem descritas ao coding agent e revise o PR como o de qualquer pessoa.

### Claude Code (extensão)

**Link:** https://code.claude.com

**Em que é bom**
- O mesmo agente do terminal, dentro do VS Code e do JetBrains, com diffs visuais.
- Muito forte em tarefas grandes e com vários arquivos.

**Como trabalhar com ele**
- Veja a seção [Claude Code](#claude-code) em agentes no terminal.

### Cline

**Link:** https://cline.bot

**Em que é bom**
- Agente de código aberto para VS Code.
- Funciona com **qualquer provedor de modelo**, inclusive local; você paga direto ao provedor.
- Mostra cada passo e pede aprovação antes de editar ou rodar comandos.

**Como trabalhar com ele**
- Regras em `.clinerules`.
- Bom para experimentar modelos diferentes e controlar o custo.

---

## Agentes no terminal (CLI)

### Claude Code

**Link:** https://code.claude.com

**Em que é bom**
- Muito bem avaliado em tarefas complexas e com vários arquivos e em refatorações.
- Funciona no terminal, VS Code, JetBrains, app desktop e web.
- Muito configurável: `CLAUDE.md`, permissões, hooks, skills, subagentes e servidores MCP.

**Como trabalhar com ele**
- Mantenha um `CLAUDE.md` curto (pode importar `@AGENTS.md`).
- Use o **modo plano** em tarefas grandes e aprove o plano antes da execução.
- Configure **permissões** para bloquear comandos destrutivos.
- Peça para rodar testes e lint antes de concluir.
- Use `/clear` ao mudar de assunto para limpar o contexto.

### Codex CLI (OpenAI)

**Link:** https://github.com/openai/codex

**Em que é bom**
- Agente de código aberto da OpenAI, rápido no terminal.
- Roda em **sandbox** com níveis de aprovação configuráveis.
- Integra com o **Codex na nuvem** para tarefas em segundo plano.

**Como trabalhar com ele**
- Regras em `AGENTS.md` (a OpenAI criou o padrão).
- Comece com o modo de aprovação mais restrito e libere conforme ganhar confiança.

### Antigravity CLI (antigo Gemini CLI)

**Link:** https://antigravity.google

- Em 2026 o Google substituiu o Gemini CLI pelo Antigravity CLI, que usa o mesmo agente do Antigravity.
- O Gemini CLI antigo continua funcionando só com chave de API paga.
- Tutoriais e configurações do Gemini CLI (`GEMINI.md`, extensões) podem não ser 100% compatíveis.

### Aider

**Link:** https://aider.chat

**Em que é bom**
- Código aberto, funciona com qualquer modelo, inclusive local.
- Integrado ao git: faz um commit por alteração, o que facilita desfazer.

**Como trabalhar com ele**
- Adicione ao contexto só os arquivos relevantes (`/add`).
- Passe as convenções do projeto com `--read CONVENTIONS.md` ou `AGENTS.md`.

### OpenCode

**Link:** https://opencode.ai

- Agente de terminal de código aberto, com interface rica e suporte a vários provedores de modelo.
- Boa alternativa aberta ao Claude Code e ao Codex CLI.

---

## Agentes na nuvem

Você descreve a tarefa (ou atribui uma issue), o agente trabalha sozinho num ambiente remoto e devolve um **pull request**.

| Agente | Onde usar |
|---|---|
| GitHub Copilot coding agent | Atribuir uma issue ao Copilot no GitHub |
| Codex (nuvem) | chatgpt.com/codex ou a partir do Codex CLI |
| Devin | devin.ai ou pelo Devin Desktop |
| Claude Code na web | claude.ai/code |

**Como trabalhar com eles**
- Escreva a issue como uma especificação: contexto, requisitos e critérios de aceite ([Dica 1](dicas.md#dica-1--seja-específico)).
- Tenha testes e CI no repositório; é assim que o agente sabe se acertou.
- Revise o PR com o mesmo rigor que um PR humano.
- Bons para tarefas bem delimitadas: correções, testes, atualizações de dependência, pequenas funcionalidades.

---

## Arquivo de regras de cada ferramenta

Onde colocar as [Regras para IAs](regras-ia.md) em cada ferramenta. **Esta é a tabela de referência do repositório**; os outros documentos apontam para cá.

Comece pelo [modelo de AGENTS.md](../modelos/AGENTS.md) e faça cada ferramenta ler esse arquivo.

| Ferramenta | Arquivo |
|---|---|
| Padrão aberto (Codex, Cursor, Copilot, Junie e outros) | `AGENTS.md` |
| Claude Code | `CLAUDE.md` contendo `@AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` ou `AGENTS.md` |
| Cursor | `.cursor/rules/` ou `AGENTS.md` |
| JetBrains Junie | `.junie/guidelines.md` ou `AGENTS.md` |
| Cline | `.clinerules` |
| Aider | `--read CONVENTIONS.md` (ou `AGENTS.md`) |
| Kiro | `.kiro/steering/` ⚠️ não verificado |
| Zed | `.rules` ou `AGENTS.md` ⚠️ não verificado |
| Antigravity | ⚠️ não verificado; confira na documentação |
| Chats (ChatGPT, Claude, Gemini) | Instruções do Project / GPT / Gem |

Confira na documentação de cada ferramenta se ela já lê `AGENTS.md` direto. O suporte muda com frequência.

---

## Boas práticas

1. **Faça commit antes** de deixar um agente trabalhar; assim é fácil desfazer.
2. **Tenha testes:** são o jeito do agente (e seu) de saber se a mudança funciona.
3. **Peça um plano** antes da execução em tarefas grandes.
4. **Revise todo diff** antes de aceitar; não aceite em bloco sem ler.
5. **Configure permissões** para bloquear comandos destrutivos; não confie só no prompt.
6. **Uma tarefa por sessão:** limpe o contexto ao mudar de assunto.
7. **Não fique preso a uma ferramenta:** use `AGENTS.md` para as regras funcionarem em qualquer uma.
8. **Cuidado com segredos:** bloqueie `.env` e credenciais do contexto da IA (`.aiignore`, permissões).

---

## Minhas experiências

> **AAAA-MM-DD — Ferramenta — Tarefa**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Fontes

Consultadas em 2026-11-21. A maioria é de comparativos de terceiros; confirme nas páginas oficiais de cada ferramenta.

- [Google Developers Blog — Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) — oficial
- [Cognition — Windsurf's next chapter](https://devin.ai/blog/windsurfs-next-chapter) — oficial
- [JetBrains — Junie sai do beta](https://blog.jetbrains.com/junie/2026/06/junie-coding-agent-out-of-beta/) — oficial
- [JetBrains — Junie CLI](https://blog.jetbrains.com/junie/2026/03/junie-cli-the-llm-agnostic-coding-agent-is-now-in-beta/) — oficial
- [Claude Code — Memória e CLAUDE.md](https://code.claude.com/docs/en/memory) — oficial
- [The Register — Gemini CLI e Antigravity](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605) — terceiro
- [dev.to — Windsurf agora é Devin Desktop](https://dev.to/hassann/devin-vs-cursor-in-2026-windsurf-is-now-devin-desktop-ajo) — terceiro
- [Digital Applied — Panorama de IDEs com IA, maio de 2026](https://www.digitalapplied.com/blog/ai-coding-ide-landscape-may-2026-10-tools) — terceiro
- [dev.to — Comparação de agentes de terminal 2026](https://dev.to/jangwook_kim_e31e7291ad98/terminal-ai-coding-agents-compared-2026-claude-code-vs-codex-cli-vs-gemini-cli-vs-aider-50ac) — terceiro

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-11-21 | Revisão: tabela de arquivos de regras virou a referência única (inclui chats), itens não verificados marcados, fontes e campo de revisão. |
| 2026-11-21 | Criação do documento com IDEs, extensões, agentes CLI e na nuvem, arquivos de regras e boas práticas. |
