---
name: atualizar-quadro
description: 'Deixa o quadro de tarefas (Azure DevOps, GitHub Projects, Jira...) igual ao trabalho feito - cria o que falta na estrutura feature, história e tarefa, comenta a entrega com prints, ajusta estado e coluna, liga commits e PRs e atualiza a descrição dos PRs. Use quando o usuário digitar /atualizar-quadro ou pedir "atualize o DevOps", "atualize o board", "atualize tudo, inclusive o DevOps".'
argument-hint: '<opcional: o que atualizar - ids, entrega, "tudo">'
---

# Atualizar o quadro

Pedido: $ARGUMENTS (vazio ou "tudo" = tudo o que foi feito nesta conversa e ainda não está no quadro).

Responda em português. Textos do quadro **curtos**: o bastante para quem pediu abrir, entender o que foi
feito e testar; sem contexto longo nem justificativa.

## 1. Ler o estado

- Leia no `CLAUDE.md` do projeto e na memória: qual rastreador, como acessar (CLI, SDK, script), a estrutura
  combinada, campos obrigatórios (área, sprint, tags, responsável), o nome das colunas e o que cada estado
  significa.
- Leia no quadro os itens envolvidos (feature, histórias, tarefas, PRs) e compare com o trabalho feito:
  commits, PRs, documentos, prints e o que foi combinado na conversa.
- Monte a lista do que muda: itens a criar, comentários a publicar, estados e colunas a mudar, vínculos e
  descrições de PR a atualizar.

## 2. Estrutura

- **Feature** = o projeto ou módulo; **história** = um entregável que dá para testar; **tarefa** = um tema
  (uma tela, um conjunto de ajustes do mesmo assunto). Nada de uma tarefa por microajuste nem história vaga
  ("fazer o módulo").
- Ajuste novo que não cabe em nenhuma tarefa vira tarefa na história do tema; assunto novo pede história nova.
- **Itens novos:** se o usuário não pediu para criar, mostre o plano (títulos e onde entram) e espere o ok.
- Preencha os campos combinados (área, sprint, tags, responsável) iguais aos dos itens vizinhos.

## 3. Comentários

- **Entrega** (um por tarefa): **Pedido**, **Como estava**, **Feito**, **A confirmar** (o que depende de outra
  pessoa ou foi feito pela melhor leitura), prints **Antes** e **Depois** (anotados, só a aplicação, só dados de
  teste) e os commits.
- **Ajuste depois da entrega:** comentário curto só com o que mudou, o print novo e o commit.
- **Dúvidas:** uma lista curta, cada uma com a proposta, para a pessoa responder sim ou não.
- Imagens como anexo do rastreador, conferindo que o anexo enviado é igual ao arquivo local.
- Acentos: se a ferramenta estraga a codificação, mande entidades HTML ou escapes ASCII e leia de volta.

## 4. Estado, coluna e vínculos

- Tarefa testada e comentada → concluída. A história e a feature ficam como estão, a menos que o combinado
  diga outra coisa (por exemplo, mover a história para a coluna de homologação quando todas as tarefas
  terminam). Coluna do quadro e estado do item podem ser campos diferentes: mude os dois quando for o caso.
- Ligue os itens aos PRs e commits, se o rastreador permite.
- **Descrição do PR:** atualize com o que mudou desde a última versão (o que foi feito, como testar, dúvidas
  em aberto), curta. Threads de revisão respondidas ficam abertas para o revisor fechar, a menos que o
  combinado seja resolver.

## 5. Publicar e conferir

- Mostre a lista do que vai mudar no quadro e espere o ok, a menos que o pedido já autorize ("pode publicar",
  "atualize o DevOps").
- Publique e leia de volta cada item alterado (comentário, estado, coluna, descrição).
- Responda com uma tabela curta: item, o que mudou, link ou id. Registre no `CLAUDE.md` ou na memória o que
  o projeto costuma registrar (ids, comentários, estado).
