# ZapFast: figurinha na hora, áudio que toca sozinho, preview fiel da imagem
**Autor:** Evandro · **Data:** 2026-12-07 · **Porte:** médio · **Status:** em execução (código pronto; falta teste manual com conta real e PRs)

## 1. Objetivo
Três correções de percepção de velocidade e fidelidade no ZapFast (Rust/egui, MIT, `github.com/crmne/zapfast`; instalado aqui: `zapfast-bin` 0.21.3):
1. figurinha clicada aparece no chat no mesmo instante, com relógio, venha de favoritas, recentes ou histórico;
2. play num áudio não baixado mostra o progresso do download e começa a tocar sozinho quando termina;
3. o preview de uma imagem antes do envio mostra a imagem na qualidade em que o destinatário vai recebê-la.

## 2. Escopo
- Dentro: envio de figurinha (worker + app), botão do player de voz/áudio, preview de imagem colada (Ctrl+V) na tela de revisão.
- Fora: fila de envio offline (o projeto recusa envio offline com aviso, para texto também; ver P2); reaproveitar upload anterior da mesma figurinha (P3); decodificação de áudio em streaming (só entra se T5 medir atraso relevante); transparência perdida no envio (#792, bug de envio, não de preview); textos novos em `assets/i18n/` (regra do repo: PR não mexe em catálogo).

## 3. Critérios de aceite
- CA1: Conectado, quando clico numa figurinha (favorita, recente ou recebida), a bolha aparece no chat com relógio antes de qualquer upload começar. → teste no worker: após `send_sticker`, a mensagem `Delivery::Pending` já está no arquivo com o `media.path` da figurinha, sem esperar `client.upload`.
- CA2: Quando o upload e o envio terminam, a mesma bolha (mesmo id) troca o relógio pelo tique; se falham, a mesma bolha vira "Não enviada", sem bolha duplicada. → teste no worker para sucesso e falha (mesmo id, uma linha só).
- CA3: Figurinhas e textos enviados em sequência rápida chegam e aparecem na ordem do clique. → teste no worker com `send_turn`.
- CA4: Áudio não baixado mostra o ícone de play; clicar inicia o download, o anel mostra o percentual (`DownloadProgress`) e, ao terminar com o chat aberto, o áudio toca sem segundo clique. → teste no app: ação de play em áudio sem arquivo arma `voice_wanted`; `handle_media` com `Ok(path)` empurra `Action::PlayVoice`.
- CA5: Se o download falha ou troco de chat antes de terminar, nada toca e o anel vira o aviso de falha que já existe. → teste no app (falha limpa `voice_wanted`; chat fechado não toca, comportamento atual de `app.rs:6204`).
- CA6: Imagem colada de 3840×2160 mostra na tela de revisão uma textura com pelo menos a resolução em pixels físicos da área onde é desenhada (limitada ao tamanho original), não mais 1024 px fixos. → teste da função de preview com tamanho alvo + inspeção visual numa tela 4K com uma captura de texto miúdo.
- CA7: O preview reproduz o que o envio faz com a imagem: mesma resolução (o envio não reduz) e o mesmo descarte de transparência que `encode_jpeg` aplica (`to_rgb8`). → teste: pixel transparente no preview tem alfa 255 e o mesmo RGB que sai do `to_rgb8`.
- CA8: Suíte do projeto verde. → `cargo fmt --all --check && cargo clippy --locked --all-targets -- -D warnings && cargo test --locked --all-targets`.

## 4. Contexto verificado
Issues: nenhum issue aberto cobre os três pontos. Relacionados: #1097 (envio lento, aberto), #298/#405 (rate limit de figurinha, fechados), #364 (fila de 429, fechado), #411 → #511 (progresso de anexos, 0.21.0), #792 (transparência, aberto), #520 (recuperação de mídia, aberto). O `main` tem 173 commits depois da 0.21.3; nenhum trata disto.

Figurinha:
- `src/ui/picker.rs:1595` clique → `Action::SendSticker(path)`; `src/app.rs:9148-9158` → `Command::SendSticker`.
- `src/backend/worker.rs:12864-12916` `send_sticker`: nada é gravado antes do `tokio::spawn`; dentro dele lê o arquivo, chama `prepare_sticker` e `quoted_outbound`, e só então manda `Command::Outbound`.
- `worker.rs:14890-14942` `prepare_sticker`: `client.upload(..)` em todo envio, mesmo de favorita já em disco. **Causa da demora: a bolha nasce depois do upload.**
- `worker.rs:15281-15368` `file_outbound`: gera o id (`15308`) e monta a linha `Pending` (`15347`).
- `worker.rs:12985-13030` `outbound` → `store_message` (`6483`, regrava a linha se o id já existe, `6526`) → `send_outgoing` (`13294`).
- Padrão de referência: `send_text` (`worker.rs:10410-10470`) grava `Pending` com `store_message` (`10458`) antes de `tokio::spawn(send_outgoing(..))`. Ordem de envio: `send_turn` em `send_files` (`worker.rs:12560`).
- Teste existente: `app.rs:24381` `sending_a_sticker_consumes_the_pending_reply`.

Áudio:
- `src/ui/conversation.rs:12049-12069` `voice_player`: sem arquivo e sem download em curso, desenha botão **Download** que emite `Action::Download { manual: true }`; com download em curso, anel `waiting` com `download_fraction` (`2751`).
- `app.rs:8003` `Action::Download` só baixa; ninguém arma `voice_wanted` nesse caminho.
- `app.rs:6164-6215` `handle_media` já toca quando `voice_wanted` bate com o id e o chat está aberto; limpa em falha.
- Padrão de referência: `Action::PlayVideoWhenDownloaded` (`app.rs:8815-8819`) arma `video_wanted`; o mesmo existe para vídeo, falta para áudio. Teste-modelo: `app.rs:21525-21560`.
- Progresso: `worker.rs:11280-11291` emite `Event::DownloadProgress` por ponto percentual (o ETA calculado em `Progress` é descartado).
- Decodificação: `src/audio.rs:537-562` decodifica o arquivo inteiro numa thread antes de tocar (`src/voice.rs:23`).

Imagem:
- `src/backend/picture_edit.rs:21` `PREVIEW_SIDE = 1024`; `:24-49` reduz a imagem colada para 1024 px no lado maior (filtro Triangle). `app.rs:1119-1135` pede esse preview para colagens maiores que 1024 px. `src/ui/attachment_preview.rs:49-88` desenha essa textura no bloco e no palco. **Causa: numa tela 4K o palco estica 1024 px.**
- Envio: `worker.rs:14721-14760` `prepare_media` não redimensiona; JPEG passa intacto, PNG/WebP/BMP/TIFF vira JPEG qualidade 88 via `encode_jpeg` (`worker.rs:14420-14427`, `to_rgb8` descarta alfa).
- Arquivo do disco usa `widgets::file_image` (`src/ui/widgets.rs:299`) em resolução cheia: este caminho já é fiel (S1).
- Padrão de referência para decodificar no tamanho desenhado: `bounded_image::scaled_uri` / `widgets::scaled_image` (`widgets.rs:307`), commit `a4b5d95`.

## 5. Desenho
- **Figurinha otimista.** `send_sticker` passa a: (a) gerar o id com `client.generate_message_id()` antes do spawn; (b) ler largura, altura e animação do WebP localmente e gravar a linha `Pending` com `store_message`, `media.path` = arquivo da figurinha; (c) no spawn, só upload + proto; (d) `quoted_outbound`/`file_outbound` ganham `id: Option<String>` (None = gera, como hoje), então `Outbound` regrava a mesma linha; (e) falha envia `Command::Sent { id: <id gerado>, error }`, que marca a linha existente. Ordem via `send_turn`, como `send_files`. Descartado: faixa de upload (`Uploading`) que arquivos usam, porque você quer a bolha no chat, não uma faixa.
- **Áudio.** Nova `Action::PlayVoiceWhenDownloaded(String)`, espelho de `PlayVideoWhenDownloaded`: para vídeo em curso, arma `voice_wanted = (open_chat, id, now)`, `voice_chat = open_chat`. Em `voice_player`, o botão sem arquivo vira ícone Play (rótulo de acessibilidade continua "Download", string existente) e empurra `Download { manual: true }` + `PlayVoiceWhenDownloaded`. Anel e percentual já existem; nenhuma string nova.
- **Preview fiel.** `picture_edit::preview` recebe o lado alvo em pixels físicos (área do palco × `pixels_per_point`, arredondado a múltiplos de 64 como `bounded_image`, teto = tamanho original) em vez de `PREVIEW_SIDE` fixo, e aplica o mesmo descarte de alfa do envio. O palco pede um preview novo quando o alvo cresce (janela maximizada, outro monitor). O bloco pequeno continua usando o preview existente. Descartado: textura da imagem inteira sempre (33 MB por colagem 4K e upload de textura lento em colagem 8K).
- Mapa: modificar `src/backend/worker.rs`, `src/app.rs`, `src/model.rs` (nova `Action`), `src/ui/conversation.rs`, `src/backend/picture_edit.rs`, `src/ui/attachment_preview.rs`, `src/backend.rs` (`Command::PreparePicturePreview` ganha o lado alvo).

## 6. Restrições, riscos, suposições
- Restrições do repo (`AGENTS.md`): sem configuração nova, sem mexer em `assets/i18n/`, sem ampliar escopo; definição de pronto exige fmt, clippy `-D warnings` e testes.
- Risco: figurinha some do disco (desfavoritada) entre o clique e o upload → falha do upload marca "Não enviada"; aceitável.
- Risco: o tempo real até o destinatário continua sendo o do upload (CA1 resolve a espera visível, não a de rede). Reaproveitar upload é P3.
- Risco: preview maior gasta mais memória (palco 4K ≈ 33 MB RGBA por imagem em revisão); só o palco ativo usa o tamanho cheio.
- Reverter: cada parte é um commit independente.
- S1: seu caso de imagem 4K é colagem (Ctrl+V/captura). Se for arquivo do disco, o preview já é cheio e o sintoma é outro (reproduzir antes de T7).
- S2: `Command::Sent { id, error }` com id existente marca a linha como falha (como faz para texto). Confirmar em T1.
- P1 (decidida): casa no Gitea `evandro/zapfast` (todo repositório e contribuição fica salvo lá), espelho por push mirror no fork GitHub `edevbr/zapfast` (fork de verdade, exigido pelo PR), branch por correção, PR aberto no GitHub para `crmne/zapfast`.
- P2 (recomendação, aguardando ok): offline continua recusando com aviso, como o texto.
- P3 (recomendação, aguardando ok): reaproveitar upload anterior fica para uma segunda etapa.

## 7. Microtasks

### T1 · teste: figurinha grava Pending antes do upload · N3
- Serve: CA1, CA2
- Depende de: nenhuma
- Arquivos: modificar `src/backend/worker.rs` (módulo de testes)
- Padrão de referência: testes com `worker.store_message` em `worker.rs:22057`; cliente simulado usado nos testes de `send_text`
- Fazer: testes `a_sticker_shows_pending_before_upload`, `a_sent_sticker_keeps_its_row`, `a_failed_sticker_marks_its_row`; confirmar S2.
- Pronto quando: os três compilam e falham pelo motivo certo.
- Verificar: `cargo test --locked -p zapfast sticker` → 3 falhas esperadas
- [x] feito (testes escritos junto com a implementação: `stage_sticker` é função nova)

### T2 · figurinha otimista no worker · N3
- Serve: CA1, CA2, CA3
- Depende de: T1
- Arquivos: modificar `src/backend/worker.rs` (`send_sticker` 12864, `prepare_sticker` 14890, `quoted_outbound` 15171, `file_outbound` 15281 e seus chamadores)
- Fazer: desenho §5 item 1; `send_turn` como `send_files:12560`.
- Pronto quando: T1 verde; `app.rs:24381` verde; nenhuma linha duplicada.
- Verificar: `cargo test --locked -p zapfast sticker` → ok
- [x] feito

### CP1 · após T1–T2 · N0
- Verificar: `cargo clippy --locked --all-targets -- -D warnings && cargo test --locked --all-targets`; build local e clicar figurinha favorita, recente e recebida num chat de teste: bolha imediata com relógio, depois tique.

### T3 · teste: play em áudio não baixado toca ao terminar · N2 [P]
- Serve: CA4, CA5
- Depende de: nenhuma
- Arquivos: modificar `src/app.rs` (testes)
- Padrão de referência: `app.rs:21525-21560`
- Fazer: `playing_an_undownloaded_voice_plays_it_once_fetched` (ação → `handle_media` Ok → `Action::PlayVoice`), `a_failed_fetch_plays_nothing`, `leaving_the_chat_plays_nothing`.
- Pronto quando: compilam (com a variante `Action::PlayVoiceWhenDownloaded` já declarada e sem efeito) e o primeiro falha.
- Verificar: `cargo test --locked -p zapfast voice` → falha esperada no primeiro
- [x] feito

### T4 · PlayVoiceWhenDownloaded e botão Play · N2
- Serve: CA4, CA5
- Depende de: T3
- Arquivos: modificar `src/model.rs` (variante de `Action`), `src/app.rs:8815` (braço novo ao lado de `PlayVideoWhenDownloaded`), `src/ui/conversation.rs:12051-12069`
- Fazer: desenho §5 item 2; ícone `Icon::Play`, rótulo existente "Download".
- Pronto quando: T3 verde; nenhuma string nova em `gettext`.
- Verificar: `cargo test --locked -p zapfast voice` → ok
- [x] feito

### T5 · medir decodificação de voz · N1 [P]
- Serve: CA4 (decide se entra streaming)
- Depende de: nenhuma
- Fazer: teste ignorado ou exemplo que mede `voice::decode` em OGG/Opus de 1, 5 e 30 min no build release.
- Pronto quando: tabela com os tempos no §8. Abaixo de 150 ms em 5 min: streaming fica fora.
- Verificar: `cargo test --release --locked decode_bench -- --ignored --nocapture`
- [x] feito parcialmente: estimativa com ffmpeg/libopus (ver §8); medição com o decodificador do ZapFast em release fica para quando decidirmos o streaming

### CP2 · após T3–T5 · N0
- Verificar: suíte + clique em áudio não baixado de 1 min e de 20 min: anel com percentual e play automático.

### T6 · teste: preview no tamanho desenhado e sem alfa · N2 [P]
- Serve: CA6, CA7
- Depende de: nenhuma
- Arquivos: modificar `src/backend/picture_edit.rs` (testes)
- Fazer: `preview(3840, 2160, rgba, alvo=2560)` tem lado maior 2560; alvo 8000 → 3840 (teto original); pixel com alfa 0 sai com alfa 255 e o RGB de `to_rgb8`.
- Pronto quando: falham contra a função atual.
- Verificar: `cargo test --locked -p zapfast picture_edit` → falhas esperadas
- [x] feito

### T7 · preview com lado alvo do palco · N3
- Serve: CA6, CA7
- Depende de: T6; S1 confirmada
- Arquivos: modificar `src/backend/picture_edit.rs:21-49`, `src/app.rs:1119-1135`, `src/ui/attachment_preview.rs:49-88` (+ `Command::PreparePicturePreview` em `src/backend.rs`)
- Padrão de referência: `bounded_image::scaled_uri` (passo de 64 px)
- Fazer: desenho §5 item 3; pedir preview novo só quando o alvo cresce; bloco pequeno mantém o atual.
- Pronto quando: T6 verde; colar captura 4K e comparar texto miúdo no palco com o arquivo enviado aberto no visualizador: mesma nitidez.
- Verificar: `cargo test --locked -p zapfast picture_edit` → ok + inspeção visual
- [x] feito (falta a inspeção visual numa tela 4K)

### CP3 · fechamento · N0
- Verificar: os seis comandos da definição de pronto (`AGENTS.md:836-841`) + CA1–CA7 à mão no build release.

## 8. Registro
2026-12-07 — spec criada a partir do código em `main` 3e4650c.
2026-12-07 — P1 decidida pelo Evandro: Gitea como casa, espelho no fork GitHub edevbr, PR pelo GitHub.
2026-12-07 — S2 confirmada: `Command::Sent { id, error }` marca a linha existente (`worker.rs` handler de `Sent`).
2026-12-07 — Desvio: `outbound` sem cliente passou a marcar como falha a linha já mostrada (sem isso a figurinha ficaria com relógio para sempre se a conexão caísse durante o upload).
2026-12-07 — Desvio: o preview de imagem colada mostra a cor "escondida" sob pixel transparente, como o JPEG enviado mostra (`to_rgb8`); o teste antigo que garantia o contrário foi trocado por um que compara com a conversão do envio. Ligado ao #792.
2026-12-07 — T5: ffmpeg/libopus mono 32 kbit/s, 1 thread, com build em paralelo (números inflados): 1 min 0,86 s; 5 min 1,73 s; 30 min 11,6 s (inclui abertura do ffmpeg). Passa do limite de 150 ms em 5 min: decodificação em blocos se justifica para áudios longos; proposta como próximo passo.
2026-12-07 — Verificação: `cargo fmt --check`, `clippy -D warnings` (padrão e `--all-features`), `cargo test --all-targets --all-features` (lib 2799 ok, 0 falhas). Cada branch `fix/*` compila sozinha com `cargo check --all-targets --all-features` sem avisos.
2026-12-07 — Branches: `fix/sticker-shows-at-once` 2dfbfa7, `fix/voice-plays-once-fetched` 9575c8e, `fix/pasted-preview-as-sent` 13a3133; juntas em `evandro/fixes` 84ee7f5. Gitea `evandro/zapfast` → espelho `edevbr/zapfast`.
