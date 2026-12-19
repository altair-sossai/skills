# Minhas skills para agentes de código

Roteiros de **como eu trabalho** com um agente de código (Claude Code e outros que leem o formato
[Agent Skills](https://agentskills.io)), para não repetir a cada pedido "documente, faça, tire os prints, teste no
navegador, revise e só publique depois do meu ok".

- [Como usar](#como-usar)
- [O que pedir em cada situação](#o-que-pedir-em-cada-situação)
- [Um dia de trabalho](#um-dia-de-trabalho)
- [As skills, uma a uma](#as-skills-uma-a-uma)
- [Onde fica cada regra](#onde-fica-cada-regra)
- [Instalação](#instalação-windows)
- [Criar ou alterar uma skill](#criar-ou-alterar-uma-skill)

## Como usar

Abra o agente na pasta do projeto e peça de um destes dois jeitos:

1. **Com o comando:** digite `/`, escolha a skill e escreva o pedido na frente.
   `/entrega os itens 1 a 4 da reunião de hoje`
2. **Com as suas palavras:** "faça uma nova rodada de testes". O agente escolhe a skill pelo que você pediu. Se ele não
   usar a certa, use o comando.

O que esperar:

- A skill vai até o fim **sem parar a cada etapa** e só então mostra o resultado e pergunta até onde publicar.
- **Nada é publicado sem o seu ok:** commit, push, deploy e comentário no quadro esperam a sua resposta.
- **Diga o ambiente:** "pode publicar até DEV". Se você não disser, ele pergunta. Para produção, só quando você citar
  produção.
- **Testes:** unitários e navegador sempre, com prints; os de integração, só se você autorizar.
- Dá para limitar o pedido na própria frase: "só o front", "não altere nada, só me diga", "só o commit e o push".

## O que pedir em cada situação

| Quero... | Digito |
|---|---|
| Entender o que foi pedido numa reunião | `/analyze-meeting a última reunião` |
| Desenvolver uma lista de pedidos | `/entrega` + a lista |
| Corrigir um detalhe que vi testando | `/entrega` + o ajuste (um print ajuda) |
| Garantir que nada quebrou | `/rodada-de-testes` |
| Revisar o código antes do PR | `/revisao` |
| Tratar os comentários que fizeram no meu PR | `/responder-revisao PR 1234` |
| Só guardar o que aprovei | `pode fazer o commit e o push` |
| Colocar num ambiente e saber quando estiver no ar | `/publicar até DEV` ou `/publicar em produção` |
| Acertar os cards | `/atualizar-quadro` |
| Mandar ao cliente o que mudou | `/documento-de-mudancas pdf e um e-mail curto` |

## Um dia de trabalho

```mermaid
flowchart LR
    R["/analyze-meeting"] --> E["/entrega"]
    E --> OK{"meu ok"}
    OK -->|até DEV ou produção| P["/publicar"]
    OK -->|ajuste| E
    P --> T["/rodada-de-testes"]
    T --> D["/documento-de-mudancas"]
```

1. **Reunião:** `/analyze-meeting a última reunião` → volta a lista de tarefas e dúvidas.
2. **Desenvolvimento:** `/entrega as tarefas T1 a T4` → cria as tarefas no quadro, tira os prints de antes, desenvolve,
   testa no celular e no desktop, revisa, documenta e para.
3. **Sua vez:** olhe os prints e teste. Algo fora do lugar? `/entrega o título quebra em duas linhas no celular`.
4. **Publicação:** `pode publicar até DEV` → commit, push, pipeline, conferência no ambiente e quadro atualizado.
5. **Envio:** `/documento-de-mudancas pdf` → o arquivo para quem pediu testar.

A `/entrega` já chama sozinha a `/revisao`, o `/documento-de-mudancas` e o `/atualizar-quadro`, e a `/publicar` também
atualiza o quadro. Use essas skills direto quando quiser **só aquela parte**.

## As skills, uma a uma

### [/entrega](entrega/SKILL.md)
O ciclo completo. Num ajuste pequeno, faz a versão curta: sem tarefa nova e mexendo só no documento que ficou velho.
Se o ajuste vier como pergunta, ela responde com uma sugestão e espera o sim.

```text
/entrega 1) botão de exportar na lista de pedidos; 2) filtro de status guardado entre visitas
/entrega a história 1234 do quadro, com as tarefas que já estão nela
/entrega nesse botão flutuante, o ideal não seria escurecer o fundo? qual a sua sugestão?
```

### [/publicar](publicar/SKILL.md)
Vai só até onde você pedir, com um commit por correção. Para apagar branches e worktrees no fim, peça também.

```text
/publicar só o commit e o push
/publicar até DEV, espere a pipeline e me avise quando estiver no ar
/publicar em produção e apague as branches dessa entrega
```

### [/rodada-de-testes](rodada-de-testes/SKILL.md)
Roda os testes unitários, testa no navegador com prints, corrige os defeitos e entrega um relatório. Sem nada na frente, testa o último desenvolvimento.

```text
/rodada-de-testes
/rodada-de-testes só o fluxo sem conexão: salvar, fila de envio e volta da conexão
```

### [/revisao](revisao/SKILL.md)
Confere padrões do projeto, estilo, simplicidade e duplicação, corrige o que é claro e lista o que é decisão. Sem nada na
frente, revisa o que ainda não foi publicado.

```text
/revisao
/revisao a branch feat/exportar-pedidos; não altere nada, só liste os pontos
```

### [/responder-revisao](responder-revisao/SKILL.md)
Para a revisão que **outra pessoa** fez: aplica o que é claro, prepara uma resposta por thread e traz as dúvidas para você
decidir. As threads ficam abertas para o revisor fechar.

```text
/responder-revisao PR 1234
/responder-revisao PR 1234, só analise e me diga o que fazer
```

### [/atualizar-quadro](atualizar-quadro/SKILL.md)
Compara o quadro (DevOps, GitHub, Jira) com o que foi feito e acerta a diferença: itens, comentários com prints, estado e
descrição dos PRs. Sem nada na frente, atualiza tudo o que foi feito na conversa.

```text
/atualizar-quadro tudo, inclusive a descrição dos PRs
/atualizar-quadro crie as histórias e tarefas dos ajustes da reunião de hoje
```

### [/documento-de-mudancas](documento-de-mudancas/SKILL.md)
Pedido, antes e depois, com prints, em linguagem de negócio e só com a versão final. PDF e e-mail só se você pedir; o
e-mail vem como texto para copiar.

```text
/documento-de-mudancas da entrega de hoje
/documento-de-mudancas pdf e um e-mail curto pedindo para testar
```

### /analyze-meeting
Não fica aqui: vem com o [Earshot](https://github.com/altair-sossai/earshot), que grava e transcreve as reuniões
(`earshot skill install`).

```text
/analyze-meeting as reuniões de hoje; foque na parte dos relatórios
```

## Onde fica cada regra

| Onde | O quê |
|---|---|
| `~/.claude/CLAUDE.md` | O que vale sempre: idioma, nada publicado sem ok, estilo de código, prints. Fica fora deste repositório |
| `CLAUDE.md` do projeto | O que é daquele projeto. **Vence** as regras globais e as skills |
| Skills | Só o roteiro, sem citar projeto, cliente ou empresa |

As skills funcionam sem configurar nada, mas perguntam o que faltar. Para não perguntarem, coloque isto no `CLAUDE.md` do
projeto, com os seus valores:

```markdown
## Entregas

- Quadro: <onde, como acessar, estrutura, campos obrigatórios>. Entregue = estado `<Done, Resolved...>`.
- Git: branch nova a partir de `<main ou prod>`. Ambientes: `<branch → DEV>`, `<branch → produção>`; nunca `<caminho proibido>`.
- Subir o app: `<comandos>`. Navegador e perfil de teste: `<qual>`. Banco de teste: `<qual>`.
- Verificação: `<lint, build, testes unitários>`. Integração, só com o meu ok: `<comando>`.
- Documentos: especificação, guia de testes e evidências em `<caminhos>`.
```

## Instalação (Windows)

Cria um link de cada pasta, então um `git pull` atualiza todas. Skill nova: rode o segundo comando de novo.

```powershell
git clone https://github.com/altair-sossai/skills.git D:\Pessoal\skills
```

```powershell
$destino = "$env:USERPROFILE\.claude\skills"; New-Item -ItemType Directory -Force $destino | Out-Null; Get-ChildItem D:\Pessoal\skills -Directory | Where-Object { Test-Path "$($_.FullName)\SKILL.md" } | ForEach-Object { New-Item -ItemType Junction -Path "$destino\$($_.Name)" -Target $_.FullName -Force | Out-Null }
```

Depois, abra uma sessão nova do agente.

## Criar ou alterar uma skill

- Só vale uma skill para o que eu peço sempre **e** o agente não faria sozinho do meu jeito.
- A `description` decide quando ela é escolhida: o que faz e as frases que eu diria.
- Regra que serve para mais de uma skill vai no `~/.claude/CLAUDE.md`; a de um projeto, no `CLAUDE.md` dele.
