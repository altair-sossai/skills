---
name: rodada-de-testes
description: 'Rodada de testes de ponta a ponta no navegador, no celular e no desktop, cobrindo o que foi desenvolvido por último (e o que está em volta), corrigindo os defeitos achados e registrando o relatório. Use quando o usuário digitar /rodada-de-testes ou pedir "faça uma nova rodada de testes".'
argument-hint: '<escopo: o que testar; vazio = o último desenvolvimento>'
---

# Rodada de testes

Escopo: $ARGUMENTS (vazio = tudo o que foi desenvolvido desde a última rodada).

Responda em português, com textos curtos. Leia o `CLAUDE.md` do projeto e a memória antes (como subir o
app, navegador e perfil de teste, banco de teste, guia de testes).

## 1. Montar a lista de cenários

- Parta do que mudou (commits, tarefas, documento do que mudou) e do guia de testes do projeto.
- Para cada tela: o caminho feliz, os casos de borda (vazio, erro da API, permissão, texto longo), a
  entrada e a saída da tela (o contexto chega na próxima? voltar leva para onde veio?).
- Inclua celular e desktop. Se o app funciona sem conexão: sem conexão, voltando a conexão, telas ainda
  não abertas e a fila de envio.

## 2. Preparar o ambiente

- Suba o que faltar (API, front, serviços falsos) e confira que respondem. Use só os bancos e usuários de
  teste; nada de dados reais nos prints.
- Pare só os programas que você mesmo iniciou.
- Cuidado com o que mascara o teste: outra aba com o app aberto (pode enviar a fila), cache do service
  worker, servidor de desenvolvimento que não percebeu a edição (`touch` nos arquivos).

## 3. Testar

- Execute os cenários clicando como o usuário faria. Confira o resultado na tela e, quando importa, na
  resposta da API ou no estado guardado no aparelho.
- Anote cada cenário: ok, defeito ou ponto de atenção (comportamento correto pela regra, mas que pode
  surpreender e vale confirmar com quem pediu).

## 4. Corrigir

- Defeito: corrija no padrão do projeto, rode tipos/lint/testes/build e teste de novo o cenário e os vizinhos.
- Tire prints de antes e depois dos defeitos visíveis.
- Ponto de atenção que é decisão de negócio: não mude; registre para confirmar.

## 5. Registrar

- Atualize a especificação e o guia de testes com o comportamento corrigido, e a documentação versionada
  com um parágrafo da rodada (o que foi testado, defeitos corrigidos).
- Se a entrega tem documento do que mudou (e PDF), atualize os dois e troque prints que ficaram velhos.
- Se um comentário já publicado no rastreador mostra o comportamento antigo, prepare um comentário curto de
  ajuste com o print novo (não publique ainda).

## 6. Relatório e ok

Relatório curto: o que foi testado (celular, desktop, sem conexão), defeitos achados e corrigidos, pontos a
confirmar, observações sobre o método de teste, documentos e prints atualizados (envie as imagens novas).
Termine com uma pergunta: fazer commit e push das correções e publicar os comentários de ajuste?
Depois do sim, siga a skill `publicar`.
