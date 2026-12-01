# Kit de vídeo no Claude Code

Pacote para fazer vídeos curtos para o Instagram (reels 9:16) direto no Claude Code: vídeo animado explicativo e vídeo seu falando para a câmera, editado sozinho.

Você não precisa saber programar. Você pede em português o vídeo que quer, e o Claude Code monta, renderiza e te devolve o arquivo .mp4.

---

## O que vem no kit

| Ferramenta | Para que serve | Exemplo de pedido |
|---|---|---|
| **diretor-de-video** | A porta de entrada. Lê seu pedido, escolhe a ferramenta certa abaixo, escreve o roteiro (gancho, corpo, chamada final) e confere o vídeo antes de entregar | "Faz um reel explicando por que a fundação é a etapa mais cara de errar" |
| **hyperframes + cinetic** | Vídeo animado com tipografia grande, cartões, ícones e gráficos no ritmo da música. É o explicativo padrão | "3 erros que encarecem uma obra, em vídeo animado" |
| **handdraw-skill** | Quadro branco: o desenho vai se fazendo na tela, com narração grátis | "Explica as etapas de uma obra em quadro branco" |
| **manim** | Número, gráfico e conta animados | "Mostra em gráfico quanto custa corrigir um erro de projeto em cada fase da obra" |
| **ffmpeg-skill** | Edita o vídeo que você gravou: corta pausa, põe legenda que acompanha a fala e exporta em 9:16 | "Corta as pausas deste vídeo e põe legenda: ~/Downloads/gravacao.mp4" |
| **ghost-editor** | Editor completo de vídeo falado: escolhe a melhor tomada de cada frase, corta erro e pausa, põe legenda que não cobre o rosto, animações e efeitos. **Só funciona em Mac com chip Apple (M1 ou mais novo)** | "Edita este vídeo em Clean OS: ~/Downloads/gravacao.mov" |
| **claude-video-vision** | Faz o Claude "assistir" um vídeo. Serve para copiar a estrutura de um reel que deu certo, e para o Claude conferir o próprio vídeo antes de entregar | "Assiste este reel e me diz por que ele prende: <link>" |

Todas são gratuitas e de código aberto (licenças MIT e Apache-2.0). Os autores originais estão listados no fim deste arquivo.

---

## Como instalar (uma vez só)

**Antes:** você precisa ter o Claude Code instalado e funcionando (https://claude.com/claude-code).

1. Abra o Claude Code numa pasta onde você vai guardar seus vídeos (por exemplo, crie uma pasta `videos` nos Documentos e abra o Claude Code nela).
2. Cole esta mensagem e aperte Enter:

```text
Instala o kit de vídeo: clona https://github.com/<DONO>/kit-video-claude-code numa pasta temporária, lê o arquivo INSTALAR.md e segue ele passo a passo, me perguntando só o que precisar. No fim, me mostra o resultado da verificação.
```

3. O Claude vai pedir permissão para rodar alguns comandos e, em um ou dois momentos, pode pedir que você digite alguma coisa (por exemplo, a sua senha do computador para instalar um programa). É normal.
4. Ele vai te pedir para digitar dois comandos que só você pode digitar (instalação do plugin que assiste vídeo). Ele te diz exatamente quais.
5. No fim, **feche e abra o Claude Code de novo** para ele enxergar as ferramentas novas.

Leva entre 15 e 40 minutos, dependendo da internet. A maior parte é download.

---

## Como usar no dia a dia

Só peça o vídeo. A skill **diretor-de-video** entra sozinha. Alguns pedidos que funcionam bem:

- "Faz um reel animado de 30 segundos: por que barato sai caro em impermeabilização."
- "Quero um quadro branco explicando a diferença entre laje maciça e laje nervurada."
- "Gravei este vídeo falando, corta as pausas e põe legenda: ~/Downloads/IMG_2041.mov"
- "Assiste este reel que viralizou e faz um roteiro com a mesma estrutura para a minha empresa: <link do Instagram>"
- "Faz um gráfico animado mostrando o custo por m² subindo nos últimos 5 anos" (passe os números, ele não inventa dado)

**Dicas que fazem diferença:**

- Comece pedindo **o roteiro primeiro** ("me mostra o roteiro antes de fazer o vídeo"). Corrigir texto é rápido; refazer vídeo demora.
- Diga sempre **o tom** ("didático", "provocativo", "sério") e **a duração** (reel bom tem entre 20 e 45 segundos).
- Mande **sua marca uma vez**: logo (arquivo .png), cores e fonte. Diga "salva isso como a minha marca para todos os vídeos".
- Para gravar: celular em pé, luz de frente (janela na sua frente, não atrás), microfone de lapela se tiver. Errou a frase? Repete a frase inteira e segue, o editor escolhe a melhor.

---

## Se algo der errado

Cole o erro no Claude Code e diga "deu este erro no kit de vídeo, resolve". Problemas conhecidos estão no fim do `INSTALAR.md`, e o Claude lê esse arquivo.

---

## Créditos (autores originais)

| Ferramenta | Repositório | Licença |
|---|---|---|
| HyperFrames | github.com/heygen-com/hyperframes | Apache-2.0 |
| cinetic | github.com/Leonxlnx/cinetic | MIT |
| HandDraw-Skill | github.com/ToBeWin/HandDraw-Skill | MIT |
| manim_skill | github.com/adithya-s-k/manim_skill | MIT |
| ffmpeg-skill | github.com/kajisho5/ffmpeg-skill | MIT |
| ghost-editor | github.com/kurbaitaev/ghost-editor | MIT |
| claude-video-vision | github.com/jordanrendric/claude-video-vision | MIT |

Este kit não copia o código dessas ferramentas: o instalador baixa cada uma direto do autor. O que é deste repositório é a skill `diretor-de-video` e o roteiro de instalação.
