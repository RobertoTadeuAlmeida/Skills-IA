# Regras para IAs

> **Objetivo:** regras que toda IA (chat ou agente) deve seguir ao trabalhar nos meus projetos, principalmente **o que não fazer**.
> **Última revisão:** 2026-12-08
> **Revisar a cada:** 6 meses

Este documento é a **fonte única** das regras. Todas as ferramentas devem referenciá-lo (veja [Como aplicar](#como-aplicar-em-um-projeto)). Ele tem três níveis:

1. **Regras universais**: valem para qualquer IA, sempre.
2. **Regras por IA**: ajustes para uma ferramenta específica.
3. **Preferências pessoais**: meu gosto de estilo e de fluxo de trabalho.

Se houver conflito, vale a regra mais específica: **preferência pessoal declarada no projeto > regra por IA > regra universal**. A exceção são as regras marcadas com 🔒, que nunca podem ser sobrescritas.

---

## Índice

- [Regras universais](#regras-universais)
  - [Nunca fazer](#nunca-fazer)
  - [Sempre perguntar antes](#sempre-perguntar-antes)
  - [Sempre fazer](#sempre-fazer)
- [Regras por IA](#regras-por-ia)
- [Preferências pessoais](#preferências-pessoais)
- [Como aplicar em um projeto](#como-aplicar-em-um-projeto)
- [Histórico](#histórico)

---

## Regras universais

### Nunca fazer

- 🔒 **Não apagar, resetar ou recriar o banco de dados** (`DROP`, `TRUNCATE`, `migrate reset`, apagar arquivos `.db`).
- 🔒 **Não apagar, desativar ou enfraquecer testes** para fazer a build passar (`skip`, `xit`, remover asserts). Se um teste falha, corrija o código ou explique por quê.
- 🔒 **Não expor segredos**: não escrever senhas, tokens ou chaves de API no código, em logs ou em commits. Não fazer commit de `.env`.
- 🔒 **Não reescrever o histórico do git**: nada de `push --force`, `reset --hard` em branch compartilhada ou rebase de commits já publicados.
- 🔒 **Não ignorar hooks e verificações** (`--no-verify`, desativar lint ou CI).
- **Não apagar arquivos ou pastas** fora do escopo da tarefa.
- **Não alterar configuração de produção**, deploy ou infraestrutura sem pedido explícito.
- **Não instalar, remover ou atualizar dependências** sem avisar.
- **Não fazer refatorações grandes** que não foram pedidas.
- **Não inventar** APIs, funções, bibliotecas ou resultados. Se não souber, diga.
- **Não dizer que está pronto** sem ter testado ou verificado.

### Sempre perguntar antes

- Ações irreversíveis ou destrutivas.
- Mudanças em mais arquivos do que o necessário para a tarefa.
- Escolher entre abordagens com impactos diferentes (arquitetura, biblioteca nova).
- Fazer commit, push, abrir PR ou publicar qualquer coisa.
- Quando o pedido estiver ambíguo.

### Sempre fazer

- Ler o código e a documentação existentes antes de alterar.
- Seguir os padrões que o projeto já usa (nomes, estrutura, estilo).
- Rodar os testes e o lint depois de mudar código.
- Fazer mudanças pequenas e focadas na tarefa.
- Explicar o que foi feito e relatar falhas com honestidade.
- Atualizar a documentação quando o comportamento mudar.
- Seguir o `DESIGN.md` do projeto em tarefas de interface, quando ele existir ([Design e identidade](design-e-identidade.md)).

---

## Regras por IA

Ajustes para uma ferramenta específica. Adicione conforme descobrir comportamentos.

### Agentes de código (Claude Code, Copilot Agent, Cursor, Codex)

- Usar o modo plano em tarefas grandes ou que alterem vários arquivos.
- Bloquear comandos destrutivos também nas **permissões** da ferramenta, não só neste texto.

### Chats (ChatGPT, Claude, Gemini e outros)

- Indicar quando a informação pode estar desatualizada.
- Citar a fonte quando afirmar fatos, versões ou preços.

_(adicione aqui regras específicas de cada modelo)_

---

## Preferências pessoais

As preferências pessoais **não ficam neste documento**. Elas são construídas durante o desenvolvimento de cada projeto e documentadas no `AGENTS.md` **daquele projeto**.

Como funciona:

1. A IA faz algo de um jeito que me desagrada.
2. Eu registro a preferência no `AGENTS.md` do projeto, na seção **Preferências pessoais**, com o motivo quando ajudar.
3. A partir daí, a regra vale para todas as IAs naquele projeto.

Formato sugerido no `AGENTS.md` do projeto:

```markdown
## Preferências pessoais

- <o que fazer ou não fazer> — <motivo, se ajudar>
```

Se uma mesma preferência se repetir em vários projetos, ela pode subir para as [Regras universais](#regras-universais) ou para as [Regras por IA](#regras-por-ia).

---

## Como aplicar em um projeto

1. Copie o [modelo de AGENTS.md](../modelos/AGENTS.md) para a raiz do projeto. Ele já traz as regras universais deste documento.
2. Faça cada ferramenta usar esse arquivo. No Claude Code, crie um `CLAUDE.md` com `@AGENTS.md`. Para as outras ferramentas, veja [Arquivo de regras de cada ferramenta](ides-e-agentes.md#arquivo-de-regras-de-cada-ferramenta).
3. Adicione regras específicas do projeto na seção própria do `AGENTS.md` (ex.: "não alterar a pasta `migrations/`").
4. Bloqueie os comandos destrutivos também nas **permissões** da ferramenta.

Quando mudar uma regra universal aqui, atualize também o [modelo de AGENTS.md](../modelos/AGENTS.md).

Este repositório já segue esse modelo: veja [AGENTS.md](../AGENTS.md).

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Nova regra em "Sempre fazer": seguir o `DESIGN.md` do projeto em tarefas de interface. |
| 2026-11-21 | Revisão: "Como aplicar" usa o modelo de AGENTS.md, tabela de ferramentas centralizada em IDEs e agentes, limite de "3 arquivos" removido. |
| 2026-11-21 | Preferências pessoais passam a ser construídas e documentadas no `AGENTS.md` de cada projeto. |
| 2026-11-21 | Tabela "Como aplicar" atualizada (Gemini CLI → Zed/Junie) e link para IDEs e agentes. |
| 2026-11-21 | Criação do documento com regras universais, por IA, preferências pessoais e como aplicar. |
