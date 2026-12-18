---
name: rodar-local
description: 'Sobe a aplicação local para o usuário testar - API, front-end e serviços de apoio, com o banco de teste - cada um numa aba do terminal, confere que respondem e passa os endereços. Use quando o usuário digitar /rodar-local ou pedir "rode a aplicação local", "sobe o app para eu testar".'
argument-hint: '<opcional: o que subir, banco ou usuário de teste>'
---

# Rodar a aplicação local

Pedido: $ARGUMENTS

Responda em português, curto.

## 1. Descobrir como subir

- Leia no `CLAUDE.md` do projeto, na memória e nos guias (README, guia de testes) como o app sobe: comandos,
  portas, variáveis de ambiente, flags de funcionalidade, serviços de apoio (emulador de storage, serviços
  falsos), banco de teste e como apontar a API para ele.
- **Nunca** aponte para o banco real nem sobrescreva `.env`. Use os mecanismos do projeto (segredos de
  usuário, variáveis na própria aba, scripts de preparo) para escolher o banco de teste.

## 2. Ver o que já está rodando

- Confira as abas do terminal e as portas. Se o que precisa já está no ar e saudável, reaproveite.
- Se uma porta está ocupada por algo que você não iniciou, não mate: avise e pergunte.

## 3. Subir

- Um serviço por aba do terminal (o usuário vê a saída e pode parar), na ordem das dependências: serviços de
  apoio → API → front-end.
- Se o projeto tem script de preparo (banco de teste, usuário de teste, perfil), rode antes, com o usuário
  pedido.
- Espere cada um ficar pronto (log de "listening", resposta na porta) antes do próximo.

## 4. Conferir

- Chame a API (rota de saúde ou uma leitura simples) e abra o front no navegador de teste do projeto.
- Se algo falhar, leia o erro, corrija o que for do ambiente (dependência, porta, variável) e tente de novo;
  erro de código vira pergunta.

## 5. Responder

Uma lista curta: o que está rodando, em que aba, o endereço de cada um, o banco e o usuário de teste, as
flags ligadas e como parar. Depois, pare só os programas que você mesmo iniciou, e só quando o usuário pedir.
