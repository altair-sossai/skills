---
name: analisar-reuniao
description: 'Transforma a transcrição de uma reunião (Earshot - Markdown com falas "Me", "Others" ou "Speaker N", prints e áudio) numa análise para o projeto aberto - decisões, pedidos, onde cada um cai no código, tarefas e dúvidas - e salva um resumo em linguagem simples ao lado da transcrição (<nome>.summary.md). Use quando o usuário compartilhar uma transcrição ou pedir "analise a reunião de hoje", "faça a ata", "o que saiu dessa reunião?".'
argument-hint: '<transcrição, dia ou reunião; e o foco, se houver>'
---

# Analisar uma reunião contra o projeto

Pedido: $ARGUMENTS

O usuário acabou de sair de uma reunião (levantamento de requisitos, alinhamento técnico, demonstração,
status) e entrega a transcrição. Seja o colega que prestou atenção **e** conhece o código: explique o que
foi combinado e transforme isso em trabalho concreto **neste** projeto. Responda no idioma do usuário.

Neste momento o trabalho é só de análise e planejamento: não mude código, a menos que o usuário peça.

## 1. Achar e ler a transcrição

- Use o arquivo indicado. Sem arquivo, procure na pasta de transcrições do Earshot (`Output.TranscriptsDir`
  em `%APPDATA%\Earshot\config.json`, ou `earshot config show`). As transcrições ficam por dia
  (`<pasta>\2026-12-02\1400-ms-teams.md`), com os prints numa pasta de mesmo nome ao lado. Quando o app
  mostrou o nome da reunião, ele está no nome do arquivo e no front matter (`title:`).
  - "a última reunião": a transcrição mais recente; "as reuniões de hoje" ou uma data: todas do dia.
  - Arquivos `.summary.md` são resumos de análises anteriores, nunca a transcrição.
  - Diga qual arquivo escolheu e confirme antes de uma análise longa.
- Várias reuniões: liste antes (hora, app, duração, assunto em uma linha), pule as sem conteúdo, analise
  cada uma na sua seção e termine com uma lista única de tarefas e dúvidas. Se o usuário mandou focar numa
  parte ("só a parte das matrizes"), foque nela.
- Leia o arquivo inteiro. Linhas no formato `**[00:12:31] Speaker 1:** texto`, front matter com `app`,
  `start`, `end`, `duration`, `language`. Material mais recente vale mais que o antigo.
- **Prints:** abra todos (`![Screenshot 00:12:34 - <janela>](1400-ms-teams/00-12-34.png)`). Eles mostram o
  que estava na tela e explicam o "esse campo", "aqui" das falas em volta. Use o que eles mostram (nomes de
  tela, rótulos, valores) para achar o código. Imagem faltando: diga e siga com o texto.
- **Áudio:** fica ao lado (`1400-ms-teams.mp3`, às vezes `.me.mp3`/`.others.mp3`), no mesmo relógio da
  transcrição. As gravações originais (`me.wav`, `others.wav`) ficam na pasta indicada por `audio:` no front
  matter, enquanto a retenção não apagou.

### Trecho duvidoso

Quando algo importante não está claro (nome, número, data, valor, quem disse), volte ao áudio daquele
trecho em vez de adivinhar: ouça, se puder, ou transcreva só o trecho de novo:
`earshot transcribe "<pasta>\others.wav" --from 12:20 --to 13:10 --no-save` (ou o `.mp3`; `--speaker Me`
para `me.wav`, `--diarize` para separar vozes, `--language en` para trecho em outro idioma). Janelas de
poucos minutos. No relatório, diga o que foi confirmado ou corrigido pelo áudio.

## 2. Quem está falando

- `Me` é o usuário; `Others` é o outro lado; `Speaker N` são vozes separadas (rótulos anônimos, às vezes
  trocados). Nome real no rótulo é voz reconhecida pelo Earshot: confiável, mas não infalível.
- Deduza nomes e papéis pela conversa. Nunca invente: na dúvida, "Speaker 2 (provavelmente o cliente)".

## 3. Ler com senso crítico

- O reconhecimento de fala erra nomes, termos e siglas. Use o vocabulário do projeto para recuperar o
  sentido; se continuar incerto, vá ao áudio e, se ainda assim não der, liste como dúvida.
- Separe: **decisões**, **pedidos/requisitos**, **ideias** (citadas, não combinadas), **compromissos** (quem,
  o quê, quando) e **dúvidas**. Se alguém mudou de ideia, vale a posição final.

## 4. Estudar o projeto antes de propor

- Leia o README, a documentação e a estrutura da solução.
- Para cada tema da reunião, ache o código relacionado e diga se já **existe**, existe **em parte** ou
  **não existe**. Anote restrições do código que o cliente talvez não conheça.

## 5. Relatório

Estrutura (corte as seções vazias):

```markdown
# <Assunto> - <data> (<duração>)

## Resumo
2 a 5 frases: quem se reuniu, por quê e o resultado.

## Participantes

## Decisões
- <decisão> — [hh:mm:ss]

## Requisitos e pedidos
| # | Requisito | Tipo | Prioridade/Prazo | Evidência |

## Impacto no projeto
Por requisito: estado no código (existe / parcial / não existe) com os arquivos, o que muda e o tamanho
estimado (P/M/G) com o motivo.

## Tarefas sugeridas
- [ ] T1 — <tarefa> (R1; arquivos: ...; depende de: ...)

## Compromissos e prazos

## Dúvidas para confirmar

## Riscos e observações

## Vocabulário para o Earshot
- "<termo certo>" — saiu como "<forma errada>" [hh:mm:ss]
`earshot vocabulary add "<termo 1>" "<termo 2>"`
```

- Toda decisão e requisito com o horário (e o print, quando ajuda). Citações curtas.
- Afirmações verificáveis, com o arquivo, em vez de conselho genérico. Estimativas marcadas como estimativas.
- Cada coisa dita uma vez, na seção certa. Reunião sem conteúdo: diga em poucas linhas.
- Vocabulário: só nomes e termos que o reconhecimento errou e vai continuar errando (pessoas, sistemas,
  módulos, siglas), fora os que já estão em `earshot vocabulary`. Dê o comando pronto, mas não rode.

## 6. Resumo ao lado da transcrição

Sempre, sem precisar pedir, salve um resumo para **pessoas lerem** ao lado da transcrição, com o mesmo nome e
a extensão `.summary.md` (um por reunião analisada; se já existe, reescreva). UTF-8, no idioma do usuário:

```markdown
---
subject: "<Assunto em até ~8 palavras>"
tags: [<projeto>, <sistema ou módulo>, <tema principal>]
people: [<Nome>, <Nome>]
summary: "<Uma ou duas frases: por que a reunião aconteceu e o que saiu dela.>"
---

# <Assunto> - <dd/mm/aaaa>, <hh:mm>-<hh:mm> (<duração>)

**Participantes:** ...
**Transcrição:** [arquivo.md](arquivo.md) · **Áudio:** [arquivo.mp3](arquivo.mp3)

## Em poucas palavras
## O que foi conversado
## O que ficou decidido
## Próximos passos
## Pontos em aberto
```

- O front matter é obrigatório e nesse formato: o Earshot mostra e busca por ele. `tags`: 3 a 6, sem pessoas
  nem palavras genéricas; `people`: só nomes identificados (`[]` se nenhum), nunca "Me" ou "Speaker 1".
  Valores de texto entre aspas duplas.
- Linguagem simples: sem caminhos, classes, ids ou estimativas. Nomes e termos com a grafia certa; o que
  ficar incerto, diga ("aparentemente", "a confirmar"). Só o que foi dito.
- Tamanho proporcional à reunião (meia página a duas páginas). O resumo fica ao lado da transcrição, fora do
  repositório. Informe o caminho no fim da resposta.

## 7. Próximos passos

Ofereça o que ajudaria em seguida (salvar o relatório no projeto, criar as tarefas no rastreador, rascunhar
um e-mail com as dúvidas, começar a primeira tarefa) e só faça com o ok do usuário.

Transcrições podem ter informação confidencial: nunca faça commit delas nem mande para serviços externos sem
pedido explícito.
