# INSTALAR.md — roteiro para o Claude Code

> Este arquivo é para o **Claude Code** executar, não para a pessoa ler. Quem pediu a instalação **pode não ser desenvolvedor**: fale em português simples, peça uma coisa por vez, diga o que cada passo faz antes de pedir permissão e nunca peça para a pessoa editar arquivo à mão.

## Regras

- As skills já vêm prontas na pasta `skills/` deste repositório. Instalar = copiar cada pasta para `~/.claude/skills/<nome>/` e instalar os programas de que ela depende.
- Se uma pasta de destino já existir, **não sobrescreva**: pergunte se pode atualizar.
- Rode os passos em ordem. Se um passo falhar, tente resolver (seção "Problemas conhecidos" no fim). Se não resolver, anote, siga e reporte no fim. Nunca diga "instalado" sem a verificação do passo 8.
- Não crie conta nem peça chave paga. Chave **grátis** opcional (Gemini, passo 6) só com o "sim" da pessoa, e ela mesma cola a chave no arquivo, nunca no chat.

## Passo 0 — Descobrir a máquina e perguntar os opcionais

1. Descubra o sistema (macOS com chip Apple, macOS Intel, Windows, Linux) e conte em uma frase.
2. Pergunte, numa mensagem só, quais opcionais a pessoa quer:
   - **ghost-editor** (edição completa de vídeo falado): só oferecer se for Mac com chip Apple. Em outra máquina, avise que não roda e que o vídeo gravado fica com o ffmpeg-skill.
   - **manim** (gráfico e número animados): ocupa uns 300 MB.
   - **shorts** (cortes de vídeo longo com legenda animada): só vale a pena com placa de vídeo NVIDIA ou Mac com chip Apple. Sem isso, o **clipify** faz o mesmo trabalho.
3. No Windows, use o Git Bash para os comandos (instale o Git for Windows se faltar).

## Passo 1 — Programas de base

Confira e instale o que faltar (Mac: Homebrew; se `brew` não existir, peça para a pessoa instalar em https://brew.sh, que pede a senha do computador. Windows: `winget`. Linux: gerenciador de pacotes):

| Programa | Versão mínima | Para quê |
|---|---|---|
| git | qualquer | — |
| Node.js | 22 | hyperframes, cinetic, handdraw, anidoodle |
| Python | 3.10 | ffmpeg-skill, clipify, earshot, manim, narração |
| FFmpeg | 6.1 | tudo que mexe com vídeo |
| uv | qualquer | instala pacotes Python sem bagunçar o sistema (`curl -LsSf https://astral.sh/uv/install.sh \| sh` ou `brew install uv`) |
| Google Chrome ou Chromium | qualquer | hyperframes e anidoodle renderizam o vídeo num navegador invisível |
| yt-dlp | qualquer | baixar vídeo de referência por link (`uv tool install yt-dlp`) |

## Passo 2 — Copiar as skills

Copie cada pasta de `skills/` deste repositório para `~/.claude/skills/`, **menos** as opcionais que a pessoa recusou (`ghost-editor`, `manim-composer` + `manimce-best-practices`, `shorts`).

## Passo 3 — Transcritor de fala (legenda automática)

Grátis, roda no computador. Usado por ffmpeg-skill, clipify e handdraw.

```bash
uv venv ~/.venvs/transcritor --python 3.12
uv pip install --python ~/.venvs/transcritor/bin/python faster-whisper openai-whisper numpy 'av<16'
```

O `'av<16'` é obrigatório: com a versão 16 ou mais nova do pacote `av`, o faster-whisper quebra com `unexpected keyword argument 'metadata_errors'` (conferido em 01/12/2026).

Quando uma skill precisar de Python com transcrição, rode com `PATH=~/.venvs/transcritor/bin:$PATH` na frente do comando. Exemplo do ffmpeg-skill:

```bash
PATH=~/.venvs/transcritor/bin:$PATH python3 ~/.claude/skills/ffmpeg-skill/scripts/caption.py VIDEO.mp4 -o VIDEO-legendado.mp4 --transcribe --engine faster-whisper --model small --language pt --platform reels --karaoke
```

## Passo 4 — Dependências de cada skill

| Skill | O que instalar | Verificação |
|---|---|---|
| hyperframes + cinetic | nada além do Node (usa `npx hyperframes`) | `npx --yes hyperframes --version` mostra um número |
| handdraw-skill | `cd ~/.claude/skills/handdraw-skill && npm install && python3 -m venv .venv && .venv/bin/pip install -r packages/audio/requirements.txt` | `node scripts/check-environment.mjs` |
| anidoodle | nada agora: na primeira vez, a própria skill cria a pasta de trabalho e roda `npm install` e `npx playwright-core install chromium` (está no `SKILL.md` dela) | — |
| ffmpeg-skill | nada (usa o transcritor do passo 3) | `python3 ~/.claude/skills/ffmpeg-skill/scripts/_contract.py doctor` |
| clipify | nada (usa o transcritor do passo 3). **Fora do Mac:** os comandos de exemplo do `SKILL.md` usam `-hwaccel videotoolbox`, que só existe no Mac; nesse caso, retire esse trecho ao rodar | `ffmpeg -version` |
| earshot | `uv tool install "earshot @ git+https://github.com/Leonxlnx/earshot"` (no PyPI, o nome `earshot` é de outro projeto) | `earshot --help` |
| soundtrack | nada (trilha feita em código) | — |
| manim (opcional) | `uv tool install manim` + bibliotecas do sistema (Mac: `brew install cairo pango pkg-config`; Linux: `libcairo2-dev libpango1.0-dev`). **Não instale LaTeX** (é enorme): fórmula em LaTeX fica de fora, número, gráfico e texto funcionam | `manim --version` |
| shorts (opcional) | siga `~/.claude/skills/shorts/README.md` (tem `setup.sh`) | o que o README indicar |

## Passo 5 — ghost-editor (opcional, só Mac com chip Apple)

Siga `~/.claude/skills/ghost-editor/docs/INSTALL.md` e rode `bash ~/.claude/skills/ghost-editor/scripts/doctor.sh` até não sobrar "MISS" (os "opt" são opcionais). Baixe a biblioteca de efeitos e músicas que o doctor indicar (`library_restore.py`).

## Passo 6 — Chave grátis do Gemini (opcional)

O ghost-editor usa a chave para conferir se cada imagem combina com a frase. Pergunte: "Quer criar uma chave grátis do Google para o editor conferir as imagens? Leva 2 minutos." Se sim, oriente a pessoa a entrar em https://aistudio.google.com/apikey, criar a chave e **colar ela mesma** no arquivo `~/.claude/skills/ghost-editor/.env`, como `GEMINI_API_KEY=...`, com o comando que você mostrar.

## Passo 7 — O Claude assistir vídeo (claude-video-vision)

A skill `video-perception` já foi copiada, mas ela depende de um plugin. Peça para a pessoa digitar no Claude Code, um de cada vez:

```text
/plugin marketplace add https://github.com/jordanrendric/claude-video-vision
```

```text
/plugin install claude-video-vision
```

Na configuração, escolha o transcritor **local (Whisper)**, que é grátis.

## Passo 8 — Teste final

Rode e **mostre o resultado para a pessoa**:

1. Gere um vídeo de 5 segundos com hyperframes (um título animado "Teste do kit") e confirme que o .mp4 abre.
2. Pegue qualquer vídeo curto com fala que estiver no computador (ou peça para a pessoa gravar 10 segundos no celular e mandar para o computador). Corte as pausas com `silence.py` e legende com o comando do passo 3.
3. Extraia um quadro do vídeo legendado com ffmpeg e mostre para conferir a legenda.

Termine com uma tabela, uma linha por skill: instalada e testada / instalada sem teste / não instalada (com o motivo). Depois diga: **"Feche e abra o Claude Code de novo para ele enxergar as ferramentas novas."**

## Problemas conhecidos

| Sintoma | Causa | Correção |
|---|---|---|
| `unexpected keyword argument 'metadata_errors'` ao legendar | pacote `av` novo demais | `uv pip install --python ~/.venvs/transcritor/bin/python 'av<16'` |
| "nenhum transcritor encontrado" | rodou com o Python do sistema | coloque `~/.venvs/transcritor/bin` na frente do PATH (passo 3) |
| clipify falha com erro de `videotoolbox` | não é Mac | retire `-hwaccel videotoolbox` do comando |
| hyperframes ou anidoodle não renderizam | falta Chrome/Chromium | instale o Google Chrome |
| ghost-editor dá erro de reconhecimento de texto | não é Mac com chip Apple | use o ffmpeg-skill para vídeo gravado |
| `pip install earshot` instala outra coisa | o nome no PyPI é de outro projeto | instale pelo GitHub (passo 4) |
| skills não aparecem | o Claude Code não foi reiniciado | feche e abra de novo |
