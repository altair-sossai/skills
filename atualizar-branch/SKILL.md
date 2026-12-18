---
name: atualizar-branch
description: 'Mantém as branches de trabalho em dia - merge da branch principal com os conflitos resolvidos, recriar uma branch depois que a base entrou por squash, renomear branch e PR - verificando build e testes antes de enviar. Use quando o usuário digitar /atualizar-branch ou pedir "faça o merge da main", "a branch está com conflito", "renomeie a branch".'
argument-hint: '<branch(es) e o que fazer: merge da main, recriar depois do squash, renomear>'
---

# Atualizar branches

Pedido: $ARGUMENTS

Responda em português. Explique o que vai acontecer com a branch antes de qualquer operação que reescreve
histórico.

## 1. Entender a situação

- Em cada repositório: branch atual, `git status` (nada pendente sem commit), `git fetch`, quanto a branch
  está atrás e à frente da base, e se a base dela já entrou na principal (squash ou merge).
- Veja o PR da branch (para onde aponta, se tem conflito, se outra pessoa commitou nela).

## 2. Merge da principal

- Merge (não rebase, a menos que o projeto use rebase) da principal atualizada na branch.
- Conflitos: resolva entendendo os dois lados; o que veio da principal e foi validado por outra pessoa
  prevalece, e o código da branch se adapta. Conflito que é decisão vira pergunta.
- Verifique tipos, lint, testes e build depois do merge. Teste de arquitetura ou de padrão que falhar por
  causa do código novo da principal é parte do merge.

## 3. Base que entrou por squash

- Depois de um squash, a branch filha conflita em tudo se receber merge. Recrie-a a partir da principal e
  traga só os próprios commits (`cherry-pick`), na ordem.
- O PR passa a apontar para a principal; tire da descrição o "baseado em" da branch antiga.
- O envio exige `push --force-with-lease`: **só com o ok explícito** do usuário.

## 4. Renomear

- Crie a branch nova no mesmo commit, envie, abra o PR novo com a mesma descrição (como rascunho, se o antigo
  era), comente no antigo apontando para o novo e só então apague a branch antiga (remota e local). Confira
  pipelines e documentos que citam o nome antigo.

## 5. Enviar e registrar

- Push só com o ok do usuário (o pedido pode já trazer o ok). Confira que o PR ficou sem conflito.
- Registre no `CLAUDE.md`/memória, se o projeto mantém esse registro: branch, commit, PR.
- Responda com uma linha por branch: o que foi feito, commit, estado do PR.
