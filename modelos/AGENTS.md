# AGENTS.md — <nome do projeto>

<!--
Modelo de AGENTS.md para qualquer projeto.
Copie para a raiz do projeto e preencha os campos <entre sinais>.
Apague as seções que não se aplicam e estes comentários.
Para o Claude Code, crie também um CLAUDE.md contendo apenas: @AGENTS.md
Se o projeto tem interface, crie também o DESIGN.md a partir de modelos/DESIGN.md.
Origem: repositório Skills-IA — docs/regras-ia.md e docs/fluxo-desenvolvimento.md
-->

## Sobre o projeto

<O que é, para quem e qual problema resolve, em 2 ou 3 frases.>

Especificação: <caminho, ex.: docs/especificacao.md>

## Stack

- Linguagem: <ex.: TypeScript>
- Framework: <ex.: React + Vite>
- Banco: <ex.: PostgreSQL>
- Testes: <ex.: Vitest>
- Outros: <ex.: Tailwind, Docker>

## Comandos

```bash
<instalar dependências>   # ex.: npm install
<rodar em desenvolvimento> # ex.: npm run dev
<rodar os testes>          # ex.: npm test
<rodar o lint>             # ex.: npm run lint
```

## Estrutura

```
<pasta>/   # <o que fica aqui>
<pasta>/   # <o que fica aqui>
```

## Padrões do projeto

- <padrão de nomes, ex.: componentes em PascalCase, um por arquivo>
- <padrão de pastas ou arquitetura>
- <siga o exemplo de: caminho/para/arquivo-de-referência>

## Identidade visual

<!-- Apague esta seção se o projeto não tiver interface. -->

- Siga o [DESIGN.md](DESIGN.md) em toda tarefa de interface. Ele prevalece sobre qualquer skill de design.
- Não crie cores, fontes ou componentes fora do DESIGN.md sem perguntar.
- Use os componentes que já existem antes de criar novos.

## Regras para IAs

### Nunca fazer

- Não apagar, resetar ou recriar o banco de dados.
- Não apagar, desativar ou enfraquecer testes para fazer a build passar.
- Não expor segredos (senhas, tokens, chaves) no código, em logs ou em commits. Não fazer commit de `.env`.
- Não reescrever o histórico do git (`push --force`, `reset --hard` em branch compartilhada).
- Não ignorar hooks e verificações (`--no-verify`, desativar lint ou CI).
- Não instalar, remover ou atualizar dependências sem avisar.
- Não fazer refatorações grandes que não foram pedidas.
- Não inventar APIs, funções ou resultados. Se não souber, diga.

### Sempre perguntar antes

- Ações irreversíveis ou destrutivas.
- Commit, push, abrir PR ou publicar.
- Escolher entre abordagens com impactos diferentes (arquitetura, biblioteca nova).
- Quando o pedido estiver ambíguo.

### Sempre fazer

- Ler o código e a documentação existentes antes de alterar.
- Seguir os padrões do projeto.
- Propor um plano antes de tarefas grandes e esperar aprovação.
- Rodar testes e lint depois de mudar código.
- Fazer mudanças pequenas e focadas.
- Relatar o que foi feito e as falhas com honestidade.
- Seguir o DESIGN.md em tarefas de interface, quando ele existir.

### Regras específicas do projeto

- <ex.: não alterar a pasta migrations/ sem pedir>
- <ex.: toda rota nova precisa de teste de integração>

## Definição de pronto

Uma tarefa só está pronta quando:

- [ ] O código atende aos critérios de aceite da especificação.
- [ ] Testes e lint passam.
- [ ] A documentação afetada foi atualizada.
- [ ] Telas novas ou alteradas foram conferidas no navegador e revisadas (ex.: Playwright CLI e Web Design Guidelines).

## Preferências pessoais

<!-- Construídas durante o projeto: quando algo desagradar, registre aqui. -->

- <o que fazer ou não fazer> — <motivo, se ajudar>
