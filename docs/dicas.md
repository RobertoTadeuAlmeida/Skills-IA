# Dicas para trabalhar com IA

> **Objetivo:** como pedir as coisas para uma IA (chat ou agente) e receber o resultado que você quer na primeira ou segunda tentativa.
> **Última revisão:** 2026-11-21
> **Revisar a cada:** 6 meses

Este documento tem duas partes: **dicas gerais**, que valem para qualquer IA, e **dicas por IA**, com o que muda em cada ferramenta e o link para o guia oficial de prompt engineering dela.

As regras do que a IA **não deve fazer** ficam em um documento próprio: [Regras para IAs](regras-ia.md).

---

## Índice

- [Dicas gerais](#dicas-gerais)
  - [Dica 1 — Seja específico](#dica-1--seja-específico)
  - [Dica 2 — Inclua documentação](#dica-2--inclua-documentação)
  - [Dica 3 — Siga o guia de prompt engineering de cada IA](#dica-3--siga-o-guia-de-prompt-engineering-de-cada-ia)
  - [Dica 4 — Diga o que NÃO fazer](#dica-4--diga-o-que-não-fazer)
- [Dicas por IA](#dicas-por-ia)
- [Arquivos de instrução por ferramenta](#arquivos-de-instrução-por-ferramenta)
- [Minhas experiências](#minhas-experiências)
- [Fontes](#fontes)
- [Histórico](#histórico)

---

## Dicas gerais

### Dica 1 — Seja específico

A IA preenche as lacunas do pedido com escolhas genéricas. Quanto mais você deixa em aberto, mais o resultado se afasta do que você imaginou.

Diga sempre:

- **O que** você quer construir e **para quem**.
- **Quais tecnologias** usar (linguagem, framework, banco, bibliotecas, versões).
- **Quais ferramentas** fazem parte do fluxo (gerenciador de pacotes, testes, lint, deploy).
- **O que você espera** do resultado: funcionalidades, comportamento e o que é "pronto".
- **O que fica de fora** desta etapa.

**Exemplo — to-do list**

❌ Vago:

```
Crie um to-do list.
```

✅ Específico:

```
Crie um to-do list web.

Tecnologias:
- Frontend: React + TypeScript, criado com Vite.
- Estilo: Tailwind CSS.
- Persistência: localStorage (sem backend nesta etapa).
- Testes: Vitest + Testing Library.

Funcionalidades:
- Adicionar, editar, concluir e excluir tarefas.
- Cada tarefa tem título (obrigatório), descrição (opcional) e data limite (opcional).
- Filtros: todas / pendentes / concluídas.
- As tarefas continuam lá ao recarregar a página.

O que eu espero:
- Componentes pequenos, um por arquivo, em src/components.
- Testes para adicionar, concluir e excluir.
- Layout responsivo que funcione no celular.

Fora do escopo agora: login, backend, sincronização entre dispositivos.
```

### Dica 2 — Inclua documentação

Uma especificação escrita vale mais do que qualquer prompt longo. Ela pode ser reutilizada, versionada e lida pela IA em toda conversa.

- Escreva **especificações** com regras, requisitos e critérios de aceite (como os documentos deste repositório).
- Mantenha um **arquivo de instruções** no projeto, que a ferramenta carrega sozinha (veja [Arquivos de instrução por ferramenta](#arquivos-de-instrução-por-ferramenta)).
- Anexe a **documentação oficial** da biblioteca/API quando ela for nova ou pouco conhecida; a IA pode não conhecer a versão mais recente.
- Mostre **exemplos do projeto**: "siga o padrão de `src/components/Button.tsx`".
- Documente **decisões**: por que escolheu tal tecnologia, padrões de nome, estrutura de pastas.

Modelo pronto para copiar: [modelos/especificacao.md](../modelos/especificacao.md). Ele traz objetivo, requisitos, regras de negócio, tecnologias, critérios de aceite, fora do escopo e decisões.

### Dica 3 — Siga o guia de prompt engineering de cada IA

Cada empresa publica como os modelos dela respondem melhor. Os princípios são parecidos (clareza, exemplos, estrutura, iterar), mas os detalhes mudam. Por exemplo, o Claude responde bem a tags XML, e na Perplexity a busca é guiada pela mensagem do usuário, não pelo prompt de sistema.

| IA | Guia oficial |
|---|---|
| Claude (Anthropic) | [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) |
| Claude Code | [Memória e CLAUDE.md](https://code.claude.com/docs/en/memory) |
| ChatGPT (OpenAI) | [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) |
| Gemini (Google) | [Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| GitHub Copilot | [Prompting and context](https://docs.github.com/en/copilot/concepts/prompting-and-context) |
| Microsoft 365 Copilot | [Write a great prompt](https://support.microsoft.com/en-us/microsoft-365-copilot/write-a-great-prompt-in-microsoft-365-copilot) |
| Perplexity | [Prompt guide](https://docs.perplexity.ai/docs/agent-api/prompt-guide) |
| Mistral | [Prompting capabilities](https://docs.mistral.ai/guides/prompting_capabilities) |
| Grok (xAI) | [Prompt engineering for Grok Code](https://docs.x.ai/docs/guides/grok-code-prompt-engineering) |
| DeepSeek | Sem guia próprio; veja a [documentação da API](https://api-docs.deepseek.com/) |

Princípios comuns a todos os guias:

1. Instruções claras e diretas.
2. Exemplos do resultado esperado (few-shot).
3. Estrutura: separe contexto, tarefa e formato (títulos, listas ou tags).
4. Defina um papel quando ajudar ("você é um revisor de código sênior").
5. Para problemas complexos, peça o raciocínio passo a passo ou divida em etapas.
6. Itere: trate a primeira resposta como rascunho.

### Dica 4 — Diga o que NÃO fazer

A IA, principalmente o agente que edita arquivos e roda comandos, tenta cumprir a tarefa pelo caminho mais curto. Às vezes esse caminho é destrutivo: apagar um teste que falha, resetar o banco, forçar um push.

- Deixe as proibições **escritas e permanentes**, não só no prompt do momento.
- Centralize em **um documento de regras** e referencie em todas as ferramentas.
- Separe as **regras universais** das **regras específicas** de cada IA e das **preferências pessoais**.

O documento de regras deste repositório é o [Regras para IAs](regras-ia.md). Para um projeto, copie o [modelo de AGENTS.md](../modelos/AGENTS.md), que já traz as regras universais.

### Outras dicas rápidas

- **Peça perguntas antes:** "Antes de começar, pergunte o que não estiver claro."
- **Peça um plano antes do código** em tarefas grandes; aprove o plano e só então execute.
- **Trabalhe em etapas pequenas** e valide cada uma (rode, teste, revise).
- **Comece conversas novas** quando o assunto mudar; contexto velho atrapalha.
- **Revise todo código gerado** antes de fazer commit.
- **Use git:** faça commit antes de deixar um agente mexer no projeto, assim dá para desfazer.
- **Verifique fatos e código:** a IA erra com confiança; teste o código e confira as fontes.
- **Compare IAs** em tarefas importantes: a mesma pergunta em dois modelos revela erros.
- **Nunca envie dados sensíveis** (senhas, chaves de API, dados de clientes) sem conhecer a política de privacidade da ferramenta.

O passo a passo completo de um projeto, juntando todas essas dicas, está em [Fluxo de desenvolvimento com IA](fluxo-desenvolvimento.md).

---

## Dicas por IA

### ChatGPT

- Configure as **instruções personalizadas** com seu perfil e o formato de resposta preferido.
- Use **Projects** com arquivos de referência para cada assunto.
- Para análise de dados, anexe o arquivo e peça o gráfico ou a tabela; ele executa código.
- Modelos de raciocínio respondem melhor a objetivos claros do que a instruções passo a passo.

### Claude

- Estruture prompts longos com **tags XML** (`<contexto>`, `<documento>`, `<tarefa>`).
- Coloque documentos longos **no início** do prompt e a pergunta **no final**.
- Use **Projects** com instruções e arquivos de conhecimento fixos.
- Peça **Artifacts** quando quiser um documento, diagrama ou página para visualizar.

### Claude Code (agente)

- Mantenha um **`CLAUDE.md`** curto e objetivo com comandos, padrões e regras do projeto.
- O Claude Code lê `CLAUDE.md`. Para reaproveitar um `AGENTS.md`, importe com `@AGENTS.md` dentro do `CLAUDE.md`.
- Use o **modo plano** para tarefas grandes: ele propõe, você aprova, depois executa.
- Peça para **rodar os testes** e verificar antes de dar a tarefa como concluída.
- Configure **permissões** para bloquear comandos perigosos em vez de confiar só no prompt.

### Gemini

- Aproveite o **contexto grande**: envie PDFs, vídeos e repositórios inteiros.
- Crie **Gems** para assistentes com instruções fixas.
- Para saída em JSON complexo, use o recurso de **structured output** da API, não só o prompt.
- Inclua **exemplos** (few-shot); o guia do Google recomenda isso em quase todos os casos.

### GitHub Copilot

- Abra os arquivos relevantes; o Copilot usa o que está aberto como contexto.
- Use **`@`** e **`#`** no chat para anexar arquivos, issues e o repositório.
- Mantenha regras do projeto em **`.github/copilot-instructions.md`** (ou `AGENTS.md`).
- Escreva um comentário descrevendo a função **antes** de deixá-lo completar o código.

### Microsoft 365 Copilot

- Siga a estrutura da Microsoft: **contexto, objetivo, fonte e expectativa**.
- Cite a fonte ("com base no e-mail de ontem do João", "no arquivo Relatório.docx").
- Use a **Prompt Gallery** como ponto de partida.

### Perplexity

- A busca é disparada pela **mensagem do usuário**; coloque a pergunta de pesquisa ali.
- Seja específico em período, região e tipo de fonte.
- Abra as fontes citadas para confirmar antes de usar.

### DeepSeek

- Ative o modo de raciocínio para matemática, lógica e algoritmos.
- Não envie dados sensíveis ao serviço hospedado; para isso, rode o modelo aberto localmente.

### Grok

- Ótimo para "o que estão falando sobre X agora"; peça os posts usados como fonte.
- Para código, o guia oficial recomenda dar contexto detalhado e objetivos explícitos.

### Mistral (Le Chat)

- Separe bem instrução de sistema e mensagem do usuário.
- Para classificação e avaliação, dê as categorias e critérios de forma explícita.

---

## Arquivos de instrução por ferramenta

Cada ferramenta carrega automaticamente um arquivo de instruções. É ali que as Dicas 2 e 4 ficam de forma permanente.

**Recomendação:** escreva as regras uma vez no `AGENTS.md` (use o [modelo](../modelos/AGENTS.md)) e faça os outros arquivos apontarem para ele. No Claude Code, o `CLAUDE.md` só precisa conter `@AGENTS.md`.

A tabela com o arquivo de cada ferramenta fica num lugar só: [Arquivo de regras de cada ferramenta](ides-e-agentes.md#arquivo-de-regras-de-cada-ferramenta).

---

## Minhas experiências

> **AAAA-MM-DD — Ferramenta — Tarefa**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Fontes

Guias oficiais (consultados em 2026-11-21):

- [Claude — Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) — oficial
- [Claude Code — Memória e CLAUDE.md](https://code.claude.com/docs/en/memory) — oficial
- [OpenAI — Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) — oficial
- [Google — Prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) — oficial
- [GitHub Copilot — Prompting and context](https://docs.github.com/en/copilot/concepts/prompting-and-context) — oficial
- [Microsoft — Write a great prompt](https://support.microsoft.com/en-us/microsoft-365-copilot/write-a-great-prompt-in-microsoft-365-copilot) — oficial
- [Perplexity — Prompt guide](https://docs.perplexity.ai/docs/agent-api/prompt-guide) — oficial
- [Mistral — Prompting capabilities](https://docs.mistral.ai/guides/prompting_capabilities) — oficial
- [xAI — Prompt engineering for Grok Code](https://docs.x.ai/docs/guides/grok-code-prompt-engineering) — oficial
- [InfoQ — AGENTS.md](https://infoq.com/news/2025/08/agents-md/) — terceiro

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-11-21 | Revisão: modelos em `modelos/`, tabela de arquivos de regras centralizada em IDEs e agentes, dicas rápidas ampliadas, fontes e campo de revisão. |
| 2026-11-21 | Tabela de arquivos de instrução atualizada (Gemini CLI removido) e link para IDEs e agentes. |
| 2026-11-21 | Criação do documento com 4 dicas gerais, dicas por IA, links de prompt engineering e arquivos de instrução. |
