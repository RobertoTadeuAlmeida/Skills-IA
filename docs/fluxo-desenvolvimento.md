# Fluxo de desenvolvimento com IA

> **Objetivo:** o passo a passo para construir um projeto com IA, da ideia à entrega, ligando todos os documentos deste repositório.
> **Última revisão:** 2026-12-08
> **Revisar a cada:** 6 meses

**Princípio:** a IA faz e sugere, **as decisões são minhas**. Em cada etapa fica claro o que a IA faz e o que eu decido.

Este é o ponto de partida do repositório. Cada etapa aponta para o documento com os detalhes.

---

## Índice

- [Visão geral](#visão-geral)
- [Etapa 0 — Protótipo ou projeto escalável?](#etapa-0--protótipo-ou-projeto-escalável)
- [Etapa 1 — Pesquisa e escolha de ferramentas](#etapa-1--pesquisa-e-escolha-de-ferramentas)
- [Etapa 2 — Especificação](#etapa-2--especificação)
- [Etapa 3 — Preparar o repositório](#etapa-3--preparar-o-repositório)
- [Etapa 4 — Plano](#etapa-4--plano)
- [Etapa 5 — Implementação em etapas](#etapa-5--implementação-em-etapas)
- [Etapa 6 — Testes e verificação](#etapa-6--testes-e-verificação)
- [Etapa 7 — Revisão](#etapa-7--revisão)
- [Etapa 8 — Documentar e aprender](#etapa-8--documentar-e-aprender)
- [Checklist de início de projeto](#checklist-de-início-de-projeto)
- [Minhas experiências](#minhas-experiências)
- [Histórico](#histórico)

---

## Visão geral

```
            ┌──────────────────────────────┐
  Ideia ──▶ │ 0. Protótipo ou escalável?   │
            └──────────────┬───────────────┘
        protótipo │                 │ escalável
                  ▼                 ▼
   ferramenta sem revisão     1. Pesquisa e ferramentas
   (validar com usuários)     2. Especificação
                  │           3. Preparar o repositório (AGENTS.md)
     validado? ───┘           4. Plano
                              5. Implementação em etapas  ◀──┐
                              6. Testes e verificação        │ próxima
                              7. Revisão                     │ tarefa
                              8. Documentar e aprender ──────┘
```

| Etapa | A IA faz | Eu decido | Documento |
|---|---|---|---|
| 0. Tipo de projeto | Sugere com base no risco | Protótipo ou escalável | [Protótipos e MVPs](prototipos-e-mvps.md) |
| 1. Pesquisa | Pesquisa e compara opções | Stack e ferramentas | [Chats](chats.md) · [IDEs e agentes](ides-e-agentes.md) · [Ferramentas](ferramentas.md) |
| 2. Especificação | Rascunha, aponta lacunas e faz perguntas | O que entra, o que fica de fora | [Modelo de especificação](../modelos/especificacao.md) · [Dicas](dicas.md) |
| 3. Repositório | Gera estrutura inicial, AGENTS.md e DESIGN.md | Regras, padrões e identidade visual | [Modelo de AGENTS.md](../modelos/AGENTS.md) · [Regras](regras-ia.md) · [Design e identidade](design-e-identidade.md) |
| 4. Plano | Propõe plano e tarefas | Aprova ou ajusta | — |
| 5. Implementação | Escreve o código | Aceita ou rejeita cada mudança | [IDEs e agentes](ides-e-agentes.md) |
| 6. Testes | Escreve e roda testes; confere telas no navegador | Testa manualmente o que importa | [Ferramentas — Playwright CLI](ferramentas.md#playwright-cli) |
| 7. Revisão | Revisa o PR | Revisão final e merge | [Ferramentas — revisão de código](ferramentas.md#revisão-de-código-com-ia) |
| 8. Documentar | Atualiza docs | Registra preferências e aprendizados | [Regras — preferências](regras-ia.md#preferências-pessoais) |

---

## Etapa 0 — Protótipo ou projeto escalável?

Decida antes de começar, porque muda todo o resto.

- **Protótipo/MVP para validar:** use uma ferramenta que cria o app sem revisão de código ([Protótipos e MVPs](prototipos-e-mvps.md)) e o [modelo de prompt](../modelos/prompt-prototipo.md). Quando a ideia for validada, volte aqui na Etapa 1 usando o protótipo como referência visual.
- **Projeto escalável:** siga as etapas 1 a 8.

O critério é o **risco** (usuários reais, dados pessoais, dinheiro), não o tamanho. Veja [Quando usar e quando não usar](prototipos-e-mvps.md#quando-usar-e-quando-não-usar).

---

## Etapa 1 — Pesquisa e escolha de ferramentas

- Use um chat com busca (Perplexity, ChatGPT ou Claude com pesquisa) para entender o domínio e comparar tecnologias ([Chats](chats.md)).
- Escolha o agente de código e a IDE ([IDEs e agentes](ides-e-agentes.md)).
- Escolha as ferramentas de apoio de que o projeto precisa: automação, RAG, observabilidade ([Ferramentas](ferramentas.md)).

**Pedido útil:**

```
Quero construir <o quê> para <quem>. Compare 2 ou 3 opções de stack
para isso, com prós, contras e quando cada uma é a melhor escolha.
Cite fontes. Não escolha por mim: eu vou decidir.
```

**Eu decido:** a stack e as ferramentas. Registre a decisão e o motivo na especificação.

---

## Etapa 2 — Especificação

Escreva **o que** será construído antes de pedir código. É a [Dica 2](dicas.md#dica-2--inclua-documentação) na prática.

1. Copie o [modelo de especificação](../modelos/especificacao.md) para o projeto (ex.: `docs/especificacao.md`).
2. Peça à IA para ajudar:

```
Leia esta especificação e aponte o que está faltando, ambíguo ou
contraditório. Faça as perguntas que precisar antes de sugerir mudanças.
```

3. Responda às perguntas e feche a primeira versão.

Se o projeto tem interface, aponte a **referência visual** na especificação (prints, protótipo ou o `DESIGN.md`).

**Eu decido:** requisitos, critérios de aceite e o que fica fora do escopo.

---

## Etapa 3 — Preparar o repositório

1. Crie o repositório e faça o primeiro commit **antes** de deixar um agente trabalhar.
2. Copie o [modelo de AGENTS.md](../modelos/AGENTS.md) para a raiz e preencha stack, comandos, padrões e regras.
3. Para o Claude Code, crie um `CLAUDE.md` com `@AGENTS.md`. Para outras ferramentas, veja [Arquivo de regras de cada ferramenta](ides-e-agentes.md#arquivo-de-regras-de-cada-ferramenta).
4. Se o projeto tem interface, copie o [modelo de DESIGN.md](../modelos/DESIGN.md) e defina a identidade visual ([Design e identidade](design-e-identidade.md)).
5. Configure as **permissões** do agente para bloquear comandos destrutivos.
6. Instale só os servidores MCP e as skills necessários ([Servidores MCP](ferramentas.md#servidores-mcp) · [Skills e CLIs](ferramentas.md#skills-e-clis-para-agentes)).
7. Prepare testes, lint e, se possível, CI. Isso é o que permite ao agente verificar o próprio trabalho.

**Eu decido:** as regras e a identidade visual do projeto. Comece pelas [regras universais](regras-ia.md#regras-universais).

---

## Etapa 4 — Plano

Antes de qualquer código, peça um plano (use o **modo plano** do agente, se houver):

```
Leia AGENTS.md e docs/especificacao.md. Proponha um plano de implementação
dividido em tarefas pequenas, cada uma testável e com no máximo algumas
horas de trabalho. Não escreva código ainda.
```

- Confira se o plano respeita a especificação e as regras.
- Ajuste a ordem: primeiro o fluxo principal, depois o resto.

**Eu decido:** aprovo ou ajusto o plano.

---

## Etapa 5 — Implementação em etapas

- **Uma tarefa por vez** e uma sessão por tarefa (limpe o contexto entre tarefas).
- Seja específico em cada pedido ([Dica 1](dicas.md#dica-1--seja-específico)).
- Revise o diff de cada mudança antes de aceitar.
- **Commit ao fim de cada tarefa** que funciona; assim é fácil voltar.
- Se o agente travar num erro, volte ao último commit bom e peça de outro jeito.

```
Implemente a tarefa <n> do plano: <descrição>.
Siga AGENTS.md. Ao terminar, rode os testes e o lint e me mostre o resultado.
```

**Eu decido:** aceito ou rejeito cada mudança.

---

## Etapa 6 — Testes e verificação

- O agente escreve testes para os critérios de aceite e os roda.
- **Desconfie de "está pronto"** sem testes rodando. É uma das [regras universais](regras-ia.md#nunca-fazer).
- Teste manualmente o fluxo principal e os casos de risco: permissões, dados de outro usuário, erros.
- Em telas, peça ao agente para **abrir no navegador** com o [Playwright CLI](ferramentas.md#playwright-cli), tirar prints em desktop e celular e comparar com o `DESIGN.md`.

**Eu decido:** se está pronto, de acordo com a definição de pronto do AGENTS.md.

---

## Etapa 7 — Revisão

- Abra um PR e use uma revisão por IA (CodeRabbit, Copilot, Claude Code) como **primeira passada** ([Revisão de código](ferramentas.md#revisão-de-código-com-ia)).
- Em telas, rode também a skill [Web Design Guidelines](design-e-identidade.md#web-design-guidelines-vercel) (acessibilidade, teclado, formulários).
- Faça a **revisão final** você mesmo: lógica, segurança, legibilidade e aderência à especificação.

**Eu decido:** o merge.

---

## Etapa 8 — Documentar e aprender

- Atualize a especificação e a documentação com o que mudou.
- Se algo na forma de a IA trabalhar te desagradou, registre em **Preferências pessoais** no AGENTS.md do projeto ([como fazer](regras-ia.md#preferências-pessoais)).
- Se algo no **visual** te desagradou, corrija o `DESIGN.md` do projeto (ex.: na seção "O que NÃO fazer").
- Registre aprendizados em **Minhas experiências** no documento correspondente deste repositório.
- Volte à Etapa 5 com a próxima tarefa.

---

## Checklist de início de projeto

- [ ] Decidi se é protótipo ou projeto escalável (Etapa 0).
- [ ] Escolhi stack, agente e ferramentas, e registrei o motivo (Etapa 1).
- [ ] Especificação escrita e revisada com a IA (Etapa 2).
- [ ] Repositório com primeiro commit, `AGENTS.md`, `DESIGN.md` (se tiver interface), permissões, testes e lint (Etapa 3).
- [ ] Plano aprovado, dividido em tarefas pequenas (Etapa 4).

---

## Minhas experiências

> **AAAA-MM-DD — Projeto — Etapa**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Identidade visual no fluxo: DESIGN.md na Etapa 3, conferência no navegador na Etapa 6 e Web Design Guidelines na Etapa 7. |
| 2026-11-21 | Criação do documento com as etapas 0 a 8, papéis da IA e meus e checklist de início. |
