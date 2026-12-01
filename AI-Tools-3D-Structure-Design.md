# AI Tools: 3D Structure & Floor Plan Design

## 1) Summary

Creating a 3D house or architectural structure from a 2D floor plan, pen sketch, or text specification has shifted from tedious manual CAD modeling to automated, AI-driven pipelines. Modern AI tools for 3D structure design fall into four distinct architectural paradigms:

1. **Agentic Code-to-3D & MCP Workflows (Highest Precision & Control):** Multimodal LLMs (like Claude or Gemini) read a 2D sketch, brochure floor plan, or dimension list, extract coordinates into a metric grid, write procedural 3D scripts (e.g., Blender Python `bpy`, Three.js scene definitions, or BIM commands via Model Context Protocol), and use a **render-inspect-fix visual loop** to self-correct geometry, materials, and lighting.
2. **Local Open-Weight Computer Vision Extruders:** Specialized segmentation networks (ResNet-UNet, Mask R-CNN) trained on architectural datasets like CubiCasa5K classify pixels in a 2D drawing into `wall`, `door`, `window`, and `floor` masks, vectorize the polygons, and extrude them into 3D `.glb` or `.obj` meshes on your CPU/GPU.
3. **Generative Layout & Embodied Scene Solvers:** Hybrid neural-symbolic systems (HouseGAN++, Mixture of Experts, or LLM spatial constraint solvers like Holodeck) that take room counts, square footage, or natural language prompts and solve for zero-gap, building-code-compliant 2D/3D layouts populated with 3D assets.
4. **Cloud Freemium Browser Platforms:** Consumer web editors (Homestyler, Planner 5D, Coohom) that combine automated 2D image/CAD wall recognition with massive drag-and-drop 3D furniture catalogs and cloud rendering.

For developers and technical creators who want full ownership, zero watermarks, and local execution, **open-source agentic skills and MCP servers paired with Blender or local WebGL/WebGPU engines** currently outperform closed SaaS platforms in both geometric fidelity and export flexibility.

---

## 2) General Process (Tool-Agnostic)

Regardless of which tool or pipeline you use, converting a concept or 2D floor plan into a finished 3D structure follows a six-stage workflow:

### Step 1: Input Preparation & Scale Calibration
- **Gather inputs:** Start with a 2D raster floor plan (PNG/JPG/PDF), a hand-drawn pen sketch with dimension labels, a CAD/SVG file, or a structured room program (bedrooms, bathrooms, lot dimensions, style references).
- **Establish ground-truth scale:** Identify at least one known real-world measurement (e.g., a printed scale bar, a labeled `4.20 m` living room wall, or a standard `0.80 m` interior door opening).
- **Crucial rule:** Always prioritize **explicit dimension numbers** over raw pixel proportions—hand sketches and brochure graphics frequently distort aspect ratios.

### Step 2: Semantic Parsing & Coordinate Extraction
- Convert visual symbols into structured spatial data (a metric coordinate grid or scene graph):
  - **Walls:** Extracted as 2D polygon footprints or centerline segments `(x1, y1) -> (x2, y2)` with thickness (typically `150–250 mm` for exterior, `100–120 mm` for interior partitions).
  - **Openings:** Doors (with swing direction and width) and windows (with sill height and head height) are identified as boolean cutouts or gaps along wall segments.
  - **Rooms / Zones:** Enclosed polygons tagged by function (kitchen, bedroom, courtyard, bath) to drive flooring materials and furniture placement.

### Step 3: 3D Volumetric Extrusion & Structural Assembly
- **Massing:** Extrude wall footprints vertically to ceiling height (typically `2.4 m–3.2 m`), generate floor slabs and ceiling planes, and cut out door/window openings.
- **Component vs. Monolithic modeling:** Basic tools extrude walls as single merged meshes; advanced carpenter-style pipelines (such as `Nyxera0x/blueprint`) instantiate every footing, sill, post, rafter, roof panel, door frame, and floorboard as separate, stage-tagged 3D objects.

### Step 4: Furnishing, Materials & Lighting
- **Materials:** Assign physically based rendering (PBR) textures (wood, concrete, plaster, glass, tile) to structural surfaces, ensuring proper UV scaling and normal maps.
- **Asset Population:** Place 3D fixtures (cabinets, plumbing, stairs) and furniture using either parametric generators or open asset libraries (e.g., Poly Haven CC0, Objaverse), enforcing clearance and wall-alignment constraints.
- **Lighting:** Configure daylight/sun orientation (e.g., sky textures, HDRI) and interior artificial lights.

### Step 5: The Visual Verification Loop (Render -> Inspect -> Fix)
- In AI-assisted workflows, the first pass rarely lands every coordinate cleanly.
- Render low-resolution orthographic top-down views and perspective stills, compare them side-by-side against the original 2D plan or style reference images, and check for geometric bugs (doors blocking hallways, floating furniture, beams poking through roofs, overlapping walls).
- Feed the discrepancies back to the model or layout solver to adjust coordinates and re-render.

### Step 6: Export, Walkthrough & Presentation
- **Interactive Web / Game Engines:** Export to `.glb` / `.gltf` or `.obj` for real-time first-person walkthroughs and orbital inspection in Three.js, Babylon.js, Unity, or Unreal Engine.
- **BIM / CAD Handoff:** Export to `.ifc`, `.blend`, or `.dxf` for architectural documentation.
- **Cinematic Visualization:** Render high-sample stills or animated assembly/walkthrough videos (using Cycles in Blender or WebGPU in browser editors).

---

## 3) Stack-Ranked Tools (Best at Top)

Tools are ranked with a strict preference for **open-source, local-first execution, architectural precision, and free accessibility**. Every tool listed below can be run locally on your machine or used for free online.

---

### 1. Blueprint (`Nyxera0x/blueprint`)
- **URL:** [https://github.com/Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint)
- **Cost:** **Free & Open Source (MIT License)** for code, procedural sound kit, and CC0 Poly Haven assets. Requires **Blender 4.2+** (free) and **Claude Code** (uses your existing Anthropic subscription/API credits; optional ElevenLabs API key only if you want AI background music on top of the procedural SFX).
- **Description:**
  A remarkable Claude Code skill that turns a pen sketch, a sales brochure floor plan, or 3–4 architectural reference images into a photorealistic 3D house in Blender—and then renders a cinematic film of the house assembling itself part-by-part on top of the original drawing. Nothing is modeled by hand and no opaque 3D blobs are used: Claude reads your plan into metric numbers first, then writes the entire structure as clean Blender Python (`bpy`) code where every footing, sill, post, rafter, tatami mat, shoji strip, and roof panel is an individual object (e.g., 2,444 separate parts in the included courtyard house example). It renders low-res stills beside your references to self-correct errors, bakes bevels and decimates heavy foliage to fit inside an **8 GB VRAM GPU**, and generates frame-accurate procedural audio (`score.py`) for every landing board, stone, and water fill.
- **Limitations:**
  - Requires Claude Code CLI and a local installation of Blender 4.2+ (tested on Blender 5.2 with Cycles GPU rendering).
  - Not a drag-and-drop GUI editor; edits are made conversationally through Claude modifying the Python build scripts (`build.py` and `film.py`).
  - Final high-sample Cycles animation renders take GPU compute time (though fast low-res preview flags are built in).
- **How to Get Started:**
  1. Ensure **Blender 4.2+**, **Python 3** (`pip install pillow opencv-python numpy`), and **ffmpeg** are installed and on your system `PATH`.
  2. Install the skill globally into Claude Code:
     ```bash
     npx skills add Nyxera0x/blueprint -g -a claude-code
     ```
  3. Fetch the CC0 Poly Haven materials and plants (cached locally in `~/.blueprint/polyhaven`):
     ```bash
     python ~/.claude/skills/blueprint/houses/courtyard/fetch_assets.py
     ```
  4. Test one of the three included reference houses (`courtyard`, `villa`, or `apartment`) directly from your terminal:
     ```bash
     blender -b --factory-startup -P houses/courtyard/build.py -- tatami engawa --samples 192 --res 1920x1080
     ```
  5. To build your own house, launch `claude` in your project directory and run `/blueprint` while passing your floor plan image, pen sketch, or reference photos.

---

### 2. Pascal Editor (`pascalorg/editor`)
- **URL:** [https://github.com/pascalorg/editor](https://github.com/pascalorg/editor) · Web App: [https://editor.pascal.app](https://editor.pascal.app)
- **Cost:** **Free & Open Source (MIT License)** when run locally via CLI or self-hosted via Docker (no account or API key required). Optional hosted cloud workspace at `editor.pascal.app` has a free tier with paid credits for hosted cloud AI runs.
- **Description:**
  A modern, local-first, open-source 3D building and architecture editor (AECO) built with React Three Fiber and WebGPU. Pascal lets you model sites, multi-story buildings, levels, walls, slabs, roofs, openings, rooms, and furniture directly in your browser while storing everything locally in `~/.pascal/data/pascal.db`. Its standout AI feature is a built-in **Model Context Protocol (MCP) server** and official agent skills (`pascal-3d` and `furniture-fit`), enabling AI coding agents (Claude Code, Cursor, Codex, etc.) to inspect, build, validate, and furnish editable 3D building models alongside you in real time. It also supports bringing in 3D scans as reference layers for scan-to-BIM workflows.
- **Limitations:**
  - Requires a modern browser with WebGPU support and Node.js (v22.23+ / v24.22+) for the local CLI.
  - Only one active AI agent client should connect to a single local CLI service instance at a time (as the local HTTP runtime shares active scene state).
- **How to Get Started:**
  1. Launch the full 3D editor and local MCP service immediately with zero repository cloning:
     ```bash
     npx @pascal-app/cli editor
     ```
  2. Connect your AI agent to the local editor (no account or API key needed):
     ```bash
     npm install --global @pascal-app/cli
     pascal mcp setup claude   # or: pascal mcp setup codex
     ```
  3. Install the agent skills for floor plan construction and furniture layout verification:
     ```bash
     npx skills add pascalorg/editor --skill pascal-3d --skill furniture-fit
     ```

---

### 3. Big Bang Planner (`darkspock/bigbangplanner`)
- **URL:** [https://github.com/darkspock/bigbangplanner](https://github.com/darkspock/bigbangplanner)
- **Cost:** **Free & Open Source (MIT License)**. Viewer runs 100% free in any browser with zero dependencies to install; building new houses via the included `SKILL.md` uses Claude.
- **Description:**
  An open-source framework and Claude skill that converts a 2D home floor plan, a few wall measurements, and optional room photos into a rich, interactive, furnished 3D home in the browser (powered by Three.js with procedural textures and furniture). Unlike static 3D viewers, the generated model is **fully interactive**: you can view the whole dollhouse, lower walls, double-click to isolate a single room, switch to a scaled printable 2D architectural plan with door swings, measure any point-to-point distance with two clicks, or walk through in first-person and interact with appliances (open doors, wardrobes, drawers, and the fridge; run water taps; switch on lamps, TVs, and computers).
- **Limitations:**
  - Uses procedural geometry and textures generated by its built-in engine rather than photorealistic ray-traced rendering.
  - Designed specifically for residential interiors/apartments rather than complex exterior structural carpentry or terrain modeling.
- **How to Get Started:**
  1. Clone the repository and start a local static server to explore the included example apartment (`apartment-4a`):
     ```bash
     git clone https://github.com/darkspock/bigbangplanner.git
     cd bigbangplanner
     python3 -m http.server 8000
     ```
  2. Open `http://localhost:8000/viewer.html` in your browser.
  3. To generate your own home from a floor plan, copy the repo into `~/.claude/skills/bigbangplanner/` and prompt Claude with your floor plan attached: *"Use bigbangplanner to build my flat from this plan. The living room wall is 4.20 m long."*

---

### 4. MCP for Blender (`ahujasid/mcp-for-blender`) + Bonsai BIM MCP
- **URL:** [https://github.com/ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) · BIM companion: [https://github.com/sinsunsan/blender-bonsai-bim-mcp](https://github.com/sinsunsan/blender-bonsai-bim-mcp)
- **Cost:** **Free & Open Source (GPL-3.0 / MIT)**. Requires Blender (free) and any MCP-compatible LLM client (Claude Desktop, Claude Code, Cursor, or local LLMs).
- **Description:**
  The foundational socket-based MCP bridge connecting LLMs directly to a live Blender session. It gives your AI agent two-way control over Blender (`execute_blender_code` and `get_viewport_screenshot`), enabling the **"act -> screenshot -> verify -> fix"** loop for reconstructing 2D floor plans in 3D. It also integrates directly with **Poly Haven** (textures/HDRIs/models), **Sketchfab**, and AI 3D object generators (Hunyuan3D, Meshy, Tripo). When paired with the `blender-bonsai-bim-mcp` addon, Claude can generate and manipulate true Industry Foundation Classes (IFC) BIM walls, slabs, doors, and windows from natural language or 2D floor plan coordinates.
- **Limitations:**
  - General-purpose 3D bridge rather than a dedicated floor-plan-only tool—unless you pair it with a structured prompt workflow or skill (like `Nyxera0x/blueprint`), you must guide the LLM to establish a pixel-to-meter coordinate conversion function first.
- **How to Get Started:**
  1. Download `addon.py` from `ahujasid/mcp-for-blender` and install it in Blender under **Edit > Preferences > Add-ons > Install from Disk**.
  2. In Blender's 3D View sidebar (`N` key), open the **BlenderMCP** tab and click **Connect to Claude**.
  3. Add the server to your MCP client config:
     ```json
     {
       "mcpServers": {
         "blender": {
           "command": "uvx",
           "args": ["mcp-for-blender"]
         }
       }
     }
     ```
  4. Attach your 2D floor plan image in Claude, provide one known wall dimension, and ask it to write a pixel-to-meter coordinate helper and build the walls, openings, and rooms using viewport screenshots to verify each step.

---

### 5. Floorplan to 3D (`Yytsi/floorplan-to-3d`)
- **URL:** [https://github.com/Yytsi/floorplan-to-3d](https://github.com/Yytsi/floorplan-to-3d) · Live Demo: [https://floorplan-to-3d.pages.dev](https://floorplan-to-3d.pages.dev)
- **Cost:** **100% Free & Open Source (MIT License)**. Runs completely offline on a local CPU or GPU—no paid LLM API keys required.
- **Description:**
  A fast, self-contained deep learning pipeline that uses a **ResNet-34 UNet** trained on the **CubiCasa5K** architectural dataset to segment every pixel of a 2D floor plan drawing into four structural classes (`floor`, `wall`, `door`, `window`). It then extracts the polygon contours and extrudes them into interactive 3D walls, doors, and windows that you can orbit in a local browser viewer.
- **Limitations:**
  - Produces untextured structural white-card / color-coded 3D geometry (walls, doors, windows, floors) without interior furniture or roofs.
  - Optimized for SVG/CubiCasa5K-style architectural drawings; requires the `cairo` system library for SVG rasterization.
- **How to Get Started:**
  1. Try the zero-install browser preview at [floorplan-to-3d.pages.dev](https://floorplan-to-3d.pages.dev), or clone and run locally (CPU works out of the box):
     ```bash
     git clone https://github.com/Yytsi/floorplan-to-3d
     cd floorplan-to-3d
     python -m venv .venv && source .venv/bin/activate
     pip install -e ".[serve]"
     ```
  2. Download the open-weight `.safetensors` model from Hugging Face:
     ```bash
     mkdir -p weights
     curl -L -o weights/best.safetensors https://huggingface.co/Yytsi/floorplan-to-3d-walls/resolve/main/best.safetensors
     curl -L -o weights/config.yaml https://huggingface.co/Yytsi/floorplan-to-3d-walls/resolve/main/config.yaml
     ```
  3. Run `./dev.sh` and open `http://localhost:8000` to upload floor plans and inspect the 3D extrusion.

---

### 6. SpatialPlan 3D (`SMITVASOYA/floorplan-visulizer`)
- **URL:** [https://github.com/SMITVASOYA/floorplan-visulizer](https://github.com/SMITVASOYA/floorplan-visulizer)
- **Cost:** **Free & Open Source**. Supports **100% free offline inference via local Ollama (`gemma4:e4b`)** or optional cloud fallback via Google Gemini API (free tier available).
- **Description:**
  An interactive 2D-blueprint-to-3D spatial visualizer built on Three.js WebGL with a dual AI engine architecture. It renders 2D layouts into 3D with architectural wall outlines, realistic materials, daylight/sun exposure simulation, and smooth camera modes (orbit, top-down, and first-person walkthrough). Featuring a Picture-in-Picture (PiP) 2D CAD overlay, its local Ollama Gemma 4 integration performs offline spatial circulation scoring, daylighting analysis, and room-by-room architectural consulting with zero cloud data egress.
- **Limitations:**
  - Focused primarily on parametric layout synthesis and spatial/daylight evaluation rather than exporting complex carpenter-level Blender meshes.
- **How to Get Started:**
  1. Install **Node.js 20+** and **Ollama**, then pull the local vision/language model:
     ```bash
     ollama pull gemma4:e4b
     ```
  2. Clone the repository and start the local web app:
     ```bash
     git clone https://github.com/SMITVASOYA/floorplan-visulizer
     cd floorplan-visulizer
     npm install
     npm run dev
     ```

---

### 7. PlanPop 3D (`jake-jiffi/planpop-3d`)
- **URL:** [https://github.com/jake-jiffi/planpop-3d](https://github.com/jake-jiffi/planpop-3d)
- **Cost:** **Free & Open Source**. Uses the Google Gemini API (accessible for free via Google AI Studio's free tier).
- **Description:**
  A clever hybrid AI + computational geometry pipeline that converts uploaded PDF, PNG, or JPG floor plans into downloadable `.glb` and `.obj` 3D white-card models. Instead of relying on brittle traditional OpenCV heuristics alone, PlanPop 3D asks Gemini to repaint the uploaded floor plan into a clean, color-coded semantic mask (Red = walls, Blue = doors, Cyan = windows, Magenta = scale bar) and read the dimension labels. A local Python FastAPI + `trimesh` backend then extracts the color channels, calibrates scale, extrudes 2400mm 3D meshes, and serves an interactive Three.js browser viewer with orbit and walk-through modes.
- **Limitations:**
  - Outputs clean "white-card" architectural massing models (walls, doors, windows, floor/ceiling planes) rather than textured or furnished rooms.
  - Accuracy depends on the multimodal model's color-coding pass on complex or cluttered blueprints.
- **How to Get Started:**
  1. Clone the repo and install the Python FastAPI + `trimesh` dependencies:
     ```bash
     git clone https://github.com/jake-jiffi/planpop-3d
     cd planpop-3d
     pip install -r requirements.txt
     ```
  2. Set your `GEMINI_API_KEY` in `.env`, start the local server, upload any PDF/PNG floor plan in the browser, and export your `.glb` or `.obj` 3D model.

---

### 8. Buildify (`sarvanithin/Buildify`)
- **URL:** [https://github.com/sarvanithin/Buildify](https://github.com/sarvanithin/Buildify) · Free Online Demo: [https://buildify-six.vercel.app](https://buildify-six.vercel.app)
- **Cost:** **100% Free & Open Source (MIT License)**. Runs locally or free in the browser at the hosted demo.
- **Description:**
  When you do **not** yet have a 2D drawing and want AI to generate the floor plan and 3D structure from requirements, Buildify is purpose-built for the task. It combines a locally trained **Mixture of Experts (MoE)** neural network for room sizing, **HouseGAN++** graph-based spatial topology, and a deterministic zone-based layout solver. You enter bedrooms, bathrooms, square footage, and style, and it generates multiple zero-gap, **US IRC (International Residential Code) compliant** architectural plans on a 2-foot construction grid with instant interactive 3D visualization and first-person walkthroughs.
- **Limitations:**
  - Generates new residential floor plans from specifications rather than tracing an existing hand-drawn image upload.
  - Tailored to US single-family residential proportions and IRC room minimums.
- **How to Get Started:**
  1. Use it immediately for free online at [buildify-six.vercel.app](https://buildify-six.vercel.app), or clone the repository:
     ```bash
     git clone https://github.com/sarvanithin/Buildify
     cd Buildify
     ```
  2. Follow the repo instructions to start the frontend and Python inference backend locally, enter your home specs (beds, baths, sqft), compare variants on the Charrette board, and switch to the 3D walkthrough view.

---

### 9. Sketch to Walkthrough (`Studio1-OSS/sketch-to-walkthrough`) & FloorplanToBlender3d (`grebtsew/FloorplanToBlender3d`)
- **URL:**
  - Sketch to Walkthrough: [https://github.com/Studio1-OSS/sketch-to-walkthrough](https://github.com/Studio1-OSS/sketch-to-walkthrough)
  - FloorplanToBlender3d: [https://github.com/grebtsew/FloorplanToBlender3d](https://github.com/grebtsew/FloorplanToBlender3d)
- **Cost:** **Free & Open Source (MIT / GPL-3.0)**.
- **Description:**
  Two lightweight open-source utilities representing the two ends of the local conversion spectrum:
  - **Sketch to Walkthrough** is a Vite + React + Three.js web app where a vision-language model reads a hand-drawn sketch and writes a structured layout generator verified by a deterministic geometry engine, turning a rough sketch into a walkable 3D browser home.
  - **FloorplanToBlender3d (FTBL)** is a classic, zero-LLM computer vision library (OpenCV + Blender Python) that detects walls, rooms, doors, and windows from 2D images and automatically generates native `.blend`, `.obj`, `.fbx`, or `.gltf` 3D files (including multi-story stacking).
- **Limitations:**
  - `sketch-to-walkthrough` has no database persistence (refreshing the page resets unsaved sessions) and requires a VLM API key for new sketch inference (though 3 pre-built local samples work offline).
  - `FloorplanToBlender3d` relies on classical OpenCV contour/threshold detection, which works well on clean black-and-white plans but struggles with noisy, shaded, or hand-drawn sketches compared to VLM-based tools.
- **How to Get Started:**
  - For **Sketch to Walkthrough**:
    ```bash
    git clone https://github.com/Studio1-OSS/sketch-to-walkthrough
    cd sketch-to-walkthrough && npm install && npm run dev
    ```
    Open `http://localhost:5180` and click any sample sketch or configure your model API key in `.env`.
  - For **FloorplanToBlender3d**:
    ```bash
    git clone https://github.com/grebtsew/FloorplanToBlender3d
    cd FloorplanToBlender3d
    pip install -r requirements.txt
    python ./create_blender_project_from_floorplan.py
    ```

---

### 10. Holodeck / Holodeck 2.0 (`allenai/Holodeck` & `bzx20/Holodeck2.0`)
- **URL:** [https://github.com/allenai/Holodeck](https://github.com/allenai/Holodeck) · Holodeck 2.0: [https://github.com/bzx20/Holodeck2.0](https://github.com/bzx20/Holodeck2.0)
- **Cost:** **Free & Open Source (Apache-2.0)**. Requires an OpenAI API key for the LLM constraint planner and local GPU/CPU for layout solving and rendering.
- **Description:**
  Created by the Allen Institute for AI (CVPR 2024), Holodeck is a language-guided 3D environment generator. Given a natural language prompt (e.g., *"a two-bedroom apartment for a researcher with a cat"* or *"a bohemian living room"*), it uses an LLM to design the floor plan, select matching doors/windows/wall/floor textures, generate spatial relational constraints, and run a Depth-First Search (DFS) / MILP mathematical solver to place 3D objects from **Objaverse** without collisions. **Holodeck 2.0** extends this with vision-language-guided 3D asset generation (via Hunyuan3D) and direct **Blender** rendering.
- **Limitations:**
  - Heavy disk and hardware footprint: downloading the Objaverse/AI2-THOR asset packs requires significant storage, and Holodeck 2.0's local 3D asset generation recommends an NVIDIA GPU with 20GB+ VRAM.
  - Optimized for text-to-3D interior environments and embodied AI simulation rather than tracing a specific 2D architectural blueprint.
- **How to Get Started:**
  1. Clone `allenai/Holodeck` and set up the Conda environment:
     ```bash
     git clone https://github.com/allenai/Holodeck
     cd Holodeck
     conda create --name holodeck python=3.10 && conda activate holodeck
     pip install -r requirements.txt
     ```
  2. Download the base Objaverse/Holodeck asset dataset (`python -m objathor.dataset.download_holodeck_base_data --version 2023_09_23`).
  3. Generate an interactive 3D scene from a text prompt:
     ```bash
     python holodeck/main.py --query "a two bedroom apartment with an open kitchen" --openai_api_key <YOUR_KEY>
     ```

---

### 11. Best Free Online Cloud Tools (Homestyler AI, Planner 5D, Coohom)
- **URL:**
  - Homestyler AI Planner: [https://www.homestyler.com/en/ai-studio/planner](https://www.homestyler.com/en/ai-studio/planner)
  - Planner 5D AI Floor Plan Generator: [https://planner5d.com/use/ai-floor-plan-generator](https://planner5d.com/use/ai-floor-plan-generator)
  - Coohom Free Floor Planner: [https://www.coohom.com/case/floor-planner](https://www.coohom.com/case/floor-planner)
- **Cost:** **Freemium (Free Online Tiers Available)**.
  - *Homestyler Basic:* Free unlimited projects, free JPG/DWG floor plan upload, 100,000+ 3D models, and **unlimited free 1K renders** (4K renders and pro exports require paid credits/subscription from ~$6.80/mo).
  - *Planner 5D Free:* Free unlimited projects and text/parameter AI floor plan generation (uploading an existing 2D image for AI auto-recognition and unlocked full catalog require a paid plan).
  - *Coohom Basic:* Free up to 3 projects with AI auto-drafting from uploaded JPG, PNG, PDF, DWG, or DXF files and free 1K/low-res renders.
- **Description:**
  If you want a zero-setup, drag-and-drop browser experience without installing Python, Node.js, or Blender, these three cloud platforms offer the strongest free tiers. They combine **AI Floor Plan Recognition** (uploading a 2D raster image or CAD file to auto-detect walls, doors, and windows) and **AI Layout Generation** (picking room counts and floor area to auto-generate layouts) with massive drag-and-drop 3D furniture catalogs and cloud photo/panorama rendering.
- **Limitations:**
  - Closed-source SaaS ecosystems: free tiers restrict 3D mesh exports (`.glb`/`.obj`/`.blend`), so your 3D structure remains locked inside their web editor unless you upgrade.
  - Free renders on Coohom/Floorplanner carry watermarks or resolution caps (Homestyler is the most generous with unlimited free 1K renders).
- **How to Get Started:**
  1. Visit [Homestyler](https://www.homestyler.com/en/ai-studio/planner) (best free rendering & image upload) or [Coohom](https://www.coohom.com/case/floor-planner) (best free CAD/PDF/image auto-trace).
  2. Create a free account, choose **Upload Floor Plan Image/CAD** (to auto-trace walls/doors/windows) or **AI Planner** (to generate from room requirements).
  3. Switch from the **2D Plan** tab to the **3D / Roam** view to adjust wall heights, drag and drop furniture, and trigger a free cloud render.

---

## Quick Comparison Matrix

| Rank | Tool | License / Type | Runs Locally? | Primary Input | Output Format | Cost |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Nyxera0x/blueprint** | MIT (Open Source) | Yes (Blender + Claude Code) | Sketch, 2D plan, or 3–4 reference photos | `.blend`, Python code, photoreal stills, animated build film (`.mp4`) | Free (uses local Blender + Claude) |
| **2** | **Pascal Editor** | MIT (Open Source) | Yes (`npx @pascal-app/cli`) & Web | Interactive 2D/3D, 3D scans, AI MCP prompts | Local SQLite scene, WebGPU 3D viewer, BIM/AECO elements | Free & Open Source |
| **3** | **Big Bang Planner** | MIT (Open Source) | Yes (Browser + Claude Skill) | 2D floor plan image + wall measurements | Interactive Three.js 3D home + printable scaled 2D plan | Free & Open Source |
| **4** | **MCP for Blender (+ Bonsai BIM)** | GPL-3.0 / MIT | Yes (Blender + MCP Client) | Natural language, 2D plan images, coordinates | `.blend`, `.glb`, `.fbx`, `.ifc` (BIM) | Free & Open Source |
| **5** | **Yytsi/floorplan-to-3d** | MIT (Open Source) | Yes (CPU/GPU, 100% offline) | 2D floor plan drawings (SVG/raster) | Extruded 3D walls/doors/windows in browser | 100% Free (No API keys) |
| **6** | **SpatialPlan 3D** | Open Source | Yes (Ollama `gemma4:e4b`) | Parametric templates & 2D blueprints | Interactive Three.js 3D + daylight/circulation analysis | 100% Free (Offline Ollama) |
| **7** | **PlanPop 3D** | Open Source | Yes (FastAPI + Three.js) | PDF, PNG, JPG floor plans | `.glb` and `.obj` 3D white-card meshes | Free (uses Gemini Free API) |
| **8** | **Buildify** | MIT (Open Source) | Yes + Free Web Demo | Room counts, sq ft, style specs | IRC-compliant 2D plans + 3D walkthrough | 100% Free |
| **9** | **Sketch to Walkthrough / FTBL** | MIT / GPL-3.0 | Yes (Node.js / Python) | Hand sketches or B&W floor plan images | Three.js walkable home / `.blend`, `.obj`, `.gltf` | Free & Open Source |
| **10** | **Holodeck / Holodeck 2.0** | Apache-2.0 | Yes (Python + Blender/Unity) | Natural language scene description | Populated 3D indoor scenes (`.glb`, Blender, AI2-THOR) | Free code (uses OpenAI API) |
| **11** | **Homestyler / Planner 5D / Coohom** | Proprietary Cloud | Free in Browser | 2D image/CAD upload or room requirements | Cloud 3D walkthroughs & 1K–4K renders | Freemium |
