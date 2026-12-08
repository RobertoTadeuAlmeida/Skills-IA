# Design e identidade visual com IA

> **Objetivo:** fazer a IA criar interfaces com a identidade do projeto, e não telas genéricas, e saber quais skills e ferramentas ajudam a gerar, conferir e revisar essas interfaces.
> **Última revisão:** 2026-12-08
> **Revisar a cada:** 3 meses

Assim como o `AGENTS.md` diz **como a IA trabalha** em um projeto ([Regras para IAs](regras-ia.md)), o `DESIGN.md` diz **como a aplicação se parece**. As skills e ferramentas deste documento servem para cumprir esse arquivo, e não para impor o gosto delas.

---

## Índice

- [Resumo rápido](#resumo-rápido)
- [Por que a IA gera interface genérica](#por-que-a-ia-gera-interface-genérica)
- [DESIGN.md: a identidade do projeto em um arquivo](#designmd-a-identidade-do-projeto-em-um-arquivo)
- [Skills que geram a interface](#skills-que-geram-a-interface)
- [Skills que revisam a interface](#skills-que-revisam-a-interface)
- [Ver o resultado no navegador](#ver-o-resultado-no-navegador)
- [Fluxo recomendado](#fluxo-recomendado)
- [Cuidados](#cuidados)
- [Minhas experiências](#minhas-experiências)
- [Fontes](#fontes)
- [Histórico](#histórico)

---

## Resumo rápido

| Etapa | O que usar | Para quê |
|---|---|---|
| Definir a identidade | `DESIGN.md` do projeto ([modelo](../modelos/DESIGN.md)), partindo de uma referência do [awesome-design-md](#awesome-design-md-referências-prontas) | Cores, tipografia, espaçamento, componentes e o que **não** fazer |
| Gerar telas | [Taste Skill](#taste-skill) ou [Image to Code](#image-to-code) | Código de interface menos genérico, ou fiel a uma imagem |
| Conferir | [Playwright CLI](ferramentas.md#playwright-cli) | O agente abre a tela, navega e tira prints |
| Revisar | [Web Design Guidelines](#web-design-guidelines-vercel) | Acessibilidade, teclado, formulários, animação, desempenho |
| Aprender | **Preferências pessoais** do `AGENTS.md` e o próprio `DESIGN.md` | Registrar o que desagradou para não repetir |

---

## Por que a IA gera interface genérica

A IA preenche o que o pedido deixa em aberto com a escolha **mais comum** ([Dica 1](dicas.md#dica-1--seja-específico)). Sem referência visual, o resultado tende ao padrão de "site feito por IA": hero centralizado, gradiente roxo e rosa, três cards de recursos alinhados, cantos muito arredondados e as mesmas fontes de sempre.

Pedir "mais bonito" ou "mais moderno" não resolve, porque também é vago. O que resolve é dar à IA:

1. **Uma identidade escrita** (o `DESIGN.md`), lida em toda tarefa de interface.
2. **Uma lista do que não fazer** visualmente ([Dica 4](dicas.md#dica-4--diga-o-que-não-fazer)).
3. **Um jeito de ver o resultado** e corrigir, em vez de entregar sem olhar.

---

## DESIGN.md: a identidade do projeto em um arquivo

**O que é:** um arquivo Markdown na raiz do projeto que descreve a identidade visual para agentes de IA: atmosfera, cores, tipografia, espaçamento, componentes e regras. O formato foi proposto pelo Google Stitch e tem especificação aberta do Google Labs ([google-labs-code/design.md](https://github.com/google-labs-code/design.md)).

**Como trabalhar com ele:**

1. Copie o [modelo de DESIGN.md](../modelos/DESIGN.md) para a raiz do projeto.
2. Preencha com a identidade **do projeto**: marca, público, tom. Se já existe um design system (Figma, biblioteca de componentes), descreva-o aqui em vez de inventar outro.
3. No `AGENTS.md` do projeto, a seção **Identidade visual** manda a IA seguir o `DESIGN.md` ([modelo de AGENTS.md](../modelos/AGENTS.md)).
4. A cada tela que desagradar, corrija o `DESIGN.md` (regra visual) ou as **Preferências pessoais** do `AGENTS.md` (forma de trabalhar).

**Eu decido:** a identidade. A IA pode rascunhar o `DESIGN.md` a partir de referências, mas quem aprova é a pessoa.

### awesome-design-md (referências prontas)

**Link:** https://github.com/VoltAgent/awesome-design-md · catálogo navegável: https://getdesign.md

- **Em que é bom:** coleção open source (MIT) de arquivos `DESIGN.md` inspirados em marcas conhecidas (Stripe, Linear, Vercel, Notion e dezenas de outras). Ótimo para **começar** sem a página em branco.
- **Como trabalhar com ele:** escolha uma ou duas referências próximas do tom do projeto, baixe o arquivo e peça à IA:

```
Use este DESIGN.md como ponto de partida e adapte para <projeto>:
público <quem>, tom <ex.: sóbrio e confiável>, cor da marca <cor>.
Mantenha a estrutura, troque o que é da marca original e liste
o que você mudou. Não aplique ainda: eu vou revisar.
```

- **Cuidados:** copiar o arquivo sem adaptar troca o genérico da IA pelo genérico de outra empresa, e pode deixar o produto parecido demais com uma marca registrada. Use como **ponto de partida**, nunca como identidade final.

---

## Skills que geram a interface

Skills são pacotes de instruções que o agente carrega quando a tarefa pede ([como instalar e cuidados](ferramentas.md#skills-e-clis-para-agentes)). As duas abaixo atuam **na hora de escrever o código** da interface.

### Taste Skill

**Link:** https://github.com/Leonxlnx/taste-skill · site: https://tasteskill.dev

- **Em que é bom:** regras de layout, tipografia, cor, espaçamento e movimento para fugir do visual padrão de IA. A versão 2 lê o pedido, infere a linguagem visual e ajusta três "dials": variação, movimento e densidade.
- **Instalar:**

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

Ou como plugin no Claude Code: `/plugin marketplace add Leonxlnx/taste-skill` e depois `/plugin install taste-skill@taste-skill`.

- **Como trabalhar com ele:** é automático; o agente carrega a skill quando a tarefa envolve interface. Funciona melhor **junto** com o `DESIGN.md`: a skill dá o padrão de qualidade, o `DESIGN.md` dá a identidade.
- **Cuidados:** é opinativa. Em projeto com design system definido, deixe claro no `AGENTS.md` que o `DESIGN.md` **prevalece** sobre a skill. Teste primeiro num projeto isolado.

### Image to Code

- **Em que é bom:** transforma uma imagem (print, mockup, protótipo, referência gerada por IA) em código de interface, com uma etapa de **análise** da imagem antes de codar: layout, hierarquia, espaçamento, cores e estados.
- **Onde encontrar:** a mais citada fazia parte do repositório da [Taste Skill](#taste-skill) (`image-to-code`). ⚠️ **não verificado:** o repositório foi reorganizado e a skill pode ter mudado de lugar; confira no GitHub antes de instalar. Há alternativas da comunidade com a mesma ideia, como `screenshot-to-code` (OneWave-AI).
- **Como trabalhar com ele:** anexe a imagem e peça para implementar **no projeto**, seguindo o `DESIGN.md` e os componentes que já existem:

```
Implemente esta tela no projeto. Antes de codar, descreva o que vê
(layout, componentes, estados). Use os componentes existentes e o
DESIGN.md; onde a imagem divergir do DESIGN.md, pergunte.
```

- **Cuidados:** o Claude já lê imagens sem skill; o ganho está no **método**. Cores e medidas tiradas de imagem são aproximadas. É o caminho natural para usar um [protótipo como especificação visual](prototipos-e-mvps.md#3-meio-termo-o-protótipo-como-especificação).

---

## Skills que revisam a interface

### Web Design Guidelines (Vercel)

**Link:** https://github.com/vercel-labs/agent-skills · diretrizes: https://vercel.com/design/guidelines

- **Em que é bom:** revisa o código de interface contra as Web Interface Guidelines da Vercel: acessibilidade, teclado, formulários, animação, desempenho e textos. Aponta os problemas no formato `arquivo:linha`, com a correção sugerida.
- **Instalar:**

```bash
npx skills add vercel-labs/agent-skills --skill "web-design-guidelines" -g -a claude-code -y
```

- **Como trabalhar com ele:** `/web-design-guidelines src/components/` ou "revise a interface desta tarefa". Use como **primeira passada** antes da [revisão do PR](fluxo-desenvolvimento.md#etapa-7--revisão).
- **Cuidados:** não muda o estilo (por isso combina com qualquer `DESIGN.md`), mas é opinativa sobre detalhes. Decida quais apontamentos valem para o projeto e registre as exceções no `AGENTS.md`.

---

## Ver o resultado no navegador

Sem ver a tela, o agente entrega a interface "no escuro". Com o [Playwright CLI](ferramentas.md#playwright-cli) ele abre a aplicação, navega, tira prints, compara com o `DESIGN.md` e corrige antes de dizer que está pronto.

```
Abra http://localhost:<porta> com o playwright-cli, percorra o fluxo
<fluxo> e tire prints em largura de desktop e de celular. Compare com o
DESIGN.md e liste as diferenças antes de corrigir.
```

---

## Fluxo recomendado

Encaixa nas etapas do [Fluxo de desenvolvimento](fluxo-desenvolvimento.md):

| Etapa do fluxo | O que fazer | A IA faz | Eu decido |
|---|---|---|---|
| 2. Especificação | Apontar a referência visual (DESIGN.md, prints, protótipo) | Sugere referências | Qual identidade seguir |
| 3. Repositório | Criar o `DESIGN.md`; instalar só as skills que vão ser usadas | Rascunha a partir das referências | Aprova o `DESIGN.md` |
| 5. Implementação | Gerar telas com Taste Skill ou Image to Code | Escreve o código | Aceita ou rejeita |
| 6. Testes | Conferir no navegador com Playwright CLI | Abre, navega, tira prints | Se está fiel |
| 7. Revisão | Auditar com Web Design Guidelines | Lista e corrige problemas | Quais correções valem |
| 8. Documentar | Ajustar `DESIGN.md` e Preferências pessoais | Atualiza os arquivos | O que vira regra |

**Combinação base:** `DESIGN.md` + Taste Skill + Playwright CLI + Web Design Guidelines.

---

## Cuidados

- **Leia o `SKILL.md` antes de instalar** skills de terceiros. São instruções que o agente segue com as suas permissões. As da Microsoft (Playwright) e da Vercel são oficiais; as outras são da comunidade.
- **Não instale tudo de uma vez.** Skills de design diferentes podem dar instruções conflitantes. Comece pelas que não mexem no estilo (Playwright CLI e Web Design Guidelines) e acrescente as de geração aos poucos.
- **O `DESIGN.md` prevalece** sobre qualquer skill. Deixe isso escrito no `AGENTS.md` do projeto.
- **Prefira instalar por projeto** (pasta `.claude/skills` do projeto) quando a skill só faz sentido ali, para não afetar os outros projetos.

---

## Minhas experiências

> **AAAA-MM-DD — Ferramenta — Tarefa**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Fontes

Consultadas em 2026-12-08.

- [Google Labs — Especificação do DESIGN.md](https://github.com/google-labs-code/design.md) — oficial
- [VoltAgent — awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — repositório do projeto
- [OSSInsight — DESIGN.md e o crescimento do awesome-design-md](https://ossinsight.io/blog/design-md-protocol-2026) — terceiro
- [Leonxlnx — Taste Skill](https://github.com/Leonxlnx/taste-skill) — repositório do projeto
- [claudekit — Taste Skill (instalação como plugin)](https://claudekit.io/en/tools/taste-skill/) — terceiro
- [open-design — Image to Code](https://open-design.ai/skills/image-to-code/) — terceiro
- [Vercel — Web Interface Guidelines como comando de agente](https://vercel.com/changelog/web-interface-guidelines-now-available-as-an-agent-command) — oficial
- [skills.sh — web-design-guidelines](https://www.skills.sh/vercel-labs/claude-skills/web-design-guidelines) — terceiro

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-12-08 | Criação do documento: DESIGN.md, awesome-design-md, Taste Skill, Image to Code, Web Design Guidelines e fluxo recomendado. |
