---
name: atualizar-quadro
description: 'Deixa o quadro de tarefas (Azure DevOps, GitHub Projects, Jira...) igual ao trabalho feito - cria o que falta na estrutura feature, história e tarefa, comenta a entrega com prints, ajusta estado e coluna, liga commits e PRs e atualiza a descrição dos PRs. Use quando o usuário digitar /atualizar-quadro ou pedir "atualize o DevOps", "atualize o card", "atualize tudo, inclusive o DevOps".'
argument-hint: '<opcional: o que atualizar - ids, entrega, "tudo">'
---

# Atualizar o quadro

Pedido: $ARGUMENTS (vazio ou "tudo" = tudo o que foi feito nesta conversa e ainda não está no quadro).

Textos **curtos**: o bastante para quem pediu abrir, entender o que foi feito e testar.

## 1. Comparar

- Leia no `CLAUDE.md` e na memória do projeto: como acessar o quadro, a estrutura, os campos obrigatórios, as colunas
  e o que cada estado significa. **A regra do projeto vence este roteiro.**
- Leia os itens envolvidos (feature, histórias, tarefas, PRs) e compare com commits, documentos, prints e o que foi
  combinado. Monte a lista do que muda.

## 2. Estrutura

- **Feature** = projeto ou módulo; **história** = um entregável que dá para testar; **tarefa** = um tema. Nada de uma
  tarefa por microajuste nem história vaga ("fazer o módulo").
- Ajuste que não cabe em nenhuma tarefa vira tarefa na história do tema; assunto novo pede história nova.
- Título curto, o pedido, como está hoje e o que será feito. Campos iguais aos dos itens vizinhos.
- Se o usuário não pediu para criar, mostre o plano e espere o ok.

## 3. Comentários

- **Entrega** (um por tarefa): **Pedido**, **Como estava**, **Feito**, **A confirmar** (se houver), prints **Antes** e
  **Depois** e os commits.
- **Ajuste depois da entrega:** só o que mudou, o print novo e o commit.
- **Dúvidas:** lista curta, cada uma com a proposta, para a pessoa responder sim ou não.
- Imagens como anexo, conferindo que o enviado é igual ao arquivo local.
- Se a ferramenta estraga os acentos, mande entidades HTML ou escapes ASCII.

## 4. Estado, coluna e vínculos

- Tarefa testada e comentada vai para o estado de entregue **do projeto** (pode ser Done, Resolved...); na dúvida sobre
  qual é, pergunte. Ajuste não muda o estado. História e feature ficam como estão, salvo combinado.
- Coluna e estado podem ser campos diferentes: mude os dois quando for o caso.
- Ligue os itens aos PRs e commits. Atualize a descrição do PR com o que mudou e como testar.

## 5. Publicar e conferir

- Mostre a lista e espere o ok, a menos que o pedido já autorize ("atualize o DevOps", "pode publicar").
- Leia de volta cada item alterado (texto, acentos, imagens, estado).
- Responda com uma tabela curta: item, o que mudou, link.
