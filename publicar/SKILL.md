---
name: publicar
description: 'Publica uma entrega já aprovada pelo usuário - commit e push nas branches, comentário de entrega com prints em cada tarefa do rastreador e tarefa concluída, conferindo cada passo. Use quando o usuário digitar /publicar ou responder "pode publicar", "pode fazer" a uma pergunta sua sobre commit, push ou comentários.'
argument-hint: '<opcional: o que publicar, se não for a última entrega>'
---

# Publicar a entrega

Pedido: $ARGUMENTS

Só publique o que o usuário aprovou na conversa. Se ele aprovou só parte (por exemplo, só o commit),
faça só essa parte. Responda em português, com textos curtos.

## 1. Conferir antes

- Em cada repositório: branch atual (a da entrega, nunca a principal), `git status` e o diff. Só entram os
  arquivos da entrega; nada de arquivos de rascunho, segredos, `.env`, transcrições ou prints pessoais.
- Os prints que vão para os comentários são os que o usuário revisou.

## 2. Commit e push

- Um commit por repositório, com a mensagem no padrão dos commits anteriores (veja o `git log`): o que mudou
  e os ids das tarefas.
- **Sem** coautor, `Co-Authored-By` ou qualquer atribuição.
- Push para a branch remota da entrega. Confira que local e remoto ficaram iguais e guarde os hashes.
- Se houver PR aberto, veja se a descrição precisa mencionar o que mudou (atualize só se o usuário aprovou).

## 3. Comentários e tarefas

Siga a skill `atualizar-quadro` (comentários, estado e coluna, vínculos com o PR e a descrição do PR). Em resumo:

- Em cada tarefa: o comentário de entrega preparado (**Pedido**, **Como estava**, **Feito**, **A confirmar**,
  prints **Antes** e **Depois**, os hashes dos commits). Para um ajuste depois da entrega, um comentário
  curto só com o que mudou e o print novo.
- Envie as imagens como anexos do rastreador e confira que o anexo enviado é igual ao arquivo local.
- Acentos: se a ferramenta do rastreador estraga a codificação, mande o texto com entidades HTML ou escapes
  em ASCII e leia o comentário de volta para conferir.
- Mude o estado para concluído quando a entrega for a da tarefa (não em comentários de ajuste).

## 4. Registrar e responder

- Atualize a nota de trabalho em andamento do `CLAUDE.md` ou a memória com os hashes e o que foi publicado,
  se o projeto mantém esse registro.
- Responda em poucas linhas: hashes por repositório, ids dos comentários, estado das tarefas e o que ficou
  para depois.
