# Segurança

## Como avisar de uma falha

**Não abra issue pública.** Use o botão **Report a vulnerability**, na aba [Security](https://github.com/thaleslaray/clint-mcp/security) deste repositório. A mensagem chega só para o mantenedor. Se o botão não aparecer, abra uma issue pedindo um canal privado, sem dar detalhes da falha.

Diga o que acontece, como reproduzir e qual versão você usa. **Nunca mande senha, chave ou dado de outra pessoa.**

## O que conta como falha

- O token da Clint aparecer em log, saída ou arquivo do repositório
- Uma ferramenta de leitura alterar, apagar ou enviar algo
- Dado de cliente gravado em arquivo que vai para o git

## O que não conta

- O Claude chamar uma ferramenta de escrita que você autorizou
- Falha da própria API da Clint

## Versões cobertas

Só a [versão mais recente](https://github.com/thaleslaray/clint-mcp/releases/latest).
