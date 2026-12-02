---
name: ace-expression-creator
description: Metodologia e ferramentas para criar expressões novas do Ace (o bot Ace do Fluxer), estáticas ou animadas - desenho dos olhos sobre a esfera, transições (morph, troca por piscada), tremor, olhar com mola, loops contínuos, exportação em PNG, GIF e APNG e validação. Use sempre que o usuário pedir uma expressão nova do Ace, uma variação de olhos, uma animação de expressão, um emoji animado, um morph entre expressões, uma folha de expressões ou a correção de uma expressão existente, mesmo que ele diga só "faz o Ace com cara de ...", "anima o Ace", "cria mais uma expressão" ou "o Ace piscando e mudando de olhos".
---

# Criador de expressões do Ace

O Ace é uma esfera sem boca: **toda a emoção está nos dois olhos**. Criar uma expressão é desenhar formas de olho sobre a superfície da esfera, em perspectiva, e conferir se ela continua legível quando o olhar se move e quando a imagem fica pequena. Esta skill reúne o método e um motor que transforma uma especificação JSON em PNG, GIF ou APNG.

As regras de marca (cores, estados, tipografia, plataforma) pertencem à skill `ace-design`. Se ela estiver disponível, siga-a. As três regras abaixo valem sempre, porque o validador as confere:

1. Olhos com **uma única cor: `#F1F1F1`**. Nada de olhos pretos, coloridos ou com contorno.
2. **Sem boca, sobrancelhas, lágrimas ou acessórios.** Só formas de olho: cápsulas, traços, pontos, arcos, símbolos.
3. Esfera **chapada**: sem sombra, brilho, contorno ou degradê. A cor da esfera indica o estado.

## Fluxo de trabalho

1. **Defina a intenção** em uma frase: qual emoção, quando o bot a usa e em que estado de cor. Se já existir uma das 15 expressões que cumpra o papel, proponha reutilizá-la em vez de criar outra (`assets/specs/expressions.json`).
2. **Escolha as primitivas** e escreva o spec JSON (modelo em `assets/templates/new-expression.json`; guia em `references/primitives.md`). Parta da expressão existente mais parecida e altere o mínimo.
3. **Renderize e confira a robustez**, não só o quadro frontal:
   ```bash
   python scripts/create_expression.py static --specs minha.json --id minha_expressao --color "#648DE5" --out e.png
   python scripts/create_expression.py check  --specs minha.json --id minha_expressao --out check.png
   ```
   O `check` mostra a expressão em 5 direções de olhar e em 128, 64 e 32 px. **Olhe a imagem**: a perspectiva deforma formas assimétricas e o olho pode sumir atrás do horizonte da esfera.
4. **Ajuste** até a expressão ficar legível a 32 px e distinta das 15 existentes (`sheet` gera a folha comparativa). Problemas comuns e correções: `references/quality.md`.
5. **Se for animada**, descreva a animação em JSON (`references/animation.md`) e gere:
   ```bash
   python scripts/create_expression.py animate --specs ../assets/specs/expressions.json,minha.json --anim minha_anim.json --color "#648DE5" --out anim.apng
   ```
   Use APNG quando precisar de fundo transparente e GIF para compatibilidade (transparência de 1 bit). Confira quadros-chave da animação em uma folha de contato, não apenas o primeiro quadro.
6. **Valide**:
   ```bash
   python scripts/validate_expression.py anim.apng --ball "#648DE5" --emoji
   ```
   Corrija qualquer FALHA antes de entregar. ATENÇÃO exige julgamento.
7. **Entregue** o PNG/GIF/APNG, o spec JSON e uma linha de uso ("quando o bot usa esta expressão"). Se a skill `ace-design` estiver em uso, indique que a expressão nova deve entrar em `scripts/render_ace.py` e em `references/expressions.md` dela, com a numeração seguinte (a 15 é a instável).

## O que ler quando

- `references/method.md`: o raciocínio de design (intenção, silhueta, simetria, escala, perspectiva). Leia ao criar uma expressão do zero.
- `references/primitives.md`: formato do spec, unidades, espelho e exemplos de cada primitiva.
- `references/animation.md`: formato de animação, receitas (olhar, piscada, morph, troca, tremor), tempos e loops.
- `references/quality.md`: lista de verificação e armadilhas já encontradas.

## Princípios que guiam as decisões

- **Silhueta primeiro.** Se a expressão não é reconhecível só pela forma branca sobre a esfera, a cor ou o movimento não vão salvá-la.
- **Escolha pelo significado**, com nomes formais em português do Brasil ("irritado", não apelidos), e um uso claro no bot.
- **Movimento tem física.** O olhar chega com mola e assenta; as piscadas são irregulares; toda troca de expressão passa por um morph ou por uma piscada, nunca por um corte seco (exceto no estado instável, onde o corte é o efeito).
- **Loops fecham.** O último quadro leva ao primeiro; a mola é simulada por três ciclos para isso.
- **Mostre o resultado.** Sempre visualize as imagens geradas antes de dizer que ficou bom.
