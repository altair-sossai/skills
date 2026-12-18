---
name: revisao
description: 'Revisão de código do jeito que eu reviso - aderência aos padrões do projeto, minhas regras de estilo (nada de tremzinhos, enum em vez de string, nomes afirmativos, sem métodos auxiliares pequenos...), código duplicado e as telas - com as correções aplicadas e verificadas. Use quando o usuário digitar /revisao, pedir "revise o código", "faça o code review" ou ao fim de uma entrega.'
argument-hint: '<opcional: o que revisar; vazio = as alterações ainda não publicadas>'
---

# Revisão de código

Escopo: $ARGUMENTS (vazio = o diff ainda não publicado em cada repositório do espaço de trabalho).

Responda em português. Revise como um revisor exigente que conhece o projeto: o objetivo é que o código
pareça escrito por quem já trabalha nele.

## 1. Base

- Leia o `CLAUDE.md` do projeto, a memória e as instruções do repositório (por exemplo
  `.github/copilot-instructions.md`). As regras do projeto valem mais do que as daqui.
- Ache a feature de referência do projeto e compare: o código novo segue o mesmo desenho, nomes e camadas?

## 2. O que conferir

**Escopo e padrão**
- Só o que foi pedido: sem refactor, lib nova ou ideia nova que ninguém pediu; nada mexido em código não
  relacionado nem em código já validado por outra pessoa.
- Reaproveitou o que existe (componentes, hooks, helpers, extensões, traduções)? Procure duplicação com o
  que já está no projeto e dentro do próprio diff.

**Minhas regras de estilo** (valem quando o projeto não diz outra coisa)
- **Sem tremzinhos:** não chamar método no resultado de outra chamada (`ObterX().Fazer()`,
  `(await ObterAsync()).Count`). Resultado intermediário vai numa variável com nome. Pipelines fluentes
  (LINQ, builders, validadores) continuam como são.
- **Sem métodos auxiliares pequenos** no meio da classe só para embrulhar uma expressão: a conversão vai no
  tipo que é dono do dado ou fica inline. Método com regra usada por uma classe só fica nela, privado; nada
  de arquivo com um único método para um único uso. Helper genérico e reaproveitável vai para extensões.
- **Sem função dentro de função** (local function, lambda auxiliar declarada dentro de outra função).
- **Enum em vez de string** para conjunto fechado de valores; converter para texto só na borda (JSON, banco, tela).
- **Nomes afirmativos e honestos:** filtro se chama pelo que o corpo filtra (`Where<condição>`), sem negação
  no nome e sem filtro escondido que o nome não diz. Nada de nome de intenção que esconde a condição.
- **Inicializador de objeto** com uma propriedade por linha, chaves nas próprias linhas.
- **Parâmetros:** `CancellationToken` (ou equivalente) sempre por último; lista longa montada numa variável
  antes da chamada. Nada de parâmetro opcional para "filtrar ou trazer tudo": dois métodos.
- **LINQ só com métodos** (`Where`, `Select`, `Join`), nunca a sintaxe `from ... in ... select`.
- **Um tipo por arquivo**, sem classes aninhadas (salvo um padrão do projeto que as use).
- **Métodos assíncronos** terminam com `Async`.
- **Comentários** só para o que o código não mostra (o porquê, um caso especial); nada de comentário que
  repete o nome do membro.
- **Nada sem uso:** propriedade, mapeamento, tradução, parâmetro ou import que ninguém usa sai.

**Front-end**
- Componente não acumula lógica: funções puras num módulo da feature, estado derivado num hook, bloco com
  regra própria num componente. Reutilizável por mais de uma feature vai para a pasta compartilhada.
- Textos nas traduções (todos os idiomas do projeto), nunca fixos no código.
- Acessibilidade: rótulo nos botões só de ícone, `role` correto, foco no primeiro campo do formulário.
- Ações que mudam o estado pedem confirmação; formulário com alteração pendente avisa antes de sair.

**Back-end**
- Regra de negócio no domínio, sem exceção para regra (use o tipo de resultado do projeto).
- Consultas: sem carregar lista para checar existência; sem N+1; filtros no banco.
- Mudança de banco do jeito que o projeto faz (script, migração), nunca improvisada.

**Testes**
- Regra nova ou alterada tem teste no padrão do projeto. O teste quebraria se a regra quebrasse?

## 3. Corrigir e verificar

- Aplique as correções que são claramente do padrão. O que é decisão (muda comportamento, mexe em código de
  outra pessoa, tem mais de um caminho bom) vai para a lista de perguntas, sem mexer.
- Preserve o fim de linha dos arquivos.
- Rode tipos, lint, testes e build. Se a correção tocou numa tela, teste a tela de novo no navegador.
- Repita a revisão no diff corrigido até não sobrar nada.

## 4. Resposta

Em poucas linhas: o que foi corrigido (agrupado), o que ficou para decidir e o resultado das verificações.
