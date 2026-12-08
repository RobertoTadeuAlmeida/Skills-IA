# Instruções para agentes de IA

Base de conhecimento sobre **como desenvolver com IA**, escrita em português. Serve a dois usos:

1. **Consultar:** usar estes documentos como referência para construir um projeto com IA.
2. **Manter:** editar e ampliar os documentos deste repositório.

## Mapa para consulta

Leia só o que a tarefa pede, para não encher o contexto.

| Se a tarefa é... | Leia |
|---|---|
| Começar ou conduzir um projeto com IA | [docs/fluxo-desenvolvimento.md](docs/fluxo-desenvolvimento.md) |
| Criar o AGENTS.md de um projeto | [modelos/AGENTS.md](modelos/AGENTS.md) e [docs/regras-ia.md](docs/regras-ia.md) |
| Escrever uma especificação | [modelos/especificacao.md](modelos/especificacao.md) |
| Criar ou revisar interface, ou definir a identidade visual (DESIGN.md) | [docs/design-e-identidade.md](docs/design-e-identidade.md) e [modelos/DESIGN.md](modelos/DESIGN.md) |
| Validar uma ideia com protótipo ou MVP | [docs/prototipos-e-mvps.md](docs/prototipos-e-mvps.md) e [modelos/prompt-prototipo.md](modelos/prompt-prototipo.md) |
| Escolher um chat de IA | [docs/chats.md](docs/chats.md) |
| Escolher IDE ou agente de código, ou o arquivo de regras de uma ferramenta | [docs/ides-e-agentes.md](docs/ides-e-agentes.md) |
| Escolher ferramentas de apoio (n8n, MCP, skills, Playwright CLI, RAG, observabilidade etc.) | [docs/ferramentas.md](docs/ferramentas.md) |
| Escrever bons prompts | [docs/dicas.md](docs/dicas.md) |
| Entender um termo | [docs/glossario.md](docs/glossario.md) |

**Princípio de todo o repositório:** a IA faz e sugere, **as decisões são da pessoa**. Proponha opções e peça aprovação antes de decidir stack, arquitetura ou regras.

Itens marcados com ⚠️ **não verificado** devem ser confirmados na documentação oficial antes de serem usados como fato.

## Regras gerais

Siga todas as regras de [docs/regras-ia.md](docs/regras-ia.md). Elas valem para qualquer IA que trabalhe neste repositório.

## Ao manter este repositório

### Manter o README sincronizado

Sempre que um documento em `docs/` ou `modelos/` for criado, renomeado, removido ou revisado, atualize o `README.md` na mesma alteração:

- Tabelas **Documentos** e **Modelos** (link, dúvida que responde, data da última revisão).
- **Por onde começar**, se o novo documento mudar algum caminho.
- Lista **Planejados** (remover o item quando o documento for criado).
- **Estrutura do repositório**.
- **Última atualização** e uma linha no **Histórico**.

Atualize também o **Mapa para consulta** deste arquivo.

### Padrão dos documentos

- Novos documentos partem de [modelos/documento.md](modelos/documento.md).
- Nome do arquivo: `docs/<tema>.md`, minúsculas e hífen.
- Cada documento tem, no topo, **Objetivo**, **Última revisão** e **Revisar a cada**; e, no final, **Fontes** (quando houver pesquisa) e **Histórico**.
- Uma informação fica em **um lugar só**; os outros documentos apontam para ela com link.
- Foque em perfis e práticas duradouras; evite depender de preços e versões específicas de modelos.
- Verifique links e fatos antes de adicionar; marque com ⚠️ **não verificado** o que não foi confirmado em fonte oficial.
- Ao mudar uma regra universal em `docs/regras-ia.md`, atualize também `modelos/AGENTS.md`.
