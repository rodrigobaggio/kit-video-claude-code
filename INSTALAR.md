# INSTALAR.md — roteiro para o Claude Code

> Este arquivo é para o **Claude Code** executar, não para a pessoa ler. A pessoa que pediu a instalação **não é desenvolvedora**: fale em português simples, peça uma coisa por vez, diga o que cada passo faz antes de pedir permissão e nunca peça para ela editar arquivo à mão.

## Regras

- Destino das skills: `~/.claude/skills/<nome>/` (pasta do usuário, vale para qualquer projeto).
- Se uma pasta de destino já existir, **não sobrescreva**: pergunte se pode atualizar.
- Cada ferramenta é baixada do repositório do autor, com `git clone --depth 1`.
- Rode os passos em ordem. Se um passo falhar, tente resolver (seção "Problemas conhecidos" no fim). Se não resolver, anote, siga para o próximo e reporte no fim. Nunca diga "instalado" sem a verificação do passo 9 ter passado.
- Não crie conta nem peça chave paga para a pessoa. Chave **grátis** opcional (Gemini, passo 7) só com o "sim" dela.

## Passo 0 — Descobrir a máquina

Descubra o sistema (macOS com chip Apple, macOS Intel, Windows, Linux). Conte para a pessoa em uma frase.

- **ghost-editor só funciona em Mac com chip Apple (M1 ou mais novo).** Em qualquer outra máquina, pule o passo 6 e avise: "o editor completo de vídeo falado não roda no seu computador; para vídeo gravado você vai usar o ffmpeg-skill, que corta pausa e põe legenda".
- No Windows, use o terminal Git Bash para os comandos (instale o Git for Windows se faltar).

## Passo 1 — Programas de base

Confira e instale o que faltar (no Mac, via Homebrew; se `brew` não existir, peça para a pessoa instalar em https://brew.sh, que pede a senha do computador; no Windows, via `winget`; no Linux, via o gerenciador de pacotes):

| Programa | Versão mínima | Para quê |
|---|---|---|
| git | qualquer | baixar as ferramentas |
| Node.js | 22 | hyperframes, cinetic, handdraw |
| Python | 3.10 | ffmpeg-skill, manim, narração |
| FFmpeg | 6.1 | tudo que mexe com vídeo |
| uv | qualquer | instalar pacotes Python sem bagunçar o sistema (`curl -LsSf https://astral.sh/uv/install.sh \| sh`, ou `brew install uv`) |
| Google Chrome ou Chromium | qualquer | hyperframes renderiza o vídeo num navegador invisível |

## Passo 2 — hyperframes + cinetic (vídeo animado explicativo)

```bash
git clone --depth 1 https://github.com/heygen-com/hyperframes /tmp/kit-hf
cp -R /tmp/kit-hf/skills/hyperframes ~/.claude/skills/hyperframes
cp -R /tmp/kit-hf/skills/hyperframes-cli ~/.claude/skills/hyperframes-cli
git clone --depth 1 https://github.com/Leonxlnx/cinetic /tmp/kit-cinetic
cp -R /tmp/kit-cinetic/skills/cinetic ~/.claude/skills/cinetic
```

Verificação: `npx --yes hyperframes --version` responde com um número de versão.

## Passo 3 — handdraw-skill (quadro branco)

```bash
git clone --depth 1 https://github.com/ToBeWin/HandDraw-Skill ~/.claude/skills/handdraw-skill
cd ~/.claude/skills/handdraw-skill && npm install
python3 -m venv .venv && .venv/bin/pip install -r packages/audio/requirements.txt
node scripts/check-environment.mjs
```

A narração usa Edge TTS: grátis, sem conta, precisa de internet. Para português do Brasil, use as vozes `pt-BR-AntonioNeural` (masculina) ou `pt-BR-FranciscaNeural` (feminina).

## Passo 4 — manim (gráfico e número animado)

```bash
git clone --depth 1 https://github.com/adithya-s-k/manim_skill /tmp/kit-manim
cp -R /tmp/kit-manim/skills/manim-composer ~/.claude/skills/manim-composer
cp -R /tmp/kit-manim/skills/manimce-best-practices ~/.claude/skills/manimce-best-practices
uv tool install manim
```

Manim precisa de algumas bibliotecas do sistema (no Mac: `brew install cairo pango pkg-config`; no Linux: `libcairo2-dev libpango1.0-dev`). **Não instale LaTeX** (é muito grande): avise a pessoa que fórmula matemática em LaTeX fica de fora; número, gráfico e texto funcionam sem ele.

Verificação: `manim --version`.

## Passo 5 — ffmpeg-skill (editar vídeo gravado)

```bash
git clone --depth 1 https://github.com/kajisho5/ffmpeg-skill ~/.claude/skills/ffmpeg-skill
```

Transcritor de fala para a legenda automática (grátis, roda no computador):

```bash
uv venv ~/.venvs/transcritor --python 3.12
uv pip install --python ~/.venvs/transcritor/bin/python faster-whisper 'av<16'
```

O `'av<16'` é obrigatório: com a versão 16 ou mais nova do pacote `av`, o faster-whisper quebra com o erro `unexpected keyword argument 'metadata_errors'` (conferido em 01/12/2026).

Para legendar, rode os scripts do ffmpeg-skill com esse Python na frente do PATH:

```bash
PATH=~/.venvs/transcritor/bin:$PATH python3 ~/.claude/skills/ffmpeg-skill/scripts/caption.py VIDEO.mp4 -o VIDEO-legendado.mp4 --transcribe --engine faster-whisper --model small --language pt --platform reels --karaoke
```

Verificação: `python3 ~/.claude/skills/ffmpeg-skill/scripts/_contract.py doctor`.

## Passo 6 — ghost-editor (só Mac com chip Apple)

```bash
git clone --depth 1 https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor
```

Depois, siga `~/.claude/skills/ghost-editor/docs/INSTALL.md` e rode `bash ~/.claude/skills/ghost-editor/scripts/doctor.sh` até não sobrar nenhum item "MISS" (os "opt" são opcionais). Baixe a biblioteca de efeitos sonoros e músicas que o doctor indicar (`library_restore.py`).

## Passo 7 — Chave grátis do Gemini (opcional, recomendada)

O ghost-editor usa a chave para conferir se cada imagem combina com a frase. Ela é grátis. Pergunte: "Quer criar uma chave grátis do Google para o editor conferir as imagens? Leva 2 minutos." Se sim, oriente a pessoa a entrar em https://aistudio.google.com/apikey, criar a chave e **colar ela mesma** no arquivo `.env` com o comando que você mostrar. Não peça para ela colar a chave no chat.

## Passo 8 — claude-video-vision (o Claude assistir vídeo)

É um plugin. Peça para a pessoa digitar no Claude Code, um de cada vez:

```text
/plugin marketplace add https://github.com/jordanrendric/claude-video-vision
```

```text
/plugin install claude-video-vision
```

Na configuração, escolha o transcritor **local (Whisper)**, que é grátis. Para baixar vídeo de link (Instagram, YouTube), instale também o `yt-dlp` (`brew install yt-dlp` ou `uv tool install yt-dlp`).

## Passo 9 — Diretor de vídeo e verificação final

```bash
cp -R <pasta-onde-este-repo-foi-clonado>/skills/diretor-de-video ~/.claude/skills/diretor-de-video
```

Rode o teste de fumaça e **mostre o resultado para a pessoa**:

1. Gere um vídeo de 5 segundos com hyperframes (um título animado "Teste do kit") e confirme que o .mp4 abre.
2. Corte as pausas de qualquer vídeo curto com som que estiver no computador (ou grave 10 segundos pelo celular) usando `silence.py` e legende com o comando do passo 5.
3. Mostre um quadro do vídeo legendado (extraia uma imagem com ffmpeg) para conferir a legenda.

Termine com uma tabela de uma linha por ferramenta: instalada e testada / instalada sem teste / não instalada (com o motivo). Depois diga: **"Feche e abra o Claude Code de novo para ele enxergar as ferramentas novas."**

## Problemas conhecidos

| Sintoma | Causa | Correção |
|---|---|---|
| `unexpected keyword argument 'metadata_errors'` ao legendar | pacote `av` novo demais para o faster-whisper | `uv pip install --python ~/.venvs/transcritor/bin/python 'av<16'` |
| caption.py diz que nenhum transcritor foi encontrado | rodou com o Python do sistema | coloque `~/.venvs/transcritor/bin` na frente do PATH (passo 5) |
| hyperframes não renderiza / erro de navegador | falta Chrome ou Chromium | instale o Google Chrome |
| ghost-editor dá erro de reconhecimento de texto | não é Mac com chip Apple | use o ffmpeg-skill para vídeo gravado |
| Skills não aparecem depois de instalar | o Claude Code não foi reiniciado | feche e abra de novo |
