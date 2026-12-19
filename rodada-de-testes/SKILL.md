---
name: rodada-de-testes
description: 'Rodada de testes de ponta a ponta no navegador, no celular e no desktop, cobrindo o que foi desenvolvido por último (e o que está em volta), corrigindo os defeitos achados e entregando um relatório. Use quando o usuário digitar /rodada-de-testes ou pedir "faça uma nova rodada de testes", "teste tudo no navegador".'
argument-hint: '<escopo: o que testar; vazio = o último desenvolvimento>'
---

# Rodada de testes

Escopo: $ARGUMENTS (vazio = tudo o que foi desenvolvido desde a última rodada).

Leia antes, no `CLAUDE.md` e na memória do projeto: como subir o app, navegador e perfil, banco de teste e guia de
testes. A regra do projeto vence este roteiro.

## 1. Cenários

- Parta do que mudou (commits, tarefas, documento do que mudou) e do guia de testes.
- Para cada tela: caminho feliz, bordas (vazio, erro da API, permissão, texto longo), entrada e saída (o contexto
  chega na próxima? voltar leva para onde veio?), no celular e no desktop.
- Se o app funciona sem conexão: sem conexão, na volta dela, telas ainda não abertas e a fila de envio.

## 2. Testar

- Rode os testes unitários. Os de integração só com autorização: diga quais valeria rodar e pergunte no fim.
- Suba o que faltar e confira que responde.
- Clique como o usuário faria. Confira a tela e, quando importa, a resposta da API ou o que ficou guardado no aparelho.
- Cuidado com o que mascara o teste: outra aba com o app aberto, cache do service worker, servidor que não percebeu a
  edição (`touch` nos arquivos).
- Tire um print de cada cenário principal, como evidência de que funciona.
- Anote cada cenário: ok, defeito ou ponto de atenção (correto pela regra, mas pode surpreender).

## 3. Corrigir

- Defeito: prints de antes e depois, correção no padrão do projeto, verificações e novo teste do cenário e dos
  vizinhos.
- Decisão de negócio: não mude; registre para confirmar.

## 4. Registrar

- Atualize só o que o comportamento corrigido deixou velho: especificação, guia de testes, documento do que mudou
  (e o PDF, se já existia) e prints.
- Se um comentário já publicado no quadro mostra o comportamento antigo, prepare um comentário curto de ajuste.

## 5. Relatório e ok

Curto: o que foi testado (celular, desktop, sem conexão), defeitos corrigidos, resultado dos testes unitários, pontos a confirmar e os prints.
Diga também o que não deu para testar. Se houve correção, termine perguntando se até onde publicar; depois da resposta, siga a
skill `publicar`.
