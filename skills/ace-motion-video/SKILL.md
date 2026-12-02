---
name: ace-motion-video
description: Cria vídeos de motion design com o Ace (o bot Ace do Fluxer) sincronizados com a batida de uma música - análise de BPM, grade de batidas e drop, estrutura de subida, silêncio, drop e saída, render dos quadros, junção do áudio e conferência da sincronia. Use sempre que o usuário pedir um vídeo, motion, animação em MP4 ou "edit" com o Ace, principalmente com música ("faz um vídeo do Ace no drop dessa música"), versões Canary, formatos vertical, quadrado ou horizontal, ou quando precisar achar o BPM/drop de uma faixa.
---

# Vídeos de motion do Ace

Um bom vídeo com música depende de **três coisas medidas, não adivinhadas**: o BPM, a fase da grade de batidas (onde cai uma batida de verdade) e o instante do drop. Esta skill traz as ferramentas para medir, renderizar o vídeo ancorado nesses valores e conferir a sincronia antes de entregar.

As regras de marca (cores, olhos `#F1F1F1`, sem sombra, Ace Canary) vêm da skill `ace-design`; as expressões usadas aqui são as 15 do kit (veja `ace-expression-creator` para criar novas). O Ace do centro e os mini Aces usam a cor da marca (azul `#648DE5` ou Canary `#F5841F`).

## Fluxo

1. **Medir a música** (se o usuário enviou uma faixa):
   ```bash
   python scripts/analyze_audio.py musica.mp3 --json analise.json
   ```
   Saem o BPM, a batida-base da grade e até 5 candidatos a drop (`t_ataque` = primeiro ataque forte; `t_grade` = alinhado à grade). Se o usuário disser qual drop quer (o primeiro, o mais forte, um tempo específico), use esse; senão, explique a escolha. Se o BPM parecer metade ou o dobro do esperado, rode com `--min-bpm` e `--max-bpm` ajustados.
2. **Conferir de ouvido** antes de renderizar. O clique sobreposto revela erro de fase que os números não mostram:
   ```bash
   python scripts/sync_check.py --audio musica.mp3 --bpm 167.6 --beat 4.52 --start 0 --dur 20 --out sync.mp4
   ```
   Se o clique cair antes ou depois do kick, ajuste `--beat` (fase) ou o `--bpm`. Peça ao usuário para ouvir se você não tiver como verificar o áudio.
3. **Renderizar**:
   ```bash
   python scripts/render_video.py --bpm 167.6 --drop 4.52 --audio musica.mp3 --out ace.mp4 --preview folha.png
   ```
   Sem `--audio`, o vídeo sai silencioso. Opções: `--size 1080x1080` (padrão), `1920x1080` (horizontal) ou `1080x1920` (vertical); `--color "#F5841F"` para Canary; `--drop-beats` (duração do drop, padrão 32 batidas); `--no-minis` para uma cena mais limpa.
4. **Ver o resultado**: abra a folha de contato (`--preview`) e confirme subida, silêncio, flash do drop, grade de minis e saída. Olhe os quadros; não presuma.
5. **Entregar** o MP4 e informe o BPM e o instante do drop usados, para o usuário poder pedir ajustes.

## Estrutura do vídeo

Tudo é ancorado no instante do drop `TD` e na batida `b = 60/BPM`:
1. **Subida** (0 → TD − meia batida): o Ace cresce, treme cada vez mais, o olhar acelera e anéis saem do corpo a cada batida real.
2. **Silêncio** (meia batida): tela preta com só os olhos. É a pausa que dá peso ao drop.
3. **Drop** (32 batidas por padrão): flash único, o Ace pulsa a cada kick, grade de mini Aces rola na diagonal e muda de olhar e expressão a cada batida, anéis, e o fundo alterna entre escuro e claro de 4 em 4 batidas.
4. **Saída** (1 batida): o Ace sorri, encolhe e a tela escurece.

Detalhes e o porquê de cada escolha: `references/scenes.md`.

## Regras importantes

- **Direitos autorais:** a música é do usuário. Não inclua o áudio em kits, pacotes ou pastas de marca; entregue a versão **sem áudio** como padrão e a versão com áudio só para o próprio usuário que enviou a faixa.
- **Segurança visual:** não crie estroboscópio. O flash do drop é único e decai rápido; os pulsos seguintes são baixos (≤ 12% de branco) e o fundo só alterna a cada 4 batidas. Acima de 175 BPM o script reduz ainda mais. Veja `references/export.md`.
- **Medir primeiro.** Nunca use um BPM "típico do gênero" como se fosse o da faixa. Há faixas com versões diferentes e ritmo sincopado.
- **Dimensões pares** (H.264 em yuv420p exige largura e altura pares).
- Avise o usuário quando o BPM ou o drop forem estimativas e ofereça refinar com ele (por exemplo, outro drop da mesma faixa).

## Referências

- `references/audio-sync.md`: como o BPM, a fase e o drop são medidos, e como corrigir erros de sincronia.
- `references/scenes.md`: receitas de cena, tempos, easings e parâmetros.
- `references/export.md`: formatos, ffmpeg, áudio, fade, tamanhos e segurança visual.
- `references/quality.md`: lista de verificação e armadilhas.
- `scripts/`: `analyze_audio.py`, `sync_check.py`, `render_video.py` e `ace_expr.py` (motor de olhos). `assets/expressions.json`: as 15 expressões.
