# AI Agent Tools & Skills for Explainer Video Generation

## Overview

This page collects AI-agent skills, open-source pipelines, rendering frameworks, and hosted tools that can turn a topic, article, document, codebase, or slide deck into a narrated explainer video.

Researched on 2026-12-22. This category is changing quickly, so recheck repository READMEs, licenses, and install instructions before adopting a skill.

The most important distinction is between:

1. **Agent-driven video built as code** — an AI coding agent writes the script, scenes, timing, captions, and rendering project. Every frame is deterministic and editable. Examples: `anything2explainer`, `explainer-video`, `explainroo`, HyperFrames, Remotion.
2. **Automated topic-to-video pipelines** — an application generates a script, obtains stock or generated footage, synthesizes narration, and assembles a video. Examples: MoneyPrinterTurbo, NarratoAI, ShortGPT.
3. **Hosted AI video services** — commercial web tools for avatar videos, slide-to-video conversion, editing, captions, and synthetic voiceover. Examples: Synthesia, HeyGen, Pictory, InVideo.

For explainer videos where factual text, diagrams, numbers, source code, and revision control matter, the agent-driven code approach is usually the strongest fit. Unlike generative video models, it does not hallucinate on-screen text or require re-rolling a whole clip to change one word.

---

## Quick Picks

| Need | Best first repository to evaluate | Why |
|---|---|---|
| Fast, local, general-purpose explainer | [vincentsch/explainroo](https://github.com/vincentsch/explainroo) | Local voice, timing, music, rendering, QA, product-demo support, and simple `npx` setup |
| Viral YouTube-style 3D/motion graphics | [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 132 deterministic Three.js/WebGL/Canvas styles inspired by major explainer channels |
| Long, researched, source-backed technical explainer | [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | Research, narration, storyboard, parallel Remotion build agents, frame QC, English/Chinese |
| Technical paper, math, or computer-science explanation | [manoletre/explainer-video](https://github.com/manoletre/explainer-video) | Picks among Remotion, Motion Canvas, three.js, ManimGX, Manim Community, and Blender |
| Short explainer with several visual styles | [petergyang/video-explainer](https://github.com/petergyang/video-explainer) | Motion, illustrated, and 3D styles; browser review page; HyperFrames rendering |
| Interactive HTML explanations, slide decks, or short narrated MP4s | [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) | Figure-first visual explanations with hand-drawn diagrams, slide mode, video-deck rendering, and web-app walkthrough recording |
| Corporate/brand-matched explainer | [baskb/explainer-video](https://github.com/baskb/explainer-video) | Extracts colors, fonts, and logo direction from a company website |
| Character-led animated explainer | [lubomier/explainer-video-skill](https://github.com/lubomier/explainer-video-skill) | AI-drawn consistent characters, Remotion animation, lip sync, audio quality gates |
| Broad agentic production studio | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Multi-pipeline production system covering explainers, documentaries, demos, localization, and editing |
| Product demo or HTML-based video editor | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Open-source HTML-to-video framework and agent skill set used by several explainer skills |
| Topic-to-vertical-short automation | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Topic in, script/footage/voice/subtitles/music/short video out |

---

## Featured Explainer-Video Skills

### 1. Vincentwei1021/anything2explainer

- **URL:** https://github.com/Vincentwei1021/anything2explainer
- **Type:** Claude Code / Codex agent skill and Remotion production method; explicitly **not** a standalone CLI.
- **License:** PolyForm Noncommercial 1.0.0 for the toolkit. Noncommercial use is free; commercial use requires prior author permission. Videos produced with it belong to the user. Bundled fonts and Remotion have separate licenses.
- **Best for:** rigorous 2-8 minute educational or technical explainers in English or Chinese, especially when sourced facts, reproducibility, chapter structure, and consistent art direction matter.

#### What it does

`anything2explainer` turns a topic, article, or document into a black-canvas motion-graphics explainer. Every frame is drawn in code with Remotion, React, and TypeScript; it does not use stock footage, frames copied from other videos, or a generative video model.

The repository ships the complete method an agent needs rather than only a renderer:

- a compilable Remotion 4 template
- a primitives, lighting, and motion library
- voiceover, storyboard, rendering, and quantitative QC tooling
- written style, composition, lighting, narration, and motion specifications
- a multi-agent division-of-labor protocol
- a complete reference film and paper trail as the quality bar

#### Production pipeline

The skill follows nine stages:

1. Scaffold a fresh Remotion project from the template.
2. Research the topic and produce a sourced research document.
3. Write narration, generate voiceover, and convert word boundaries into a frame-accurate timeline and subtitle table.
4. Storyboard every shot, including frame range, beat, visuals, motion, hero element, and lighting.
5. Build overlays and topic-specific visual primitives.
6. Produce a pilot shot group and a roughly 30-second preview.
7. Dispatch parallel build agents for the remaining shot groups.
8. Render the full film and calculate quantitative frame metrics.
9. Run QC agents by chapter, fix issues, re-verify, and package delivery notes.

The workflow intentionally pauses at four human checkpoints: length/language, narration approval, voiceover selection, and review of the first 30 seconds.

#### Output

- 1280x720 H.264 MP4 at 30 fps
- synchronized voiceover
- word-boundary-aligned subtitles
- chapter cards, top HUD, and bottom chapter-progress bar
- black-canvas visual system with either a star-field/fog or dot-field-wave backdrop
- supporting artifacts: research with source URLs, narration, storyboard, per-shot source code, QC reports, and delivery notes

Typical scope:

| Target length | Narration size | Shots | Approximate wall-clock effort |
|---|---:|---:|---:|
| 2-3 minutes | 280-420 English words / 650-880 Chinese chars | 24-32 | about 1 hour |
| 3-5 minutes | 420-700 English words / 1100-1400 Chinese chars | 40-50 | about 2 hours |
| 5-8 minutes | 700-1150 English words / 1650-2200 Chinese chars | 60-80 | about 2-3 hours |

#### Voice and language support

- **Chinese:** default `edge-tts` voice `zh-CN-YunxiNeural`.
- **English:** default local Kokoro-82M voice `am_liam`.
- A user-supplied TTS engine or finished narration audio can be substituted if the timeline files are supplied in the documented format.

#### Installation and requirements

Basic installation is a clone plus symlinks into Claude Code or Codex skill directories. Requirements include:

- Node.js 18+
- ffmpeg
- Python 3
- `edge-tts`, NumPy, Pillow, and SciPy
- Kokoro, soundfile, and espeak-ng for the default English local voice

Windows requires Git Bash, Python 3, Node.js, and ffmpeg; the README notes that script tests pass in simulated Windows environments but a full Windows render was not yet verified. Linux and Raspberry Pi ARM have additional Chromium/browser notes.

#### Strengths

- Strong provenance: every number, year, organization, and term shown on screen is expected to trace to a source URL.
- Deterministic and reproducible: animation is a pure function of frame number with seeded randomness.
- Good for deep explainers: the multi-agent process can sustain dozens of shots and multiple chapters.
- Built-in QC culture: includes contrast/good-frame examples, frame metrics, review prompts, fix prompts, and lessons learned.
- Human checkpoints are placed where changes are cheapest.

#### Limitations and cautions

- One deliberate visual style, with only two backdrop variations.
- Landscape 1280x720 only; no current vertical 9:16 template.
- Once narration is voiced, changing wording can re-time the whole film.
- Parallel Remotion builds are resource-intensive and may require several GB of free disk.
- Not suitable for talking-head footage, live-action-heavy videos, or recreating an existing video.
- PolyForm Noncommercial is materially different from MIT/Apache; confirm rights before commercial use.

---

### 2. doorlessai/explainer-video

- **URL:** https://github.com/doorlessai/explainer-video
- **Live style gallery:** https://doorlessai.github.io/explainer-video/
- **Type:** agent skill for Claude Code, OpenAI Codex, Google Antigravity, and Cursor.
- **License:** MIT.
- **Best for:** visually polished faceless YouTube explainers, viral-style shorts, editorial motion graphics, data/scale comparisons, 3D visual explanations, SaaS launches, and developer-product videos.

#### What it does

This repository gives a coding agent a large catalog of deterministic visual worlds rather than asking it to invent motion design from scratch. It currently advertises **132 styles across 8 collections**:

- more than 100 styles inspired by well-known YouTube explainer, animation, documentary, and science channels
- additional styles for SaaS launches, CLI demos, product reveals, and vertical shorts
- templates implemented in Three.js, WebGL, Canvas, CSS3, and related browser technology

Examples of the visual families documented in the README include:

- Kurzgesagt-like flat vector science scenes
- Vox-like editorial halftone and relief-map visuals
- 3Blue1Brown-like neural/math matrix scenes
- Johnny Harris-like geopolitical globes and maps
- Fern-like isometric crime scenes
- Jared Owen-like engineering cutaways
- BranchEducation-like microchip/silicon cutaways
- scale-comparison scenes for money, buildings, and physical quantities
- 3D product, MacBook, iPhone, Command-K, Bento-grid, pricing, and launch templates

#### Production model

The workflow is prompt-driven:

1. Pick or ask for a style ID.
2. Describe the topic, length, format, narration, captions, and sound requirements.
3. The agent writes scene parameters and builds the film in code.
4. Headless Chromium renders deterministic frames locally.
5. FFmpeg mixes the result with voice, captions, music, and procedural sound effects.
6. The `readcheck` QA suite looks for text-bound and overlap/collision problems.

The default narration path uses free neural `edge-tts`; no paid image-generation or video-generation API is required for the core render.

#### Output

- 1920x1080 landscape MP4 for 16:9
- 1080x1920 vertical MP4 for 9:16
- narration, captions, sound effects, and music when requested
- deterministic local re-renders when copy, timing, colors, data, or scene parameters change

All 132 templates are documented as supporting both 16:9 and 9:16.

#### Installation and usage

The simplest installation path is:

```bash
npx skills add doorlessai/explainer-video
```

Or ask an agent:

```text
Help me install https://github.com/doorlessai/explainer-video — clone it, run npm install, connect skills/explainer-video, and read SKILL.md.
```

Example prompt:

```text
Using explainer-video, create a 25-second 16:9 film in the wealth-scale-skyscraper style comparing $1M vs $1B in physical height, with narration, captions, Foley, and -14 LUFS 1080p MP4 output.
```

Manual installation is a normal clone, `npm install`, and then linking `skills/explainer-video` into the relevant agent skill directory. Google Antigravity additionally has a plugin path that loads an Explainer Studio side pane and director agent.

#### Strengths

- Very broad art-directed style catalog; useful when visual distinctiveness is more important than a single house style.
- Crisp typography and accurate data because text and charts are rendered as code rather than synthesized pixels.
- Zero required third-party image/video API spend for the core pipeline.
- No Three.js expertise or dedicated GPU required for normal use.
- MIT license, and the README states rendered MP4s belong to the user.
- Particularly strong fit for Shorts, faceless channels, explainers, launch videos, and visual comparisons.

#### Limitations and cautions

- It is primarily a visual/production skill; the agent still needs a reliable research and fact-checking process for educational claims.
- Because many styles are explicitly inspired by well-known channels, use them as inspiration rather than implying endorsement or copying distinctive branded assets.
- Optional external voice providers or sponsor integrations may introduce accounts, cost, or data sharing; the core local pipeline does not require them.
- Style breadth can be a downside if a consistent series identity is needed. Pick one style or a small design system before batch production.

---

### 3. vincentsch/explainroo

- **URL:** https://github.com/vincentsch/explainroo
- **Website/docs:** https://www.explainroo.com
- **Type:** free, open-source explainer-video studio and CLI designed for AI agents, with Claude Code/Codex plugin and skills.sh installation paths.
- **License:** MIT.
- **Best for:** fast local production of short narrated explainers, product demos, launch videos, vertical shorts, educational clips, and videos that must run without a cloud video-generation bill.

#### What it does

Explainroo is a local video-production runtime that an agent drives. The agent writes two central files:

- `script.md` — the narration and structure
- `scenes.js` — JavaScript scene drawings tied to words or moments in the narration

Explainroo then performs the production work:

1. **Voice:** Kokoro-82M synthesizes narration locally.
2. **Timing:** Whisper measures when each word is spoken.
3. **Pictures:** headless Chrome draws canvas scenes.
4. **Camera:** a virtual camera moves toward the object currently being explained and pulls back for context.
5. **Sound:** generated background music and small effects are ducked beneath narration.
6. **Assembly:** ffmpeg renders the final MP4 and supporting files.

The result is deterministic enough for iterative agent work: change a line, scene instruction, timing, color, or label and re-render.

#### Voice and language support

The free local Kokoro path supports English, Spanish, French, Italian, Brazilian Portuguese, Hindi, Japanese, and Mandarin Chinese, with 54 voices. ElevenLabs, Cartesia, or a user recording can be used instead. German requires one of those alternatives because Kokoro does not provide a German voice.

A single project can produce multiple language versions using separate scripts.

#### Visual and output capabilities

Built-in looks include:

- studio
- paper
- clean
- chalk
- blueprint
- midnight
- editorial

Scenes can include hand-drawn Rough.js-style lines, Lucide icons, charts, math formulas, evolving code, screenshots, screen recordings, and user-supplied media.

Outputs can include:

- MP4 video
- `.srt` and `.vtt` subtitle files
- cover/thumbnail image
- YouTube chapters
- GIF for READMEs or posts
- transparent-background MOV for compositing
- embeddable web player
- platform-specific packages for YouTube, Shorts, TikTok, Reels, LinkedIn, and X

Supported aspect ratios include wide YouTube, vertical Shorts/TikTok/Reels, 4:5 social, and square. Vertical formats can use word-by-word captions or large-caption styles.

#### Product demos

Explainroo is unusually strong for software product demos. It can:

- inspect a product's code or website
- capture screenshots, colors, fonts, logos, and copy
- rebuild screens as animated scenes
- move a pointer, click controls, and type into fields in sync with narration
- record a real app and replay the recording with narration-timed zooms and pointer movement

#### Quality checks and editing utilities

Because coding agents cannot literally watch or hear the output, explainroo exposes machine-readable checks:

- black or blank frames
- static stretches
- silence, loudness, and true peak
- text too small on a phone-sized player
- overlapping or clipped text
- words in the script that speech recognition did not hear

`explainroo check` and `verify` can also inspect videos made by other tools. `explainroo cut` can edit a talking recording by deleting words or long pauses in a text representation and applying the cuts with short crossfades.

#### Installation and requirements

```bash
npx --yes explainroo doctor --fetch
```

Requirements:

- Node.js 20.11+
- ffmpeg
- Chrome or Chromium
- no GPU required

The first run downloads roughly 860 MB of voice/timing models plus about 100 MB for the package. Tests run on Linux, macOS, and Windows.

Agent/plugin installation options include:

```text
Claude Code: /plugin marketplace add vincentsch/explainroo
then:        /plugin install explainroo@explainroo
```

```bash
codex plugin marketplace add vincentsch/explainroo
codex plugin add explainroo@explainroo
```

or:

```bash
npx skills add vincentsch/explainroo
```

Typical agent prompt:

```text
Make me a short explainer video about [topic].
Use explainroo for it: run npx --yes explainroo docs and follow what it prints.
```

#### Privacy and cost model

The core voice, timing, music, and rendering run locally with no account, key, telemetry, or per-render charge. External services are explicit opt-ins: ElevenLabs/Cartesia voices, OpenRouter images or video clips, publishing integrations, capture of external pages, and future presenter/share services.

#### Limitations and cautions

- A small `explainroo.com` watermark is enabled by default, though `"watermark": false` in `video.json` disables it.
- The best results currently depend on a capable coding agent; the README notes Claude Code with Opus-class models works best.
- AI-generated real-world clips are optional and can be inconsistent or costly; diagrams and text are better handled by the deterministic scene system.
- The consent/AI-labeling rules for presenter-like content should be followed carefully.

---

## Additional GitHub Agent Skills for Explainer Videos

### nicobailon/visual-explainer

- **URL:** https://github.com/nicobailon/visual-explainer
- **License:** MIT
- **Type:** broad visual-explanation agent skill with slide-deck and video-export capabilities, rather than a video-only pipeline.
- **Best for:** architecture diagrams, visual diff reviews, implementation-plan audits, data tables, project recaps, comparisons, fact-checks, state-machine walkthroughs, interactive HTML explanations, slide decks, short narrated MP4 explainers, and recorded web-app walkthroughs.

#### Why it is relevant to explainer videos

The core skill turns complex terminal output or technical material into a figure-first, self-contained HTML page. Its `/generate-video` command then uses the same visual-explanation model to produce a video deck and render it frame by frame as a 1080p MP4. This makes it useful when the explainer needs strong diagrams and technical accuracy but does not require a long multi-agent film-production pipeline.

#### Feature set

- Generates polished HTML pages instead of ASCII diagrams or hard-to-read terminal tables.
- Uses hand-drawn inline SVG diagrams, linked text/figure highlighting, status-chip tables, bars, sparklines, small multiples, animated steppers, scene players, replays, live figures, and optional three.js scenes.
- Follows four visual registers: **Instrument** for reviews and metrics, **Blueprint** for architecture, **Paper** for concepts, and **Editorial** for recaps and decks.
- Includes 11 palettes, optional live theme/font pickers, and shared project or personal configuration.
- Automatically upgrades complex terminal tables (4+ rows or 3+ columns) into HTML pages.
- Produces interactive output where readers can select words or figure parts, comment or answer questions, and paste or send a structured reply back to the agent.
- Can write an optional AI-readable Markdown companion beside the HTML output.

#### Commands

| Command | Purpose |
|---|---|
| `/generate-web-diagram` | Figure-first page for a topic, diagram, data, or concept |
| `/generate-visual-plan` | Interactive implementation-plan page with decisions and post-build recap |
| `/generate-slides` | Magazine-quality HTML slide deck |
| `/generate-video` | Narrated MP4 explainer or recorded live-web-app walkthrough |
| `/diff-review` | Visual diff review with architecture comparison and code review |
| `/plan-review` | Checks a plan against the codebase with evidence and accept/reject fixes |
| `/project-recap` | Mental-model snapshot for returning to a project |
| `/compare` | Side-by-side options, recommendation, and reader selection |
| `/fact-check` | Verifies a document against actual code |
| `/state-machine` | Draws and replays a state machine derived from code, including missing states, dead ends, and broken rules |

Any scrollable-page command can use `--slides` for deck output. PPTX export is available, but it is deliberately static and best-effort: animations, reader navigation, responsive layout, custom fonts, live diagrams, and JavaScript behavior remain HTML-only.

#### Video generation workflow

`/generate-video` uses a **video deck**: one HTML file whose scenes carry narration in `data-say` attributes. The `visual-explainer-video` renderer plays that deck on a virtual clock, sets beat attributes and events, captures every frame, and muxes the result with ffmpeg.

The documented video contract includes:

- typical length of 45-120 seconds across 6-12 scenes
- one claim per scene and usually 1-3 sentences per scene
- visual changes synchronized to sentence beats
- 1280x720 CSS-pixel scene canvas recorded as 1920x1080 MP4
- support for CSS animations, Web Animations API, timers, `requestAnimationFrame`, canvas, SVG, and three.js on the renderer clock
- caption rendering through `p.ve-caption`
- still-frame scene review before final rendering
- narration clips keyed by sentence hash, so only edited lines need regenerated voice audio

If no speech API key is configured, the renderer can produce a silent video with burned-in captions. Documented narration providers include ElevenLabs, Seed Audio through fal, OpenAI, and xAI; keys remain user-supplied environment variables.

The same tool can record a tutorial of a live web application through Playwright: perform one action per step, move a visible cursor, time each narration clip to the action, and mux the voice with ffmpeg. It avoids asking for credentials; the user creates reusable browser storage state separately when needed.

#### Agent and host support

The repository documents several installation paths:

- Claude Code marketplace plugin
- Pi package with a native `visual_explainer` tool
- local stdio MCP server (`visual-explainer-mcp`)
- Antigravity CLI
- Codex CLI
- OpenCode/opencode
- Cursor
- Agent Plugins clients
- OpenClaw and VS Code Copilot/Copilot CLI through guidance/configuration files

For normal HTML generation, there is no build step and no dependency beyond a browser. Video rendering additionally needs ffmpeg, Chrome or Chromium, and `playwright-core`. The video renderer can also be invoked through `npx -y -p visual-explainer -p playwright-core visual-explainer-video`.

#### Output and QA model

Generated files default to `~/.agents/diagrams/`, although native Pi and MCP installations can configure a different output directory. The renderer creates a compact `.src.html` source, builds the final HTML, checks it in a browser when Chrome and Playwright are available, and writes a contact sheet covering the first screen, figures, and steps. That sheet gives the agent visual evidence for revision without ad-hoc screenshot scripting.

#### Strengths

- Strongest choice here for interactive technical explanations that may later become slides or a short video.
- Especially good at codebase-centered material: diffs, plans, architecture, state machines, comparisons, and fact-checking against implementation.
- Figure-first design rules are more sophisticated than generic "make slides" prompting.
- Broad host support, including MCP and multiple coding-agent skill systems.
- HTML remains portable and editable; video is an optional output rather than the only output.

#### Limitations and cautions

- Not a long-form multi-chapter video production system like `anything2explainer` or OpenMontage; video output is best suited to short deck-style explainers.
- Narration is not fully local by default: the documented voice paths use external speech APIs unless the user supplies audio another way.
- PPTX output is static and lossy; use the HTML deck when fidelity matters.
- Results depend on model capability and on the host harness's ability to open browser output.
- MCP rendering is intentionally confined to an output-directory jail; review the security model before exposing it to a broader agent environment.

### petergyang/video-explainer

- **URL:** https://github.com/petergyang/video-explainer
- **License:** MIT
- Turns a topic, document, codebase, or URL into a roughly 1-minute explainer using Claude, ChatGPT, Gemini, or another agent.
- Three visual modes: high-energy 2D motion graphics, hand-drawn illustrated style, and single-take Three.js 3D flythroughs.
- Uses HyperFrames for HTML/Canvas/WebGL rendering and Parakeet for local speech alignment.
- Supports local free voiceover, Gemini TTS, music/sound effects, synchronized captions, web media with attribution, vertical output, and a browser review page with frame-pinned comments.
- Good fit when speed and ease of use matter more than a long multi-chapter production.

### iart-ai/explainer-video-skills

- **URL:** https://github.com/iart-ai/explainer-video-skills
- **License:** MIT
- A suite rather than one skill: `explainer-video`, `repo-launch-video`, `wrapped-video`, `diagram-animation`, `whiteboard-animation`, and `isometric-animation`.
- Covers narrated 30-90 second explainers, repository launch videos, personalized year-in-review videos, progressive diagrams/charts, VideoScribe-style draw-on videos, and 2.5D/isometric scenes.
- Installable through `npx skills add iart-ai/explainer-video-skills` or as a Claude Code plugin marketplace; documented for Claude Code, Cursor, Codex, and many other agents.
- Good fit for product teams that need several reusable motion formats rather than one monolithic pipeline.

### Marwanenoudouar10/motion-explainer

- **URL:** https://github.com/Marwanenoudouar10/motion-explainer
- **License:** MIT
- Claude Code skill for narrated, music-led, or text-only motion-graphics explainers in Remotion.
- Emphasizes research and fact-checking, script judgment, voice timing, chapter-by-chapter parallel builds, polish agents, word-synced captions, sound effects, music, audio mastering, and QA.
- Supports process explanations, timelines, comparisons, lists, data stories, maps, walkthroughs, and kinetic typography.
- Template includes safe zones for 9:16 by default, with 16:9 and 1:1 available.
- Requires Node.js 18+, ffmpeg, Python 3.9+, whisper.cpp for word timing, and an external TTS account or user-recorded voice.
- Good fit for careful, editorial-quality vertical or horizontal motion graphics where the user is willing to participate in voice generation.

### manoletre/explainer-video

- **URL:** https://github.com/manoletre/explainer-video
- **License:** MIT
- Skill for Claude Code and Devin aimed at technical, mathematical, scientific, and paper-based explainers.
- Researches the source, writes narration, plans visuals, selects the best framework for the machine, animates, voices locally with Kokoro, verifies speech with faster-whisper, and emits subtitles plus a formula/source cheat sheet.
- Framework picker chooses among Remotion for general 2D, Motion Canvas for vector tweening, three.js for simple 3D, ManimGX for math/3D math, Manim Community for CPU-friendly 2D math, and Blender for photoreal shots.
- Hardware-aware: inspects CPU, RAM, disk, GPU, Node, ManimGX, and voice speed before choosing a renderer.
- Best documented for macOS and Linux; strong choice for interview prep, CS concepts, math, and research-paper explanations.

### baskb/explainer-video

- **URL:** https://github.com/baskb/explainer-video
- **License:** MIT
- Claude Code skill that produces a 3-5 minute 1920x1080 MP4 from a script or document, styled after a company website.
- Uses Remotion React components timed to spoken words; extracts brand colors, fonts, and logo material from a target website.
- Includes generated music/sounds, edge-tts narration, multilingual subtitle files, subtitle burning, website screenshots, and review checkpoints.
- Requires Claude Code, Node.js 20+, full ffmpeg/ffprobe with libass, Python 3, `edge-tts`, and NumPy.
- Good fit for internal corporate explainers, customer-facing brand-matched videos, and document-to-video conversion.
- Note the README's licensing cautions: edge-tts is fine for trials/internal use, but public production voice use may require Azure AI Speech or a human voice; website brand assets remain the owner's property.

### lubomier/explainer-video-skill

- **URL:** https://github.com/lubomier/explainer-video-skill
- **License:** MIT
- Claude Code skill for animated explainers with AI-drawn characters, scenes, and props, animated in Remotion.
- Deliberately avoids text-to-video models so characters remain consistent and every frame can be reproduced.
- Starter project includes storyboard layout, parallax camera moves, pose crossfades, loudness-envelope lip sync, music ducking, opening/closing cards, and subtitle support.
- Includes useful audio gates: music/effects cannot mask the voice, startling effects are rejected, and voice regeneration is line-scoped so unchanged takes are preserved.
- Supports pluggable media backends for Gemini images, ElevenLabs speech/effects/music, free edge-tts, and local background removal.
- Good fit for story-led explainers, character consistency, educational narratives, and teams wanting explicit reproducible project structure.

### mhuot/explainer-video-skill

- **URL:** https://github.com/mhuot/explainer-video-skill
- **License:** MIT
- Agent skill for 45-90 second narrated concept explainers and solution-preview videos, with a strong offline/local-production emphasis.
- Pipeline: research, outline, locked script, per-scene Kokoro TTS, measured timing, HTML/CSS/GSAP scenes rendered by HyperFrames, deterministic headless-Chrome render, FFmpeg encoding, and ffprobe/frame/loudness self-review.
- Designed to be auditable: script, measured timings, decision log, QA evidence, and the one-file HTML composition are all inspectable.
- Supports Scout, GitHub Copilot CLI, Claude Code, Gemini CLI/Antigravity, and generic file+shell agents.
- Docker-first `skills-video-engine` reduces host dependency problems; native installation is also documented.
- Good fit for offline or privacy-sensitive production, customer presentations, dashboard walkthroughs, and short concept explainers.

### mgpai22/kinesis

- **URL:** https://github.com/mgpai22/kinesis
- **License:** MIT
- Agent skill for narrated, captioned, 3Blue1Brown-style educational videos.
- Writes a storyboard and one HTML scene per chapter, synthesizes narration through Fish Audio, renders in headless Chromium, mixes a generated music bed, audits motion/voice/captions, and publishes a 1080p MP4 with chapters.
- Unusually strong teaching-oriented workflow: asks how deep the viewer wants to go, audits unfamiliar terms, supports repository discovery, and can generate an optional quiz/lesson page with timestamped review links.
- Supports Claude Code, Codex, Cursor, Grok Build, OpenBot, OMP, Antigravity, Gemini CLI, GitHub Copilot, OpenCode, and manual skill installation.
- Has explicit Windows support and notes, but requires Bun 1.4.4+, ffmpeg with libass, Chromium headless shell, and a paid Fish Audio API key.
- Good fit for rigorous technical lessons where audience calibration and comprehension matter.

### noelpuig/claude-explains

- **URL:** https://github.com/noelpuig/claude-explains
- **License:** MIT
- Claude Code pipeline for animated explanation, presentation, tutorial, infographic, onboarding, course, and product-demo videos.
- Emphasizes persistent diagrams that stay on screen and transform while narration progresses, rather than slide-like flashes of disconnected visuals.
- Multi-agent pipeline can decompose long content into chapters; the README claims no fixed duration limit, including long courses.
- Renderer uses deterministic browser time control so headless frame capture is frame-accurate regardless of machine speed.
- Includes interactive HTML review with annotation boxes and structured feedback that can be pasted back into Claude.
- Good fit for long-form technical walkthroughs, codebase tours, onboarding, and videos where context must persist visually.

### triptu/create-explainer-videos

- **URL:** https://github.com/triptu/create-explainer-videos
- **License:** MIT
- Lightweight agent-driven project for turning blog posts, research papers, pull requests, or rough notes into short narrated videos with captions.
- Designed to be pasted directly into Claude Code, Codex, Cursor, or another coding agent; the agent clones and follows the repository instructions.
- Default voice is free and local; an OpenRouter key can enable a more natural Gemini voice.
- Two visual modes: clean slide-style explainers and a more animated Kurzgesagt-like story mode with a robot host, music, sound design, and optional two-voice conversation.
- Good fit for quick personal-use conversion of reading material into watchable explanations.

### wshuyi/remotion-video-skill

- **URL:** https://github.com/wshuyi/remotion-video-skill
- **License:** MIT
- General Claude Code skill for creating programmatic videos with Remotion.
- Scene-based architecture with automatic timing, animations, subtitles, music visualization, and TTS through free Edge TTS or paid MiniMax/voice cloning.
- Useful as a simpler foundation when the goal is not specifically an explainer but a tutorial, data-visualization video, or music/visualization piece.
- Requires Node.js 18+, Python 3.8+, ffmpeg/ffprobe, and a Claude Code skills-folder installation.

### remotion-dev/skills

- **URL:** https://github.com/remotion-dev/skills
- Official Remotion agent skills for Claude Code, Codex, Grok Build, Kimi Code, OpenCode, and other agents.
- Includes skills for project/composition creation, markup best practices, Studio preview, rendering, captions/subtitles, map animations, reusable elements, interactivity, SaaS architecture, documentation lookup, licensing, upgrades, and multimedia handling.
- Install in a Remotion project with `npx remotion skills add`, or generally with `npx skills add remotion-dev/skills`.
- Not an end-to-end explainer pipeline by itself, but highly valuable as the authoritative foundation underneath a custom Remotion-based explainer workflow.

---

## Broader Open-Source Video Production Systems

### heygen-com/hyperframes

- **URL:** https://github.com/heygen-com/hyperframes
- **License:** Apache-2.0
- Open-source framework and editor for turning HTML, CSS, JavaScript, media, and seekable animations into deterministic MP4 video.
- Positioned as "Write HTML. Render video. Built for agents." No React required.
- Can be used through a browser studio, desktop app, coding-agent skills, CLI, cloud rendering, or AWS Lambda.
- Agent skills cover video creation, editing, captions, reverse-engineering/remaking videos, slideshow, Figma, style sampling, and porting Remotion projects.
- Especially useful for product demos, launch videos, faceless explainers, docs-to-video, real-UI motion graphics, chart/map animations, and editable HTML-based video projects.
- Several explainer skills use it as the rendering engine because browsers are good at precise typography, Canvas, SVG, WebGL, and deterministic layout.

### OpenMontageInc/OpenMontage

- **URL:** https://github.com/OpenMontageInc/OpenMontage
- **License:** AGPL-3.0
- Agent-first open-source video production system: the AI coding assistant is the orchestrator, while Python tools, YAML pipeline manifests, Markdown director skills, schemas, and checkpoints define the production process.
- Includes an **Animated Explainer** pipeline plus animation, avatar spokesperson, cinematic, clip factory, documentary montage, hybrid, localization/dub, podcast repurpose, screen demo, and talking-head pipelines.
- Typical flow: research, proposal, script, scene plan, assets, edit, compose.
- Research is a first-class stage that gathers current source material and audience questions before scripting.
- Provides a large tool/provider abstraction for video generation, image creation, TTS, music, mixing, subtitles, enhancement, analysis, avatars, composition, and rendering.
- Supports both paid cloud providers and local/free alternatives, with scored provider selection, quality gates, budget controls, decision logs, and post-render self-review.
- Good fit when an explainer is only one part of a larger production workflow involving stock footage, generated media, editing, localization, or multi-format distribution.
- AGPL-3.0 licensing is important for commercial or hosted-service use cases.

### Remotion

- **URL:** https://github.com/remotion-dev/remotion
- **Website:** https://www.remotion.dev/
- Programmatic video framework for React/TypeScript.
- Best for teams that want complete control over scenes, layout, animation, data visualization, subtitles, audio, and batch rendering.
- Many explainer skills above use it because React components are a natural way for coding agents to compose deterministic video.
- Remotion has its own license terms: free for individuals/small teams under defined limits, with company licensing for larger organizations. Check the current license before commercial deployment.

### Revideo

- **URL:** https://github.com/midrender/revideo
- **License:** MIT
- Programmatic video-editing framework designed for AI pipelines.
- Useful when video generation must be embedded in an application or automated content system rather than driven interactively by an agent.
- Good fit for data-driven video generation, template rendering, and custom editing workflows.

### Motion Canvas

- **URL:** https://github.com/motion-canvas/motion-canvas
- **License:** MIT
- TypeScript/Web-based framework for visualizing ideas with code.
- Strong for vector animation, programmatic diagrams, educational visualizations, and Manim-like tweens in a web toolchain.
- Not a complete explainer pipeline; pair it with TTS, alignment, ffmpeg, and an agent skill or custom orchestration.

### Manim Community

- **URL:** https://github.com/ManimCommunity/manim
- **License:** MIT
- Community-maintained Python framework for mathematical animations.
- Best for equations, geometry, graphs, linear algebra, and other math-first explanations.
- Requires more manual scene authoring and does not itself provide agent orchestration, narration alignment, or a complete explainer pipeline.

---

## Topic-to-Video Automation Pipelines

These repositories are less focused on precise motion-graphics explainers, but they are useful when the goal is fast faceless-video automation from a topic.

### harry0703/MoneyPrinterTurbo

- **URL:** https://github.com/harry0703/MoneyPrinterTurbo
- **License:** MIT
- Starts with a topic or keyword and produces an HD short video: AI script, voiceover, footage, subtitles, background music, and edit.
- Supports AI Agent, WebUI, API, and CLI workflows; batch generation; task history; and custom scripts, footage, or audio.
- Supports vertical 9:16, horizontal 16:9, and square 1:1 output.
- Can use stock footage sources such as Pexels/Pixabay/Coverr, user media, or configured AI video-generation providers.
- Includes optional publishing automation for TikTok, Instagram, and YouTube Shorts.
- Best for high-volume short-form content. Less suitable when precise diagrams, code, formulas, or exact on-screen data are central.

### linyqh/NarratoAI

- **URL:** https://github.com/linyqh/NarratoAI
- **License:** MIT
- All-in-one AI narration/commentary and automated editing tool.
- Pipeline covers LLM-written commentary, automated video clipping, TTS voiceover, subtitle generation, background music, and final composition.
- Supports multiple LLM and TTS providers, local deployment, Docker, and a Streamlit WebUI.
- Best for movie/documentary/drama commentary and transforming existing footage into narrated content, rather than generating precise explanatory diagrams from scratch.

### RayVentura/ShortGPT

- **URL:** https://github.com/RayVentura/ShortGPT
- **License:** MIT
- Experimental framework for automating YouTube Shorts and TikTok-style channel content.
- Useful as a reference architecture for script generation, asset sourcing, voiceover, editing, and automated publishing.
- Treat as a framework/research project rather than a polished explainer-production skill.

---

## Curated Directories and Research Indexes

These are useful for finding newly published agent video skills. Treat their security grades and benchmark claims as starting points, not a substitute for reviewing code and install scripts yourself.

- [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) — large, frequently refreshed collection of open-source video skills/toolkits for Claude Code, Codex, and other agents. Organized by frameworks, promos/demos, explainers, editing, shorts/social, avatars, stories/animation, motion graphics, scripts/learning, and music videos. Includes security grading and an end-to-end benchmark of selected skills.
- [clonn/awesome-agent-video-skills](https://github.com/clonn/awesome-agent-video-skills) — English-first curated list of agent video skills, plugins, MCP servers, and toolkits, with license and installation notes.
- [ella-wang-opus/awesome-video-skills](https://github.com/ella-wang-opus/awesome-video-skills) — video-first curated index of open-source agent skills for production and supporting visual work.
- [heygen-com/hyperframes-community-skills](https://github.com/heygen-com/hyperframes-community-skills) — community-maintained HyperFrames skills, including Vox-style collage explainers, camera/3D captions, paint/handwriting animation, and social formats. Review carefully before use because community skills vary in quality and maintenance.

---

## Hosted Commercial Tools for Presentation, Avatar, and Narrated Videos

These are not GitHub agent skills, but they remain useful when a hosted editor, avatars, brand kits, team collaboration, or managed rendering is more important than local deterministic control.

| Tool | URL | Best for | Notes |
|---|---|---|---|
| Pictory.ai | https://pictory.ai/ | Text, blogs, scripts, and PPT-to-video | Automatic editing, captions, ElevenLabs-powered voices, brand kits, multiple aspect ratios, API access |
| Runway ML | https://runwayml.com/ | Cinematic AI video and generated slide/visual assets | Strong generative video/editing platform; useful for B-roll and visual experimentation rather than precise technical diagrams |
| InVideo | https://invideo.io/ | Presentation-to-video and marketing videos | PPTX conversion, summarization, templates, voiceover in many languages, collaboration |
| Synthesia | https://www.synthesia.io/ | AI-presenter training and corporate videos | Custom/library avatars, multilingual generation, script-to-video workflow |
| Steve AI | https://app.steve.ai/ | Automatic presentation-to-narrated-video | Scene-by-scene video construction and automatic narration |
| Veed.io | https://www.veed.io/ai | Browser-based editing, captions, and presentation conversion | Auto-captioning, templates, voiceover editing, no local install |
| Descript | https://www.descript.com/ | Text-based video/audio editing and voiceover | Overdub voice cloning, transcription, screen recording, presentation import |
| Lumen5 | https://www.lumen5.com/ | Documents, blog posts, and presentations to social videos | Storyboard generation, scene suggestions, brand controls, social optimization |
| Colossyan | https://www.colossyan.com/ | Training videos with AI presenters | Custom avatars, scripts, templates, bulk generation |
| HeyGen | https://www.heygen.com/ | Avatar and talking-head videos | Presentation/video generation, many avatar and language options, subtitles, brand customization |
| Fliki | https://fliki.ai/features/ai-presentation-maker | AI presentations plus narrated MP4s | AI copy, neural voiceover, avatars, captions, many languages, PPTX/PDF/image/MP4 export |
| ChatSlide | https://www.chatslide.ai/ai-presentation-maker | Documents/research papers/YouTube URLs to slides and videos | Multi-document input, OCR, speaker notes, charts, voice/avatar narration, PPTX/Keynote/PDF/MP4 export |
| SlideVids | https://slidevids.com/ | PPTX-to-narrated-video automation | AI voices, voice cloning, API/CLI access, editorial export formats |
| Libertify | https://www.libertify.com/ai-presentation-to-video/ | Interactive presentation videos | AI narration, animation, chat layer, sharing links, engagement analytics |

---

## Selection Guidance

### Choose an agent-driven code skill when

- the video must explain a mechanism, architecture, equation, codebase, process, or data accurately
- exact text, numbers, labels, charts, source code, and diagrams matter
- you expect repeated revisions and want one-line changes rather than regenerating a whole clip
- you need source control, reproducibility, review evidence, or batch generation
- you want the video itself to be inspectable source code

### Choose a hosted avatar/slide tool when

- a realistic presenter is more important than motion-graphics explanation
- non-technical users need a GUI editor
- brand approval, collaboration, or enterprise asset management matters
- turnaround time is more important than deterministic scene-level control

### Choose a topic-to-short pipeline when

- you are producing high-volume social clips
- stock footage or generated B-roll is acceptable
- precise diagrams and exact visual continuity are less important
- automated publishing matters

### Evaluation checklist before installing a skill

1. **License:** check both the skill license and renderer license. `anything2explainer` is noncommercial-only by default; OpenMontage is AGPL; Remotion has separate commercial terms.
2. **Execution risk:** agent skills can run shell commands, install packages, download models, and read local files. Inspect `SKILL.md`, scripts, and install instructions before use.
3. **Network/data exposure:** determine whether narration, prompts, documents, screenshots, or source code leave the machine.
4. **Cost:** local rendering may be free, but TTS, image generation, video models, stock media, publishing, and avatars can incur usage-based costs.
5. **Windows compatibility:** many skills are developed macOS/Linux-first. Check for PowerShell instructions, ffmpeg/libass availability, browser paths, symlink behavior, and Unicode/encoding issues.
6. **Factuality:** prefer skills with an explicit research, citation, fact-check, or claim-review stage. A beautiful renderer does not guarantee correct content.
7. **Voice rights and disclosure:** do not clone a real person's voice without consent. Follow platform synthetic-media and AI-disclosure rules.
8. **Editing workflow:** look for checkpoints, browser review pages, contact sheets, frame QA, loudness checks, subtitle validation, and re-render scoping.

---

## Related Wiki Pages

- [AI-Agent-Tools-Skills-Slide-Generation](https://github.com/spinningideas/resources/wiki/AI-Agent-Tools-Skills-Slide-Generation) — slide-generation skills and slide-to-video tools, including Fliki, HyperFrames, HeyGen Slideshow Maker, ChatSlide, SlideVids, and Libertify.
- [AI-Video-Resources](https://github.com/spinningideas/resources/wiki/AI-Video-Resources) — broader AI video generation, editing, production, and pipeline resources including HyperFrames, OpenMontage, Remotion, Revideo, MoneyPrinterTurbo, NarratoAI, and ShortGPT.
- [AI-Video-Generation](https://github.com/spinningideas/resources/wiki/AI-Video-Generation) — general video-generation providers, apps, models, and resources.
- [AI-Video-Image-Generation-Providers](https://github.com/spinningideas/resources/wiki/AI-Video-Image-Generation-Providers) — API aggregators, official model providers, and browser/video-generation tooling.
- [AI-Tools-Voice-TTS-STT](https://github.com/spinningideas/resources/wiki/AI-Tools-Voice-TTS-STT) — voice synthesis and speech-recognition tools relevant to narration and word-level timing.
- [Three-JS](https://github.com/spinningideas/resources/wiki/Three-JS) — relevant to deterministic 3D explainer scenes and WebGL-based video templates.
