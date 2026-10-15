# Jarvis

**Jarvis** ("Just A Rather Very Intelligent System") is Tony Stark's AI assistant from Iron Man — a voice-controlled agent that understands natural speech, remembers context, and takes real actions on your computer instead of just chatting. In practice it means a local AI agent with a wake word, a voice, persistent memory, and hands (PC/browser/app control), usually powered by Claude Code, Gemini, or Groq as the brain.

See it in action:
- https://www.youtube.com/watch?v=vvimBPJ3XGQ — Mark Zuckerberg's real-life Jarvis running his home, voiced by Morgan Freeman (the iconic demo)
- https://youtu.be/FiOTrxq9ckM?si=syaHkxZfN7vvSO50 — 9-min tour of a working open-source Jarvis setup you can build today (voice, face, memory, hands)

---

## Fullstack Agent (jaredrhod)

> **At a glance:** Claude Code install wizard · Win/Mac/Linux · ~1.1k★ · Runs on Claude subscription · Full Jarvis stack: memory + voice + face + optional hands

Tour video: https://youtu.be/FiOTrxq9ckM?si=syaHkxZfN7vvSO50

**Fullstack Agent** — not a single app, but a Claude Code install wizard that assembles a complete Jarvis stack from four separate repos (~1.1k stars, AGPL-3.0):

- **Mind:** `ai-memory-vault` — persistent memory as plain-text/markdown files the agent reads and writes across sessions
- **Mouth:** `backtalk` — push-to-talk voice, answers through speakers with full tool access
- **Face:** `ai-visualizer` — full-screen animated faces (living circuit board, particle orb, Matrix rain, constellation brain) synced to the conversation
- **Hands (optional):** `barehands` — webcam gesture control to move notes/images on screen

**Functional agent:** Yes — this is the "I want a Jarvis" shortcut. Runs entirely on a Claude Code subscription ($20 Pro is enough); Claude Code is the brain, the wizard wires up memory, voice, and face. Ships `start.sh`/`start.bat` launchers for Chat / Talk / Barehands modes.

Repo: https://github.com/jaredrhod/fullstack-agent

---

## isair/jarvis

> **At a glance:** Packaged app or Python source · Win/Mac/Linux · ~2k★ · Fully offline via Ollama · MCP tools · Full agent

**isair/jarvis** — private, local-first desktop AI assistant (~2k stars). Voice and text chat, personal memory, dictation, and MCP tools; runs fully offline with Ollama or any OpenAI-compatible server (LM Studio, llama.cpp). Packaged apps for Windows/macOS/Linux or run from source; TTS via Piper/Chatterbox.

**Functional agent:** Yes — probably the most polished "download and run" local Jarvis here; MCP support means it can grow hands for browser, Home Assistant, GitHub, etc.

Repo: https://github.com/isair/jarvis

---

## Leon (leon-ai)

> **At a glance:** Node.js + Python bridges · Win/Mac/Linux · ~17.5k★ · Offline-capable · Full platform, heavier setup

**Leon** — the biggest open-source personal assistant (~17.5k stars), Node.js core with Python bridges. Built around tools, context, memory, and agentic execution; runs offline, web app UI, STT/TTS built in. Not named Jarvis, but it's exactly that — the most mature Node.js option on this list.

**Functional agent:** Yes — full assistant platform with a skills system; heavier setup than the small repos but far more battle-tested.

Repo: https://github.com/leon-ai/leon

---

## Jarvis Claude Code (Itsme23476)

> **At a glance:** Python + Claude Code + web HUD · ~14★ · Runs on Claude subscription, needs Fish Audio key · Full agent with markdown memory vault

Demo video: https://youtu.be/kpBMntwPOL8?si=OG0a4kVp1oPPAZE0

**Jarvis Claude Code** — local JARVIS: voice + memory-graph HUD driven by Claude Code, speaking through Fish Audio TTS. Memory is just a folder of markdown files ("vault"). Python backend (`server.py`, `voice.py`, `memory.py`, `commands.py`, `runtime.py`), a `ui/` HUD, and agent skills folders.

**Functional agent:** Yes — complete voice assistant with persistent markdown memory and a visual HUD. Runs on your Claude subscription (no API key needed); requires a Fish Audio key for the voice.

### Setup prompt:

Clone https://github.com/Itsme23476/jarvis-claude-code and set it up for me. Read SETUP-PROMPT.md in the repo first and follow it — it has the rules that matter.

Short version: it runs on my Claude subscription, so never use --bare and never set ANTHROPIC_API_KEY. Ask me for my Fish Audio key and put it in .env without printing it back. Help me pick a voice. Then start it and verify it actually speaks before telling me it works.

Repo: https://github.com/Itsme23476/jarvis-claude-code

---

## Atlas Assistant (sharith45)

> **At a glance:** Packaged Windows app (no coding) · ~75★ · Local-first · Answers WhatsApp calls, phone remote control · Full agent

**Atlas Assistant** — local, private personal assistant for Windows (Spanish README), distributed as a packaged download — no programming needed.

- Answers WhatsApp messages **and** picks up WhatsApp phone calls in real time, takes the message, and summarizes it for you
- Remote control: message it on WhatsApp from your phone and it does the work on your PC (reports, files, fixes) while you're away
- Multi-model routing by cost: `conversational`, `os_agent` (coding/PC control), `navigate` (web), `fast_search`, `memory_cortex` (what to remember); persistent memory; folders `herramientas/` (tools), `prompts/`

**Functional agent:** Yes — arguably the most complete product here: voice, phone-call answering, PC control, and mobile remote access, all local-first.

Repo: https://github.com/sharith45/atlas-Assistant

---

## Jarvis Voice Butler (ruxakK)

> **At a glance:** Python (LiveKit Agents) + Next.js/Flutter clients · ~57★ · Needs LiveKit + Gemini + Playwright · Realtime voice, browser-control specialist

**Jarvis Voice Butler** — voice-controlled AI butler on the LiveKit Agents framework with a sarcastic British-butler persona.

- Stack: Gemini Flash Live realtime model (British "Enceladus" voice), real-time voice I/O with interruptions and preemptive generation, camera input so it can "see" you
- Browser control: full Playwright Chromium automation via 11 tools (`open_url`, `search_the_web`, `read_page`, `click`, `type_text`, `scroll`, `take_screenshot`, `confirm_browser_action` safety gate, etc.)
- Clients: Next.js/React web UI with animated HUD, Flutter mobile app (`agent-starter-flutter/`), and console mode; Docker-ready

**Functional agent:** Yes — a realtime conversational agent whose speciality is driving a real web browser on your behalf.

Repo: https://github.com/ruxakK/jarvis-voice-butler

---

## JarvisAI (jeehank)

> **At a glance:** Python terminal app · Windows · ~17★ · Needs Groq + ElevenLabs keys · Full PC-control agent, tiny codebase

**JarvisAI** — terminal-based voice-controlled Windows PC assistant with a "Jarvis … over" wake-word protocol (start command with "Jarvis", end with "over" so it never cuts you off).

- Stack: Python, Groq (ultra-fast LPU inference) as the brain, ElevenLabs TTS — just three files: `jarvis.py`, `jarvis_agent.py`, `jarvis_tools.py`
- Capabilities: WhatsApp voice/video calls and texting, autonomously codes games/websites and opens them, file search/create, app launching, browser tab control, system volume, shutdown/restart, maps routes, media playback, "Jarvis stop" emergency halt

**Functional agent:** Yes — a complete standalone PC-control voice agent, no Claude needed.

Repo: https://github.com/jeehank/JarvisAI

---

## JARVIS-VORNEX (VORNEX-01)

> **At a glance:** Python 3.11+ with own GUI · Windows · ~22★ · Needs Gemini key(s) · Real UI automation inside Windows apps

**JARVIS-VORNEX** — voice-first desktop assistant for Windows built on a "See. Understand. Act. Verify." loop: it inspects a real app's UI, finds usable controls, acts, and verifies the result rather than assuming success.

- Stack: Python 3.11+, Gemini API (up to 3 keys stored locally), speech recognition + TTS, own GUI (`ui.py`) and setup wizard
- Structure: `core/` (desktop control logic), `actions/`, `memory/` (long-term JSON memory), `dashboard/` (authenticated remote dashboard for LAN devices), `config/`, `tools/`
- Includes monitoring, error detection, and controlled recovery; README partly in Persian

**Functional agent:** Yes — a genuine UI-automation agent that works inside real Windows apps, not just a chatbot.

Repo: https://github.com/VORNEX-01/JARVIS-VORNEX

---

## Jarvis holographic UI (ehteshambuildagents)

> **At a glance:** React/Three.js UI + Claude Code bridge · Windows · ~22★ · Needs Claude Code · Full agent (Claude brain + holographic face)

**Jarvis (ehteshambuildagents)** — J.A.R.V.I.S. voice assistant with an Iron Man-style holographic UI (React + Three.js), driven by Claude Code. Fork of `adewaskar/jarvis` with added Windows support and a loopback-only `bridge/` that safely connects the web UI to the local Claude Code process.

**Functional agent:** Yes — Claude Code provides the brain and tools; this repo adds the holographic face, voice I/O, and a localhost bridge between them.

Repo: https://github.com/ehteshambuildagents/jarvis

---

## microsoft/JARVIS (HuggingGPT)

> **At a glance:** Python research system · ~24k★ · Needs OpenAI + Hugging Face keys · AI-task orchestrator, not a desktop butler

**microsoft/JARVIS** — the famous research JARVIS (HuggingGPT, ~24k stars). ChatGPT acts as a controller that plans tasks, picks expert models from Hugging Face, executes them, and summarizes — task planning → model selection → execution → response. Python server with local or HF-endpoint inference modes.

**Functional agent:** Yes, but it's an AI-task orchestration system, not a desktop butler — the canonical "LLM as brain coordinating tools" architecture that most Jarvis clones imitate.

Repo: https://github.com/microsoft/JARVIS

---

## LOCAL-JARVIS (PedroRicoPaula)

> **At a glance:** Node.js (pnpm) + dashboard UI · macOS-flavoured · small repo · Free/local infra only · Full agent with skill architecture

**LOCAL-JARVIS** — Node.js (pnpm) local-first assistant: listens, sees on request (camera + gestures), remembers, and teaches. Self-contained skills (briefing, tasks via Reminders.app, shopping list, weather, app launcher, clipboard, wardrobe, system health, media) plus read-only MCP integrations for Gmail and GitHub, with a dashboard UI.

**Functional agent:** Yes — a real Node.js Jarvis with a skill architecture; macOS-flavoured in parts (Reminders, Keychain) but the pattern ports anywhere.

Repo: https://github.com/PedroRicoPaula/LOCAL---JARVIS

---

## sukeesh/Jarvis

> **At a glance:** Python CLI · Linux/Mac/Win · ~3.8k★ · The OG Jarvis · Rule-based plugins, no LLM · Good skeleton to build on

**sukeesh/Jarvis** — the original open-source Jarvis (~3.8k stars, since 2017). Python CLI personal assistant for Linux/macOS/Windows with a big plugin ecosystem: weather, news, reminders, music, file ops, nearby places; optional voice via pyttsx3.

**Functional agent:** Yes, but rule-based — commands are keyword plugins, not an LLM. A classic skeleton, good as a base to wire a modern brain into.

Repo: https://github.com/sukeesh/Jarvis

---

## jarvis-ai-assistant (AnubhavChaturvedi-GitHub)

> **At a glance:** Python · ~357★ · Modular swappable subsystems · Vision + WhatsApp + web search · Full agent

**jarvis-ai-assistant** (~357 stars) — modular Python voice desktop assistant: speech recognition, TTS, real-time web search, image generation, computer vision (camera), WhatsApp automation, app/system control, alarms. Subsystems are swappable so you can take only what you need.

**Functional agent:** Yes — broad feature set, runs fully local except where cloud APIs are plugged in.

Repo: https://github.com/AnubhavChaturvedi-GitHub/jarvis-ai-assistant

---

## J.A.R.V.I.S (GauravSingh9356)

> **At a glance:** Python · ~1.4k★ · Rule/intent-based, no LLM · Face-recognition login · Full feature-rich assistant

**J.A.R.V.I.S (GauravSingh9356)** — classic Python voice assistant (~1.4k stars): face-recognition login (OpenCV), send emails, news/weather APIs, todo list, Wikipedia, dictionary with spell-check, YouTube search/download, Google Maps, and a JARVIS↔F.R.I.D.A.Y voice switch.

**Functional agent:** Yes — rule/intent-based rather than LLM-driven, but a complete feature-rich assistant you can read end to end.

Repo: https://github.com/GauravSingh9356/J.A.R.V.I.S

---

## JARVIS voice web app (AlexandreSajus)

> **At a glance:** Python + Taipy web UI · ~525★ · Needs Deepgram + OpenAI + ElevenLabs keys · Voice Q&A only, no PC control

**AlexandreSajus/JARVIS** (~525 stars) — clean voice→LLM→speech pipeline with a web UI (Taipy): Deepgram STT → OpenAI LLM → ElevenLabs TTS. Minimal, readable codebase — a good starter for the modern "voice agent" architecture.

**Functional agent:** Yes for voice Q&A with a live web interface; no PC control tools out of the box.

Repo: https://github.com/AlexandreSajus/JARVIS

---

## Components & libraries (not standalone agents)

### Jarvis Frontend workshop (Chandrabhanu-Prusty)

> **At a glance:** React 19 + Vite · ~58★ · UI only — needs separate FastAPI backend to function · Good HUD code to reuse

**Jarvis Frontend (workshop)** — React 19 + Vite cyberpunk HUD: voice orb animation, mic capture, SpeechSynthesis/Edge TTS playback, safe web-navigation and app-launch confirmations, movable panels. Runs standalone in demo mode with mock responses.

**Functional agent:** No — this is only the UI half. It needs the separate `jarvis-backend-workshop` FastAPI server (Groq chat, Whisper STT, Edge TTS) on port 8765 to become a real assistant.

Repo: https://github.com/Chandrabhanu-Prusty/jarvis-frontend

---

### AI Visualizer (jaredrhod)

> **At a glance:** JS canvas + tiny Python server · ~104★ · Zero deps · Face component only — no agent logic

**AI Visualizer** — "give your AI agent a face": four full-screen visualizers (living circuit board with cinematic fly-through, particle-orb starburst, Matrix rain, constellation brain) driven live by the voice agent's signal bus. Zero dependencies — a browser plus one tiny Python server; pairs with `backtalk` out of the box.

**Functional agent:** No — it's the _face_ component only. It animates idle/listen/think/speak states but contains no agent logic; it's one piece of the `fullstack-agent` stack above.

Repo: https://github.com/jaredrhod/ai-visualizer

---

### JarvisAI library (Dipeshpal)

> **At a glance:** Python library (`pip install JarvisAI`) · Partially cloud-backed API · Build-your-own toolkit, not a ready agent

**JarvisAI library** — Python package (`pip install JarvisAI`, TensorFlow/PyTorch/Transformers) that gives you ready-made assistant functions — mic input, TTS, intent handling — so you can build your own Jarvis instead of cloning one.

**Functional agent:** Not standalone — it's a toolkit/library. Note the intent-answering calls hit their hosted API (free tier), so it's not fully local.

Repo: https://github.com/Dipeshpal/Jarvis_AI
