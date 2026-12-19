---
name: documento-de-mudancas
description: 'Gera (ou refaz) o documento "o que mudou" de uma entrega para quem pediu - por tema, o pedido, como era antes e como ficou depois, com prints - e o PDF ou o e-mail de envio quando o usuário pede. Use quando o usuário digitar /documento-de-mudancas ou pedir "gere o documento do que mudou", "o PDF atualizado para o cliente".'
argument-hint: '<entrega ou data; "pdf" para gerar também o PDF>'
---

# Documento do que mudou

Pedido: $ARGUMENTS

É para a pessoa de negócio que pediu as mudanças: linguagem simples, sem caminhos de arquivo, classes ou ids técnicos.

## Conteúdo

- Título com o assunto e a data, e duas ou três frases de introdução (de onde vieram os pedidos, onde testar).
- Um tópico por tema, cada um com **Pedido** (nas palavras de quem pediu, resumido), **Antes**, **Depois** (poucos
  itens), **A confirmar** (só se houver) e os prints de antes e depois, com legenda curta.
- Só a **versão final**: nada de rodadas, tentativas ou defeitos corrigidos no meio do caminho.
- No fim, o que ficou de fora ou para depois, se houver.
- Print que mostra comportamento velho é trocado.

## Onde salvar

No lugar que o projeto indica; se não houver, na raiz do espaço de trabalho, como
`<ASSUNTO>-O-QUE-MUDOU-<dd-mm>.md`, com os prints por caminho relativo. Se já existe um para esta entrega, reescreva-o.

## PDF (só se pedido)

Antes, confira se o Markdown está atualizado com a última versão. Converta em HTML com as imagens e imprima com o
Chrome headless (`--headless=new --no-pdf-header-footer --print-to-pdf=<arquivo>`), com `--user-data-dir` numa pasta de
rascunho para não tocar no navegador do usuário. Apague o HTML, abra o PDF para conferir as páginas e envie o arquivo.

## E-mail (só se pedido)

Um texto curto e simples, pronto para copiar: o que está indo, o que se espera da pessoa e o prazo, se houver. Não envie
nem crie rascunho na caixa de correio sem pedido explícito.
