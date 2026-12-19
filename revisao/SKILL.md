---
name: revisao
description: 'Revisão de código do jeito que eu reviso - padrões do projeto, minhas regras de estilo, simplicidade, duplicação e as telas - com as correções aplicadas e verificadas. Use quando o usuário digitar /revisao, pedir "revise o código", "faça o code review" ou ao fim de uma entrega.'
argument-hint: '<opcional: o que revisar; vazio = as alterações ainda não publicadas>'
---

# Revisão de código

Escopo: $ARGUMENTS (vazio = o diff ainda não publicado em cada repositório do espaço de trabalho).

Revise como um revisor exigente que conhece o projeto: o código deve parecer escrito por quem já trabalha nele.

## 1. Base

- Leia o `CLAUDE.md` e a memória do projeto e as instruções do repositório (por exemplo
  `.github/copilot-instructions.md`). As regras de estilo estão na seção "Código" do `CLAUDE.md` global
  (`~/.claude/CLAUDE.md`); a regra do projeto vence.
- Ache a feature de referência e compare desenho, nomes e camadas.

## 2. O que conferir

- **Pedido:** tudo o que foi pedido está feito, e nada além disso? Código já validado por outra pessoa não muda.
- **Estilo:** cada regra da seção "Código", uma a uma, no diff inteiro.
- **Simplicidade:** dá para ter o mesmo resultado com menos código, menos camadas ou menos consultas?
- **Reuso:** usou os componentes e helpers que o projeto já tem? Há duplicação com eles ou dentro do diff?
- **Front-end:** lógica fora do componente (função pura na feature, estado derivado em hook); textos nas traduções, em
  todos os idiomas; rótulo em botão só de ícone, `role` e foco corretos; confirmação para ação que muda o estado;
  aviso ao sair com alteração pendente.
- **Back-end:** regra de negócio no domínio, com o tipo de resultado do projeto em vez de exceção; filtro no banco, sem
  N+1 nem lista carregada para checar existência; mudança de banco do jeito do projeto.
- **Testes:** regra nova tem teste, se o projeto os usa? Ele quebraria se a regra quebrasse?

## 3. Corrigir e verificar

- Corrija o que é claramente do padrão. O que é decisão (muda comportamento, mexe em código de outra pessoa, tem mais
  de um caminho bom) vai para a lista de perguntas.
- Se o usuário pediu só a análise, ou o código é de outra pessoa, não mexa: liste os pontos.
- Rode as verificações do projeto (testes de integração só com autorização); se tocou numa tela, teste-a de novo. Repita até não sobrar nada.

## 4. Resposta

Em poucas linhas: o que foi corrigido (agrupado), o que ficou para decidir e o resultado das verificações.
