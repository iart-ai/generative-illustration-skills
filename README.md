# Motion Illustration Skills

> Animated-illustration / 动态平面 skills for AI coding agents — combine **AI-generated illustration assets** with **code-driven motion** to make expressive, concept-driven pieces (motion poems, visual metaphors, ambient brand art).

The agent-native take on motion graphic design: an AI makes the visuals, code gives them life and meaning.

## Install

```bash
npx skills add iart-ai/motion-illustration-skills
```

Or add it as a Claude Code plugin marketplace:

```bash
/plugin marketplace add iart-ai/motion-illustration-skills
```

## Requirements

- **Rendering is local and free** — Node + `playwright-core` (auto-fetches Chromium) + `ffmpeg`.
- **AI generation (assets + music) needs one API key** — the simplest is an **OpenRouter** key (`OPENROUTER_API_KEY`), because one key covers all three models this skill uses:
  - vectors → `recraft/recraft-v4.1-vector`
  - textures → `google/gemini-2.5-flash-image`
  - music → `google/lyria-3-clip-preview`
- Optional: `REPLICATE_API_KEY` for cheaper Recraft, a Google `GEMINI_KEY` for Lyria direct — or bring your own assets/music and skip generation entirely.

## What's included

| Skill | What it does |
|---|---|
| [motion-illustration](./skills/motion-illustration) | Generate isolated illustration assets with AI, composite them as sprites, and animate them frame-accurately into poetic, concept-driven motion. Covers asset prompting, background-stripping, a deterministic seek-harness render, and the craft (causality, restraint, rhythm). |

## The one idea

Don't try to animate one big AI illustration (you get a PowerPoint, or an uncanny wobble). **Generate many small independent elements and let code animate each as a whole unit** — the structure lives *between* assets, not inside one image.

---

The full agent runs at **[iart.ai](https://iart.ai)**.
