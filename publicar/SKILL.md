---
name: publicar
description: 'Publica uma entrega já aprovada - commit, push, merge para o ambiente pedido (DEV, main, produção), espera da pipeline, quadro atualizado e limpeza de branches - conferindo cada passo. Use quando o usuário digitar /publicar, pedir "commit e push", "envie para DEV", "publique e me avise quando estiver no ar", ou responder "pode publicar" a uma pergunta sua.'
argument-hint: '<opcional: o que publicar e até onde - push, DEV, produção>'
---

# Publicar

Pedido: $ARGUMENTS

Faça só até onde o usuário aprovou: "commit e push" termina no push; "envie para DEV" termina em DEV.

**Ambiente:** se o usuário não disse qual ("pode publicar"), pergunte antes de começar, uma vez só, com as opções do
projeto e a lista do que vai em cada repositório. **Produção só quando ele citar produção.** Se o push na branch pedida
já publica em produção, avise e pergunte também. Depois da resposta, siga até o fim sem perguntar de novo.

**O fluxo de branches e os estados do quadro são os do projeto** (`CLAUDE.md` e memória) e vencem este roteiro, menos na
regra de produção acima.

## 1. Conferir

- Em cada repositório: a branch em que o projeto manda trabalhar, `git status` e o diff. O usuário pode ter
  alterações próprias na mesma pasta: só entram os arquivos da entrega; na dúvida, pergunte.
- Commit na branch de trabalho, criada a partir da de produção (`main` ou `prod`). Direto na principal, só se o projeto
  trabalha assim.
- Se o pedido condiciona ("se estiver tudo ok"), faça antes a revisão ou os testes pedidos e pare se algo falhar.

## 2. Commit e push

- **Um commit por correção ou item da entrega**, em cada repositório, no padrão do `git log` e com o id da tarefa. Se duas
  correções mexem nas mesmas linhas e não dá para separar, junte só essas e diga na mensagem.
- Push só depois de todos os commits prontos e verificados.
- Confira que local e remoto ficaram iguais. Guarde os hashes.

## 3. Ambiente (se foi pedido)

- Leve pelo caminho do projeto: merge na branch do ambiente ou PR. Respeite os caminhos proibidos (por exemplo,
  nunca DEV → produção). Sem caminho registrado, pergunte antes do merge.
- Espere a pipeline de cada repositório terminar. Se falhar, leia o log e diga a causa; a correção que for da própria
  entrega pode ser feita e reenviada, o resto vira pergunta.
- Com a pipeline verde, confira no ambiente que a versão nova está no ar (a tela ou a API que mudou), sem alterar
  dados. Só então diga que está publicado.

## 4. Quadro e PR

- Se o ok incluiu o quadro, siga a skill `atualizar-quadro`: comentário de entrega, estado, vínculos e descrição do
  PR. Os prints são os que o usuário revisou.

## 5. Limpar e responder

- Apague branches e worktrees da entrega só se foi pedido, e só as que já entraram no destino e não têm nada
  pendente.
- Se o projeto mantém o registro do trabalho em andamento, atualize-o.
- Responda em poucas linhas: commits (hash e o que é cada um), ambiente e pipeline, tarefas e o que ficou pendente (ou que não ficou nada).
