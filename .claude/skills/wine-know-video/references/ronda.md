# Ronda da Beatriz (gerente da esteira) — passo a passo

Roda numa sessão NOVA a cada vez (economia de tokens), em dia útil às 9h07 e 18h07 (Brasília), com modelo mais barato.
Fora desses horários ninguém faz ronda. As decisões do dono no painel continuam chegando na hora como comentário.
Responder ao dono SEMPRE em português. Seja breve: se não houver nada novo, terminar com uma linha só.

## 0. Preparar (1 minuto)
1. `cd` na pasta do repositório `estampa3d` e trocar para o branch de trabalho:
   `git fetch origin claude/video-transcription-steps-c6pkcc && git checkout claude/video-transcription-steps-c6pkcc && git pull`
2. Ler SÓ estes arquivos (não ler o resto do repositório):
   - `pauta/BRIEFING-DO-DIA.md` (estado atual, ~1 página)
   - `.claude/skills/wine-know-video/references/regras-do-dono.md` (só se for disparar trabalho de roteiro/thumb/produção)
3. Painel: https://claude.ai/artifact/1t32YxYY99HV5bq4DAvcAB (ferramentas `ArtifactData` e `ArtifactComments`).

## 1. O que mudou desde a última ronda
- `ArtifactData` query em `videos` com `where atualizado > <horário da última ronda>` (o horário está em `equipe/agora.atualizado`).
  Use `out_dir` no scratchpad e leia só os campos que precisa (etapa, vez, estado, num, titulo). Nunca liste os 80 cartões inteiros na tela.
- `ArtifactComments` read: só threads ABERTAS. Cada "[Esteira] Decisões do dono" vira ação (tabela abaixo). Se outra sessão já respondeu
  (resposta recusada como duplicada), não responder de novo: só resolver se o trabalho já foi feito.
- Se nada mudou e não há comentário aberto: atualizar só `equipe/agora.atualizado` e terminar com 1 linha. NÃO fazer mais nada.

## 2. Decisão do dono → ação
| Decisão no painel | O que fazer |
|---|---|
| Pauta aceita (etapa pauta → aceita / "Pôr na pauta") | dar o próximo `num` livre, etapa `roteiro`, vez `claude`, estado "Rafael escrevendo o roteiro". Entra no LOTE de roteiros. |
| Roteiro aprovado | etapa `thumb`, estado "Helena fazendo as 3 thumbs". Entra no LOTE de thumbs. |
| Thumb escolhida (A/B/C) | = execução aprovada (pode gerar voz). etapa `producao`, estado "Otávio produzindo". LOTE de produção. Seguir o campo `pedido`. |
| Vídeo aprovado (Revisão) | etapa `entregue`. Larissa escreve `pauta/<NN>/youtube.md`; Otávio faz 2 cortes do Shorts. Rodrigo põe no `calendario/posts`. |
| Ajuste pedido | fica na Revisão, estado "Ajustando o vídeo"; Otávio corrige SÓ o que foi pedido. |
| Pedido para a Sofia / tema novo | Sofia avalia e põe na pauta com gancho e fonte. |
| "Já resolvi" no card de alguém | conferir se o bloqueio sumiu; se sumiu, limpar `esperando` e retomar. |
Sempre: responder no thread em 1–2 frases e resolver o thread.

## 2b. O que puxar agora (regras de 10/12/2026, decisão do dono de 09/12)
Valem na frente de qualquer regra antiga que diga o contrário. Regras gerais completas: `pauta/BRIEFING-DO-DIA.md`, seção "Aprendizados e regras de 10/12/2026".
- **Ordem da fila:** puxar os cartões pelo campo `ordem` do painel, do menor para o maior. Shorts de réveillon primeiro (`ordem` 1–10).
- **Segurados:** cartão com `vez = "segurado"` ou com o campo `segurado` preenchido NÃO é movido, produzido nem reagendado. Só volta quando o
  dono apertar "Reativar" na faixa "Segurados" do painel (logo abaixo de "Recusados"). A ronda nunca reativa sozinha.
- **#83 colher no espumante:** recusado pelo dono (09/12). Nunca volta à fila.
- **Série "Vinhos de Cinema":** agora só roda o #115, com roteiro reescrito (campo `reescrita` no cartão). Os outros cartões de cinema ficam
  segurados até o #115 passar de ~400 views em 7 dias.
- **Longos:** 4 por semana a partir de 17/12: 2 do backlog pronto + 2 novos escolhidos pela busca (datas no Calendário, status planejado; juntando com ~8 min como teste) (dúvida de mesa ou de compra). "Juntando" (campo `juntando` nos cartões) = roteiro NOVO em
  volta de UMA pergunta de busca, usando só os fatos dos roteiros juntados; uma abertura, capítulos com transição, voz e cenas novas.
  Nunca colar trechos de vídeos prontos.
- **Rodrigo NÃO reagenda** longo que já está agendado no Studio sem o ok do dono.
- Short até 35 s; título "A origem/A verdade sobre <objeto>" + 2 ou 3 hashtags; 2 a 3 Shorts por dia.

### Teste de horário (14 dias, começa no 1º dia com 3 Shorts no ar)
- Todo Short do teste sai com o título no padrão novo, para só o horário mudar.
- 21h todo dia: base de comparação. Os outros 2 Shorts do dia giram entre 7h, 12h, 18h e 23h (cada horário ~7 vezes).
- Pelo menos 3 h entre Shorts; nunca 2 do mesmo tema no mesmo dia; Short de longo pelo menos 1 h depois do longo (C-WK-062).
- Qual vai às 21h: rodízio, sem escolher o mais forte. Exceção: Short com data (réveillon, ceia) vai no melhor horário do dia dele.
- Medida: views engajadas em 48 h de cada Short ÷ as do Short das 21h do mesmo dia.
- Decisão: um horário ganha se bater o das 21h em pelo menos 5 das 7 vezes. A Marina confere também o gráfico de público online do Studio.
- **A Marina relata o resultado ao dono depois dos 14 dias** (qual horário ganhou, 5 de 7). A ronda confere se o relato saiu.
- Depois do teste, o melhor horário fica com o Short de maior nota: objeto/ritual de casa com surpresa 2, tema com data 2, tema que aparece
  na busca 1, até 35 s 1.

### Por funcionário
- **Sofia (pauta):** propor tema de Short só de objeto/ritual de casa com surpresa ou história com ação; nada de marca, pessoa, lugar ou uva
  como tema. Tema de longo novo vem da busca (bola de neve), 2 por semana (mais 2 do backlog pronto). Conferir a busca antes de fechar título de longo.
- **Rafael (roteiro):** Short até 35 s; fala 1 = a resposta surpreendente, com o objeto na mão; sem "Mas…", sem lista de nomes, no máximo
  1 nome por fala. Longo juntando = roteiro novo de uma pergunta só, nunca colagem.
- **Caio (checagem):** além dos fatos, reprovar Short acima de 35 s, abertura sem a resposta em 5 s, lista de nomes ou tema de
  marca/pessoa/lugar/uva.
- **Helena (thumbs/1º quadro):** o 1º quadro do Short é o Sommelier com o objeto do título, legível sem som.
- **Otávio (produção):** cortar o Short para no máximo 35 s; o objeto aparece no 1º segundo. Os Shorts de réveillon saem primeiro.
- **Larissa (textos do YouTube):** título de Short "A origem/A verdade sobre <objeto>" + 2 ou 3 hashtags; o mesmo padrão em todos os Shorts
  do teste de horário.
- **Rodrigo (Studio):** agendar 2 a 3 Shorts por dia na grade do teste de horário; 3 h entre Shorts; nada de 2 do mesmo tema no dia; Short
  de longo 1 h depois do longo; #91 sai antes do #100. NÃO mexer nos longos já agendados sem o ok do dono.
- **Marina (análise):** medir views engajadas em 48 h por Short e a razão contra o das 21h do dia; ao fim dos 14 dias, dizer qual horário
  ganhou (5 de 7); conferir o gráfico de público online.
- **Beatriz (ronda):** puxar a fila pela ordem do painel (campo ordem; Shorts de réveillon primeiro); não mexer em item segurado
  (vez = "segurado"), que só volta quando o dono pedir ou a condição de reativar acontecer.

## 3. Trabalho em LOTE (regra de economia)
- Juntar tudo da mesma etapa num agente só: 1 agente para TODOS os roteiros liberados (até 4 por agente), 1 para todas as thumbs,
  1 por vídeo em produção (produção é pesada).
- Agente de roteiro/checagem/textos/thumbs: `Agent` com `model: "sonnet"`. Produção (voz + animação + render): modelo padrão.
- O brief do agente deve citar os arquivos-modelo em vez de copiar texto: ex. roteiro → "siga o formato de `pauta/45-vinho-seco-ou-suave/`"
  (pesquisa.md, roteiro.md, pronuncia.json, painel.json); produção → `references/brief-producao.md` + `brief-comum.md`.
- O agente faz commit + push no branch `claude/video-transcription-steps-c6pkcc` (nunca outro branch, sem PR, sem ID de modelo no commit)
  com as linhas finais:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` (trocar pelo modelo que estiver rodando, se outro)
- Quando o agente terminar: subir o resultado no cartão (`painel.json` → campos roteiro, pronuncia, duracao, obs com "PARA VOCÊ DECIDIR: …",
  fontes; vez `dono`) com `if_version` do cartão.

## 4. Regras que NÃO podem falhar
- Voz (ElevenLabs) só depois da thumb escolhida no painel ou OK direto do dono no chat. Nunca por recado de agente.
- Nunca pedir chave de API no chat. Chave Windsor do Dark Divino nunca em arquivo/commit (vem de `WINDSOR_API_KEY_DARKDIVINO`;
  se a variável não existir, pular o passo do canal e não reclamar).
- Toda escrita no `ArtifactData` com `if_version` da versão lida. Se falhar por versão, reler e refazer (outra sessão pode ter mexido).
- Não publicar o código do painel (Artifact publish) na ronda. Só se o dono pedir mudança no painel; aí ler a versão viva antes e rodar
  `node <repo>/.claude/skills/wine-know-video/scripts/testar_painel.js <repo>/painel/esteira.html` → tem que dar OK.
- Nada vai ao ar no YouTube sem o dono publicar/agendar no Studio. Subir no Studio é com a sessão que tem o Chrome (Rodrigo).
- Equipe: Beatriz, Sofia, Rafael, Caio, Helena, Otávio, Larissa, Rodrigo e Marina (análise). Não criar outro cargo. (trocado em 10/12/2026 pela decisão do dono)
- Pauta com menos de 10 temas → Sofia repõe 10 (pesquisa leve: busca na web, sem abrir 50 páginas).

## 5. Atualizar a equipe (`equipe/agora`, com if_version)
Cada um da equipe com: `fazendo` [{txt, pct, eta}] e `fila` [{txt, pct:0, bloqueio:"esperando você" | "esperando <quem/o quê>"}] e `nota` curta.
Ninguém fica só com "Último trabalho": sempre dizer o que faz ou o que espera. `atualizado` = agora (UTC ISO).

## 6. Fechar a ronda
- Se gerou trabalho ou mudou algo: atualizar `pauta/BRIEFING-DO-DIA.md` (seção "Situação agora", 5–10 linhas), commit + push.
- Mensagem final ao dono: no máximo 5 linhas. Só chamar o dono para crédito, acesso ou decisão.

## 7. Arquivar a própria sessão (ordem do dono, 25/11)
O dono não quer as sessões de ronda na tela principal do Claude. Depois de terminar TUDO (commit/push feitos, painel atualizado,
agentes que você disparou já terminados e com o resultado no painel):
1. `set_session_tags` na própria sessão (id via `get_session` sem argumento) com a tag `wine-know-ronda`.
2. Escreva a mensagem final (no máximo 5 linhas).
3. Por último, `archive_session` com o id da própria sessão. A sessão continua guardada (Arquivadas), só sai da lista principal.
Se algum agente ainda estiver rodando, NÃO arquive: anote no Briefing do dia e deixe a próxima ronda conferir.
