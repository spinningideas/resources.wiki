# AI Tools: 3D World Models

Tools that generate explorable 3D worlds from text, images, video, or coarse layouts - and learned "world models" that simulate environments in real time. Two distinct families:

- **Persistent world generators** - produce a durable 3D asset you can export (Gaussian splats, meshes, panoramas) into Unreal/Unity/Blender pipelines.
- **Interactive world models** - generate the world *as you move through it*; the model predicts the next frame given your actions, like a playable dream.

---

## Flagship: Marble (World Labs)

[marble.worldlabs.ai](https://marble.worldlabs.ai/) - first product from World Labs (Fei-Fei Li's spatial intelligence company), powered by their multimodal world models.

- **What it does:** creates high-fidelity, persistent 3D worlds from a text prompt, single image, multiple images (directional: front/back/left/right), 360 panorama, short video, or a coarse 3D layout via **Chisel** (block out geometry, then generate on top). Worlds are editable (pano edits, object swap/remove, restyle, restructure), expandable (select a region to outpaint), and remixable via community prompts.
- **Export:** Gaussian splats (SPZ/PLY), 360 panoramas, collider meshes for Unreal/Unity/Blender/Houdini; high-quality textured GLB + commercial rights on Pro. Free plan cannot export.
- **Models:** Marble 1.0 Draft (150 credits, fast iteration) - 1.0 / 1.1 (1,500 credits) - 1.1 Plus (1,500 base + variable, largest worlds).
- **Cost:** credit-based subscriptions - Free (up to 4 generations), Standard (~$20/mo, 12 gens + editing/export), Pro (25 gens + GLB export + commercial rights), Max (75 gens). Also a prepaid **World API** for programmatic generation.
- **Use:** sign up at marble.worldlabs.ai, pick an input mode, generate, then export splats into your engine of choice.

---

## Interactive / real-time world models

### Google Genie 4 / Project Genie
Google DeepMind's flagship interactive world model. Prompt mid-session to change the world in real time (weather, characters, events), with native audio (ambience + dialogue). **Genie 3** remains in the model picker for longer runs: sessions up to ~3 min, world chaining, 360-pano seeding, in-world events.
- **Link:** [Project Genie / Genie 4 announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/)
- **Cost/access:** Genie 4 = research preview for trusted testers; Project Genie requires a **Google AI Ultra** plan (18+).

### Odyssey-3 (Odyssey)
Real-time interactive worlds from text prompts; autoregressive diffusion transformer predicting scene evolution as you act. First- and third-person navigation plus independent camera; tops Physics-IQ Verified and 3 of 4 WorldMark categories. Aimed at physical-AI developers (agent/robot training).
- **Link:** [odyssey.systems](https://odyssey.systems/meet-odyssey-3) - browser preview at experience.odyssey.systems
- **Cost/access:** free public browser preview; API by request (Odyssey-2 Pro API available).

### Decart Oasis 3
Real-time world model exposed as an API - stream interactive worlds programmatically, ~200 ms end-to-end latency. Strong for robotics/driving simulation and productized interactive demos.
- **Link:** [decart.ai](https://decart.ai/) (model `oasis-3-preview`)
- **Cost:** ~$0.02/second of generated world; free starter credits for new accounts.

### Runway GWM Worlds 2
Runway's general world model: uncapped session lengths, native 48 kHz audio, persistent world state across long explorations.
- **Link:** [runwayml.com](https://runwayml.com/)
- **Cost/access:** research preview via request form.

---

## Open-weight / self-hostable

| Tool | Maker | What it does | License / access |
|------|-------|--------------|------------------|
| **Matrix-Game 4.0** | Skywork AI | Playable game-world prototypes; up to ~67 FPS on an RTX 5080 at 864x480 | Apache-2.0 on Hugging Face |
| **HY-World 1.5 / 2.0 (WorldPlay)** | Tencent Hunyuan | Long-horizon streaming world generation (1.5 streams ~24 FPS) | Community license, open weights |
| **LingBot-World** | Robbyant | Interactive world model; v1 real-time (~16 FPS) | v1 Apache-2.0; Infinity CC BY-NC-SA 4.0 |
| **NVIDIA Cosmos (3 / Edge)** | NVIDIA | World foundation models for robotics & autonomous driving; synthetic data generation | Open weights (NVIDIA license) |
| **V-JEPA 2** | Meta | Feature-space video prediction for robotic planning (no pixel rendering) | Open weights |

Self-hosting needs serious GPUs - these target builders training policies, simulating agents, or running worlds without per-generation fees.

---

## Adjacent / announced

- **World Labs Atlas** - World Labs' next system (announced; watch worldlabs.ai/blog).
- **Microsoft MUSE (WHAMM)** - earlier real-time game-world model research (Copilot Gaming experiences).
- **3D asset generators** (Tripo3D, Meshy, Luma Genie/Dream Machine, Kaedim) - generate objects/scenes rather than explorable worlds; useful companions for populating generated environments.

---

## Quick comparison

| Tool | Kind | Access today | Export | Cost model | Best for |
|------|------|--------------|--------|------------|----------|
| **Marble 1.1** | Persistent 3D worlds | Public web app | Splats, meshes, panos, GLB (Pro) | Free + subs from ~$20/mo; prepaid API | Game/VFX pipelines, 3D assets |
| **Genie 4 / Project Genie** | Interactive live | Trusted testers / AI Ultra | In-app | Subscription | Realism + live steering |
| **Odyssey-3** | Interactive live | Free browser preview | API by request | Free preview | Trying a live world now; agent training |
| **Oasis 3** | Interactive live (API) | Public API | Streamed | ~$0.02/sec | Productized interactive worlds |
| **Runway GWM Worlds 2** | Interactive live | Request access | In-app | TBA | Long sessions + native audio |
| **Matrix-Game 4.0** | Interactive live | Open weights | Self-host | Free (your GPU) | Playable prototypes |
| **HY-World 1.5/2.0** | Interactive live | Open weights | Self-host | Free (your GPU) | Long-horizon streaming |
| **Cosmos 3** | Sim/robotics | Open weights | Self-host | Free (your GPU) | Robotics & driving sim |
| **V-JEPA 2** | Prediction/planning | Open weights | Self-host | Free | Robotic planning research |

---

## Sources

- [World Labs - Marble: A Multimodal World Model](https://worldlabs.ai/blog/marble-world-model) · [Marble docs](https://docs.worldlabs.ai/) · [Export guide](https://docs.worldlabs.ai/marble/export/gaussian-splat) · [Models & credits](https://docs.worldlabs.ai/marble/models) · [Billing](https://docs.worldlabs.ai/marble/support/account-billing)
- [Google DeepMind - Project Genie / Genie 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/)
- [Odyssey - Meet Odyssey-3](https://odyssey.systems/meet-odyssey-3)
- [vidwip - 6 Best AI World Models Ranked 2026](https://vidwip.com/blog/best-ai-world-models)
- [Quantslant - AI World Models Explained: Genie, Odyssey, Cosmos & V-JEPA](https://quantslant.com/ai-world-models-explained/)
- [apidog - 7 Project Genie Alternatives](https://apidog.com/blog/project-genie-alternatives/)
