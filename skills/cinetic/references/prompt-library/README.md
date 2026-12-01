# Biblioteca de prompts de vídeo por código

Montada em 21/10/2026 a partir de 703 prompts públicos (awesome-opus5-5-videos, MIT), 15 do mg-styles-15 e o guia do lemo-opuscar.

Uso: antes de escrever um brief de vídeo (para mim mesma, um subagente ou outro agente), abrir esta página, escolher o exemplar mais próximo e montar o prompt no esqueleto abaixo. Os exemplares ensinam a forma; não copiar a peça.

## Anatomia que se repete nos melhores (6 blocos)

Só 94 dos 703 trazem o prompt inteiro, com mediana de ~1.800 caracteres. Os mais refeitos usam estes blocos, nesta ordem:

1. `<inputs>`: o que pedir antes de começar (nome, promessa em uma linha, 3-5 momentos de UI ou cenas, uma cor de acento, footage real que o dono tem, música com licença comercial e um drop claro).
2. `<direction>`: estética em 3-5 frases: o nível ("Dribbble-level", "Apple keynote"), uma ideia por plano, espaço vazio, **uma** cor de acento, **uma** fonte. Fecha com a **lista de proibidos**: `bouncy` (17 prompts), shake, lens flare, neon, partícula, RGB split, grid floor, fundo piscando, ponto final no texto da tela.
3. `<structure>`: a linha do tempo em **compassos/batidas** ("10 bars a 120 BPM, 2 s cada"; "54 beats, algo acontece em toda batida") ou em **palavras da narração** ("pendurar cada cena nos timestamps de palavra do faster-whisper"). Cada cena diz o que vira o quê.
4. `<build>`: a engenharia: um HTML, cada quadro é função pura de `seek(t)`, sem transição CSS nem timer; springs em forma fechada; footage como sequência JPEG ou all-intra (`-g 1`); render no Playwright com 3-8 subquadros + `tmix` = motion blur real; SFX posicionado pelo **pico medido**, não pelo início do arquivo; -14 LUFS; checar 20+ quadros antes do render cheio.
5. `<gotchas>`: armadilhas técnicas aprendidas (o bloco que mais vale a pena guardar, ver abaixo).
6. `<start>`: "Pergunte os inputs e me mostre o storyboard com todos os tempos na grade de batidas antes de escrever código."

Variantes: o prompt-estilo do mg-styles-15 (`mg15-template-de-estilo.md`: Style, Output fixo, rota técnica, semente criativa, **Signature features** que o júri cobra, How to work, Rules, Craft checklist) e o "manifesto de restrição" do `produto-premium-remotion.md` (regras numeradas do tipo "uma tomada = uma ideia", "a UI do produto é a heroína", "nada de efeito que existe só porque é bonito").

## Ideias de linguagem que mais aparecem
- **Uma forma, nenhum corte:** o mesmo elemento muda de tamanho, raio e cor de estado em estado; o conteúdo troca com um blur curto; um cursor real clica e arrasta pra causar cada mudança (`ui-uma-forma-sem-corte.md`, 8 remakes).
- **Tomada contínua:** cada cena nasce da anterior; objeto muda de forma em vez de fade/corte (texto vira botão, botão vira anel de progresso, anel vira produto). **Último quadro = primeiro quadro** quando é loop.
- **Objeto-condutor:** um ponto laranja, uma linha de lápis promovida três vezes, o ponto final da marca contendo o vídeo inteiro.
- **Cortado na voz:** cada cena pendurada na palavra falada; a palavra-chave sublinhada no momento em que é dita.
- **Footage real no beat:** parede de clipes com linha de scan e 3 vencedores, carrossel 3D, whip com motion blur para o clipe-herói.

## Armadilhas que valem a pena (dos `<gotchas>`)
- Passagem só parece suave se o último quadro da cena A é o primeiro da B: desenhe a cena que sai por baixo da transição.
- Inundação de cor precisa passar dos cantos e durar ~0,3 s, senão meia tela muda num quadro. Inundação que ainda recua quando a próxima cena começa lê como corte seco.
- `opacity`/`filter` num elemento `preserve-3d` achata e mostra as duas faces: anime o wrapper.
- Texto que troca dentro de uma forma que se transforma precisa de máscara própria.
- `python http.server` não faz seek em vídeo: use blob URL ou sequência de JPEG.
- Depois do render: procurar "pops" de um quadro (diferença entre quadros 3x maior que os vizinhos).

## Exemplares salvos (prompt original completo + link)
| Arquivo | Serve para |
|---|---|
| `ui-uma-forma-sem-corte.md` | Promo de app/SaaS |
| `keynote-tomada-continua.md` | Lançamento premium, tudo se transformando em tudo |
| `produto-premium-remotion.md` | Filme de produto em Remotion com o design system real (nossa stack) |
| `vertical-footage-real-no-beat.md` | Reel com clipes reais no beat |
| `trailer-poster-barulhento.md` | Trailer quadrado tipo pôster, Archivo 900, cores chapadas  |
| `filme-cortado-na-voz.md` | Peça guiada por narração (promo, explicação de tese) |
| `filme-de-marca-uma-ideia.md` | Filme de marca: um sentimento, uma ideia, material real |
| `showreel-conceito-objeto.md` | Conceito com objeto que evolui |
| `explainer-ui-real.md` | Explainer com estados reais da interface |
| `sistema-criativo-anuncios.md` | Sistema de anúncios: personas, 10 ângulos, 20 hooks, 12 conceitos (4 UGC, 4 demo, 2 comparação, 2 problema-solução) |
| `mg15-legenda-reality-hanazi.md` | Legenda cinética de reality em 9:16 sobre footage |
| `mg15-template-de-estilo.md` | Esqueleto de prompt-estilo |
| `juri-rubrica.md` | Júri independente: 7 eixos, nota 1-10, correções com timecode |

## Moldes (preencher e usar)

**A. Reel com foto/vídeo real e legenda cinética**
```text
<inputs> 3-6 fotos/clipes reais, a tese em uma frase, a palavra-gancho, áudio (narração própria ou trilha com licença) </inputs>
<direction> [tom da marca em 3 frases]. Rosto e pouca letra: no máximo 5 palavras por tela, uma fonte display, UMA cor de acento, branco e preto. Legenda em 3 camadas (preenchimento + contorno grosso + sombra), pop 0→1,15→1,0 em ~8 quadros, entra 2-3 quadros depois do som. Proibido: stock genérico, bouncy em tudo, partícula, lens flare, shake fora do impacto. </direction>
<structure> 9:16, 12-20 s, grade de batidas da trilha. Gancho no 1º meio segundo. Momento-herói a 60-75%. Quadro final segura ~1 s com micro-movimento. </structure>
<build> cinetic (Remotion ou HyperFrames), footage como sequência, motion blur por subquadros, SFX pelo pico medido, -14 LUFS, tempo de leitura: letras÷15+1,5 s. </build>
<gotchas> legenda nunca tampa o rosto; sujeito ≥ 1/3 da altura; nada de cor sobre a mesma cor. </gotchas>
<start> Storyboard com tempos na grade antes de codar. </start>
```

**B. Promo de app/sistema**: partir de `ui-uma-forma-sem-corte.md` + regras de `produto-premium-remotion.md`, com prints reais do produto e as cores/fontes da marca. Não inventar função que o produto não tem.
