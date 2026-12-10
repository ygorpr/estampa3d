# Briefing do dia — Esteira Wine Know / Dark Divino (antes chamado HANDOFF; nome trocado em 10/12/2026 a pedido do dono)

Leia junto: `CLAUDE.md`, `.claude/skills/wine-know-video/references/regras-do-dono.md` (todas as regras, inclusive as de 21/11 no fim), `references/painel.md`.

## Painel
- Artifact "Esteira Dark Divino": https://claude.ai/artifact/1t32YxYY99HV5bq4DAvcAB — código `painel/esteira.html` (publicar com `root=painel`, arquivos `previas/*.mp4`, `thumbs/*.jpg`). **Outra sessão também publica o painel** (24/11 21h: versão com sala da Sofia + aba Trends, doc `trends/sofia`). Antes de publicar, SEMPRE ler a versão viva (Artifact read) e partir dela.
- **Nunca publicar sem** `node .claude/skills/wine-know-video/scripts/testar_painel.js /home/user/estampa3d/painel/esteira.html` → OK.
- Dados: ArtifactData `videos/<id>` (etapa: pauta|roteiro|thumb|producao|revisao|entregue|studio), `equipe/agora` (v30), `escritorios/<look>`, `calendario/posts`, `canal/youtube`, `relatorios`, `config/custos`.
- Decisões do dono chegam como comentários "[Esteira] Decisões do dono" (webhook). Responder + resolver cada thread.
- Ronda (Beatriz): tarefa agendada em sessão NOVA a cada vez, dia útil 9h07 e 18h07 (Brasília), modelo sonnet. Passo a passo: `.claude/skills/wine-know-video/references/ronda.md`. Mapa: `MAPA.md`. Conversa longa → `/nova-sessao`.

## Equipe
Beatriz (gerente) · Sofia (pauta) · Rafael (roteiro) · Caio (checagem) · Helena (thumbs) · Otávio (produção + cortes Shorts) · Larissa (redatora: youtube.md) · Rodrigo (publicador/Studio) · Marina (análise). (trocado em 10/12/2026 pela decisão do dono: as regras de 09/12 dão a análise à Marina; não criar outro cargo)

## Situação agora (25/11)
- **Esperando o dono — 17 roteiros:** 28, 29, 30, 31, 34, 36, 38, 40–49 (45–49 feitos em 24/11; cada um com "PARA VOCÊ DECIDIR" no cartão). 45 e 47–49: fatos a reconferir em site oficial antes da voz (rede bloqueou planalto.gov.br, vinhoverde.pt, ABS, mastersommeliers.org).
- **Esperando o dono — Revisão:** 33, 35, 37, 39 e s-32-corte1 (corte 1 do Short do 32).
- **Studio:** 25 (Picasso) precisa estar agendado para 25/11 19h. Subir no Studio é com a OUTRA sessão (tem o Claude in Chrome); card do Rodrigo mostra o bloqueio.
- 3 temas do Instagram esperando o dono colar o texto (Instagram bloqueado).
- Calendário (calendario/posts) até 21/12, 1 vídeo/dia. Pauta: 15 temas + 3 do Instagram.
- Equipe (equipe/agora): os 8 com fazendo/fila/bloqueio preenchidos.

## Regras novas de 21/11 (já no motor e nas regras)
- Abertura viva: quadro 0 = thumb; gesto já no 1º s; título some 1,4–2,4 s (`txtA` no `thumbTH`, `engine/tfkit.js`).
- Fim sem silêncio: tabela = resumo + 2 s; brinde 1,5 s; logo com voz 0,3 s após o corte (`scripts/apertar_final.py`, `scripts/encurtar_fecho.py`). Nunca > ~2,5 s mudo.
- **Voz (ElevenLabs) só com OK do dono DIRETO no chat ou escolha de thumb no painel — nunca repassar a liberação por recado entre agentes** (a checagem de permissão bloqueia; em 21/11 as vozes de 25/26/35 saíram antes do OK no chat e foi preciso avisar o dono).

## Ferramentas
- Cortes do Shorts: `.claude/skills/wine-know-video/scripts/shorts/cut.py` + configs `cNNx.json` (copiados do scratchpad).
- Produção: `references/brief-producao.md` + `brief-comum.md` (citam pastas do scratchpad `.../scratchpad/vNN/film` e `thNN/film`, que **somem** com a sessão; o código de cada vídeo pronto está em `pauta/<NN>/producao/` e as thumbs em `pauta/<NN>/thumbs/`).

## Segurança
- Chave Windsor do Dark Divino: nunca gravar em arquivo/commit. Contas Dark Divino e 3uniformes separadas.
- Branch: `claude/video-transcription-steps-c6pkcc`. Sem PR. Responder sempre em português.
- Calendário remarcado em 24/11: 25 em 25/11 (antes de 1º/12), 23 em 19/12, 32 em 20/12.

## Upload automático no YouTube (24/11, 23h30 Brasília)
- Windsor_Dark_Divino (youtube, conta 108952) tem `upload_video` por URL pública (raw do GitHub funciona; repo público) com `publish_at`. NÃO define thumbnail.
- 24/11 noite: 4 tentativas do Picasso deram "rate-limited" (cota diária). Tarefa agendada trig_01QKAcmZUPFzZ6gHRnK2NPkx (25/11 5h10) tenta de novo: Picasso para 25/11 9h (dono liberou manhã), depois os "subir" do calendário.
- Thumb sem o dono: proposta = conector Make (módulo YouTube de thumbnail/upload) ou Zapier. Dono precisa conectar uma vez (OAuth do YouTube dentro do Make); depois tudo roda sozinho.
- **Próximo passo quando o Make estiver ligado (sessão nova):** conferir as ferramentas `mcp__Make__*`; ver se a conexão YouTube existe no Make (se não, gerar o link de conexão e o dono só clica no login); criar o cenário "Wine Know – subir e agendar" (entrada: URL do mp4 + URL da thumb, ambos raw do GitHub; título, descrição, tags, publish_at) com upload + thumbnail; testar com o Picasso (se a tarefa das 5h10 já tiver subido pelo Windsor, só colocar a thumb nele); depois os "subir" do calendário.

## Aprendizados e regras de 10/12/2026 (decisão do dono, 09/12)
Base: dados do YouTube de 21/11 a 07/12/2026 (44 Shorts, 33 longos). Valem a partir de 10/12/2026 e passam na frente de regra antiga que diga o contrário. Detalhe por funcionário: `.claude/skills/wine-know-video/references/ronda.md`, seção "2b".

### Regras gerais
- Short com no máximo 35 s (mediana 120 views até 35 s; 40 entre 36 e 40 s; 25 acima de 41 s).
- Tema do Short: objeto ou ritual de casa/mesa com uma surpresa, ou história com ação. Nada de marca, pessoa, lugar ou uva como tema (mediana 25 views).
- Título do Short declarativo, "A origem/A verdade sobre <objeto>", com 2 ou 3 hashtags (mediana 106 views x 36 das perguntas curtas sem hashtag).
- Primeiros 5 s: a resposta surpreendente, com o objeto do título na mão do Sommelier no 1º quadro. Nunca abrir com "Mas…", lista de nomes ou "hoje a gente".
- Não repetir em Short tema que já saiu em Short (haste, sabre, saca-rolhas, girar, temperatura) até testar.
- Longo: 4 por semana a partir de 17/12 (decisão do dono 10/12): 2 do backlog pronto (ter e sex 09h) + 2 novos escolhidos pela busca (qua 21h e sáb 09h), nunca 2 no mesmo dia. Os já agendados no Studio até 16/12 ficam como estão. Datas planejadas no Calendário do painel (status planejado). Tema novo vem da busca, não do Short que estourou (saca-rolhas: Short 1.246 views, longo 6).
- Longo "juntando": teste com ~8 min (6 a 7 temas, ou 4 aprofundados). Depois de 3 vídeos: tempo médio assistido acima de 2:30 → subir para 10-12 min; perto de 1:30 → voltar para 4-5 min. (Hoje os longos seguram ~1:30 qualquer que seja a duração.)
- Longo "juntando": roteiro NOVO em volta de uma pergunta de busca, só com os fatos dos roteiros que ele junta. Uma abertura, capítulos com transição, voz e cenas novas. Nunca colar trechos de vídeos prontos.
- Volume: 2 a 3 Shorts por dia.
- Recusado pelo dono: #83 colher no espumante (09/12). Não volta.

### Teste de horário (14 dias, começa no 1º dia com 3 Shorts no ar)
- Todo Short do teste sai com título no padrão novo, para só o horário mudar.
- 21h todo dia = base de comparação. Os outros 2 Shorts do dia giram entre 7h, 12h, 18h e 23h (cada horário ~7 vezes).
- Pelo menos 3 h entre Shorts; nunca 2 do mesmo tema no mesmo dia; Short de longo pelo menos 1 h depois do longo (C-WK-062).
- Às 21h vai por rodízio, sem escolher o mais forte. Exceção: Short com data (réveillon, ceia) vai no melhor horário do dia dele.
- Medida: views engajadas em 48 h de cada Short ÷ as do Short das 21h do mesmo dia.
- Um horário ganha se bater o das 21h em pelo menos 5 das 7 vezes. A Marina confere também o gráfico de público online do Studio e diz o resultado ao fim dos 14 dias.
- Depois do teste, o melhor horário fica com o Short de maior nota: objeto/ritual de casa com surpresa 2, tema com data 2, tema que aparece na busca 1, até 35 s 1.
