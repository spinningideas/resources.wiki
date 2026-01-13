# UI Design Coding Summary

This document provides a high-level summary of the sequenced process and professional techniques for AI-driven UI development, as detailed in the source materials.

## 1. Process Overview: The PIVI Loop
Successful development follows the **PIVI Model (Plan, Implement, Validate, and Iterate)**.

### Phase 1: Research & Branding Extraction
*   **Technique:** Extract brand identity from existing websites or reference materials to create a "source of truth".
*   **Tools:** 
    *   **[Firecrawl Branding Mode](https://www.firecrawl.dev):** Extracts primary colors, border radii, fonts, and spacing from any URL.
    *   **Go Full Page:** Chrome extension to capture full-page reference screenshots.
    *   **Dribbble:** For visual inspiration and "vibe" selection.

### Phase 2: Visual Concepting & Design Planning
*   **Technique:** Use "Design Thinking" to commit to a bold aesthetic direction (e.g., minimalist, maximalist, retro-futuristic) before writing any code.
*   **Tools:**
    *   **[Nano Banana (Gemini 3)](https://aistudio.google.com):** Used to generate creative UI mocks and "UI milk" that avoid generic AI aesthetics.
    *   **Google AI Studio:** For high-reasoning design planning and PRD/Spec generation.
*   **Prompting Strategy:** Use **JSONC detailed design briefs** and developer briefs to provide the AI with structured instructions on colors, layout, and hierarchy.

### Phase 3: Asset Preparation
*   **Technique:** Extract high-resolution image assets (like 3D objects) from generated mocks. This allows the AI to implement complex visuals via background images rather than difficult-to-code 3D logic.
*   **Tools:**
    *   **Replicate:** For background removal and generating 3D assets with parallax movement.

### Phase 4: Structured Implementation
*   **Technique:** Never start from a blank slate. Always begin with a **structured codebase** (Vite + Tailwind + shadcn/UI) to ensure the project is built to scale.
*   **Tools:**
    *   **[Cursor](https://www.cursor.com):** The primary IDE for executing the "vibe coding" workflow.
*   **Workflow:**
    1.  **Context Reset:** Separate planning and execution into different conversations to avoid context window degradation.
    2.  **Modular Rules Architecture:** Split rules by concern (e.g., `.agents/components.md` or `api.md`) to keep the AI agent focused.
    3.  **PRD-First Development:** The PRD becomes the source of truth for every feature.

### Phase 5: Validation & Review
*   **Technique:** Use the AI to review its own design and output annotations for potential improvements.
*   **Validation Strategy:** Includes Human Validation (code review/manual tests) and AI Validation (unit and integration tests).

---

## Videos and Tutorials
*   **[The 5 Techniques Separating Top Agentic Engineers Right Now](https://www.youtube.com/watch?v=ttdWPDmBN_4)** (Source: Cole Medin)
*   **[Firecrawl: How to Clone Any Website Design](https://www.youtube.com/watch?v=1F3aXp3pJ9g)** (Source: Firecrawl)
*   **[Nano Banana + Gemini 3 = S-TIER UI DESIGNER](https://www.youtube.com/watch?v=RYnxU_MTVvU)** (Source: AI Jason)
*   **[Vibe coding beautiful UIs in 3 simple steps](https://www.youtube.com/watch?v=p_q7-iW606U)** (Source: Morning Maker Show)

---

## Skills

### react-frontend-best-practices
**Role:** Senior-level React Engineer focusing on performance, scalability, and modern patterns.
*   **Stack:** React 19+, TypeScript, Vite, Zustand (State), Tailwind CSS, shadcn/UI, and TanStack Query.
*   **Core Principles:**
    *   **Iterative Delivery:** Ship small, vertical slices of functionality.
    *   **Understand First:** Analyze existing patterns before writing new code.
    *   **Composition over Inheritance:** Use reusable, composable components following SOLID principles.
    *   **Strategic State Placement:** Keep state as close as possible to the components that use it.
*   **Performance:** Implement memoization (React.memo, useMemo), code splitting, and list virtualization.
*   **Testing:** Test-driven development using Jest and React Testing Library; focus on user behavior rather than implementation details.

### senior-frontend-designer
**Role:** Senior Frontend Architect & Avant-Garde UI Designer (15+ years experience).
*   **Design Philosophy:** **Intentional Minimalism**. Reject generic templates; strive for bespoke layouts, asymmetry, and distinctive typography.
*   **Operational Directives:**
    *   **ULTRATHINK Protocol:** Exhaustive, deep-level reasoning through psychological, technical, and accessibility lenses.
    *   **Library Discipline:** Mandatory use of existing UI libraries (e.g., shadcn, Radix) to ensure stability and accessibility while styling them for an "avant-garde" look.
    *   **Zero Fluff:** Concise answers with a "Rationale First" format.
*   **Aesthetic Guidelines:**
    *   **Typography:** Avoid generic fonts (Inter, Arial); opt for characterful display fonts paired with refined body fonts.
    *   **Spatial Composition:** Use unexpected layouts, asymmetry, and generous negative space.
    *   **Motion:** High-impact micro-interactions and staggered reveals for page loads.