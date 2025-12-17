# Google AI Solutions

Below are the primary web-based AI tools offered by Google as of late 2025.

## Google AI Studio

**Description**
Google AI Studio is a browser-based prototyping environment for developers to experiment with Gemini models. It offers a low-barrier entry to prompt engineering, allowing users to test prompts, multimodal inputs (text, images, video), and structured outputs (JSON). It is the fastest way to start building with the Gemini API.

**How to Get Started**

1.  Go to [aistudio.google.com](https://aistudio.google.com/).
2.  Sign in with your Google Account.
3.  Click "Create new" to start a prompt or chat interface.
4.  Test your prompts against various models (Gemini 2.0 Flash, Pro, etc.).

**Cost**

- **Free Tier:** Generous free tier for prototyping and testing.
- **Pay-as-you-go:** Pricing applies if you exceed free tier limits or move to production scaling (pricing follows Gemini API costs).

**API Key Needed?**

- **Yes.** You can generate an API key directly within the AI Studio interface to use the Gemini API in your external applications.

**Extra Notable Features**

- see Veo 3 : https://aistudio.google.com/apps/bundled/veo_studio?showPreview=true&showAssistant=true
- use image generation tool: https://deepmind.google/models/imagen/ - links to whisk or gemini image tool

---

## NotebookLM

**Description**
NotebookLM is an AI-powered research assistant that grounds its answers in your specific documents. You can upload PDFs, text files, or link Google Drive docs, and the model (Gemini) will answer questions, summarize, and synthesize information strictly from those sources, reducing hallucinations.

**How to Get Started**

1.  Go to [notebooklm.google.com](https://notebooklm.google.com/).
2.  Create a "New Notebook".
3.  Add sources (Upload PDF, Paste text, Drive link, website URL).
4.  Chat with your documents or generate summaries/audio overviews.

**Cost**

- **Free:** Currently free for personal use (with usage limits on source count/size).
- **NotebookLM Plus:** Included in Google One AI Premium subscription for higher limits.

**API Key Needed?**

- **No.** It is a SaaS application; no API key is needed to use the interface.

## Google Flow

**Description**
Google Flow is an AI filmmaking tool designed for creators to produce cinematic clips, scenes, and stories with visual consistency. It leverages Google’s advanced generative models, including Veo (for video), Imagen 4 (for images), and Gemini, allowing users to create high-quality video content from text prompts or existing frames.

**How to Get Started**

1.  Go to [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow).
2.  Click "Create with Flow" to enter the tool.
3.  Sign in with your eligible Google Account (requires specific subscription).

**Cost**

- **Paid Subscription:** Requires a Google AI Pro, AI Ultra, or AI Ultra for Business plan.
- **Workspace:** Select Workspace plans include monthly AI credits.

**API Key Needed?**

- **No.** It is a web-based creative tool; no API key is needed to use the interface.

---

## Stitch

**Description**
Stitch is an AI-powered design tool that enables users to create high-fidelity UI prototypes for web and mobile applications simply by describing them. It uses advanced models (like Gemini) to interpret design intent and generate visual layouts and components, accelerating the design-to-code workflow.

**How to Get Started**

1.  Go to [stitch.withgoogle.com](https://stitch.withgoogle.com/).
2.  Click "Try now" to access the dashboard.
3.  Sign in with your Google Account.
4.  Start a new "App" or "Web" project by typing a design prompt.

**Cost**

- **Free (BETA):** Currently in Google Labs beta and appears to be free for personal experiments.

**API Key Needed?**

- **No.** It is a browser-based design tool; no API key is needed.

---

## Gemini Canvas

**Description**
Gemini Canvas is a dedicated workspace within same Gemini interface designed for writing and coding projects. It provides a side-by-side view where you can generate content in a "canvas" (e.g., a document or code editor) while chatting with Gemini to refine, edit, or debug it. It is ideal for iterative creative work and building web apps.

**How to Get Started**

1.  Go to [gemini.google.com/canvas](https://gemini.google.com/canvas).
2.  Or, open [gemini.google.com](https://gemini.google.com) and select "Canvas" from the mode selector (if available) or simply ask Gemini to "open a canvas".
3.  Start by asking Gemini to "write a blog post about..." or "create a python script to...".

**Cost**

- **Free:** Available to personal Google Accounts (uses standard models).
- **Advanced:** Included in the Gemini Advanced subscription (offering arguably better models and larger context windows for complex projects).

**API Key Needed?**

- **No.** It is a feature of the consumer Gemini web interface.

---

## Gemini Gems

**Description**
Gemini Gems are custom versions of Gemini that you can create to act as expert assistants on specific topics. You can give them unique instructions, knowledge, and personalities to handle repetitive tasks or provide specialized advice (e.g., a "Coding Mentor", "Creative Writing Coach", or "Gym Buddy").

**How to Get Started**

1.  Go to [gemini.google.com](https://gemini.google.com).
2.  Look for "Gems" in the sidebar menu or Gem manager.
3.  Click "Create a Gem" or select a pre-made Gem to start chatting.
4.  Provide instructions to define your Gem's behavior and knowledge.

**Cost**

- **Paid Subscription:** Creation and use of Gems generally requires a **Gemini Advanced** subscription (part of Google One AI Premium) or a Google Workspace Business/Enterprise add-on.

**API Key Needed?**

- **No.** It is a feature of the consumer/business Gemini web interface.

---

## Google Vertex AI

**Description**
Vertex AI is Google Cloud's unified, enterprise-grade machine learning platform. It allows users to train, deploy, and manage ML models and AI applications. It includes **Vertex AI Studio** for generative AI, **AutoML** for training without code, and model garden for accessing open-source and first-party models. It is designed for scalability, security, and compliance.

**How to Get Started**

1.  Go to the [Google Cloud Console](https://console.cloud.google.com/vertex-ai).
2.  Select or create a Google Cloud Project.
3.  Enable the "Vertex AI API".
4.  Navigate to "Vertex AI" in the menu to access the dashboard and Studio.

**Cost**

- **Free Trial:** New Google Cloud users usually get $300 in credits.
- **Pay-as-you-go:** Charged based on compute hours (training/prediction), storage, and token usage for generative models.
- **Enterprise:** Custom pricing for large scale commitments.

**API Key Needed?**

- **Yes.** Access implies using Google Cloud credentials (Service Accounts/OAuth) or API keys associated with the project.

---

## Google Colab

**Description**
Google Colaboratory (Colab) is a hosted Jupyter Notebook environment that runs in the browser. It allows users to write and execute Python code, making it ideal for data science, machine learning, and education. It provides free access to computing resources including GPUs and TPUs.

**How to Get Started**

1.  Go to [colab.research.google.com](https://colab.research.google.com/).
2.  Sign in with your Google Account.
3.  Click "New Notebook" to start writing Python code.

**Cost**

- **Free:** Basic access to standard GPUs/TPUs (with usage limits/interruptions).
- **Colab Pro ($9.99/mo):** Priority access to faster GPUs and longer runtimes.
- **Colab Pro+ ($49.99/mo):** Background execution and even higher priority.
- **Colab Enterprise:** Pay-as-you-go integration with GCP.

**API Key Needed?**

- **No.** Not for the tool itself. However, if you call external APIs (like Gemini) from within Colab, you will need those keys.

---

## Firebase Studio

**Description**
Firebase Studio is an AI-assisted workspace for full-stack, multiplatform app development in the cloud. It provides a web-based IDE (familiar to VS Code users) with built-in simulators (Android/iOS) and generative AI assistance for coding.

**How to Get Started**

1.  Go to [firebase.google.com/studio](https://firebase.google.com/studio).
2.  Sign in with your Google Account.
3.  Choose a template (Next.js, Flutter, etc.) or import a repo to create a workspace.

**Cost**

- **Free:** Currently in public beta/preview and free to use.
- **Future:** Likely to have tiered pricing similar to other IDE cloud services.

**API Key Needed?**

- **No.** The environment itself is an IDE. (You would use API keys for services you build _within_ it).

---
