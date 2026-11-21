# Chats de IA

> **Objetivo:** saber rapidamente qual chat de IA usar para cada tipo de tarefa e como tirar o melhor dele.
> **Última revisão:** 2026-11-21

Os modelos e recursos mudam rápido. Este documento foca no **perfil** de cada chat (em que ele se destaca e como trabalhar com ele), não em versões específicas de modelos. Ao revisar, atualize a data acima e registre o que mudou no [histórico](#histórico).

---

## Índice

- [Qual chat usar para quê](#qual-chat-usar-para-quê)
- [ChatGPT (OpenAI)](#chatgpt-openai)
- [Claude (Anthropic)](#claude-anthropic)
- [Gemini (Google)](#gemini-google)
- [Microsoft Copilot](#microsoft-copilot)
- [Perplexity](#perplexity)
- [DeepSeek](#deepseek)
- [Grok (xAI)](#grok-xai)
- [Le Chat (Mistral)](#le-chat-mistral)
- [Boas práticas para qualquer chat](#boas-práticas-para-qualquer-chat)
- [Minhas experiências](#minhas-experiências)
- [Histórico](#histórico)

---

## Qual chat usar para quê

| Tarefa | Primeira opção | Alternativas |
|---|---|---|
| Programar, revisar e refatorar código | Claude | ChatGPT, Gemini |
| Textos longos, documentação, escrita técnica | Claude | ChatGPT |
| Uso geral do dia a dia, multimodal (voz, imagem) | ChatGPT | Gemini |
| Pesquisa na web com fontes citadas | Perplexity | ChatGPT / Gemini (modo pesquisa) |
| Analisar documentos ou vídeos muito grandes | Gemini | Claude |
| Integração com Google Workspace (Gmail, Docs, Drive) | Gemini | — |
| Integração com Microsoft 365 (Word, Excel, Teams) | Copilot | — |
| Gerar imagens | ChatGPT | Gemini, Copilot |
| Raciocínio matemático / lógico com custo baixo | DeepSeek | ChatGPT, Claude |
| Assuntos em tempo real / redes sociais | Grok | Perplexity |
| Opção europeia, foco em privacidade, modelos abertos | Le Chat | DeepSeek (pesos abertos) |

---

## ChatGPT (OpenAI)

**Link:** https://chatgpt.com

**Em que é bom**
- Generalista forte: conversa, explicações, brainstorm, resumos.
- Multimodal completo: voz em tempo real, análise de imagens, geração de imagens.
- Execução de código Python para analisar planilhas e gerar gráficos.
- Ecossistema grande: GPTs personalizados, plugins/conectores, modo de pesquisa profunda.

**Como trabalhar com ele**
- Use **Projects** para agrupar conversas e arquivos de um mesmo assunto.
- Configure **instruções personalizadas** (quem você é, como quer as respostas) para não repetir contexto.
- Para dados: suba o CSV/Excel e peça a análise — ele roda código e mostra o resultado.
- Crie um **GPT personalizado** para tarefas repetitivas (ex.: revisor de commits, tradutor técnico).
- Ative a **memória** se quiser que ele lembre preferências entre conversas; revise-a de tempos em tempos.

**Cuidados**
- Pode responder com confiança coisas erradas — peça fontes quando o fato importa.
- Respostas tendem a ser genéricas sem contexto; seja específico no pedido.

---

## Claude (Anthropic)

**Link:** https://claude.ai

**Em que é bom**
- Programação: entender bases de código, refatorar, explicar e escrever código limpo.
- Escrita longa e estruturada: documentação, artigos, especificações.
- Seguir instruções detalhadas e manter o tom pedido.
- Janela de contexto grande: lê documentos e códigos extensos de uma vez.

**Como trabalhar com ele**
- Use **Projects** com arquivos de conhecimento e instruções do projeto (ex.: padrões de código, glossário).
- **Artifacts** geram páginas, diagramas, documentos e pequenos apps visualizáveis direto no chat.
- Para desenvolvimento, use o **Claude Code** (CLI, VS Code, JetBrains, desktop) — ele trabalha direto no repositório, roda comandos e edita arquivos.
- Mantenha um arquivo `CLAUDE.md` no repositório com regras do projeto; o Claude Code o lê automaticamente.
- Dê contexto em blocos claros (ex.: tags `<contexto>`, `<tarefa>`) para pedidos complexos.

**Cuidados**
- Limites de uso nos planos podem ser atingidos em sessões longas; divida tarefas grandes.
- Confirme informações recentes ativando a busca na web quando necessário.

---

## Gemini (Google)

**Link:** https://gemini.google.com

**Em que é bom**
- Janela de contexto muito grande: livros, repositórios, vídeos longos.
- Multimodal nativo: entende áudio, vídeo e imagens muito bem.
- Integração com o ecossistema Google: Gmail, Drive, Docs, YouTube, Maps.
- Pesquisa profunda (Deep Research) com relatórios extensos.

**Como trabalhar com ele**
- Use **Gems** para criar assistentes personalizados com instruções fixas.
- Conecte as **extensões/apps do Google** para buscar e-mails, arquivos do Drive etc.
- Para estudo: suba PDFs ou links do YouTube e peça resumos, perguntas e explicações.
- Para desenvolvimento, experimente o **Google AI Studio** para testar prompts e a API.
- **NotebookLM** (produto irmão) é ótimo para estudar a partir das suas próprias fontes.

**Cuidados**
- Qualidade varia entre o app e o AI Studio; teste no AI Studio quando o resultado importar.

---

## Microsoft Copilot

**Link:** https://copilot.microsoft.com

**Em que é bom**
- Integração com Microsoft 365: Word, Excel, PowerPoint, Outlook, Teams (no plano corporativo).
- Busca na web com Bing e fontes citadas.
- Geração de imagens gratuita.

**Como trabalhar com ele**
- Em ambiente corporativo, use dentro do Office para resumir reuniões, e-mails e documentos.
- No Excel, peça fórmulas, análises e gráficos em linguagem natural.
- Não confundir com o **GitHub Copilot** (focado em código dentro da IDE).

**Cuidados**
- Os recursos dependem muito do plano (pessoal x empresarial).

---

## Perplexity

**Link:** https://www.perplexity.ai

**Em que é bom**
- Motor de busca conversacional: respostas com **fontes citadas** em cada afirmação.
- Pesquisa atualizada sobre notícias, documentação, comparações de produtos.
- Permite escolher entre diferentes modelos (no plano pago).

**Como trabalhar com ele**
- Use para **descobrir e verificar** informações; depois leve o material para outro chat produzir o texto/código.
- Use **Spaces** para organizar pesquisas por tema.
- Filtre o foco da busca (acadêmico, social, etc.) quando quiser fontes específicas.
- Sempre abra as fontes principais para confirmar.

**Cuidados**
- Não é a melhor opção para tarefas longas de criação (código grande, documentos extensos).

---

## DeepSeek

**Link:** https://chat.deepseek.com

**Em que é bom**
- Raciocínio (matemática, lógica, código) com ótimo custo-benefício.
- Modelos com **pesos abertos**: dá para rodar localmente ou em provedores próprios.
- API barata para experimentos.

**Como trabalhar com ele**
- Ative o modo de raciocínio para problemas que exigem passo a passo.
- Para privacidade, rode os modelos abertos localmente (ex.: via Ollama ou LM Studio).

**Cuidados**
- Avalie a política de dados antes de enviar informações sensíveis ao serviço hospedado.
- Pode ter restrições/censura em certos temas.

---

## Grok (xAI)

**Link:** https://grok.com

**Em que é bom**
- Acesso a informações em tempo real do X (Twitter).
- Tom mais informal e menos restritivo.

**Como trabalhar com ele**
- Use para entender tendências e discussões recentes nas redes.
- Peça os posts/fontes usados na resposta.

**Cuidados**
- Conteúdo de redes sociais tem muito ruído; confirme em fontes confiáveis.

---

## Le Chat (Mistral)

**Link:** https://chat.mistral.ai

**Em que é bom**
- Respostas rápidas, opção europeia com foco em privacidade (GDPR).
- Mistral publica modelos abertos, bons para uso local e em empresas.

**Como trabalhar com ele**
- Boa alternativa para tarefas gerais quando privacidade/soberania de dados importa.
- Use a API ou modelos abertos para integrar em projetos próprios.

---

## Boas práticas para qualquer chat

> Versão detalhada, com exemplos e links de prompt engineering: [Dicas para trabalhar com IA](dicas.md).

1. **Dê contexto:** quem você é, objetivo, público, restrições e formato esperado.
2. **Mostre exemplos** do resultado que você quer (few-shot).
3. **Divida tarefas grandes** em etapas; valide cada uma antes de seguir.
4. **Peça para perguntar:** "Antes de responder, faça as perguntas que precisar."
5. **Itere:** refine a resposta ("mais curto", "mais técnico", "em tabela") em vez de recomeçar.
6. **Verifique fatos e código:** IA erra com confiança — teste o código e confira fontes.
7. **Nunca envie dados sensíveis** (senhas, chaves de API, dados de clientes) sem saber a política de privacidade.
8. **Use o recurso de projetos/instruções fixas** do chat para não repetir contexto.
9. **Compare chats** em tarefas importantes: a mesma pergunta em dois modelos revela erros.

---

## Minhas experiências

> Registre aqui testes, comparações e aprendizados práticos. Formato sugerido:
>
> **AAAA-MM-DD — Chat — Tarefa**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-11-21 | Link para o documento de Dicas na seção de boas práticas. |
| 2026-11-21 | Criação do documento com 8 chats, tabela de uso e boas práticas. |
