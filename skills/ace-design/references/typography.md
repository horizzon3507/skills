# Tipografia

## Famílias

| Função | Família | Pesos | Alternativas (nesta ordem) |
|---|---|---|---|
| Principal | **Geist** | 400, 500, 600, 700 | Inter, Helvetica Neue, Arial, system-ui, sans-serif |
| Serifada de apoio | **Geist Serif** (quando disponível) | 400, 600 | Lora, Georgia, serif |
| Monoespaçada | **Geist Mono** | 400, 500 | JetBrains Mono, ui-monospace, SFMono-Regular, Menlo, monospace |

```css
--font-sans: "Geist", "Inter", "Helvetica Neue", Arial, system-ui, sans-serif;
--font-serif: "Geist Serif", "Lora", Georgia, serif;
--font-mono: "Geist Mono", "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
```

A Geist é a fonte definida para a marca. Ela não acompanha esta skill. Quando o ambiente não tiver o arquivo da fonte, use a alternativa disponível (nas peças já entregues: Liberation Sans Bold para sans e Lora SemiBold para serifada) e informe ao usuário qual fonte foi usada. Se o usuário fornecer os arquivos da Geist, use-os e refaça as peças com texto.

Dentro do Fluxer, o texto das mensagens usa a fonte da própria plataforma. A Geist vale para peças gráficas: banners, imagens de status, manuais, apresentações e interfaces próprias.

## Escala

| Nível | Tamanho / altura de linha | Peso | Observação |
|---|---|---|---|
| Display | 48 / 56 px | 700 | Espaçamento entre letras −1% |
| Título | 32 / 40 px | 700 | |
| Subtítulo | 24 / 32 px | 600 | |
| Corpo | 16 / 24 px | 400 | |
| Pequeno | 14 / 20 px | 400 | |
| Legenda | 12 / 16 px | 500 | Espaçamento +1% |

Em banners de 1000 × 500 px, use 56 a 64 px para a chamada principal (700) e 24 a 28 px para a linha de apoio (500). Evite abaixo de 20 px, pois as imagens costumam ser reduzidas.

## Regras

1. **Capitalização de frase.** Nada de caixa-alta contínua. "Ace" sempre com A maiúsculo; "Ace Canary" com as duas iniciais maiúsculas.
2. **Cores de texto:** `#171717` sobre fundo claro; `#F1F1F1` sobre fundo escuro; texto secundário `#5B6475` sobre claro. O destaque de "online" usa `#1F9E60` no claro e `#34B878` no escuro. Nunca use o azul da marca em texto corrido.
3. **Alinhamento:** à esquerda em documentos; centralizado apenas em chamadas de banner.
4. **Medida:** até 70 caracteres por linha em texto corrido.
5. **Idioma:** português do Brasil, com acentuação correta, em tom formal nos documentos.
6. **Texto e Ace lado a lado:** o Ace fica à esquerda, o texto à direita, na mesma linha. A altura das maiúsculas do texto equivale a cerca de metade do diâmetro da esfera, com espaço entre os dois de cerca de um quarto do diâmetro. O texto nunca fica sobre a esfera.
7. **Assinatura de status:** "Ace online e estável", com "online" em verde e o restante em Ink.

## Exemplos de uso por peça

| Peça | Fonte e peso | Tamanho |
|---|---|---|
| Banner de status | Geist 700 (chamada) | 56–64 px |
| Manual de marca | Geist 700 títulos, 400 corpo | 40 / 20 px |
| Legendas de imagens | Geist 400 | 15 px |
| Comandos e IDs | Geist Mono 400 | 14–16 px |
