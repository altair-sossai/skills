---
name: documento-de-mudancas
description: 'Gera (ou refaz) o documento "o que mudou" de uma entrega para quem pediu - por tema, o pedido, como era antes e como ficou depois, com prints - e o PDF quando o usuário pede. Use quando o usuário digitar /documento-de-mudancas ou pedir "gere o documento do que mudou", "o PDF atualizado para o cliente".'
argument-hint: '<entrega ou data; "pdf" para gerar também o PDF>'
---

# Documento do que mudou

Pedido: $ARGUMENTS

O documento é para a pessoa de negócio que pediu as mudanças (não para desenvolvedores). Escreva em
português, em linguagem simples, sem caminhos de arquivo, nomes de classe ou ids técnicos. Siglas de
negócio com o significado entre parênteses.

## Conteúdo

- Título com o assunto e a data; uma introdução de duas ou três frases (de onde vieram os pedidos, onde
  testar).
- Um tópico por tema (as mesmas tarefas da entrega), cada um com:
  - **Pedido:** o que foi pedido, nas palavras de quem pediu, resumido;
  - **Antes:** como era;
  - **Depois:** como ficou, em poucos itens;
  - **A confirmar:** só se houver decisão pendente;
  - prints de antes e de depois, com legenda curta.
- Só a **versão final**: nada de rodadas, tentativas, defeitos corrigidos no meio do caminho ou "na versão
  anterior". Se algo mudou depois, o documento mostra só o resultado.
- No fim, o que ficou de fora ou para depois, se houver.

## Prints

- Use os prints de antes/depois da entrega; se algum mostra um comportamento velho, troque pelo novo.
- Só o conteúdo da aplicação e só dados de teste. Confira todas as imagens.

## Onde salvar

- No lugar que o projeto indica para documentos de trabalho (no `CLAUDE.md`). Se não houver, na raiz do
  espaço de trabalho, como `<ASSUNTO>-O-QUE-MUDOU-<dd-mm>.md`, com os prints referenciados por caminho
  relativo.
- Se já existe um documento para esta entrega, reescreva-o (não crie outro).

## PDF

Só gere quando o usuário pedir. Converta o Markdown em HTML (com as imagens) e imprima em PDF com o Chrome
em modo headless (`--headless=new --no-pdf-header-footer --print-to-pdf=<arquivo>`), usando um perfil
temporário (`--user-data-dir` numa pasta de rascunho) para não tocar no navegador do usuário. Apague o HTML
intermediário, confira o tamanho do PDF e envie o arquivo ao usuário.

## E-mail de envio

Se o usuário pedir, escreva o rascunho de um e-mail curto para quem vai receber o documento: o que está indo,
o que se espera da pessoa (por exemplo, testar e anotar o que precisa melhorar) e o prazo, se houver. Só o
texto na resposta, pronto para copiar: **nunca** envie e-mail nem crie rascunho na caixa de correio sem
pedido explícito.
