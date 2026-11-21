# IAs para protótipos e MVPs

> **Objetivo:** saber quando e como usar IAs que criam aplicações do zero, sem precisar olhar o código, para entregar protótipos e MVPs funcionais.
> **Última revisão:** 2026-11-21
> **Revisar a cada:** 3 meses

---

## Índice

- [Meu ponto de vista](#meu-ponto-de-vista)
- [Quando usar e quando não usar](#quando-usar-e-quando-não-usar)
- [Qual usar para quê](#qual-usar-para-quê)
- [Ferramentas](#ferramentas)
- [Como pedir um protótipo](#como-pedir-um-protótipo)
- [Checklist antes de publicar](#checklist-antes-de-publicar)
- [Do protótipo ao projeto real](#do-protótipo-ao-projeto-real)
- [Minhas experiências](#minhas-experiências)
- [Fontes](#fontes)
- [Histórico](#histórico)

---

## Meu ponto de vista

Estas ferramentas são ótimas para **entregar MVPs e protótipos funcionais** e validar uma ideia no mercado ou com gestores, rápido e com pouco esforço.

Para **projetos escaláveis**, prefiro usar IA seguindo as boas práticas de desenvolvimento: **a IA faz e sugere, mas as decisões são minhas.** Para isso uso as ferramentas de [IDEs e agentes de código](ides-e-agentes.md), com [regras](regras-ia.md) e revisão.

Em **aplicações pequenas e de baixo risco**, ferramentas que não pedem revisão são aceitáveis.

---

## Quando usar e quando não usar

### 1. O critério é o risco, não o tamanho

Uma aplicação pequena pode ser perigosa se guarda dados reais. Essas ferramentas costumam errar justamente em segurança: chaves de API expostas no frontend, banco sem regras de acesso e autenticação fraca.

Casos reais:
- Em 2025, uma falha nas regras de acesso ao banco (Row Level Security do Supabase) de apps criados no Lovable expôs dados de mais de 170 aplicações ([CVE-2025-48757](https://www.sentinelone.com/vulnerability-database/cve-2025-48757/)).
- Em 2026, um app hospedado no Lovable expôs dados de 18 mil usuários por falhas básicas ([The Register](https://www.theregister.com/2026/02/27/lovable_app_vulnerabilities)).

| Pode usar sem revisar o código | Precisa de revisão |
|---|---|
| Protótipo interno ou demo para gestores | Usuários reais de fora da empresa |
| Ferramenta pessoal | Dados pessoais (nome, e-mail, documentos) |
| Dados fictícios | Pagamentos ou dinheiro envolvido |
| Validação de fluxo e interface | App público na internet com login |

### 2. Protótipo não é produto

O maior risco é o protótipo aprovado virar produção ("já está pronto, é só colocar no ar").

- **Combine antes** com quem vai ver que o protótipo é **descartável** e serve para validar a ideia, não para ir ao ar.
- **Prefira ferramentas que exportam o código** para o GitHub, para não ficar preso à plataforma.
- Se a ideia for validada, **leve o código para o seu fluxo normal** (agente de código, regras, testes) ou **reescreva do jeito certo**.

### 3. Meio-termo: o protótipo como especificação

Use a ferramenta sem revisão para o que ela faz melhor, **interface e fluxo de telas**, e depois assuma o controle:

1. Gere o protótipo e valide com usuários ou gestores.
2. Registre o que foi aprovado: telas, fluxos e regras de negócio.
3. Use o protótipo como **especificação visual** do projeto real ([Dica 2](dicas.md#dica-2--inclua-documentação)).
4. Construa o projeto real com a sua arquitetura e com você tomando as decisões.

---

## Qual usar para quê

| Situação | Primeira opção | Alternativas |
|---|---|---|
| MVP web completo (telas, login, banco) sem programar | Lovable | Bolt, Base44 |
| Protótipo rápido para demonstrar uma ideia | Bolt | Lovable, Google AI Studio |
| Interfaces React/Next.js de qualidade para reaproveitar | v0 | Lovable |
| Quero ver e editar o código quando precisar | Replit | Bolt |
| App de negócio interno com backend pronto | Base44 | Lovable |
| App mobile nativo (iOS/Android) | Rork | FlutterFlow |
| Protótipo a partir de um design | Figma Make | v0 |
| Gratuito e no ecossistema Google | Google AI Studio | Firebase Studio |
| Testar uma ideia simples em minutos, sem publicar | Claude (Artifacts) / ChatGPT (Canvas) | — |

---

## Ferramentas

Os preços e planos mudam com frequência; confira na página oficial. **Exportar código** indica se dá para levar o código para fora da plataforma.

### Lovable

**Link:** https://lovable.dev

- **Em que é bom:** aplicações web completas a partir de texto, com banco e login (normalmente Supabase). Muito usado por fundadores e gestores para validar MVPs.
- **Exportar código:** sim, sincroniza com o GitHub.
- **Cuidados:** **revise as regras de acesso (RLS) no Supabase** antes de usar dados reais; já houve vazamentos por causa disso.

### Bolt.new

**Link:** https://bolt.new

- **Em que é bom:** protótipos full-stack muito rápidos, rodando no próprio navegador. Bom para JavaScript/TypeScript.
- **Exportar código:** sim (download ou GitHub).
- **Cuidados:** projetos grandes ficam instáveis; use para protótipos.

### v0 (Vercel)

**Link:** https://v0.app

- **Em que é bom:** interfaces e componentes React/Next.js de alta qualidade, com deploy fácil na Vercel.
- **Exportar código:** sim; o código é limpo e reaproveitável.
- **Cuidados:** mais forte em frontend do que em app completo com backend.

### Replit

**Link:** https://replit.com

- **Em que é bom:** agente que cria a aplicação dentro de uma IDE no navegador, com terminal, banco, hospedagem e acesso total ao código. Também faz apps mobile com Expo.
- **Exportar código:** sim, o código fica totalmente acessível.
- **Cuidados:** o consumo do agente pode encarecer o uso.

### Base44

**Link:** https://base44.com

- **Em que é bom:** apps de negócio (painéis, CRMs, ferramentas internas) com backend, banco e login já embutidos. Pertence à Wix.
- **Exportar código:** limitado ⚠️ não verificado; confira antes de depender da plataforma.
- **Cuidados:** no plano gratuito, os apps podem ficar acessíveis para quem tiver o link.

### Rork

**Link:** https://rork.com

- **Em que é bom:** apps **mobile nativos** (React Native ou Swift) a partir de texto.
- **Exportar código:** sim.
- **Cuidados:** publicar nas lojas (App Store, Google Play) ainda exige conta de desenvolvedor e revisão das lojas.

### FlutterFlow

**Link:** https://flutterflow.io

- **Em que é bom:** apps mobile e web com Flutter, montados visualmente com ajuda de IA. Bom quando o app mobile precisa ir mais longe que um protótipo.
- **Exportar código:** sim (código Flutter).
- **Cuidados:** é mais low-code do que "sem código"; tem curva de aprendizado.

### Figma Make

**Link:** https://www.figma.com/make

- **Em que é bom:** transforma designs do Figma em protótipos funcionais. Ideal para designers e para validar interface.
- **Exportar código:** parcial; o envio para o GitHub é só em uma direção ⚠️ não verificado em fonte oficial.
- **Cuidados:** foco em protótipo, não em app de produção.

### Google AI Studio e Firebase Studio

**Links:** https://aistudio.google.com · https://firebase.studio

- **Em que é bom:** o AI Studio cria apps com Gemini de graça, ótimo para experimentar. O Firebase Studio leva o app para o ecossistema Firebase/Google Cloud.
- **Exportar código:** sim.
- **Cuidados:** o Firebase Studio tem curva de aprendizado para quem não conhece o Google Cloud.

### Claude (Artifacts) e ChatGPT (Canvas)

**Links:** https://claude.ai · https://chatgpt.com

- **Em que é bom:** criar em minutos uma página ou um pequeno app interativo dentro do chat, para mostrar uma ideia.
- **Exportar código:** sim, copiando o código.
- **Cuidados:** sem banco e sem login de verdade; serve para demonstrar, não para operar.

---

## Como pedir um protótipo

Mesmo sem olhar o código, a [Dica 1 — Seja específico](dicas.md#dica-1--seja-específico) continua valendo.

Modelo de pedido pronto para copiar: [modelos/prompt-prototipo.md](../modelos/prompt-prototipo.md). Ele cobre objetivo da validação, telas, fluxo principal, dados fictícios, visual e o que fica fora do escopo.

Dicas:
- **Comece pelo fluxo principal** e só depois adicione o resto.
- **Uma mudança por mensagem:** pedidos com muitas mudanças de uma vez costumam quebrar o que funcionava.
- **Salve versões** (checkpoints, GitHub) antes de mudanças grandes.
- Quando a IA entrar em loop tentando corrigir um erro, **volte para a última versão boa** e peça de outro jeito.

---

## Checklist antes de publicar

Antes de mostrar o protótipo para alguém de fora ou colocar dados reais:

- [ ] Usa **só dados fictícios**? Se não, passe pelos itens abaixo.
- [ ] As **regras de acesso do banco** (ex.: RLS no Supabase) estão ativas em todas as tabelas?
- [ ] Um usuário **não consegue ver os dados de outro**? Teste com duas contas.
- [ ] Não há **chaves de API secretas** no código do frontend?
- [ ] O link público está **protegido** ou é aceitável que qualquer pessoa acesse?
- [ ] Quem vai ver sabe que é um **protótipo descartável**?

Se algum item for "não" e houver dados reais, **revise o código** ou leve o projeto para o fluxo de desenvolvimento normal.

---

## Do protótipo ao projeto real

Quando a ideia for validada:

1. **Exporte o código** para o GitHub.
2. **Documente o que foi validado:** telas, fluxos, regras de negócio e feedback recebido.
3. **Decida:** evoluir o código do protótipo ou reescrever. Reescrever costuma ser melhor quando a arquitetura do protótipo não aguenta o crescimento.
4. **Siga o [Fluxo de desenvolvimento com IA](fluxo-desenvolvimento.md)** a partir da Etapa 1: especificação, `AGENTS.md`, plano, testes e revisão, com você tomando as decisões.

---

## Minhas experiências

> **AAAA-MM-DD — Ferramenta — Protótipo**
> O que funcionou / o que não funcionou / conclusão.

_(nenhum registro ainda)_

---

## Fontes

Consultadas em 2026-11-21. Os perfis das ferramentas vêm na maior parte de comparativos de terceiros.

- [SentinelOne — CVE-2025-48757](https://www.sentinelone.com/vulnerability-database/cve-2025-48757/) — base de vulnerabilidades
- [The Register — App no Lovable expôs 18 mil usuários](https://www.theregister.com/2026/02/27/lovable_app_vulnerabilities) — imprensa
- [Superblocks — Falha de RLS no Lovable](https://www.superblocks.com/blog/lovable-rls-breach) — terceiro
- [dev.to — Teste de v0, Bolt, Lovable e Replit](https://dev.to/techsifted/best-ai-app-builders-in-2026-i-tested-v0-boltnew-lovable-and-replit-agent-45f4) — terceiro
- [Morph — 10 app builders comparados](https://www.morphllm.com/best-ai-app-builder) — terceiro
- [Geekflare — Melhores app builders 2026](https://geekflare.com/guides/best-ai-app-builders/) — terceiro
- [Jotform — Alternativas ao Rork](https://www.jotform.com/blog/rork-alternatives/) — terceiro

---

## Histórico

| Data | Alteração |
|---|---|
| 2026-11-21 | Revisão: modelo de prompt movido para `modelos/`, link para o fluxo de desenvolvimento, itens não verificados marcados, fontes e campo de revisão. |
| 2026-11-21 | Criação do documento com ponto de vista, critérios de uso, ferramentas, modelo de pedido, checklist e caminho para o projeto real. |
