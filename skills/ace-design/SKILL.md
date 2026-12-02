---
name: ace-design
description: Sistema de design do Ace, a identidade visual do bot Ace para o Fluxer (e também mascote), incluindo a variante laranja Ace Canary. Use sempre que o pedido envolver o Ace visualmente, mesmo sem citar "design" - avatar, banner, emoji, ícone, status online/erro/instável, expressões, animação, GIF/APNG, vídeo de motion, mensagem ou embed do bot, manual de marca, documento, slide ou código de interface com a marca Ace. Define função do Ace, cores, regra dos olhos, 15 expressões, estados, tipografia (Geist), movimento e especificações técnicas, e traz um renderizador oficial para gerar o Ace em qualquer expressão e cor.
---

# Design do Ace

O Ace é uma esfera chapada com dois olhos e sem boca. Toda a expressividade vem dos olhos. A função principal do Ace é ser a identidade visual do **bot Ace no Fluxer** (avatar, banners, emojis, mensagens e indicadores de status). O uso como **mascote** (comunidade, divulgação, material de apoio) é secundário e segue exatamente as mesmas regras. Quando houver dúvida entre os dois contextos, trate como bot: sobriedade, clareza e consistência vêm antes de personalidade.

## Regras que não mudam

Estas regras existem para o Ace continuar reconhecível em qualquer tamanho e em qualquer peça. Se o pedido do usuário as contrariar, aponte o conflito antes de produzir.

1. **Forma:** esfera inteira, sem boca. Nenhum contorno, sombra, degradê ou brilho dentro da esfera. A sensação de volume vem somente da perspectiva dos olhos sobre a esfera.
2. **Olhos com uma única cor, padronizada:** Eye White `#F1F1F1`, em todas as expressões, cores e estados. Nunca use olhos pretos, coloridos ou com contorno.
3. **A cor da esfera indica o estado.** Azul `#648DE5` é o Ace padrão; verde, vermelho e cinza indicam online, erro e instável.
4. **Ace Canary** é a variante laranja: apenas as cores da família azul são trocadas por laranja (`#F5841F`). As cores de estado permanecem iguais.
5. **No mesmo desenho, o Ace central e os Aces das faixas laterais usam a mesma cor de estado.**
6. **Texto formal e profissional** em manuais, guias e documentos: sem gírias nem apelidos. Use "faixas laterais", não termos coloquiais. Português do Brasil, com acentuação correta.

## Cores essenciais

| Uso | Nome | Hex |
|---|---|---|
| Ace padrão | Ace Blue | `#648DE5` |
| Ace Canary | Canary Orange | `#F5841F` |
| Olhos (sempre) | Eye White | `#F1F1F1` |
| Fundo escuro e texto | Ink | `#171717` |
| Estado online | Online | `#34B878` (texto em fundo claro: `#1F9E60`) |
| Estado erro/offline | Error | `#E53E3E` |
| Estado instável | Unstable | `#8C919A` |

Paleta completa, variações Canary e gradientes: `references/colors.md`. Tokens prontos em `assets/cores/` (CSS e JSON).

## Como produzir uma peça

1. **Identifique o contexto:** bot no Fluxer ou mascote? Ace azul ou Canary? Qual estado (online, erro, instável) ou expressão?
2. **Escolha a expressão** pelo significado, não pela estética. A tabela de usos está em `references/expressions.md` (15 expressões; "instável" é a 15ª).
3. **Gere o Ace com o renderizador oficial** em vez de redesenhar à mão:
   ```bash
   python scripts/render_ace.py --expr normal --color "#648DE5" --size 512 --out ace.png
   python scripts/render_ace.py --expr instavel --color "#8C919A" --bg "#171717" --out ace-instavel.png
   python scripts/render_ace.py --sheet --color "#F5841F" --out folha-canary.png
   ```
   Ele desenha os olhos sobre a esfera, com a geometria exata do kit. Em animações, importe `render_ace.draw_ace` e varie `gaze` e a expressão quadro a quadro. Os PNGs prontos (azul) ficam em `assets/`.
4. **Aplique tipografia e layout** conforme `references/typography.md` (Geist; sentence case; contrastes).
5. **Aplique movimento** conforme `references/states-and-motion.md` quando a peça for animada.
6. **Confira os limites da plataforma** em `references/fluxer.md` (tamanhos, formatos, peso máximo dos emojis).
7. **Verifique antes de entregar** (lista abaixo).

## Lista de verificação

- Os olhos estão em `#F1F1F1` e a esfera inteira aparece, sem corte indevido?
- Não há boca, contorno, sombra, brilho ou degradê na esfera?
- A cor da esfera corresponde ao estado (e ao Canary, se for o caso)?
- Texto em Geist (ou alternativa documentada), em capitalização de frase, com contraste adequado?
- A peça cabe no tamanho e no peso exigidos (emoji: 512 × 512 px, 128 × 128 px recomendado)?
- Em animações: loop contínuo, sem salto entre o último e o primeiro quadro?
- Linguagem formal e sem gírias em qualquer texto de manual ou documento?

## Referências (leia só o que for necessário)

- `references/colors.md`: paleta completa, Canary, gradientes, regras de uso.
- `references/typography.md`: famílias, escala, regras, contrastes e uso por tipo de peça.
- `references/expressions.md`: as 15 expressões, significado e uso no bot, e como criar novas (skill `ace-expression-creator`).
- `references/states-and-motion.md`: estados, princípios e parâmetros de movimento, taxas de quadros.
- `references/fluxer.md`: especificações técnicas e recomendações para o Fluxer.
- `scripts/render_ace.py`: renderizador oficial (`--list` mostra as expressões).
- `assets/`: logo (SVG e PNG), 15 expressões em PNG, emojis e tokens de cor.
