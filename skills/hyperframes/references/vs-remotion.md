# HyperFrames vs Remotion — decision notes

Both drive headless Chrome + FFmpeg and render deterministically. The only real fork is what the author writes: React/TSX with frame counts (Remotion) or HTML/CSS + paused GSAP timeline in seconds (HyperFrames). Neither is universally better; decide per job.

## Fit

| Need | Lean |
| --- | --- |
| Agent-written one-off launch/promo/explainer, paste a landing page and animate it, site-to-video capture, 380+ installable blocks, shader transitions, local TTS/transcribe | HyperFrames |
| Existing Remotion projects, React design-system reuse, typed props/data-driven batches, mature distributed render (Remotion Lambda), Player embed, maps/captions skills | Remotion |
| Licence-free for a team of 4+ | HyperFrames (Apache-2.0) |

## Licence (re-check on the pricing page before any company use)

Remotion is free for individuals, for-profit orgs up to 3 people, non-profits and evaluation; 4+ people needs a Company License (per-seat for manual creation, per-render for automation/pipelines, Enterprise above that). HyperFrames has no thresholds or per-render fees. Flag this when a project involves a multi-person company, not a solo João project.

## Speed claims conflict: measure, do not quote

Published comparisons contradict each other (HyperFrames 2-3x faster in some, slower on one machine in others; neither project publishes a benchmark). Many articles also repeat stale claims ("no Lambda", "cannot import video"); the repo now documents AWS Lambda and Cloud Run packages and caption/overlay workflows over existing MP4. Verify claims against the repo docs and the current version before repeating them.

## How to decide with evidence

Run an A/B on the SAME piece (same script, same approved audio, same fonts, same format), in both frameworks on your host. Record: render wall time (cold AND repeated), first-run setup cost, peak RAM (`/usr/bin/time -v`), iterations the agent needed, visual fidelity of text/shaders, and an ffprobe audio-stream check. Reuse already-approved narration so the test spends no voice credits; get word timings once (STT) and share one `words.json` so both captions use identical timing. Render each engine 3 times: the first Remotion run pays the bundle cost and misleads.

## Measured baseline on a 4-core VPS without GPU (simple 9 s, 1080x1920, 30 fps, 3 scenes + word captions + audio)

Remotion 4.0.535 vs HyperFrames 0.8.162, system Chrome 151, 4 cores: repeated renders ~20-23 s vs ~18-24 s (tie); cold 64 s vs 35 s; install 29 s/268 MB vs none (`npx hyperframes@<ver>`); peak RAM ~560-890 MB vs ~510 MB; both byte-identical across reruns; frames visually near-identical. Conclusion: on simple pieces the engine is not the lever.

## Measured heavy piece on a 4-core VPS without GPU (Three.js, HyperFrames only)

8 s, 1080x1920, 60 fps (480 frames): 1,600 instanced boxes, soft PCF shadows, 700 points, orbiting camera. Render 7 min 5 s (~1.1 fps, 1 worker, `beginframe`, software GL), peak RAM ~490 MB, 17 MB output, lint clean. The three.js adapter contract works as documented: load `three.min.js` locally, read time from the `hf-seek` event detail (`window.__hfThreeTime`), draw the whole scene as a pure function of that time, seeded PRNG only. Same piece in Remotion, shaders, video underlay, 4K and distributed render are NOT measured. Planning rule: on a GPU-less host, budget 3D at ~1 fps of capture; keep pieces short or lower fps/size for review renders (`--quality draft`), and run the final in the background.

Craft trap on 3D backdrops: bright/gold geometry behind same-colour or small text kills legibility (headline accent and captions disappeared at some frames). Put a dark scrim under text, or keep the camera/key light so the text zone stays dark, and check stills at several timestamps before delivering.

## Suggested default

Default engine for new pieces: HyperFrames (npx, no install, Apache-2.0, plain HTML so design craft applies directly). Remotion stays as fallback for existing Remotion projects, React-reuse, and Lambda-scale batches. Re-open if a heavy-piece A/B shows a real gap.

## Host notes

- HyperFrames used the deterministic `beginframe` capture path on Chrome 151 system Chrome (check the render trace for `captureMode`); no `chrome-headless-shell` was needed. Still run `npx hyperframes doctor` and read `captureMode` per host/version.
- WebGL works in headless Chrome on a GPU-less host but only via software GL (very slow, see heavy-piece numbers); shader transitions still need an explicit test.
- Any render that may pass ~5 min (3D, 60 fps, 4K) must be started with the terminal in background + notify; a foreground call is killed by the tool timeout near the end of the render and the whole run is lost. Add a progress check from the `@hf-progress` lines in the log.
- Use `npx hyperframes@<pinned>` per project instead of the global install the setup script does; pin the version used for a delivered piece (pre-1.0, ships daily).
- Authoring lint traps hit in practice: a CSS `transform` on an element that GSAP also animates fails lint (move the offset into GSAP `x`/`y`); several `fromTo` on the same target need `immediateRender:false` on all but the earliest, or the last `from` becomes the resting state on early seeks.
- Lint also warns to split scenes into sub-compositions (`data-composition-src`); fine to ignore for a short single-file piece.

## Migration

One-way only: the repo ships a `remotion-to-hyperframes` skill. There is no export back. Running both engines in one video is not a supported pipeline; split by piece, not by layer.

## Workflow that makes agent video good (engine-independent)

Context dump, 5 story angles, pick one, scene table, one still frame per scene as a contact sheet for approval, then animate; capture real brand fonts/colours/screens instead of inventing; reuse blocks from prior launch compositions. This loop, not the engine, is what the high-view creators credit.
