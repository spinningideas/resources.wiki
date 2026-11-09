# Three.js

Resources for building 3D graphics, experiences and visualizations with three.js - example galleries, learning material, React integration, AI agent skills and asset sources.

# Three.js - Directories & Collections

Collections, galleries and curated directories of three.js examples, components and resources:

- https://threejs.org/examples/ - official example gallery (~590 demos), every one with full source code
- https://threejsresources.com/ + https://threejsresources.com/showcase - directory of three.js tools/tutorials plus a showcase of 180+ real production sites with the libraries and techniques behind each
- https://mesh3d.gallery/ - curated gallery of the best three.js/WebGL sites + weekly "render" newsletter
- https://www.awwwards.com/websites/three-js/ - award-winning sites built with three.js
- https://theanimatedweb.com/collection/three.js/ - large collection of three.js sites and experiments
- https://webgpu.com/showcase/ - WebGL/WebGPU showcase with per-project writeups
- https://tympanus.net/codrops/tag/webgl/ - Codrops: 260+ WebGL/three.js tutorials with live demos and source
- https://www.threevault.io/ - three.js examples dissected and explained; each project ships with an AI prompt so you can rebuild it without coding
- https://r3f.docs.pmnd.rs/getting-started/examples - official React Three Fiber example showcase, live codesandbox demos
- https://github.com/pmndrs/react-three-examples - the official three.js examples rebuilt in idiomatic R3F v10, WebGPU-first; 268 examples each linking back to its original (~17% less code)
- https://github.com/gsimone/awesome-react-three-fiber - awesome list of r3f links, ecosystem libraries and tutorials
- https://onion2k.github.io/r3f-by-example/ - cookbook of categorized r3f examples (cameras, effects, geometry, materials, physics...)
- https://market.pmnd.rs - pmndrs market: curated 3D assets and components for r3f
- https://github.com/MengTo/threeui - open-source catalog of live interactive three.js components (by Design+Code)
- https://github.com/pulkitxm/claude-directory - open-source AI interfaces built with Claude (Fable 5): hero sections, GLSL shaders, design systems, animations, 3D components and landing pages in React, Tailwind and three.js - plug them into your AI agent
- https://github.com/hepengwei/visualization-collection - frontend visual-effects collection: CSS, canvas, three.js 3D and AI demos (4.6k+ stars)
- https://github.com/mintdotgg/mint-playground - open-source collection of three.js experiences built with Mint MCP and Mint three.js skills
- https://github.com/img2threejs/img2threejs-showcase - live demo gallery for img2threejs: procedural three.js models rebuilt from a single reference image

# Three.js - Example & Inspiration

Standalone three.js demos and example projects:

- https://github.com/Braffolk/fable5-world-demo - "Laas": a 3D world built entirely by Claude Fable 5 in three.js to test the model's capabilities
- https://github.com/Leonxlnx/athenaion - massive ancient Greek world built entirely in code with three.js; zero assets, made with Claude Code (Opus 5.5)
- https://github.com/Kevin-Liu-01/Claude-of-Tanks - World of Tanks-style armored combat sim in three.js + Vite: 220 vehicles, 33 destructible battlefields, 13 modes, plate-level armor/ballistics/physics; built end-to-end by a multi-agent Claude/Codex pipeline
- https://github.com/dimartarmizi/web-flight-simulator - browser-based arcade flight simulator using three.js + CesiumJS over real-world terrain
- https://github.com/cclank/cell-architecture-studio - interactive 3D cell architecture gallery built with React and three.js
- https://github.com/colincode0/earth-view - interactive 3D satellite imagery explorer: NASA GIBS + Copernicus Sentinel data on a three.js globe, with regional zoom, time lapses and OpenAI/Anthropic view analysis
- https://github.com/MengTo/sylva - interactive three.js landscape study: procedural, pointer-responsive moss world (by Design+Code)
- https://github.com/mrdoob/three-quake - a port of Quake to three.js, by mrdoob himself
- https://github.com/jeantimex/flight-path - flight path visualization simulated in three.js
- https://github.com/owenyuwono/poseidon - GPU-driven real-time FFT ocean (three.js + WebGPU/TSL)
- https://github.com/MisterPrada/singularity - black hole renderer in three.js with TSL (WebGPU/WebGL)
- https://github.com/Token-Gremlin/natural-disasters - fully procedural cinematic ocean + extreme weather sim: multi-cascade FFT waves, volumetric clouds, hurricanes, tsunamis; all GPU, zero external assets (WebGL2/GLSL3)
- https://github.com/niccolofanton/dithering-shader - real-time ordered (Bayer) dithering post-processing effect for 3D scenes (R3F + three.js)
- https://github.com/SahilK-027/Elemental-Serenity - 3D diorama with custom WebGL shaders: season transitions and real-time weather (rain, snow, wind, particles)
- https://github.com/hexianWeb/Third-Person-MC - Minecraft in the browser, built with three.js
- https://github.com/quiet-node/gesture-lab - cinematic 3D interaction lab: Iron Man armor workshop, galaxy sims and gamified gesture experiments (MediaPipe + three.js, on-device tracking)
- https://github.com/ScottieFox/chordscope - single-HTML-file MIDI chord visualizer: names chords live, writes a grand-staff score, and renders a playable three.js 3D keyboard with player-piano MIDI/MusicXML playback
- https://github.com/xr843/insect-world - interactive 3D insect field guide: 63 species across 14 orders, every body procedurally generated with TypeScript + three.js (zero model/texture files); 8 species run full life cycles
- https://github.com/ektogamat/threejs-conference - walkable rainy cyberpunk alley on WebGPU + TSL: neon billboards, wet pavement, GPU rain that respects rooftops/props, cinematic post-processing, first-person BVH collision
- https://github.com/Khalidabdi1/factory - live isometric world in the browser: seaside town, city, farming village and Starship launch site simulated in real time; built with Claude Opus 5.5 (three.js + Next.js)

# Three.js - Learning

- https://www.threejs-journey.com/ - Bruno Simon's definitive course (116h+ video, WebGL + WebGPU/TSL tracks)
- https://discoverthreejs.com/ - free "missing manual" book written by a core three.js developer
- https://threejs.org/manual/ - official manual covering fundamentals
- https://github.com/adrianhajdin/project_3D_developer_portfolio - JSMastery tutorial project: build a full 3D developer portfolio site (7k+ stars)
- https://www.youtube.com/@WawaSensei - Wawa Sensei tutorials (mostly React Three Fiber)
- https://www.youtube.com/@simondevyoutube - SimonDev: three.js, shaders and graphics techniques

# Three.js - React (React Three Fiber)

React resources that make three.js scenes declarative and component-based:

- https://github.com/pmndrs/react-three-fiber - React renderer for three.js (the core library)
- https://github.com/pmndrs/drei - drei: essential helpers/abstractions for r3f (controls, loaders, effects)
- https://github.com/pmndrs/uikit - user interfaces for react-three-fiber
- https://github.com/pmndrs/react-three-next - react-three-fiber + three.js + Next.js starter
- https://wawasensei.dev - Wawa Sensei r3f tutorials and courses

# Three.js - AI Skills (SKILL.md)

Markdown agent skills that teach coding agents to write correct, current three.js:

- https://github.com/CloudAI-X/threejs-skills - 9+ skills covering three.js r186, React Three Fiber 9.8, drei and WebGPU/TSL; includes "common mistakes" lists that stop agents using outdated APIs (Claude Code, skills CLI)
- https://github.com/majidmanzarpour/threejs-game-skills - 9 skills + a director skill for building playable three.js browser games; bundles a Vite+TS scaffold and Playwright test hooks (Codex + Claude Code)
- https://github.com/alton47/threejs-skills - skills for renderer setup, geometry, PBR materials, lighting, shaders, post-processing, R3F and WebXR; installs into 40+ agents via the skills CLI
- https://github.com/emalorenzo/three-agent-skills - `three-best-practices` (100+ rules across 17 categories) and `r3f-best-practices`; follows the Agent Skills spec
- https://github.com/dgreenheck/webgpu-claude-skill - WebGPU + TSL skill aligned to three.js r183+: node materials, compute shaders, post-processing; ships SKILL.md + reference + example files + templates
- https://github.com/Nyxera0x/cutaway - Claude Code skill that turns one picture into a 3D object that takes itself apart: built in three.js from code, checked against the picture, filmed at 60 fps with a synced score
- https://github.com/img2threejs/img2threejs - rebuild the object in a reference image as a code-only, procedural, quality-gated, animation-ready three.js model; token-efficient image-to-3D (21k+ stars)
- https://github.com/vinhhien112/img2obj - Codex plugin that turns attached object images into code-only, animation-ready procedural three.js models
- https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills - agent skills for producing high-quality graphics in three.js scenes and games (Claude Code + Codex)
- https://github.com/sloemo01/diorama - SKILL.md playbook + three.js code kit for detailed dioramas: pixel-art/stroked-toon looks, intake gates for look and model sourcing, animated toy-scale cast, per-entity frame QA
- https://github.com/img2threejs/plugin-interior - SKILL.md plugin for the img2 ecosystem: production interior authoring + interactive three.js delivery
- https://github.com/AThevon/genjutsu - creative coding skills (Claude Code, claude.ai, Cowork) covering motion/micro-interactions across three.js, GSAP, CSS, Compose and SwiftUI; proposes an interaction thesis you approve before it writes code; anti-AI-slop

# Three.js - Libraries, Frameworks & Tools

Higher-starred repos that extend or build on three.js:

- https://github.com/aframevr/aframe - web framework for building VR experiences, built on three.js (17k+ stars)
- https://github.com/pascalorg/editor - open-source 3D architecture software (AECO/scan-to-BIM); agent-friendly, browser-first, MCP + CLI (25k+ stars)
- https://github.com/theatre-js/theatre - motion design editor for the web; keyframe-animate three.js scenes
- https://github.com/tengbao/vanta - animated 3D backgrounds for websites
- https://github.com/xiangechen/chili3d - browser-based 3D CAD for AI-assisted, parametric and direct modeling
- https://github.com/kovacsv/Online3DViewer - visualize and explore 3D models in the browser
- https://github.com/gkjohnson/three-mesh-bvh - BVH implementation for fast raycasting and spatial queries
- https://github.com/gkjohnson/three-gpu-pathtracer - GPU path tracing renderer built on three-mesh-bvh
- https://github.com/gkjohnson/three-geojson - three.js shape loaders for GeoJSON and WKT formats
- https://github.com/N8python/n8ao - N8AO: fast screen-space ambient occlusion for three.js and R3F
- https://github.com/pmndrs/postprocessing - post processing library for three.js
- https://github.com/nidorx/matcaps - huge library of matcap PNG textures organized by color
- https://github.com/ruucm/shadergradient - animated shader gradients for Framer, Figma and React
- https://github.com/vasturiano/3d-force-graph - 3D force-directed graph component (three.js/WebGL)
- https://github.com/vasturiano/globe.gl - globe data visualization component (three.js/WebGL)
- https://github.com/tensorspace-team/tensorspace - 3D neural network visualization framework for TensorFlow/Keras models
- https://github.com/AR-js-org/AR.js + https://github.com/hiukim/mind-ar-js - web AR (image/face tracking) on three.js
- https://github.com/troisjs/trois + https://github.com/Tresjs/tres - declarative three.js via Vue components
- https://github.com/threlte/threlte - declarative three.js for Svelte
- https://github.com/takram-design-engineering/three-geospatial - geospatial rendering in three.js: atmosphere, clouds and terrain-effect packages (see also the Geo Data Visualization wiki page)
- https://github.com/wesbos/3d-model-anything - capture iPhone LiDAR and photos, reconstruct editable three.js rooms and explore them in a browser
- https://github.com/MengTo/complete-shelf - single-file three.js library of seven interactive clothbound hardcovers (by Design+Code)
- https://github.com/dgreenheck/threejs-particle-fluids - Particle Based Fluids (PBF) library for three.js
- https://github.com/laanlabs/openPlan3D - open-source 2D/3D floor plan editor built with SvelteKit and three.js
- https://github.com/game4automation/realvirtual-WEB - browser-based 3D-HMI for industrial automation: three.js/TypeScript viewer for realvirtual digital twins
- https://github.com/google/draco - Google's library for compressing/decompressing 3D meshes and point clouds (7.5k stars); used in glTF via `KHR_draco_mesh_compression` to drastically shrink model downloads - the standard way to compress three.js assets
- https://github.com/mrdoob/draco.js - small, drop-in, pure-JavaScript Draco mesh loader for three.js, by mrdoob

# Three.js - Gaussian Splatting

Three.js renderers and plugins for 3D Gaussian Splatting. Full ecosystem (capture, formats, geo integration): https://github.com/spinningideas/resources/wiki/Geo-Data-Gaussian-Splatting

- https://github.com/sparkjsdev/spark - advanced 3D Gaussian Splatting renderer for three.js (3.9k stars); used by maplibre-gl-splat and 3D Tiles renderer plugins
- https://github.com/mkkellogg/GaussianSplats3D - three.js-based 3DGS implementation; `.ply`/`.splat`/`.ksplat`, WebXR, spherical harmonics, drop-in `DropInViewer` (2.9k stars)
- https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite - high-performance 3DGS renderer; WebGPU + WebGL2, PLY/SPZ, streaming LOD (SOG, RAD, LCC2)
- https://github.com/reall3d-com/Reall3dViewer - 3DGS viewer on three.js with marking, measurements and preset-LOD rendering
- https://github.com/sparkjsdev/radix - WebGPU 3D Gaussian Splatting renderer for three.js
- https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin - splat tile plugin for 3d-tiles-renderer streaming GS content in three.js via Spark
- https://github.com/dvt3d/splat-mesh - mesh-based splatting + hybrid mesh/Gaussian-splat rendering for three.js
- https://github.com/zappar-xr/three-gaussian-splat - three.js GS rendering with masking sphere/plane support
- https://github.com/guyettinger/gle-gs3d - TypeScript port of GaussianSplats3D

# Three.js - 3D Assets

- https://github.com/lucas-martinic/polyfork-catalog - free low-poly 3D models for three.js and the web: 3,156 GLB models and 29 themed kits, CC BY 4.0, no account/key; load as mesh or as code with configurable knobs (index of https://polyfork.dev)
- https://poly.pizza - free low-poly 3D models (Quaternius and others), searchable, GLB downloads
- https://quaternius.com - free CC0 low-poly game assets
