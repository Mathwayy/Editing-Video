# Editing-Video

A lean copy of **[Herk Edit Kit](https://github.com/nateherkai/herk-edit-kit)** by Nate Herk: 15 agent skills for editing talking-head videos, reels, and YouTube Shorts with Claude Code (and Codex), built on [HyperFrames](https://github.com/heygen-com/hyperframes).

> This is not the original repository. It is a trimmed copy for personal use. Credit for the skills, scripts, style library, and docs goes to the original author. Code is MIT-licensed (see `LICENSE`); bundled HyperFrames skills are Apache-2.0 (see `licenses/`).

## What is included

- `.claude/skills/` – 15 skills for Claude Code (`edit-video`, `cut-silences`, `cut-mistakes`, `video-storytelling`, `short-form-edit`, `motion-showreel`, `style-library`, `hyperframes`, `gsap`, and more)
- `.agents/skills/` – the same skills mirrored for Codex (kept so `npm run check` stays consistent)
- `scripts/` – transcription, EDL review, beat-sync validation, preflight, setup
- `style-library/` and `style-templates/` – 406 motion-graphics cards and 2 scene templates
- `docs/` – editing playbook, workflow, prompts, setup, tools and API keys
- `tests/` and `examples/` – fixtures used by the tests and the starter composition

## What was left out on purpose

The original repo is ~790 MB and contains material that is not licensed for reuse:

- AI Automation Society brand assets (logo, brand guideline, brand tokens, `DESIGN.ais-example.md`)
- Showcase videos and their thumbnails
- The 12 teaching projects under `video-projects/`
- The author's internal planning docs

Because of this, any skill text that mentions those example projects or the AIS brand is describing material that is **not** in this repo. Use your own brand and footage.

## Use with Claude Code

Open this folder in Claude Code. Skills in `.claude/skills/` load automatically and can use the helper scripts at the repo root.

```bash
git clone https://github.com/Mathwayy/Editing-Video.git
cd Editing-Video
npm ci
npm run setup     # checks node 22+, ffmpeg, ffprobe; creates .env if absent
npm test
claude            # then: /edit-video, /short-form-edit, /cut-silences ...
```

Requirements: Node.js 22+, Git, FFmpeg (with ffprobe), Chrome or Chromium.

Copying a single skill into `~/.claude/skills/` also works, but most skills call files at the repo root (`scripts/`, `style-library/`, `docs/`), so they only work fully when Claude Code is opened in this folder.

## Use in Claude (claude.ai)

Upload individual skill folders as zips under Settings → Skills. Be realistic about what works there: the cloud sandbox has restricted network access and no access to your local footage. The planning and storytelling skills (`video-storytelling`, `short-form-edit`, `cut-mistakes`, `cut-silences`) are the useful ones; rendering with HyperFrames and paid APIs (ElevenLabs, Kie.ai) belongs in Claude Code on your own machine.

## API keys

Nothing paid is required for the starter. Copy `.env.example` to `.env` and add only the keys you choose to use. Never commit `.env`. See `docs/TOOLS-AND-API-KEYS.md`.

## Attribution

- Herk Edit Kit © 2026 Nate Herk, MIT License – https://github.com/nateherkai/herk-edit-kit
- HyperFrames skills (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `gsap`, `website-to-hyperframes`) – Apache-2.0 – https://github.com/heygen-com/hyperframes
- See `THIRD_PARTY_NOTICES.md` for font and library notes
