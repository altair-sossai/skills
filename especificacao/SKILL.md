---
name: especificacao
description: 'Escreve ou atualiza a especificação funcional de um módulo, tela por tela, a partir de reuniões, do sistema legado e do código - com glossário, permissões, sem conexão, dúvidas com proposta e telas navegáveis num HTML - mantendo um documento só como fonte da verdade. Use quando o usuário digitar /especificacao ou pedir "escreva a especificação", "documente as telas", "monte a pauta de dúvidas".'
argument-hint: '<módulo ou tema; fontes (reuniões, legado, protótipo); "pauta" para só as dúvidas>'
---

# Especificação funcional

Pedido: $ARGUMENTS

Escreva em português, em linguagem de produto: sem nome de classe, tabela ou caminho, a não ser numa seção
técnica separada. Siglas de negócio com o significado entre parênteses e no glossário.

## 1. Fontes

- Leia tudo o que existe: transcrições e resumos de reunião, o sistema antigo (telas, fluxos, regras), o
  código e o protótipo, documentos anteriores. Diga quais fontes usou.
- **Um documento só** é a fonte da verdade. Se já existe uma especificação, atualize-a; não crie plano,
  fluxo ou checklist paralelos. Material antigo vira histórico.

## 2. Estrutura

1. Objetivo, quem usa e em que contexto (celular, campo, escritório).
2. Glossário dos termos e siglas do negócio.
3. Regras gerais: navegação, contexto entre telas (número abre a lista filtrada, diálogo chega pré-preenchido,
   voltar para a origem, botão desabilitado com o motivo), permissões (descritas por permissão), sem conexão
   (o que funciona, fila de envio, conflitos).
4. **Tela por tela** (T1, T2…): para que serve, o que mostra, ações, regras, estados (vazio, carregando, erro,
   sem permissão, sem conexão), celular × desktop, e um print do protótipo quando houver.
5. Fora do escopo desta versão.
6. Dúvidas em aberto (Q1, Q2…).

O que não está decidido aparece no lugar certo como "a confirmar (Qn)", nunca como decisão.

## 3. Dúvidas com proposta

Cada dúvida: **Hoje** (como funciona), **O problema**, **Pergunta**, **Proposta** (a sua sugestão) e
**Resposta** (em branco). Com "pauta" no pedido, entregue só essa lista, ordenada pelo que bloqueia mais.
Quando chegam respostas, mova a decisão para o texto da tela e marque a dúvida como respondida.

## 4. Telas navegáveis (se pedido)

Um HTML único, sem dependências, com as telas da especificação, celular e desktop, as jornadas passo a passo
(com destaque de onde tocar) e os selos das dúvidas em aberto. Dados de exemplo; nada é gravado. Mantenha o
HTML igual à especificação a cada mudança.

## 5. Entregar

- Releia contra as fontes: nada inventado; o que veio de suposição está marcado.
- Responda com o que mudou na especificação, as dúvidas novas e as que foram respondidas.
- Não gere PDF, a menos que o usuário peça.
