# Generative Illustration Skills

> Generative-illustration / 动态平面 skills for AI coding agents — **AI generates the illustration parts, code structures and animates them** into expressive, concept-driven pieces (motion poems, visual metaphors, ambient brand art).

![Generative Illustration Skills — animated showcase](./showcase.gif)

Not the same as [motion-design-skills](https://github.com/iart-ai/motion-design-skills) (timing/easing/AE/Remotion craft for visuals you already have). This pack is about *making the visuals generatively* — an AI draws the independent parts, and code gives them structure, life, and meaning.

## Install

```bash
npx skills add iart-ai/generative-illustration-skills
```

Or add it as a Claude Code plugin marketplace:

```bash
/plugin marketplace add iart-ai/generative-illustration-skills
```

then `/plugin install generative-illustration-skills`.

## Requirements

**One API key.** AI generation (assets + music) uses an **OpenRouter** key — set `OPENROUTER_API_KEY`; it covers all three models this skill uses:

- vectors → `recraft/recraft-v4.1-vector`
- textures → `google/gemini-2.5-flash-image`
- music → `google/lyria-3-clip-preview`

Rendering itself needs no key. Optional: `REPLICATE_API_KEY` (cheaper Recraft), Google `GEMINI_KEY` (Lyria direct), or bring your own assets/music. (Render toolchain — Node + Playwright + ffmpeg — is documented in `references/render-harness.md`.)

## What's included

| Skill | What it does |
|---|---|
| [generative-illustration](./skills/generative-illustration) | Generate isolated illustration assets with AI, composite them as sprites, and animate them frame-accurately into poetic, concept-driven motion. Covers asset prompting, background-stripping, a deterministic seek-harness render, and the craft (causality, restraint, rhythm). |

## The one idea

Don't try to animate one big AI illustration (you get a PowerPoint, or an uncanny wobble). **Generate many small independent elements and let code animate each as a whole unit** — the structure lives *between* assets, not inside one image.

## Topics

`generative-illustration` `motion-graphics` `ai-art` `creative-coding` `animation` `claude-skill`

## More packs

Part of a 19-pack open-source collection: install only what you need. Browse every pack and skill at **[iart.ai/skills](https://www.iart.ai/skills?utm_source=github&utm_medium=readme&utm_campaign=generative-illustration-skills&utm_content=more-packs)**, or the hub at **[github.com/iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)**.

[tiktok-video-skills](https://github.com/iart-ai/tiktok-video-skills) (TikTok / Reels / Shorts creators) · [text-message-video-skills](https://github.com/iart-ai/text-message-video-skills) (Text-message story creators) · [youtube-video-skills](https://github.com/iart-ai/youtube-video-skills) (Podcasters & YouTubers) · [ecommerce-video-skills](https://github.com/iart-ai/ecommerce-video-skills) (E-commerce sellers) · [ad-video-skills](https://github.com/iart-ai/ad-video-skills) (Brand advertisers & marketers) · [data-animation-skills](https://github.com/iart-ai/data-animation-skills) (Analysts & PMs) · [explainer-video-skills](https://github.com/iart-ai/explainer-video-skills) (Educators & content creators) · [map-animation-skills](https://github.com/iart-ai/map-animation-skills) (Vox-style editorial maps) · [web-animation-skills](https://github.com/iart-ai/web-animation-skills) (Frontend developers) · [motion-design-skills](https://github.com/iart-ai/motion-design-skills) (Motion designers) · [kinetic-typography-skills](https://github.com/iart-ai/kinetic-typography-skills) (Kinetic type / text animation) · [freelance-motion-skills](https://github.com/iart-ai/freelance-motion-skills) (Freelancers & studios) · [webgl-animation-skills](https://github.com/iart-ai/webgl-animation-skills) (3D / WebGL / technical) · [manim-skills](https://github.com/iart-ai/manim-skills) (Math / educational animators) · [generative-illustration-skills](https://github.com/iart-ai/generative-illustration-skills) (Generative-illustration & creative coders) · [javascript-animation-skills](https://github.com/iart-ai/javascript-animation-skills) (Every frame drawn in JavaScript) · [lower-thirds-skills](https://github.com/iart-ai/lower-thirds-skills) (Streamers, podcasters & editors) · [b-roll-skills](https://github.com/iart-ai/b-roll-skills) (YouTubers, course creators & editors) · [talking-head-skills](https://github.com/iart-ai/talking-head-skills) (Creators & educators)

Install any of them:

```bash
npx skills add iart-ai/tiktok-video-skills
npx skills add iart-ai/text-message-video-skills
npx skills add iart-ai/youtube-video-skills
npx skills add iart-ai/ecommerce-video-skills
npx skills add iart-ai/ad-video-skills
npx skills add iart-ai/data-animation-skills
npx skills add iart-ai/explainer-video-skills
npx skills add iart-ai/map-animation-skills
npx skills add iart-ai/web-animation-skills
npx skills add iart-ai/motion-design-skills
npx skills add iart-ai/kinetic-typography-skills
npx skills add iart-ai/freelance-motion-skills
npx skills add iart-ai/webgl-animation-skills
npx skills add iart-ai/manim-skills
npx skills add iart-ai/generative-illustration-skills
npx skills add iart-ai/javascript-animation-skills
npx skills add iart-ai/lower-thirds-skills
npx skills add iart-ai/b-roll-skills
npx skills add iart-ai/talking-head-skills
```

## License

MIT

---

Built by **[iart.ai](https://www.iart.ai/?utm_source=github&utm_medium=readme&utm_campaign=generative-illustration-skills&utm_content=footer)**, the AI motion agent.
