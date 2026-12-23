# AI Agent Skills for 3D Design & Scene Creation

This page collects AI agent skills, MCP servers, Blender/DCC plugins, open-source pipelines, hosted generators, and capture tools for creating, editing, reconstructing, and exporting 3D models and scenes.

Researched on 2026-12-23. Star counts, licenses, hosted pricing, and install instructions are volatile; verify the linked repository or docs before adopting anything.

It is useful to separate four kinds of resources that are often conflated:

1. **Agent skills** teach a coding agent a workflow: when to measure, which Blender/Python commands to write, how to verify renders, and how to package exports.
2. **MCP servers and DCC plugins** expose live tools to an agent, such as executing Blender Python, reading the viewport, importing meshes, or generating materials.
3. **Generative models and hosted services** produce meshes, textures, splats, or scene assets from text, images, video, or layouts.
4. **Capture apps and photogrammetry tools** create the source data: photos, video, LiDAR scans, Gaussian splats, or camera solves.

The strongest workflows usually combine these layers: capture or prompt -> generate/reconstruct -> import into Blender/engine -> agent verifies and refines -> export GLB/FBX/BLEND/STEP.

---

## Quick Picks

| Need | Best first resource | Why |
|---|---|---|
| Rebuild a real room/place from phone video into editable Blender geometry | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Measures first, solves cameras, builds ordinary editable geometry, and labels measured vs guessed evidence |
| Let an agent operate a live Blender session | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | Mature community MCP bridge with `execute_blender_code` and viewport screenshots; detailed setup is also in [AI-Tools-3D-Structure-Design](https://github.com/spinningideas/resources/wiki/AI-Tools-3D-Structure-Design) |
| Newer Blender MCP alternatives | [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender), [anomalyco/baku](https://github.com/anomalyco/baku), [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Typed tool surfaces, headless Blender, or a Rust-native 3D engine alternative |
| Broad Blender production skills | [arjun988/blender-skills](https://github.com/arjun988/blender-skills), [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | Large skill collections covering modeling, UVs, PBR, baking, rigging, animation, export, and QA |
| Photo/reference -> editable Three.js model | [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | Procedural, code-only Three.js output with animation-ready hierarchy and quality gates |
| Local image/prompt -> 3D mesh on your GPU | [lightningpixel/modly](https://github.com/lightningpixel/modly), [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2), [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Privacy/local control; hardware and license requirements differ sharply |
| Hosted text/image -> 3D with agent access | [Meshy MCP](https://docs.meshy.ai/en/api/remote-mcp), [Tripo Studio MCP](https://studio.tripo3d.ai/mcp), [Sloyd MCP](https://www.sloyd.ai/mcp) | Fast hosted generation, account/OAuth or API-key auth, credits-based pricing |
| Gaussian splat capture/edit/reconstruction | [ooolabdev/ooosplat](https://github.com/ooolabdev/ooosplat), [Scaniverse](https://scaniverse.com/), [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough) | Local or mobile capture plus agent-friendly export and Blender/web conversion skills |
| CAD / 3D-printable hardware from prompts | [flowful-ai/cad-skill](https://github.com/flowful-ai/cad-skill), [amagine-ai/Amagine3D](https://github.com/amagine-ai/Amagine3D) | Parametric CadQuery/OpenCASCADE-style output and editable STEP/STL/3MF hardware designs |

---

## Featured: TiElixir/blender-anything

- **URL:** https://github.com/TiElixir/blender-anything
- **Type:** Agent skill plus ordinary Python scripts; Claude Code plugin first, with a portable `SKILL.md` for other agents that read skills folders.
- **License:** MIT
- **Created / stars:** created 2026-12-16; about 2.1k stars on 2026-12-23
- **Best for:** turning a phone video of a real interior, facade, street, courtyard, shop, or furnished room into an editable, real-scale Blender scene.

### What it does

`blender-anything` is not a mesh generator. It is a measurement-and-reconstruction workflow:

1. Pull frames from the video and identify useful marks: corners, screws, tile joints, floor edges, and repeated features.
2. Solve the phone camera path and scene surfaces together, producing positions with standard errors where possible.
3. Use a known size — floor tile, brick, door height, LiDAR scan, or photogrammetry model — to put the result in metres.
4. Build ordinary Blender geometry: walls, floors, objects, cloth/cushions/fur approximations, lights, and cameras.
5. Fit the phone's exposure and lens glow, then compare renders against the original frames and iterate.
6. Report evidence quality: objects are described as measured, estimated, or guessed, with centimetre error where available.

The output is editable scene geometry, not a baked video or opaque reconstruction. The same-shot camera path can follow the phone movement, and the scene can be relit or modified after the fact.

### Requirements and install

Requirements:

- Blender 5
- ffmpeg
- Python 3.10+
- Claude Code for the packaged plugin path; other agents can use `skills/blender-anything` directly if they support `SKILL.md`

Claude Code install:

```text
/plugin marketplace add TiElixir/blender-anything
/plugin install blender-anything@blender-anything
```

Example prompt from the README:

```text
Rebuild this room in Blender from D:\videos\living-room.mp4. The floor tiles are 60 cm, and floorplan.jpg is my robot vacuum's map.
```

The agent installs needed Python packages into a project-local `.venv`; it does not touch other Python installs.

### Inputs that improve results

| Input | Value |
|---|---|
| Phone video | Required. Supplies camera path, shapes, colors, and lighting. |
| One known size | Strongly recommended. Tile, brick, or door height sets metric scale. Without it, sizes are relative. |
| Robot-vacuum floor plan | Optional second opinion on wall angles, room outline, and scale. Treat it as a check, not truth: it shows where the robot could drive and knows nothing about heights. |
| Phone LiDAR scan | Optional real-size reference and wall/height check. PLY is best; OBJ/LAS also work, and GLB/FBX/USDZ can be converted. |
| RealityScan/photogrammetry model | Optional shape check or camera-solve source. Useful for glossy/organic scenes where pure video solving is weak. |

### Capture guidance

The README emphasizes that filming quality matters more than later cleanup:

- Walk through the space instead of only panning in place; depth comes from parallax.
- Move slowly, keep lights stable, avoid blur, and keep each area in view for several seconds.
- Include floor and at least one known-size reference.
- Finish where you started for loop closure.

### Reported accuracy

On clean synthetic test films with human-like mark noise:

| Scene | Cameras solved | Typical camera position error | Focal length | Exposure error |
|---|---:|---:|---:|---:|
| Night room | 24/24 | 0.8 cm | 636 px vs true 640 | within 0.2 stops |
| Courtyard | 24/24 | 1.6 cm | 642 px vs true 640 | within 0.01 stops |

On a real 33-second clip, 32 of 38 frames solved from rough guesses, median marks were 1.6 px off, and room sizes were within about 5% of a careful hand-tuned solve.

### Strengths

- Produces editable Blender geometry with real-world scale rather than a non-editable splat or baked mesh.
- Explicitly separates measured, estimated, and guessed content.
- Uses optional floor plans, LiDAR scans, and photogrammetry as checks instead of blindly trusting video.
- Scripts can run without an agent once Python is set up; the agent mainly handles marking, iteration, and scene judgment.
- MIT license and local scripts keep the reconstruction pipeline inspectable.

### Limitations and cautions

- Not one-click: the agent marks points, reads errors, and repeats; a detailed room can take an hour or more.
- Works well on rooms, shops, facades, streets, courtyards, furniture, and boxy objects.
- Works badly on trees, terrain, water, crowds, mirrors, and glass walls; use photogrammetry or Gaussian splatting there.
- Cloth folds, small clutter, patterns, and unseen areas remain approximate or guessed.
- Privacy matters: the agent sees video frames, so the model provider's privacy terms apply. Film only places you are allowed to film, and ask before sharing models of someone else's home. The skill instructs the agent to leave people out and obscure readable screens, letters, and plates.

---

## Recent GitHub Skills & Agent Tools

The tables below focus on repositories created in the last year with more than 20 stars when checked on 2026-12-23. A few foundational or older runtimes are included where they are the practical default; those rows are marked. They are grouped by job rather than ranked; "license" means the GitHub-detected SPDX license unless noted otherwise.

### Blender & DCC Agent Skills

| Repository | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | 2026-12-16 | ~2.1k | MIT | Video-to-editable-Blender scene reconstruction; see featured section above |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 2026-07-05 | ~9.2k | MIT | 94 specialist Blender skills for Cursor, Claude Code, Kiro, and Codex; blockout-to-engine-export pipeline |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | 2026-10-14 | ~7.2k | MIT | Professional Blender 5.3 workflows: modeling, UVs, PBR, baking, rigging, animation, export, QA |
| [achimala/dream-loop](https://github.com/achimala/dream-loop) | 2026-09-07 | ~2.9k | MIT | Blender + image generation + subagent critic loop for ambitious 3D visuals |
| [viettranx/3dviz-pro-max](https://github.com/viettranx/3dviz-pro-max) | 2026-09-10 | ~1.8k | MIT | Creative 3D visualization skills for Three.js/Blender scenes; Claude Code and Codex plugin with recipes and studies |
| [Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint) | 2026-11-24 | ~555 | MIT | Pen sketch/floor plan/reference images -> self-assembling photoreal Blender house; already detailed in [AI-Tools-3D-Structure-Design](https://github.com/spinningideas/resources/wiki/AI-Tools-3D-Structure-Design) |
| [Prithvi-Web/cinematic-city-blender](https://github.com/Prithvi-Web/cinematic-city-blender) | 2026-12-16 | ~535 | MIT | 10-second 8K Blender city film built entirely with code, plus guide/source/Claude Code skill |
| [kevinbadi/blender-skills](https://github.com/kevinbadi/blender-skills) | 2026-04-04 | ~518 | none detected | Blender skills for Claude Code focused on 3D product generation and camera animation |
| [cth9191/blender-to-web](https://github.com/cth9191/blender-to-web) | 2026-09-12 | ~513 | MIT | Two skills: build detailed Blender models from numeric specs with agents, then move them to live Three.js pages |
| [gokayfem/image-to-sculpt](https://github.com/gokayfem/image-to-sculpt) | 2026-11-08 | ~693 | MIT | One image -> measured 3D sculpt with registered views, map-fitting passes, Blender replay, and timelapse |
| [mromidev/claude-blender-skills](https://github.com/mromidev/claude-blender-skills) | 2026-10-25 | ~428 | MIT | Realistic Blender animation workflows plus the actual scripts behind YouTube examples |
| [flowful-ai/cad-skill](https://github.com/flowful-ai/cad-skill) | 2026-02-10 | ~810 | check LICENSE | Claude Code skill for parametric 3D-printable models with CadQuery |
| [PHUMWIWAT/3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) | 2026-12-07 | ~83 | MIT | PNG/procedural/AI models -> low-poly game-ready FiveM/GTA V props via Blender + Sollumz |
| [viczx1/viczx-sculpt](https://github.com/viczx1/viczx-sculpt) | 2026-12-14 | ~28 | GPL-3.0 | Text-to-3D engine for agents: scripts become textured, rigged glTF models; MCP server, no GPU, ~5 MB Rust |

### Blender Control, Headless Engines & MCP Bridges

| Repository | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | 2025-03-07 | ~40.9k | GPL-3.0 / MIT components | Foundational Blender MCP bridge for any LLM; older than one year but still the most widely used control path |
| [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | 2026-11-09 | ~397 | check LICENSE | Blender MCP server/add-on with 741 typed tools for modeling, sculpting, rigging, animation, rendering in Blender 3.6-5.3 |
| [anomalyco/baku](https://github.com/anomalyco/baku) | 2026-12-08 | ~1.5k | check LICENSE | Agent-first headless Blender: warm daemon, CLI + MCP, bpy API in JavaScript via Psychoscript |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 2026-12-02 | ~36.7k | GPL-3.0 | 1.2 MB pure-Rust B-rep 3D modeling engine positioned as a headless-Blender alternative; CLI + MCP |
| [voyager-so/vork](https://github.com/voyager-so/vork) | 2026-11-05 | ~2.8k | check LICENSE | Rust 3D/VFX/motion-graphics engine on Vulkan and Metal for AI agents |
| [brainfish-ai/motion](https://github.com/brainfish-ai/motion) | 2026-11-30 | ~32 | Apache-2.0 | Rust + wgpu 3D engine for agents; TypeScript-driven animated scenes on WebGPU/WebGL2 with physics, splats, WebXR |
| [nirholas/three.ws](https://github.com/nirholas/three.ws) | 2026-01-08 | ~311 | Apache-2.0 | Text/photo -> rigged GLB avatars and 3D models through MCP, Claude Code plugin, one-tag Three.js embed, LLM brain, Solana wallet |

### Three.js, Web, Game, Character & General 3D Skills

| Repository | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | 2026-07-15 | ~23.6k | Apache-2.0 | One reference image -> code-only procedural Three.js `THREE.Group` with pivots, sockets, colliders, staged quality gates |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | 2026-06-14 | ~4.0k | MIT | Playable polished Three.js browser games: gameplay, graphics, UI, QA, optional AI-generated assets |
| [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) | 2026-09-24 | ~319 | MIT | Concept art -> rigged game-ready Blender assets measured against references |
| [SyphoDev-yt/roblox-ai-skills](https://github.com/SyphoDev-yt/roblox-ai-skills) | 2026-10-07 | ~469 | check LICENSE | 18 Roblox skills for Claude Code/Codex/Cursor/Gemini CLI: Luau, UI, maps, 3D models, VFX, SFX, animation, cutscenes |
| [CXP-2024/cxp-character-forge](https://github.com/CXP-2024/cxp-character-forge) | 2026-10-23 | ~127 | none detected | One illustration -> MMD-ready 3D character: Tripo generation, component texturing, rigging, expressions, Houdini cloth, rendering |
| [CharlieDreemur/Anyone3D](https://github.com/CharlieDreemur/Anyone3D) | 2026-12-15 | ~419 | MIT | Portrait -> editable 3D head in Blender with expression sheets, face fitting, shape keys, modeled mouth geometry |
| [matinsizen/ai-3d-animator-skill](https://github.com/matinsizen/ai-3d-animator-skill) | 2026-11-04 | ~109 | MIT | LLM -> professional 3D artist/animator workflows across Three.js + Blender, 14 art styles, rigged examples, film-grade animation/sound |
| [codepawl/creator-generalist](https://github.com/codepawl/creator-generalist) | 2026-11-06 | ~450 | MIT | Generalist 2D/3D creation skills for agents |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 2026-10-08 | ~32.8k | MIT | Agent skill for detailed interactive isometric illustrations of machines/systems; SVG plus optional WebGL shaders and 3D effects — adjacent to 3D scene work rather than a mesh pipeline |

### Gaussian Splats, Scans & Reconstruction Skills

| Repository | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [ooolabdev/ooosplat](https://github.com/ooolabdev/ooosplat) | 2026-08-15 | ~3.0k | Apache-2.0 | Local desktop app: videos/images -> 3D Gaussian splats in one click; COLMAP + Brush locally, agent-callable, Win/macOS/Linux alpha |
| [jaccen/Awesome-Gaussian-Skills](https://github.com/jaccen/Awesome-Gaussian-Skills) | 2026-04-28 | ~249 | Apache-2.0 | 1000+ arXiv-verified 3DGS methods, 15 agent skills, MCP server with 34 tools, open ebook |
| [michaelrubloff/splat-walkthrough](https://github.com/michaelrubloff/splat-walkthrough) | 2026-12-03 | ~183 | Apache-2.0 | Direct a Gaussian splat into a controllable video; free skill for Claude Code and other agents using Remotion, HyperFrames, or PlayCanvas |
| [gokayfem/gaussian-splat-to-blender-nodes](https://github.com/gokayfem/gaussian-splat-to-blender-nodes) | 2026-10-24 | ~95 | MIT | Reconstruct Gaussian splats as editable Blender Geometry Nodes meshes and Shader Node materials |

### Hosted-Service Skills & MCP Connectors

| Repository / service | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | 2026-08-12 | ~6.0k | MIT | Production-ready image/video/audio/3D skills through Scenario MCP; includes `scenario-3d`, textures, skyboxes, walkable rooms, PBR retexture, motion capture, and expert DCC skill families |
| [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin) | 2026-08-30 | ~2.0k | GPL-3.0-or-later | Scenario for Blender: AI image/video/3D/PBR/audio/360 generation inside Blender 5.0+ plus local MCP server |
| [meshy-dev/meshy-3d-agent](https://github.com/meshy-dev/meshy-3d-agent) | 2026-03-17 | ~175 | MIT | Agent skills for Meshy's hosted 3D generation platform |
| [Tripo-Developer/Tripo-Studio-MCP](https://github.com/Tripo-Developer/Tripo-Studio-MCP) | 2026-11-10 | ~92 | none detected | Official skill/plugin manifests for Tripo Studio MCP: create, refine, texture, rig, export 3D |

### Local Desktop & Agent-Native Runtimes

| Repository | Created | Stars | License | Use it for |
|---|---:|---:|---|---|
| [lightningpixel/modly](https://github.com/lightningpixel/modly) | 2026-03-17 | ~9.2k | MIT | Desktop app for local image/prompt -> 3D mesh generation on your GPU; Windows, Linux, Apple Silicon macOS; extension system for models/processes |
| [workingprototype/Fuobe](https://github.com/workingprototype/Fuobe) | 2026-10-16 | ~285 | MIT | Open creative studio on ComfyUI: images, video, 3D, audio on open weights; camera motions, effects, apps, Cinema, Layers, Image-to-3D, AI agent |
| [felippeomgt/mymeshy](https://github.com/felippeomgt/mymeshy) | 2026-06-12 | ~25 | MIT | Local-first text/image -> 3D, mesh texturing, PBR baking, multi-format export, MCP server for coding agents |
| [amagine-ai/Amagine3D](https://github.com/amagine-ai/Amagine3D) | 2026-08-19 | ~5.9k | Apache-2.0 | Hardware requirements -> editable 3D-printable enclosure/assembly designs; BRep masters, editable Python/build123d source, STEP/STL/3MF export |

---

## Open-Weight & Local Image-to-3D Models

These are model/runtime repositories rather than skills. Several predate the last-year window but are the practical local alternatives to hosted generators.

| Repository | License | Hardware / platform notes | Best for |
|---|---|---|---|
| [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | MIT | 4B image-to-3D model; tested on Linux with NVIDIA GPU >=24 GB; H100/A100 verified; ~3s at 512^3, ~17s at 1024^3, ~60s at 1536^3 | High-quality textured meshes with PBR attributes, open/non-manifold topology via O-Voxel |
| [microsoft/TRELLIS](https://github.com/microsoft/TRELLIS) | MIT | Structured-latent 3D generation; check current hardware requirements | Earlier TRELLIS image/shape/text-to-3D pipeline and training code |
| [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Tencent Hunyuan3D 2.1 Community License | About 10 GB VRAM for shape, 21 GB for texture, 29 GB total; Mac/Windows/Linux claimed | Production-ready PBR assets from a single image; strong community integrations |
| [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) | MIT | Fast feed-forward single-image reconstruction; about 6 GB VRAM; under 0.5s on A100 class hardware | Quick local object drafts, especially with ComfyUI-style pipelines |
| [Stability-AI/stable-fast-3d](https://github.com/Stability-AI/stable-fast-3d) | Stability AI Community License | About 6 GB VRAM default; CPU fallback; MPS experimental; Windows experimental; ComfyUI nodes included | Fast GLB meshes with UV unwrap, texture, material params, optional remesh |
| [alicevision/Meshroom](https://github.com/alicevision/Meshroom) | see repo | Photogrammetry node-based pipeline | Photos -> textured meshes when you have many controlled viewpoints |

License cautions:

- **Hunyuan3D-2.1** is a community license, not OSI open source. It expressly does not apply in the EU, UK, or South Korea, requires license terms for >1M MAU commercial products, and has acceptable-use/attribution obligations.
- **stable-fast-3d** uses the Stability AI Community License: free for research/non-commercial and commercial use below the revenue threshold in the license, with registration and attribution/notice requirements; larger commercial use needs a Stability enterprise license.
- TRELLIS/TRELLIS.2 and TripoSR are MIT, but dependencies, model cards, and bundled assets can still have separate terms.

---

## Hosted AI 3D Generators & Agent Integrations

Hosted services are the fastest path when you want polished text/image-to-3D assets without local GPUs, but they send prompts, references, and sometimes scene data to a provider and usually bill through credits/subscriptions.

| Service | Agent access | Notes |
|---|---|---|
| [Meshy](https://www.meshy.ai/) | Remote MCP at `https://mcp.meshy.ai/mcp` (`https://mcp.meshy.cn/mcp` for China); OAuth or API key | Hosted generation/tracking/download; models appear in Meshy web app. Local `meshy-mcp-server` package stops working 2027-03-15; local-only tools move to Meshy CLI |
| [Tripo AI / Tripo Studio](https://www.tripo3d.ai/) | [Tripo Studio MCP](https://studio.tripo3d.ai/mcp) at `https://msapi.tripo3d.ai/mcp`; OAuth, no API key for MCP | Generate, refine, texture, rig, export; uses Studio credits |
| [Hyper3D Rodin](https://hyper3d.ai/) | Check current API/MCP docs | Hosted image/text-to-3D with PBR-oriented outputs |
| [Kaedim](https://www.kaedim3d.com/) | Sales/contact for production workflows | AI + human artist pipeline for retopology, UVs, textures, and game-ready assets; premium pricing, verify current plan terms |
| [WorldEngen by Masterpiece X](https://worldengen.masterpiecex.com/) | Desktop agentic 3D editor; beta transport plugins for Blender/Unity/Unreal | Concept -> assets -> scenes with AI agents; Masterpiece X Generate is being retired in favor of WorldEngen, so verify current access |
| [Sloyd](https://www.sloyd.ai/) | Hosted MCP at `https://api.sloyd.ai/api/mcp` with API-key headers; also API and plugins | Browser text/image/multi-view-to-3D, retexture, split-to-parts, skyboxes/images; exports GLB/FBX/OBJ/USDZ/BLEND/STL/3MF/PLY and sends to Unity/Unreal/Godot/Roblox/Maya/Blender |
| [Scenario](https://www.scenario.com/) | [Scenario MCP](https://mcp.scenario.com/mcp) plus [Scenario skills](https://github.com/scenario-labs/skills) and [Scenario for Blender](https://github.com/scenario-labs/blender-plugin) | Broader creative platform: images, video, audio, 3D, PBR materials, 360 environments, textures, skyboxes, walkable rooms, model training; generations spend Creative Units |

### Scenario for Blender details

`scenario-labs/blender-plugin` is worth a closer look because it puts generation inside the DCC app rather than only exposing a remote API:

- Requires Blender 5.0+, a Scenario account/API credentials, and Blender online access.
- Install through Blender's remote repository: add `https://blender.scenario.com/repo/index.json` under Edit > Preferences > Get Extensions > Repositories, then install Scenario and sign in.
- Features include image generation/editing, video from prompts/images/playblasts, mesh generation and provider edit tasks on selected meshes, saved PBR texture sets applied to material slots, speech/music/SFX into the sequencer, still/video scene renders, 360 panoramas/HDRIs/upscales for World, and Blockout greybox layout generation from scene descriptions.
- It includes a local MCP server at `http://127.0.0.1:9876/mcp` and one-click connect buttons for Claude Code, Codex, Cursor, and Claude Desktop.
- Connected agents can read the open scene and request paid work; arbitrary Python execution is a separate opt-in permission and disabled by default.
- The bundled `scenario-blender` skill teaches agents the local server's tools, quotes, and approvals; install with `npx skills add scenario-labs/blender-plugin --skill scenario-blender`.
- Privacy note: cost previews send prompts/parameters before Generate; reference uploads send files/scene captures/exported meshes; anonymous usage data is off by default but can be enabled.

---

## 3D Scene Capture, Photogrammetry & Gaussian Splats

Capture tools are complements to generative models: they preserve real geometry, appearance, and camera paths that text-to-3D cannot recover.

| Tool | Platform | Output / use |
|---|---|---|
| [Scaniverse](https://scaniverse.com/) | iOS/Android/web workflows | Free on-device Gaussian splat capture; exports splats plus GLB/USDZ-style assets for downstream use |
| [Polycam](https://poly.cam/) | iOS/Android/web | Photogrammetry, LiDAR, and Gaussian splat capture; useful for rooms, objects, and sites |
| [KIRI Engine](https://www.kiriengine.app/) | iOS/Android | Mobile photogrammetry and 3D capture |
| [Luma 3D Capture](https://lumalabs.ai/) | iOS | Neural/gaussian-style capture; verify current app status and export options before relying on it |
| [RealityScan](https://www.epicgames.com/realityscan) | Desktop/mobile capture ecosystem | Photogrammetry from photos/video; useful as a check or camera solve for `blender-anything` |
| [Meshroom](https://github.com/alicevision/Meshroom) | Windows/Linux/macOS | Free open-source photogrammetry pipeline for controlled photo sets |
| [OOOSplat](https://github.com/ooolabdev/ooosplat) | Windows/macOS/Linux alpha | One-click local video/image -> Gaussian splat app with agent-callable workflow; COLMAP + Brush run locally |

For Blender specifically, the recent skills above can convert splats into editable Geometry Nodes meshes/materials or direct splat cameras into rendered walkthrough videos. Treat splats as high-fidelity captures, not as fully editable CAD-like geometry; convert to meshes when you need selection, rigging, or boolean editing.

---

## Choosing a Stack

- **Editable reconstruction of a real place:** start with `blender-anything`; add LiDAR/RealityScan/Meshroom only when the scene has mirrors, glass, vegetation, crowds, or weak parallax. Use splats when photoreal navigation matters more than editability.
- **Agent controls Blender:** use `mcp-for-blender` for the mature path, or evaluate `MifBlender`, `baku`, `sculta`, `vork`, and `motion` if you want typed tools, headless operation, or non-Blender engines. Pair with a skill pack such as `arjun988/blender-skills`, `EL4CTEO/blender-skills`, or `scenario-blender`.
- **Text/image -> game asset:** hosted Meshy/Tripo/Sloyd/Scenario are fastest; local TripoSR/stable-fast-3d/TRELLIS.2/Hunyuan3D-2.1/Modly are better for privacy and repeated offline use. Expect cleanup: retopology, UVs, materials, and scale often still need artist or agent work.
- **Reference image -> web/Three.js:** `img2threejs` is the standout for code-only procedural models; `3dviz-pro-max`, `threejs-game-skills`, and `blender-to-web` cover broader scene/game workflows.
- **Characters/animation:** combine generation (`Tripo`, `Meshy`, `Rodin`, `Anyone3D`, `cxp-character-forge`) with rigging/animation skills (`blender-game-skills`, `ai-3d-animator-skill`, `claude-blender-skills`, `threejs-game-skills`).
- **CAD/3D printing:** use `cad-skill` for CadQuery-style parametric parts and `Amagine3D` for enclosure/assembly-level hardware design; still verify tolerances, wall thickness, and printability in CAD/ slicer software.

## Cautions

- **Licenses are not uniform.** MIT/Apache repos are easy to adopt; GPL Blender add-ons can affect distribution; `check LICENSE` entries need manual review; Hunyuan3D and Stability have custom community terms.
- **Credentials and privacy.** Hosted generators and MCP servers send prompts, images, meshes, or scene captures to providers. Blender-anything sends video frames to the agent provider. Review each provider's privacy terms and use API keys/OAuth scopes deliberately.
- **MCP security.** A local MCP server that can execute Blender Python or read scene data is powerful. Keep arbitrary code execution opt-in, restrict network exposure, and avoid giving agents production credentials.
- **Version drift.** Several new skills target Blender 5.x or specific agent hosts. Confirm Blender version, Python version, OS support, and agent compatibility before installing.
- **Output realism.** Generated meshes often need scale normalization, retopology, UV repair, material cleanup, and collision setup. Splats look real but are not a substitute for editable geometry.

## See Also

- [AI-Tools-3D-Structure-Design](https://github.com/spinningideas/resources/wiki/AI-Tools-3D-Structure-Design) — floor plans, architecture, rooms, and building-scale 3D workflows.
- [AI-Tools-3D-World-Models](https://github.com/spinningideas/resources/wiki/AI-Tools-3D-World-Models) — Marble, Genie, Odyssey, and learned interactive world models.
- [Three-JS](https://github.com/spinningideas/resources/wiki/Three-JS) — Three.js examples, React Three Fiber, and agent skills for web 3D.
- [AI-Agent-Skills-Design](https://github.com/spinningideas/resources/wiki/AI-Agent-Skills-Design) — adjacent agent-skill conventions for design work.
- [AI-Agent-Tools-Skills-Video](https://github.com/spinningideas/resources/wiki/AI-Agent-Tools-Skills-Video) — explainer-video skills that may consume 3D scenes or motion graphics.
