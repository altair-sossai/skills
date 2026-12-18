---
name: registrar-decisoes
description: 'Registra o que foi decidido ou aprendido na sessão no lugar certo - CLAUDE.md do projeto, memória do agente, especificação - e arruma a pasta de trabalho, movendo documentos de entregas já feitas para o arquivo. Use quando o usuário digitar /registrar-decisoes ou pedir "registre isso", "atualize o CLAUDE.md", "guarde essa regra", "limpe a pasta".'
argument-hint: '<opcional: a decisão ou o que arrumar; vazio = o que foi decidido nesta sessão>'
---

# Registrar decisões e arrumar a pasta

Pedido: $ARGUMENTS

Responda em português.

## 1. O que registrar

- Junte o que foi decidido na sessão: regras novas ("daqui para frente…"), correções que o usuário fez no seu
  jeito de trabalhar, decisões de negócio, estado do trabalho (branches, commits, PRs, tarefas).
- Para cada item, escolha **um** lugar:
  - **Especificação do projeto** (se ela é a fonte única): decisão de produto, regra de negócio, tela.
  - **`CLAUDE.md` do projeto:** padrão de código, regra do projeto, estado do trabalho em andamento.
  - **Memória do agente:** preferência do usuário que vale em outros projetos (com o porquê e como aplicar).
- Não registre o que o código ou o histórico do Git já mostram.

## 2. Escrever

- Procure se já existe algo sobre o assunto e **atualize** (troque o que ficou velho) em vez de duplicar.
- Curto e com data absoluta ("18/12/2026", nunca "hoje"); o porquê quando não é óbvio.
- Na memória: um fato por arquivo, com o índice atualizado.

## 3. Arrumar a pasta de trabalho

- Se o projeto combina "raiz só com o trabalho atual", mova planos, relatórios e evidências de entregas já
  concluídas para a pasta de arquivo do projeto (atualizando o índice dela e os links que apontavam para eles).
- Não apague nada; não mexa em arquivos versionados de outras pessoas.

## 4. Responder

Lista curta: o que foi registrado e onde, o que foi movido. Se algo registrado contradiz uma regra antiga,
diga qual regra foi substituída.
