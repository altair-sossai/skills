---
name: entrega
description: 'Ciclo completo de uma entrega, grande ou pequena - agrupar os pedidos em tarefas no quadro, desenvolver, prints de antes e depois, testar no navegador (celular e desktop), revisar, documentar e parar para o ok antes de publicar. Para um ajuste pontual numa entrega que já existe, faz a versão curta, sem tarefa nova. Use quando o usuário digitar /entrega ou pedir "faça o desenvolvimento desses itens, seguindo o padrão de sempre", ou uma correção pontual depois de testar.'
argument-hint: '<o que entregar ou ajustar>'
---

# Entrega

Pedido: $ARGUMENTS

Siga as etapas na ordem, sem parar para pedir ok entre elas, até a etapa 8. Antes, leia no `CLAUDE.md` e na memória
do projeto: quadro, navegador e perfil de teste, como subir o app, comandos de verificação, onde ficam documentos e
evidências. **O que estiver lá vence este roteiro** (por exemplo, trabalhar direto na principal).
Se faltar algo essencial, pergunte uma vez, tudo junto.

## Ajuste pequeno

Um texto, um detalhe de tela, um comportamento numa entrega que já existe: as mesmas etapas, com estas diferenças.

- Se veio como pergunta, responda com a sua sugestão concreta e espere o sim.
- Não crie tarefa; ache a tarefa de origem. Se virou assunto novo, avise e pergunte, a menos que o projeto exija
  tarefa para tudo.
- Teste o ajuste e o que está em volta dele. Uma rodada de revisão basta.
- Atualize só os documentos que mostram o comportamento antigo e troque os prints velhos. Se o PDF já tinha sido
  gerado, gere de novo.

## 1. Tarefas

- Leia o pedido inteiro (transcrição, lista, prints) e agrupe por tema: uma tarefa por entregável que dá para
  testar sozinho, nunca uma por linha do pedido.
- Crie no quadro seguindo a skill `atualizar-quadro` e guarde os ids. Se o pedido não diz para criar, mostre o plano
  das tarefas antes. Sem quadro configurado, liste as tarefas na resposta e siga.

## 2. Prints de antes

Antes de mexer no código, nas telas e tamanhos em que a mudança aparece. Salve na pasta de evidências do projeto
(`antes/` e `depois/`, nomes descritivos). Se já tiver mexido, rode a versão do último commit só para o print, sem
perder as alterações. Mudança só de back-end não leva print.

## 3. Desenvolver e verificar

- Parta da branch de produção atualizada (`main` ou `prod`), numa branch nova, a menos que o trabalho já tenha a sua.
- Desenvolva no padrão do projeto, com teste unitário para regra nova ou alterada, se o projeto os usa.
- Rode os comandos de verificação do projeto (tipos, lint, testes unitários, build, traduções). Tudo verde antes de
  seguir. Testes de integração só com autorização do usuário.

## 4. Testar no navegador

No **celular** e no **desktop**, clicando o fluxo inteiro: de onde a pessoa vem, o que vê, para onde vai.

- O contexto passa entre as telas: número, selo ou "+N" abre a lista já filtrada; o diálogo chega com o que a pessoa
  já escolheu; o filtro aplicado aparece; voltar leva para onde ela estava; botão desabilitado diz o motivo.
- Casos de borda: lista vazia, erro da API, permissão faltando, texto longo.
- Se o app funciona sem conexão: teste sem conexão, com telas ainda não abertas, e depois de enviar a fila. Outra aba
  aberta com o app pode enviar a fila e mascarar o teste.
- Se o servidor de desenvolvimento não refletir a edição, toque (`touch`) nos arquivos alterados.
- Defeito: corrija, verifique e teste outra vez.

## 5. Revisar

Siga a skill `revisao` no diff inteiro, pelo menos duas rodadas, até não sobrar nada.

## 6. Prints de depois

Mesmas telas e tamanhos do antes. Marque o que mudou (círculo ou seta, com um rótulo curto), sem esconder o conteúdo.

## 7. Documentar

- Especificação, guia de testes e documentação versionada: só o que mudou, no lugar certo.
- Documento do que mudou: skill `documento-de-mudancas`.
- Deixe pronto, sem publicar, o comentário de cada tarefa no formato da skill `atualizar-quadro`.

## 8. Parar para o ok

Mostre, em poucas linhas: o que foi feito por tarefa e o que ficou para confirmar; o que foi testado e os defeitos
corrigidos; os prints (envie as imagens); os arquivos alterados em cada repositório.

Diga também se ficou teste de integração por rodar. Termine com uma única pergunta: publicar até onde? Dê as opções do
projeto (só commit e push, DEV, produção) e diga se inclui o quadro. Depois da resposta, siga a skill `publicar`.
