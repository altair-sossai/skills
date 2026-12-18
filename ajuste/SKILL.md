---
name: ajuste
description: 'Ajuste pequeno numa entrega que já existe (um texto, um comportamento, um detalhe de tela) - propor, fazer, testar no navegador, prints de antes e depois, atualizar a documentação e parar para o ok, sem criar tarefas novas. Use quando o usuário digitar /ajuste ou pedir uma correção pontual depois de testar.'
argument-hint: '<o que ajustar>'
---

# Ajuste pequeno

Pedido do usuário: $ARGUMENTS

Responda em português, com textos curtos. Leia o `CLAUDE.md` do projeto e a memória antes (padrões,
navegador de teste, pastas de documentação e evidências).

## 1. Entender e, se preciso, propor

- Se o pedido é uma pergunta ("o ideal não seria…?", "qual a sua sugestão?"), responda com a sua sugestão
  concreta (o que muda, como fica, onde no código) e pergunte se pode fazer. Não mude nada antes do sim.
- Se o pedido já diz o que fazer, siga direto.
- Descubra a tarefa do rastreador a que o ajuste pertence (a entrega de origem). Não crie tarefa nova,
  a menos que o usuário peça ou o ajuste seja outro assunto.

## 2. Print de antes

Antes de mexer, tire o print de **antes** na tela e no tamanho em que o ajuste aparece (só o conteúdo da
aplicação, só dados de teste). Se já tiver mexido, volte o arquivo à versão do último commit só para o
print e restaure depois.

## 3. Fazer

Mudança mínima, no padrão do projeto, preservando o fim de linha dos arquivos. Comentário só se o porquê
não for evidente.

## 4. Verificar e testar

- Tipos, lint, testes e build do projeto.
- No navegador indicado pelo projeto: o ajuste em si, no celular e/ou desktop conforme onde ele aparece,
  e o que está em volta (não quebrou outra coisa na mesma tela, nem o fluxo de entrada e saída dela).
- Se o app funciona sem conexão e o ajuste toca nisso, teste sem conexão também.

## 5. Print de depois e documentação

- Print de **depois** igual ao de antes. Confira as imagens.
- Atualize a especificação, o guia de testes, a documentação versionada e o documento do que mudou (se
  existir para esta entrega), trocando o print antigo pelo novo quando ele mostrar o comportamento velho.
- Se o PDF do documento já foi gerado antes, gere de novo (o usuário costuma enviá-lo).

## 6. Parar para o ok

Mostre o que mudou, como foi testado, os prints (envie as imagens) e os arquivos alterados. Termine com
uma pergunta: fazer commit e push e publicar um comentário curto com os prints na tarefa de origem?
Nada de commit, push ou comentário antes do sim; depois dele, siga a skill `publicar`.
