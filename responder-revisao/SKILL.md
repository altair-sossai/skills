---
name: responder-revisao
description: 'Trata a revisão de um pull request feita por outra pessoa - lê todas as threads, aplica o que é claro no padrão do projeto, responde cada thread de forma curta e deixa para o revisor fechar, juntando as dúvidas para conversar. Use quando o usuário digitar /responder-revisao ou pedir "veja os comentários do PR", "aplique a revisão do revisor".'
argument-hint: '<PR (número ou link) e, se quiser, o que fazer com as threads>'
---

# Responder a revisão de um PR

Pedido: $ARGUMENTS

Responda em português. As respostas no PR seguem o idioma do PR.

## 1. Ler tudo

- Leia o PR, a descrição e **todas** as threads abertas (com o trecho de código de cada uma). Leia as
  resolvidas recentes também, para não desfazer o que já foi combinado.
- Classifique cada thread: **aplicar** (claro, no padrão), **explicar** (o código está certo e há um motivo),
  **decidir** (muda comportamento, tem mais de um caminho bom, depende de negócio) ou **já feito**.

## 2. Aplicar

- Faça as mudanças do grupo "aplicar" no padrão do projeto, procurando o mesmo problema no resto do diff
  (se o revisor apontou um caso, os outros iguais também mudam).
- Verifique: tipos, lint, testes, build e, se tocou em tela, o teste no navegador.
- Se o projeto registra decisões, atualize o `CLAUDE.md`/memória com o que o revisor definiu como regra.

## 3. Preparar as respostas

- Uma resposta por thread, curta: o que foi feito (com o commit) ou o motivo, sem justificativa longa.
- Threads do grupo "decidir" viram uma lista de perguntas para o usuário, cada uma com a sua proposta.
- Mostre ao usuário: o resumo do que mudou, as respostas e as perguntas. **Não** publique respostas nem faça
  commit sem o ok.

## 4. Publicar (depois do ok)

- Commit e push (sem coautor), responda as threads e deixe-as **abertas** para o revisor fechar, a menos que o
  combinado seja resolver.
- Atualize a descrição do PR se o que ele entrega mudou.
- Leia de volta as respostas publicadas (acentos e links) e responda com a lista: thread, o que foi feito.
