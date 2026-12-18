# Minhas skills para agentes de código

Skills que descrevem **como eu trabalho** com um agente de código (Claude Code e outros que leem o formato
[Agent Skills](https://agentskills.io), `SKILL.md`): da reunião em que o pedido nasce até a publicação da
entrega, passando por desenvolvimento, testes no navegador, prints de antes e depois, revisão e documentação.

A ideia é não precisar repetir, a cada pedido, "documente, faça, tire os prints, teste no navegador, revise e
só publique depois do meu ok". Cada skill é um roteiro que o agente segue do começo ao fim.

As skills são **genéricas**: não citam projeto, cliente nem empresa. O que muda de um projeto para outro
(rastreador de tarefas, navegador de teste, onde ficam os documentos) vai no `CLAUDE.md` de cada projeto
(veja [Configurar um projeto](#configurar-um-projeto)).

## Sumário

- [O fluxo](#o-fluxo)
- [As skills](#as-skills)
- [Instalação](#instalação)
- [Configurar um projeto](#configurar-um-projeto)
- [Como usar cada skill](#como-usar-cada-skill)
  - [/analisar-reuniao](#analisar-reuniao)
  - [/entrega](#entrega)
  - [/rodada-de-testes](#rodada-de-testes)
  - [/ajuste](#ajuste)
  - [/revisao](#revisao)
  - [/documento-de-mudancas](#documento-de-mudancas)
  - [/publicar](#publicar)
  - [/atualizar-quadro](#atualizar-quadro)
  - [/rodar-local](#rodar-local)
  - [/responder-revisao](#responder-revisao)
  - [/atualizar-branch](#atualizar-branch)
  - [/registrar-decisoes](#registrar-decisoes)
  - [/especificacao](#especificacao)
- [Earshot](#earshot)
- [Regras que valem em todas](#regras-que-valem-em-todas)
- [Criar ou alterar uma skill](#criar-ou-alterar-uma-skill)

## O fluxo

```mermaid
flowchart LR
    R["/analisar-reuniao<br/>o que foi pedido"] --> E["/entrega<br/>tarefas, código, testes,<br/>prints e documentos"]
    E --> OK{"meu ok"}
    OK -->|sim| P["/publicar<br/>commit, push e<br/>comentários nas tarefas"]
    P --> T["/rodada-de-testes<br/>teste de ponta a ponta"]
    T --> A["/ajuste<br/>correção pontual"]
    A --> OK
    E -. usa .-> V["/revisao"]
    E -. usa .-> D["/documento-de-mudancas"]
    P -. usa .-> Q["/atualizar-quadro"]
    R -. vira .-> S["/especificacao"]
```

1. Depois da reunião, `/analisar-reuniao` transforma a transcrição em decisões, pedidos e tarefas.
2. `/entrega` faz tudo: cria as tarefas, desenvolve, testa no celular e no desktop, revisa, tira os prints e
   documenta. Para no fim e espera o meu ok.
3. Com o ok, `/publicar` faz commit e push e comenta nas tarefas com os prints.
4. Quando quero mais segurança, `/rodada-de-testes` testa tudo de novo e corrige o que aparecer.
5. Pedidos pequenos depois disso ("escurece o fundo desse menu") vão por `/ajuste`.

## As skills

| Skill | Para quê | Parâmetro |
|---|---|---|
| [`analisar-reuniao`](analisar-reuniao/SKILL.md) | Transcrição de reunião → decisões, pedidos, impacto no código, tarefas e dúvidas; salva um resumo ao lado da transcrição | Transcrição, dia ou reunião; o foco, se houver |
| [`entrega`](entrega/SKILL.md) | Ciclo completo: tarefas, código, prints, testes no navegador, revisão, documentação e parada para o ok | O que entregar |
| [`rodada-de-testes`](rodada-de-testes/SKILL.md) | Teste de ponta a ponta no navegador (celular, desktop, sem conexão), com correção dos defeitos e relatório | Escopo (vazio = último desenvolvimento) |
| [`ajuste`](ajuste/SKILL.md) | Correção pontual numa entrega que já existe, com prints de antes e depois, sem tarefa nova | O que ajustar (ou uma pergunta) |
| [`revisao`](revisao/SKILL.md) | Revisão de código com os padrões do projeto e as minhas regras de estilo, já corrigindo | O que revisar (vazio = diff não publicado) |
| [`documento-de-mudancas`](documento-de-mudancas/SKILL.md) | Documento "o que mudou" para quem pediu (pedido, antes e depois, prints) e o PDF quando peço | Entrega ou data; `pdf` |
| [`publicar`](publicar/SKILL.md) | Commit, push, comentário de entrega com prints em cada tarefa e tarefa concluída | Opcional: o que publicar |
| [`rodar-local`](rodar-local/SKILL.md) | Sobe API, front e serviços de apoio com o banco de teste, cada um numa aba, e passa os endereços | Opcional: o que subir, banco ou usuário |
| [`responder-revisao`](responder-revisao/SKILL.md) | Revisão de PR feita por outra pessoa: aplica, responde cada thread curto e junta as dúvidas | PR e o que fazer |
| [`atualizar-branch`](atualizar-branch/SKILL.md) | Merge da principal, branch recriada depois de squash, renomear branch e PR | Branch(es) e a operação |
| [`registrar-decisoes`](registrar-decisoes/SKILL.md) | Leva decisões para a especificação, o `CLAUDE.md` ou a memória e arruma a pasta de trabalho | Opcional: a decisão |
| [`especificacao`](especificacao/SKILL.md) | Especificação funcional tela por tela, dúvidas com proposta e telas navegáveis num HTML | Módulo e fontes; `pauta` |
| [`atualizar-quadro`](atualizar-quadro/SKILL.md) | Deixa o quadro (DevOps, GitHub, Jira) igual ao trabalho: itens que faltam, comentários com prints, estado e coluna, vínculos e descrição dos PRs | Opcional: ids, entrega ou "tudo" |

## Instalação

As skills ficam neste repositório; o agente lê da pasta de skills do usuário. Em vez de copiar, crio um link
de cada pasta, assim um `git pull` atualiza todas.

**Windows (PowerShell)**

```powershell
git clone https://github.com/altair-sossai/skills.git D:\Pessoal\skills
```

```powershell
$destino = "$env:USERPROFILE\.claude\skills"; New-Item -ItemType Directory -Force $destino | Out-Null; Get-ChildItem D:\Pessoal\skills -Directory | Where-Object { Test-Path "$($_.FullName)\SKILL.md" } | ForEach-Object { New-Item -ItemType Junction -Path "$destino\$($_.Name)" -Target $_.FullName -Force | Out-Null }
```

**macOS / Linux**

```bash
git clone https://github.com/altair-sossai/skills.git ~/skills
mkdir -p ~/.claude/skills && for d in ~/skills/*/; do [ -f "$d/SKILL.md" ] && ln -sfn "$d" ~/.claude/skills/"$(basename "$d")"; done
```

Para atualizar: `git pull` na pasta do repositório. Skill nova? Rode o comando de links de novo.

Só num projeto: crie os links em `<projeto>/.claude/skills` em vez da pasta do usuário.

Abra uma sessão nova do agente depois de instalar. No Claude Code, digite `/` para ver a lista.

## Configurar um projeto

As skills leem o `CLAUDE.md` do projeto (e a memória do agente) antes de começar. Coloque lá uma seção como
esta, adaptada ao projeto:

```markdown
## Entregas

- Rastreador: Azure DevOps, organização `<org>`, projeto `<id>`; tarefas com a tag `<tag>`, filhas da
  história da entrega. Comentário de entrega pelo SDK do `az` (script em `<caminho>`). Estrutura: feature → história por
  entregável → tarefa por tema; área `<área>`, sprint atual, responsável `<pessoa>`; coluna de homologação
  `<nome da coluna>`.
- Testes no navegador: Chrome com o perfil `<perfil de teste>`, banco `<banco de teste>`
  (nunca o banco real). Subir o app: `<comando da API>` e `<comando do front>`.
- Verificação: `npm run lint`, `npm run build`, `dotnet test`.
- Documentos: especificação em `<caminho>` (fonte única), guia de testes em `<caminho>`, documentação
  versionada em `<caminho>`, evidências (prints) em `<pasta>/antes` e `<pasta>/depois`.
- Documento do que mudou: `<pasta>/<ASSUNTO>-O-QUE-MUDOU-<dd-mm>.md`.
- Git: branch `feat/<nome>` a partir da `main`; nunca commit ou push sem o meu ok.
```

Sem essa seção as skills funcionam do mesmo jeito, mas perguntam o que faltar (uma vez, tudo junto) ou
pulam a etapa (por exemplo, sem rastreador listam as tarefas na resposta).

## Como usar cada skill

O texto depois do nome da skill é o parâmetro (`$ARGUMENTS` dentro do `SKILL.md`). Pode ser uma frase,
uma lista, um caminho ou uma referência a algo da conversa. As skills também são escolhidas pelo agente
sozinhas quando o pedido combina com a descrição (por exemplo, "faça uma nova rodada de testes").

### /analisar-reuniao

Lê a transcrição (com os prints e, quando preciso, o áudio), estuda o código e entrega um relatório com
decisões, pedidos, impacto no projeto, tarefas sugeridas e dúvidas. Salva também um resumo em linguagem
simples ao lado da transcrição (`<reunião>.summary.md`). Não muda código.

**Parâmetro:** qual reunião (arquivo, "a última", "as de hoje", uma data) e, se quiser, o foco.

```text
/analisar-reuniao a última reunião
/analisar-reuniao as reuniões de hoje
/analisar-reuniao D:\Transcricoes\2026-12-18\1400-ms-teams.md
/analisar-reuniao Hoje tive duas reuniões; desconsidere a segunda e foque na parte das matrizes. É só planejamento.
```

**Cenários**
- Saiu de uma reunião de requisitos → relatório + tarefas; depois `/entrega` com as tarefas aprovadas.
- Fim do dia → "as reuniões de hoje" analisa todas e junta as tarefas numa lista só.
- Trecho confuso na transcrição → o agente ouve ou retranscreve só aquele trecho e diz o que confirmou.

Veja também a seção [Earshot](#earshot).

### /entrega

O ciclo inteiro, sem parar para pedir ok entre as etapas:

1. agrupa os pedidos em tarefas e cria no rastreador;
2. tira os prints de antes;
3. desenvolve no padrão do projeto;
4. roda tipos, lint, testes e build;
5. testa no navegador, no celular e no desktop (e sem conexão, se o app funciona offline), clicando o fluxo inteiro;
6. revisa com a [`revisao`](#revisao), pelo menos duas rodadas;
7. tira os prints de depois e confere todos;
8. atualiza especificação, guia de testes, documentação e o [documento do que mudou](#documento-de-mudancas);
9. **para** e mostra o resumo e os prints, perguntando se pode publicar.

**Parâmetro:** o que entregar: os itens, a lista de tarefas da análise da reunião ou um texto livre.

```text
/entrega os itens A1 a E3 da análise da reunião de hoje
/entrega 1) botão de exportar na lista de pedidos; 2) filtro por status guardado entre visitas; 3) nome do cliente no PDF
/entrega a história 1234 do quadro, com as tarefas que já estão nela
```

**Cenários**
- Lista de pedidos de uma reunião → `/entrega` com a lista; responda o ok no fim e ele segue com `/publicar`.
- Sem rastreador no projeto → as tarefas ficam só na resposta; o resto do ciclo é igual.
- Mudança só de back-end → sem prints; o teste vira chamada à API e testes automatizados.

### /rodada-de-testes

Monta os cenários a partir do que mudou e do guia de testes, testa no navegador (celular, desktop, sem
conexão), corrige os defeitos, atualiza a documentação e entrega um relatório. Pontos que são decisão de
negócio ficam registrados para confirmar, sem mudança.

**Parâmetro:** o escopo. Vazio = o que foi desenvolvido desde a última rodada.

```text
/rodada-de-testes
/rodada-de-testes considerando o desenvolvimento novo das matrizes
/rodada-de-testes só o fluxo sem conexão: salvar, fila de envio e volta da conexão
```

**Cenários**
- Antes de mandar a entrega para quem pediu testar → `/rodada-de-testes`.
- Depois de vários `/ajuste` seguidos → uma rodada para garantir que nada quebrou em volta.
- Defeito achado na rodada → ele corrige, testa de novo, atualiza os prints e prepara um comentário de ajuste
  para a tarefa (publicado só com o seu ok).

### /ajuste

Para o pedido pequeno, depois de testar: um texto, um detalhe de tela, um comportamento. Se o pedido vem como
pergunta, ele responde com a sugestão e espera o sim; se vem como ordem, faz. Tira o print de antes (voltando
o arquivo ao último commit, se já tiver mexido), faz, testa, tira o print de depois, atualiza os documentos e
o PDF (se já existia) e para para o ok. Não cria tarefa nova: comenta na tarefa de origem.

**Parâmetro:** o que ajustar, ou a pergunta. Um print colado junto ajuda.

```text
/ajuste nesse botão flutuante, o ideal não seria escurecer o fundo como nos modais? qual a sua sugestão?
/ajuste o título da tela está quebrando em duas linhas no celular; leve a busca para o corpo da tela
/ajuste trocar "Salvar" por "Salvar e fechar" no diálogo de edição
```

**Cenários**
- Testou e achou algo estranho → `/ajuste` com o print; ele sugere, você diz "pode fazer", ele faz e mostra.
- Ajuste que vira assunto novo → ele avisa e pergunta se cria tarefa.

### /revisao

Revisão de código como eu faço: padrões do `CLAUDE.md`, a feature de referência do projeto, as minhas regras
de estilo (sem "tremzinhos", enum em vez de string, nomes afirmativos, sem métodos auxiliares pequenos, sem
função dentro de função, `CancellationToken` por último, LINQ só com métodos, um tipo por arquivo...),
duplicação, front-end, back-end e testes. Corrige o que é claramente do padrão, verifica tudo de novo e lista
o que é decisão.

**Parâmetro:** o que revisar. Vazio = o diff ainda não publicado.

```text
/revisao
/revisao a branch feat/exportar-pedidos inteira, comparando com a main
/revisao só o front-end da tela de responsáveis
```

**Cenários**
- No fim de uma entrega (a `/entrega` já chama).
- Antes de abrir um PR feito à mão → `/revisao` sobre a branch.
- Código de outra pessoa → ele não mexe em código já validado; lista os pontos.

### /documento-de-mudancas

O documento para a pessoa de negócio: por tema, **Pedido**, **Antes**, **Depois** e prints, em linguagem
simples e só com a versão final (sem rodadas nem tentativas). Gera o PDF quando você pede.

**Parâmetro:** a entrega ou a data e, se quiser, `pdf`.

```text
/documento-de-mudancas da entrega de hoje
/documento-de-mudancas 18/12 pdf
/documento-de-mudancas refaça só com a versão final, mostrando o pedido, o antes e o depois
/documento-de-mudancas pdf e um e-mail curto para quem pediu, dizendo que é para testar e anotar o que precisa melhorar
```

**Cenários**
- Enviar para quem pediu testar → documento + `pdf` + rascunho do e-mail; você envia (o agente nunca envia e-mail por você).
- Mudou algo depois → rode de novo: ele reescreve o mesmo documento e troca os prints velhos.

### /publicar

Publica o que você aprovou: confere branch e diff, faz um commit por repositório (sem coautor), push,
comentário de entrega com prints em cada tarefa, tarefa concluída e registra os hashes. Se você aprovou só
parte ("pode fazer o commit"), faz só essa parte.

**Parâmetro:** opcional, o que publicar se não for a última entrega.

```text
/publicar
/publicar só o commit e o push, sem comentar nas tarefas
/publicar o ajuste do botão flutuante, com o comentário na tarefa de origem
```

**Cenários**
- Respondeu "pode publicar" ao fim de uma `/entrega` → ele segue com este roteiro sozinho.
- Ajuste depois da entrega → comentário curto de ajuste com o print novo, sem mudar o estado da tarefa.

### /atualizar-quadro

Compara o quadro com o trabalho feito e acerta a diferença: cria o que falta na estrutura **feature → história
por entregável → tarefa por tema**, publica os comentários de entrega (pedido, como estava, feito, a confirmar,
prints de antes e depois) e de ajuste, move tarefas para concluído (e a coluna do quadro, quando é outro
campo), liga PRs e commits e atualiza a descrição dos PRs. Item novo que você não pediu aparece primeiro como
plano. No fim, uma tabela do que mudou no quadro.

**Parâmetro:** opcional: ids, a entrega ou "tudo". Vazio = tudo o que foi feito na conversa e ainda não está lá.

```text
/atualizar-quadro
/atualizar-quadro tudo, inclusive a descrição dos dois PRs
/atualizar-quadro as tarefas 101 a 110: comentário de entrega com os prints e Done
/atualizar-quadro crie as histórias e tarefas para os ajustes da reunião de hoje
```

**Cenários**
- "Pode fazer o commit e o push e atualizar tudo, inclusive as docs e o DevOps" → `/publicar` já chama esta skill.
- Ajustes de uma reunião que ainda não estão no quadro → mostra o plano das histórias e tarefas e cria depois do ok.
- Correção depois da entrega → comentário curto de ajuste na tarefa de origem, sem mudar o estado.
- PR que mudou desde a última revisão → descrição atualizada com o que mudou e como testar.

### /rodar-local

Descobre no `CLAUDE.md` e nos guias como o app sobe, reaproveita o que já está no ar, sobe o resto (serviços
de apoio → API → front), cada um numa aba do terminal, com o banco de teste (nunca o real, nunca mexendo no
`.env`), confere que responde e passa os endereços.

**Parâmetro:** opcional: o que subir, o banco ou o usuário de teste.

```text
/rodar-local
/rodar-local só o front, apontando para a API de homologação
/rodar-local com o banco de teste preparado para o usuário de teste do perfil de gestor
```

**Cenários**
- Quer testar sozinho o que foi entregue → `/rodar-local` e abre os endereços.
- Porta ocupada por algo que o agente não subiu → ele avisa e pergunta, sem matar nada.

### /responder-revisao

Lê todas as threads do PR, separa em aplicar, explicar, decidir e já feito, aplica o que é claro (e os casos
iguais no resto do diff), verifica, prepara uma resposta curta por thread e junta as decisões numa lista com
proposta. Publica só depois do seu ok, deixando as threads abertas para o revisor.

**Parâmetro:** o PR (número ou link) e, se quiser, o que fazer.

```text
/responder-revisao PR 1234
/responder-revisao https://dev.azure.com/org/projeto/_git/repo/pullrequest/1234 só as threads do front
/responder-revisao PR 1234, aplique e responda, mas resolva as threads que forem só de estilo
```

**Cenários**
- Revisor deixou 40 comentários → tudo classificado, o claro aplicado, você decide só o que é decisão.
- Comentário que vira regra do projeto → também registrado no `CLAUDE.md`.

### /atualizar-branch

Merge da principal com os conflitos resolvidos e tudo verificado; branch filha recriada a partir da principal
com `cherry-pick` quando a base entrou por squash (o `push --force-with-lease` só com o seu ok); branch e PR
renomeados sem perder nada.

**Parâmetro:** as branches e a operação.

```text
/atualizar-branch merge da main nas duas branches da entrega
/atualizar-branch a base da feat/relatorios entrou por squash; recrie a partir da main
/atualizar-branch renomeie feat/prototipo para releases/novo-modulo, com PR novo
```

**Cenários**
- O PR ficou com conflito → merge da principal, verificação e push.
- A branch-mãe entrou por squash → a filha recriada, o PR apontando para a principal.

### /registrar-decisoes

Junta o que foi decidido na sessão e escreve no lugar certo: especificação (produto), `CLAUDE.md` (padrão do
projeto, trabalho em andamento) ou memória (preferências suas que valem em todo projeto), atualizando o que já
existe. Também move documentos de entregas concluídas para a pasta de arquivo.

**Parâmetro:** opcional: a decisão ou o que arrumar.

```text
/registrar-decisoes
/registrar-decisoes daqui para frente, prints sempre com seta e rótulo no que mudou
/registrar-decisoes mova os relatórios da entrega passada para o arquivo
```

### /especificacao

Especificação funcional tela por tela (para que serve, o que mostra, ações, regras, estados, celular e
desktop), com glossário, permissões, regras sem conexão, dúvidas no formato Hoje / Problema / Pergunta /
Proposta / Resposta e, se pedido, as telas navegáveis num HTML. Um documento só como fonte da verdade.

**Parâmetro:** o módulo e as fontes; `pauta` para só a lista de dúvidas.

```text
/especificacao do módulo de inspeções, a partir das reuniões desta semana e do sistema antigo
/especificacao pauta das dúvidas em aberto, ordenadas pelo que bloqueia mais
/especificacao atualize com as respostas da reunião de hoje e refaça as telas navegáveis
```

## Earshot

[Earshot](https://github.com/altair-sossai/earshot) é um projeto meu, feito com a ajuda do Claude: grava os
dois lados de qualquer chamada no Windows (Teams, Meet, Zoom, Slack...) e transcreve no próprio computador
com o Whisper, sem bot e sem nuvem. As transcrições saem em Markdown, com prints da tela e o áudio ao lado,
prontas para um agente ler.

O Earshot traz a skill oficial [`analyze-meeting`](https://github.com/altair-sossai/earshot/blob/main/skills/analyze-meeting/SKILL.md)
(em inglês, responde no idioma do usuário), instalada com:

```powershell
earshot skill install
```

A [`analisar-reuniao`](analisar-reuniao/SKILL.md) deste repositório é a mesma skill escrita em português, no
meu jeito de usar (com o foco na reunião e o lembrete de que é só planejamento). Instale **uma das duas**:
com as duas, o agente fica sem saber qual usar quando você pede "analise a reunião".

Comandos do Earshot que as skills usam:

```powershell
earshot config show                                   # onde ficam transcrições e gravações
earshot transcribe "<pasta>\others.wav" --from 12:20 --to 13:10 --no-save   # retranscrever um trecho
earshot vocabulary add "Termo 1" "Termo 2"            # ensinar nomes que a transcrição erra
```

## Regras que valem em todas

- **Português**, textos curtos; toda sigla de negócio com o significado entre parênteses.
- **Nunca** commit, push, PR, comentário em rastreador ou e-mail sem o meu ok. Nunca o agente como coautor.
- **Prints:** só o conteúdo da aplicação (nada do navegador pessoal, abas, favoritos, outras janelas) e só
  dados de teste. Todas as imagens conferidas e mostradas antes de publicar.
- **Testes** num banco ou ambiente de teste, nunca no real; celular e desktop; o fluxo inteiro, com o
  contexto passando de uma tela para a outra.
- **Padrão do projeto** acima de tudo: mudanças mínimas, nada de lib ou refactor que não foi pedido, fim de
  linha dos arquivos preservado.
- **Especificação como fonte única**, quando o projeto tem uma: decisão nova vai nela, não num documento novo.
- **PDF** só quando eu peço.
- Parar só os programas que o agente iniciou.

## Criar ou alterar uma skill

Cada skill é uma pasta com um `SKILL.md`:

```markdown
---
name: nome-da-skill           # igual ao nome da pasta; vira o comando /nome-da-skill
description: O que faz e quando usar, com frases que eu diria ("faça uma nova rodada de testes").
argument-hint: <o que passar>  # aparece ao digitar o comando
---

# Título

Pedido: $ARGUMENTS            # o texto digitado depois do comando

Etapas, regras e o formato da resposta.
```

- A `description` decide quando o agente escolhe a skill sozinho: escreva o que ela faz e as frases que a
  disparam.
- Mantenha o texto genérico; o que é de um projeto vai no `CLAUDE.md` dele.
- Depois de mudar, abra uma sessão nova do agente para ele ler a versão nova.
