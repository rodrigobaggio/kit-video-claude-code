# Kit de vídeo no Claude Code

Pacote com 14 skills para fazer vídeos curtos para Instagram, TikTok e Shorts (formato vertical 9:16) direto no Claude Code: vídeo animado explicativo, quadro branco, ilustração animada, vídeo seu falando para a câmera editado sozinho, cortes de vídeo longo, trilha e efeitos sonoros.

Serve para qualquer negócio. Você não precisa saber programar: pede em português o vídeo que quer, e o Claude Code monta, renderiza e te devolve o arquivo .mp4.

---

## O que vem no kit

Todas as skills estão na pasta `skills/`, prontas para usar.

### Para criar vídeo sem gravar nada

| Skill | Para que serve | Exemplo de pedido |
|---|---|---|
| **diretor-de-video** | A porta de entrada. Lê seu pedido, escolhe a skill certa, escreve o roteiro (gancho, corpo, chamada final) e confere o vídeo antes de entregar | "Faz um reel explicando os 3 erros mais comuns de quem contrata [seu serviço]" |
| **hyperframes + cinetic** | Vídeo animado com tipografia grande, cartões, ícones e gráficos no ritmo da música | "Faz um vídeo animado de 30 segundos sobre por que barato sai caro" |
| **handdraw-skill** | Quadro branco: o desenho vai se fazendo na tela, com narração grátis | "Explica o passo a passo do nosso atendimento em quadro branco" |
| **anidoodle** | Ilustração e animação desenhada em código, em 32 estilos, com narração e legenda | "Faz uma animação ilustrada, estilo desenho, contando a história de um cliente" |
| **manim-composer + manimce-best-practices** (opcional) | Gráfico, número e conta animados | "Mostra em gráfico animado quanto o cliente economiza em 12 meses" |

### Para editar o que você gravou

| Skill | Para que serve | Exemplo de pedido |
|---|---|---|
| **ffmpeg-skill** | Corta pausa, põe legenda que acompanha a fala, ajusta volume e exporta no formato de cada rede | "Corta as pausas deste vídeo e põe legenda: ~/Downloads/gravacao.mp4" |
| **ghost-editor** (opcional, **só Mac com chip Apple M1 ou mais novo**) | Editor completo: escolhe a melhor tomada de cada frase, corta erro e pausa, legenda que não cobre o rosto, animações e vários estilos de edição | "Edita este vídeo em Clean OS: ~/Downloads/gravacao.mov" |
| **clipify** | Pega um vídeo longo (live, palestra, podcast) e tira os melhores trechos como cortes verticais com legenda | "Tira 3 cortes desta live: ~/Downloads/live.mp4" |
| **shorts** (opcional) | Mesmo trabalho do clipify, com legenda animada e nota para cada trecho. Vale a pena com placa de vídeo NVIDIA ou Mac com chip Apple | "Acha os 5 melhores momentos deste podcast e corta" |

### Som

| Skill | Para que serve | Exemplo de pedido |
|---|---|---|
| **earshot** | Efeitos sonoros feitos em código (clique, whoosh, impacto) e o Claude "ouvindo" o áudio para escolher e conferir | "Põe efeito sonoro nas trocas de tela" |
| **soundtrack** | Música de fundo composta em código, no tempo dos cortes, sem problema de direito autoral | "Faz uma trilha calma que acompanhe os cortes" |

### Para assistir e copiar o que funciona

| Skill | Para que serve | Exemplo de pedido |
|---|---|---|
| **video-perception** (claude-video-vision) | Faz o Claude "assistir" um vídeo por link ou arquivo: estudar um reel que viralizou e conferir o próprio vídeo antes de entregar | "Assiste este reel e faz um roteiro com a mesma estrutura para mim: <link>" |

**Para se inspirar:** github.com/yihui-dev/awesome-opus5-5-videos reúne centenas de vídeos feitos com IA e o prompt de cada um. Copie um prompt e peça para o Claude adaptar ao seu negócio.

Todas as skills são gratuitas e de código aberto (licenças MIT e Apache-2.0) e nenhuma exige conta paga. Os créditos aos autores estão no fim deste arquivo.

---

## Como instalar (uma vez só)

**Antes:** você precisa ter o Claude Code instalado e funcionando (https://claude.com/claude-code).

1. Crie uma pasta para os seus vídeos (por exemplo, `videos` dentro de Documentos) e abra o Claude Code nela.
2. Cole esta mensagem e aperte Enter:

```text
Instala o kit de vídeo: clona https://github.com/rodrigobaggio/kit-video-claude-code numa pasta temporária, lê o arquivo INSTALAR.md e segue ele passo a passo, me perguntando só o que precisar. No fim, me mostra o resultado da verificação.
```

3. O Claude vai perguntar quais opcionais você quer e pedir permissão para rodar comandos. Às vezes vai pedir que você digite alguma coisa, como a senha do computador para instalar um programa. É normal.
4. Para a skill que assiste vídeo, o Claude vai te passar dois comandos (começam com `/plugin`) para você mesmo digitar.
5. No fim, **feche e abra o Claude Code de novo** para ele enxergar as skills novas.

Leva de 20 a 60 minutos, dependendo da internet e dos opcionais. Quase todo esse tempo é download.

---

## Como usar no dia a dia

Só peça o vídeo. A **diretor-de-video** entra sozinha.

**Na primeira vez, mande a sua marca:** logo (arquivo .png), 2 ou 3 cores e a fonte, e diga "salva isso como a minha marca para todos os vídeos". Sem isso, os vídeos saem com o visual padrão das ferramentas.

Pedidos que funcionam bem:

- "Me dá 5 ideias de reel para o meu negócio e o roteiro da melhor."
- "Faz um reel animado de 30 segundos: [tema]. Tom didático."
- "Quero um quadro branco explicando [processo] em 3 passos."
- "Gravei este vídeo falando, corta as pausas e põe legenda: ~/Downloads/IMG_2041.mov"
- "Tira os 3 melhores cortes desta live para reels: ~/Downloads/live.mp4"
- "Assiste este reel que viralizou e faz um roteiro com a mesma estrutura para mim: <link>"

**Dicas que fazem diferença:**

- **Peça o roteiro primeiro** ("me mostra o roteiro antes de fazer o vídeo"). Corrigir texto leva segundos; refazer vídeo leva minutos.
- Diga **o tom** (didático, provocativo, sério, divertido) e **a duração**. Reel bom tem entre 20 e 45 segundos.
- Número, preço e dado: passe você. O Claude não deve inventar.
- **Para gravar:** celular em pé, luz de frente (janela na sua frente, não atrás), microfone de lapela se tiver. Errou a frase? Repita a frase inteira e siga em frente, o editor escolhe a melhor.

---

## Se algo der errado

Cole o erro no Claude Code e diga "deu este erro no kit de vídeo, resolve". Os problemas já conhecidos estão no fim do `INSTALAR.md`, e o Claude lê esse arquivo.

---

## Créditos

As skills deste kit são cópias das versões originais, redistribuídas conforme a licença de cada uma (o arquivo de licença do autor vai dentro da pasta de cada skill). Foram retirados só vídeos de demonstração e testes automáticos, para o pacote ficar leve. A skill `diretor-de-video`, o roteiro de instalação e este guia são deste repositório.

| Skill | Autor original | Licença |
|---|---|---|
| hyperframes | github.com/heygen-com/hyperframes | Apache-2.0 |
| cinetic | github.com/Leonxlnx/cinetic | MIT |
| handdraw-skill | github.com/ToBeWin/HandDraw-Skill | MIT |
| anidoodle | github.com/alexgreensh/anidoodle | Apache-2.0 |
| manim-composer, manimce-best-practices | github.com/adithya-s-k/manim_skill | MIT |
| ffmpeg-skill | github.com/kajisho5/ffmpeg-skill | MIT |
| ghost-editor | github.com/kurbaitaev/ghost-editor | MIT |
| clipify | github.com/louisedesadeleer/clipify | MIT |
| shorts | github.com/AgriciDaniel/claude-shorts | MIT |
| earshot | github.com/Leonxlnx/earshot | MIT |
| soundtrack | github.com/iart-ai/javascript-animation-skills | MIT |
| video-perception | github.com/jordanrendric/claude-video-vision | MIT |

Para pegar a versão mais nova de uma skill, baixe direto do autor.
