# Claude plugins by Maciej Dzierżek

The plugin marketplace for all my Claude skills. Add it once, install anything from it.

```bash
/plugin marketplace add maciejdzierzek/claude-plugins
```

Then:

```bash
/plugin install kling-ai-prompt-generator@maciejdzierzek
/plugin install seedance-prompt-generator@maciejdzierzek
/plugin install nano-banana-prompt-generator@maciejdzierzek
/plugin install z-image-prompt-generator@maciejdzierzek
```

Or browse them interactively with `/plugin`.

## What's in here

| Plugin | What it does | Source repo |
|---|---|---|
| **kling-ai-prompt-generator** | Prompts for Kling AI video - image-to-video, text-to-video, multi-shot storyboards, talking avatars, motion transfer, video editing. Picks the right model and prices the job. | [kling-ai-prompt-generator](https://github.com/maciejdzierzek/kling-ai-prompt-generator) |
| **seedance-prompt-generator** | Prompts for ByteDance Seedance 2.0 video - shot storyboards, native audio and lip-sync, reference assets, video editing and extension. Includes the official fixes for face drift and stray subtitles. | [seedance-prompt-generator](https://github.com/maciejdzierzek/seedance-prompt-generator) |
| **nano-banana-prompt-generator** | Prompts for Nano Banana, Google's Gemini image models - generation, conversational editing, thumbnails, infographics, video-to-image, in-image translation. Picks the right model and prices the job. | [nano-banana-prompt-generator](https://github.com/maciejdzierzek/nano-banana-prompt-generator) |
| **z-image-prompt-generator** | Prompts for Z-Image, Alibaba's open-weights local image model. Leads with the Turbo-vs-base fork: on Turbo, negative prompts are inert and seeds barely vary. | [z-image-prompt-generator](https://github.com/maciejdzierzek/z-image-prompt-generator) |

Two for video, two for images - one paid API and one open/self-hosted option in each pair.

This repository holds the catalogue only. Each plugin lives in its own repository and is pinned here to a released tag, so what you install is a specific reviewed version, not whatever happens to be on the default branch.

## Why one marketplace instead of one per plugin

Claude Code registers **one marketplace per name**. Adding a second marketplace with the same name silently replaces the first. When each plugin repository shipped its own catalogue under the same name, installing both meant losing one. A single catalogue listing every plugin is the format Anthropic documents for exactly this case.

If you previously ran `/plugin marketplace add maciejdzierzek/kling-ai-prompt-generator` or the nano-banana equivalent, switch to the command at the top of this page. The old per-repo catalogues still work but are no longer the recommended path.

## Also available without Claude Code

- **Claude.ai and Claude Desktop:** download the skill ZIP from a plugin's Releases page, then **Customize > Skills** → **"+"** → **Upload a skill**. Requires code execution enabled in **Settings > Capabilities**.
- **Interactive web generator**, no install and no API key - all four models in one place: [Kling](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=kling) · [Nano Banana](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=nano-banana) · [Seedance](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=seedance) · [Z-Image](https://maciejdzierzek.com/narzedzia/generator-promptow/?model=z-image)

## How these skills are maintained

Every factual claim - model IDs, resolutions, durations, per-image and per-second costs, language support - is verified against **vendor-controlled sources** (official release notes, model cards, API pricing pages), with the URL cited in the skill and the verification date stated. Third-party review blogs are not used: they routinely invent terminology, merge separate models, and misdate releases.

Each skill carries a "Verification & Sources" section listing what was checked and what the skill deliberately does *not* claim because the vendor never published it. Audits run roughly every 3-6 months, or immediately when a vendor ships a breaking change.

## About

Built by [Maciej Dzierżek](https://maciejdzierzek.com) - consultant, trainer and creator from Poland, working on AI in day-to-day business workflows.

- All AI tools: [maciejdzierzek.com/narzedzia](https://maciejdzierzek.com/narzedzia/)

## License

MIT for this catalogue. Each plugin carries its own LICENSE file (all MIT at time of writing).
