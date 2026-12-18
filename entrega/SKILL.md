---
name: entrega
description: 'Ciclo completo de uma entrega - agrupar os pedidos em tarefas no quadro do projeto, desenvolver, tirar prints de antes e depois, testar no navegador (celular e desktop), revisar, documentar e parar para o ok do usuário antes de publicar. Use quando o usuário digitar /entrega ou pedir "faça o desenvolvimento desses itens, seguindo o padrão de sempre".'
argument-hint: '<o que entregar: itens, reunião, lista de pedidos>'
---

# Entrega completa

Pedido do usuário: $ARGUMENTS

Siga as etapas na ordem, sem parar para pedir ok entre elas, até a etapa 9. Responda sempre em português,
com textos curtos. Toda sigla de negócio vem com o significado entre parênteses na primeira vez.

## 0. Antes de começar

- Leia o `CLAUDE.md` do projeto e a memória. Procure a seção de entregas (rastreador de tarefas, navegador
  e perfil de teste, como subir o app, onde ficam especificação, guia de testes, documentação e evidências,
  comandos de verificação). O que estiver lá vale mais do que este roteiro.
- Se faltar algo essencial (por exemplo, em que quadro criar as tarefas), pergunte uma vez, tudo junto,
  e siga com o resto.
- Monte a lista de passos visível para o usuário e mantenha-a atualizada.

## 1. Planejar e criar as tarefas

- Leia o pedido inteiro (transcrição, lista, prints) e agrupe os itens por tema: uma tarefa por entregável
  que dá para testar sozinho, nunca uma tarefa por linha do pedido.
- Para cada tarefa: título curto, o pedido, como está hoje e o que será feito. O bastante para entender e
  testar, sem texto longo.
- Crie as tarefas no rastreador do projeto, na estrutura da skill `atualizar-quadro` (feature → história por
  entregável → tarefa por tema), com os campos iguais aos dos itens vizinhos, e guarde os ids. Se o pedido
  não diz para criar, mostre o plano das tarefas antes. Sem rastreador configurado, liste as tarefas na
  resposta e siga.

## 2. Prints de antes

- Antes de mexer no código, tire os prints de **antes** de cada tarefa, nas telas e tamanhos em que a
  mudança aparece (celular e desktop quando os dois mudam).
- Regras dos prints: só o conteúdo da aplicação (nada de barra de favoritos, abas, outras janelas ou dados
  do navegador pessoal); só dados de teste, nunca pessoas ou dados reais; nada de cursor por cima do que
  importa. Salve na pasta de evidências do projeto (`antes/` e `depois/`, nomes descritivos).

## 3. Desenvolver

- Siga exatamente os padrões do projeto (`CLAUDE.md`, feature de referência). Sem libs novas, refactors
  ou ideias que não foram pedidas; mudanças mínimas e focadas.
- Procure o que já existe (componentes, hooks, helpers, traduções) antes de criar.
- Preserve o fim de linha dos arquivos (CRLF/LF): não use ferramentas que reescrevem o arquivo inteiro.
- Testes automatizados para regra nova ou alterada, no padrão do projeto.

## 4. Verificar

- Rode os comandos do projeto (tipos, lint, testes, build, checagem de traduções). Tudo verde antes de seguir.

## 5. Testar no navegador

- Use o navegador e o perfil que o projeto indica. Se o servidor de desenvolvimento não refletir a edição,
  toque (`touch`) nos arquivos alterados.
- Use sempre um banco ou ambiente de teste (uma cópia, nunca o banco real) e usuários de teste.
- Teste cada tarefa no **celular** (viewport de celular) e no **desktop**, clicando o fluxo inteiro: de onde
  a pessoa vem, o que ela vê, para onde vai. Regra do contexto entre telas:
  - número, selo ou "+N" abre a lista já filtrada;
  - o diálogo chega com o que a pessoa já escolheu (posição, item, seleção, aba);
  - o filtro aplicado aparece na tela; nada some sem aviso depois de salvar;
  - voltar leva para onde a pessoa estava; botão desabilitado diz o motivo.
- Se o app funciona sem conexão, teste também sem conexão (inclusive telas ainda não abertas e depois de
  enviar a fila). Outra aba aberta com o app pode enviar a fila e mascarar o teste.
- Confira também os casos de borda: lista vazia, erro da API, permissão faltando, textos longos.
- Defeito encontrado: corrija, verifique de novo (etapa 4) e teste outra vez.

## 6. Revisar

- Revise o diff inteiro seguindo a skill `revisao` (padrões do projeto, as regras de estilo dela, código
  duplicado, telas).
- Faça pelo menos duas rodadas (revisão → correção → verificação → teste da tela afetada) até não sobrar nada.

## 7. Prints de depois

- Mesmas telas e tamanhos dos prints de antes, com o resultado final. Cada print mostra uma parte
  significativa da tela; marque o que mudou ou entrou (círculo ou seta, com um rótulo curto), sem esconder
  o conteúdo. Tarefa só de back-end não leva print.
- Abra e confira **todas** as imagens antes de mostrar ao usuário.

## 8. Documentar

- Especificação, guia de testes e documentação versionada do projeto: atualize só o que mudou, no lugar
  certo. Se o projeto tem uma especificação como fonte única, a decisão vai nela, sem documento novo.
- Documento do que mudou: siga a skill `documento-de-mudancas` (pedido, antes e depois por tema).
- Não gere PDF, a menos que o usuário peça.
- Prepare o comentário de entrega de cada tarefa: **Pedido**, **Como estava**, **Feito**, **A confirmar**
  (se houver), prints **Antes** e **Depois**. Ainda não publique.

## 9. Parar para o ok

Mostre ao usuário, em poucas linhas:

- o que foi feito por tarefa e o que ficou para confirmar;
- o resultado dos testes (o que foi testado no celular, no desktop, sem conexão) e os defeitos achados e corrigidos;
- os prints (envie as imagens para ele revisar);
- os arquivos alterados em cada repositório.

Termine com uma única pergunta: publicar (commit e push, comentários nas tarefas e tarefas concluídas)?
**Nunca** faça commit, push, PR ou comentário no rastreador antes desse ok. Depois do ok, siga a skill `publicar`.
