---
name: responder-revisao
description: 'Trata a revisão de um pull request feita por outra pessoa - lê todas as threads, aplica o que é claro no padrão do projeto, responde cada uma de forma curta e deixa para o revisor fechar, juntando as dúvidas para conversar. Use quando o usuário digitar /responder-revisao ou pedir "veja os comentários do PR", "aplique a revisão do revisor".'
argument-hint: '<PR (número ou link) e, se quiser, o que fazer com as threads>'
---

# Responder a revisão de um PR

Pedido: $ARGUMENTS

Se o usuário pediu só a análise ("não altere nada"), pare na classificação, com a sua proposta para cada thread. A regra
do projeto vence este roteiro.

## 1. Ler e classificar

- Leia a descrição e **todas** as threads abertas, com o código de cada uma, e as resolvidas recentes, para não desfazer
  o que já foi combinado.
- Classifique: **aplicar** (claro, no padrão), **explicar** (o código está certo e há um motivo), **decidir** (muda
  comportamento, depende de negócio ou tem mais de um caminho bom) ou **já feito**.

## 2. Aplicar

- Faça o grupo "aplicar" e procure o mesmo problema no resto do diff.
- Rode as verificações do projeto (testes de integração só com autorização) e, se tocou em tela, teste no navegador.
- O que o revisor definiu como regra vai para o `CLAUDE.md` ou a memória do projeto.

## 3. Preparar e parar para o ok

- Uma resposta por thread, no idioma do PR, curta: o que foi feito ou o motivo.
- O grupo "decidir" vira uma lista de perguntas, cada uma com a sua proposta.
- Mostre o que mudou, as respostas e as perguntas.

## 4. Publicar (depois do ok)

- Commit e push; depois responda as threads, com o commit, e deixe-as **abertas** para o revisor fechar, a menos que o
  combinado seja resolver.
- Atualize a descrição do PR se o que ele entrega mudou.
- Leia as respostas de volta e responda com a lista: thread e o que foi feito.
