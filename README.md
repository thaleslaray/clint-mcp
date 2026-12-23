<div align="center">

# Clint MCP

**Conecta o Claude ao seu Clint CRM, para consultar contatos, negócios e conversas e enviar mensagens pelo WhatsApp oficial pedindo em português.**

[![versão 0.4.0](https://img.shields.io/badge/vers%C3%A3o-0.4.0-blue)](CHANGELOG.md)
[![Python ≥3.11](https://img.shields.io/badge/Python-%E2%89%A53.11-3776AB)](https://www.python.org)
[![protocolo MCP](https://img.shields.io/badge/protocolo-MCP-d97757)](https://modelcontextprotocol.io)
[![licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

<img src="docs/fluxo.svg" alt="O Claude pede, o clint-mcp chama a API da Clint e devolve a resposta" width="760">

</div>

<details>
<summary>Sumário</summary>

- [Por que usar](#por-que-usar)
- [Aviso de risco](#aviso-de-risco)
- [Instalação](#instalação)
- [Uso](#uso)
- [Configuração](#configuração)
- [Ferramentas](#ferramentas)
- [Como é testado](#como-é-testado)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Limites conhecidos](#limites-conhecidos)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

</details>

## Por que usar

Você pergunta ao Claude e ele busca no CRM, sem abrir telas nem montar filtros.

- 46 ferramentas, uma para cada endereço da [API da Clint](https://clint-api.readme.io/reference/), geradas a partir da especificação.
- 6 painéis visuais (funil, negócios abertos, desempenho, ficha do contato, conversas) em clientes que mostram Prefab UI, como o Claude Desktop.
- Dicas em cada campo para o modelo não errar nomes (`message` e não `text`, `url` e não `audio_url`).

## Aviso de risco

> [!WARNING]
> O servidor **envia mensagens de WhatsApp, altera e apaga** contatos, negócios e etiquetas no seu CRM de verdade, com o seu token. Não há modo de teste nem desfazer. Confira o que o Claude vai fazer antes de autorizar a ferramenta. Os dados dos seus clientes passam pela conversa com o Claude.

## Instalação

> [!NOTE]
> Precisa de Python 3.11 ou mais novo, do [uv](https://docs.astral.sh/uv/) e de um token da API da Clint.

```bash
git clone https://github.com/thaleslaray/clint-mcp.git
cd clint-mcp && uv sync
```

No Claude Code, adicione a `~/.claude.json`, depois saia e abra de novo:

```json
{
  "mcpServers": {
    "clint": {
      "type": "stdio",
      "command": "/caminho/absoluto/clint-mcp/.venv/bin/clint-mcp",
      "env": { "CLINT_API_TOKEN": "<seu-token>" }
    }
  }
}
```

## Uso

```text
Quais negócios abertos eu tenho no Clint nos últimos 30 dias?
```

```text
Ache o contato com o telefone +55 11 90000-0000 e me mostre os negócios dele.
```

```text
Liste os modelos de mensagem de WhatsApp aprovados.
```

## Configuração

| Variável | Padrão | Para quê |
|---|---|---|
| `CLINT_API_TOKEN` | obrigatória | token enviado no cabeçalho `api-token` |
| `CLINT_MAX_RPS` | `5` | limite de pedidos por segundo |
| `CLINT_MCP_CODE_MODE` | desligada | junta tudo em 3 ferramentas (veja Limites) |

## Ferramentas

| Categoria | Qtd | O que faz |
|---|---|---|
| Contatos | 8 | listar, ver, criar, alterar, apagar, anexos, etiquetas |
| Negócios | 5 | listar, ver, criar, alterar, apagar |
| Etiquetas | 4 | listar, ver, criar, apagar |
| Organizações | 2 | ver, alterar |
| Grupos, motivos de perda, origens, usuários | 8 | listar e ver |
| Conta | 1 | campos personalizados |
| Contas de canal e modelos de mensagem | 4 | listar e ver |
| Conversas | 3 | ver e listar por contato ou canal |
| Mensagens | 7 | listar, ver e enviar texto, imagem, áudio, documento, modelo |
| Painéis da Clint | 4 | listar, ver, dados |

## Como é testado

Não há testes automáticos de unidade. O que existe:

| Teste | O que prova |
|---|---|
| Avaliação de 414 pedidos ([relatório](scripts/eval-report.md), maio de 2026) | Com subagentes fazendo o papel de cliente: ferramenta certa em 100% e ferramenta e campos certos em 97,3%. Não foi refeita desde então |
| `scripts/smoke_test.py` | Cinco leituras na API real (precisa de token) |
| `scripts/smoke_write.py` | Um envio real, só para o número que você puser em `CLINT_SMOKE_PHONE` |
| Release | A marca bate com a versão e o pacote é montado |

## Estrutura do repositório

```text
src/clint_mcp/tools/   ferramentas geradas (não edite à mão)
src/clint_mcp/apps/    painéis visuais
specs/                 especificação da API e referências
scripts/               avaliação e testes manuais
```

Para gerar as ferramentas de novo: `uv run python -m clint_mcp.generator`. Detalhes em [CLAUDE.md](CLAUDE.md).

## Limites conhecidos

- O modo `CLINT_MCP_CODE_MODE=1` está quebrado: a ferramenta `execute` falha com `'Monty' object has no attribute 'run_async'`. Deixe desligado.
- Os painéis só aparecem em clientes com Prefab UI; no Claude Code vêm como texto.
- Os painéis são só de leitura.
- Instale com `uv sync`, que usa as versões travadas. Instalar sem o `uv.lock` pode trazer versões não testadas.

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Mudanças estão em [CHANGELOG.md](CHANGELOG.md). Para avisar de uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE), Thales Laray.
