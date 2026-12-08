# Glossário

> **Objetivo:** explicar em poucas palavras os termos usados nos documentos deste repositório.
> **Última revisão:** 2026-12-08
> **Revisar a cada:** 12 meses

Em ordem alfabética. Quando o termo tem um documento próprio, há um link para ele.

---

| Termo | O que significa |
|---|---|
| **AI slop** | Resultado genérico e sem identidade que a IA gera por padrão (em interfaces: gradiente roxo, hero centralizado, três cards). Veja [Design e identidade](design-e-identidade.md). |
| **Agente** | IA que planeja, usa ferramentas (editar arquivos, rodar comandos, buscar na web) e itera sozinha até concluir uma tarefa. Veja [IDEs e agentes](ides-e-agentes.md). |
| **Agente na nuvem** | Agente que trabalha num ambiente remoto e entrega o resultado, geralmente como pull request. |
| **AGENTS.md** | Arquivo padrão aberto com instruções para agentes de código, lido por várias ferramentas. Veja o [modelo](../modelos/AGENTS.md). |
| **Alucinação** | Quando a IA afirma com confiança algo falso ou inventado (uma função, um fato, uma fonte). |
| **API** | Forma de um programa usar um modelo de IA por código, pagando por uso. |
| **Artifact / Canvas** | Área do chat (Claude / ChatGPT) onde a IA cria documentos, páginas ou pequenos apps visualizáveis. |
| **Banco vetorial** | Banco que guarda embeddings e busca por significado. Veja [Ferramentas](ferramentas.md#bancos-vetoriais-e-rag). |
| **CLAUDE.md** | Arquivo de instruções lido automaticamente pelo Claude Code. Pode importar o AGENTS.md com `@AGENTS.md`. |
| **CLI** | Command-Line Interface: ferramenta usada por comandos no terminal. Agentes com terminal usam CLIs como o [Playwright CLI](ferramentas.md#playwright-cli). |
| **Contexto / janela de contexto** | Tudo o que o modelo "vê" numa conversa (mensagens, arquivos, instruções). Tem tamanho máximo, medido em tokens. |
| **DESIGN.md** | Arquivo Markdown com a identidade visual do projeto (cores, tipografia, componentes, o que não fazer), lido pela IA. Veja o [modelo](../modelos/DESIGN.md) e [Design e identidade](design-e-identidade.md). |
| **Embedding** | Representação de um texto como lista de números, de forma que textos parecidos fiquem próximos. |
| **Eval (avaliação)** | Conjunto de casos de teste para medir se as respostas de um LLM estão boas. |
| **Few-shot / zero-shot** | Prompt com alguns exemplos do resultado esperado (few-shot) ou sem exemplos (zero-shot). |
| **Fine-tuning** | Treinar mais um modelo com seus dados para especializá-lo. Raramente é o primeiro passo; prompt e RAG costumam resolver. |
| **Gateway de LLM** | Camada que dá uma API única para vários modelos e provedores. Veja [Ferramentas](ferramentas.md#gateways-de-llm). |
| **Hook** | Ação automática que a ferramenta executa em certos momentos (ex.: rodar o lint depois de cada edição do agente). |
| **LLM** | Large Language Model: o modelo de linguagem por trás dos chats e agentes (Claude, GPT, Gemini etc.). |
| **MCP** | Model Context Protocol: padrão para conectar agentes a ferramentas e dados externos. Veja [Servidores MCP](ferramentas.md#servidores-mcp). |
| **Modelo de raciocínio** | Modelo que "pensa" passo a passo antes de responder; melhor em lógica, matemática e código, porém mais lento. |
| **Modo plano** | Modo do agente em que ele só propõe um plano, sem alterar nada, até você aprovar. |
| **MVP** | Minimum Viable Product: a menor versão de um produto que permite validar a ideia. Veja [Protótipos e MVPs](prototipos-e-mvps.md). |
| **Observabilidade** | Registrar e visualizar as chamadas ao LLM (entrada, saída, custo, tempo) para depurar e melhorar. |
| **Playwright** | Ferramenta da Microsoft para controlar o navegador por código; usada em testes e por agentes para ver a aplicação. Veja [Playwright CLI](ferramentas.md#playwright-cli). |
| **Pesos abertos (open weights)** | Modelo cujos arquivos são publicados e podem rodar no seu próprio computador ou servidor. |
| **Prompt** | O pedido ou instrução que você envia para a IA. Veja [Dicas](dicas.md). |
| **Prompt de sistema** | Instruções fixas que definem o comportamento da IA em toda a conversa (ex.: instruções do Project, GPT ou Gem). |
| **Prompt engineering** | Técnicas para escrever prompts que dão resultados melhores e mais consistentes. Veja a [Dica 3](dicas.md#dica-3--siga-o-guia-de-prompt-engineering-de-cada-ia). |
| **RAG** | Retrieval-Augmented Generation: buscar trechos relevantes dos seus documentos e enviá-los ao LLM junto com a pergunta. |
| **RLS** | Row Level Security: regras do banco (ex.: Supabase/Postgres) que definem quais linhas cada usuário pode ver ou alterar. |
| **Self-hosted** | Ferramenta que você instala e roda no seu próprio servidor, em vez de usar a versão na nuvem do fornecedor. |
| **Skill** | Pacote de instruções e arquivos que um agente carrega quando a tarefa pede (ex.: skills do Claude Code). Veja [Skills e CLIs](ferramentas.md#skills-e-clis-para-agentes). |
| **Subagente** | Agente secundário criado por um agente principal para executar uma parte da tarefa com contexto próprio. |
| **Token** | Unidade de texto que o modelo processa (cerca de 3/4 de uma palavra em inglês). Limites e preços são medidos em tokens. |

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Novos termos: AI slop, CLI, DESIGN.md e Playwright. |
| 2026-11-21 | Criação do glossário. |
