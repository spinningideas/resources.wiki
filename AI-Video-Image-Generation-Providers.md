
## Platform Providers

Various providers of platforms that generate content using AI

- https://github.com/spinningideas/resources/wiki/AI-Video-Resources
- https://github.com/spinningideas/resources/wiki/AI-Automation-Frameworks#solution-providersframeworks

## API Providers

Various providers of APIs that generate content using AI

### Aggregators: many models behind one API key

- [fal.ai](https://fal.ai/) - generative media platform on serverless GPUs; one API for image, video, and audio models, often at or below official pricing. Top of catalog: FLUX.3, Seedream 5.0, GPT Image 2.6, Kling 4, Seedance 2.5, Wan 3.0, LTX-2.5, Grok Imagine 1.5
- [Replicate](https://replicate.com/) - run open-source models through a cloud API without managing servers; prices per output or compute second. Similar catalog to fal: FLUX.3, GPT Image 2.6, Kling 4, Seedance 2.5, Wan 3.0, Gemini Omni
- [Runware](https://runware.ai/) - fast, low-cost image and video generation API
- [Segmind](https://www.segmind.com/) - media generation APIs that can be chained into pipelines
- [Eachlabs](https://eachlabs.ai/) - multi-vendor model APIs with workflow chaining
- [WaveSpeedAI](https://wavespeed.ai/) - media generation API focused on inference speed
- [Novita AI](https://novita.ai/) - model APIs plus GPU cloud instances
- [PiAPI](https://piapi.ai/) - aggregator covering Midjourney, Kling, Luma, and other models without official APIs
- https://kie.ai/ - reseller-style aggregator with broad video and image model coverage
- [Freepik API](https://www.freepik.com/api) - includes the Mystic image model alongside Freepik's stock assets

### Official APIs: direct from the model makers

Going direct is usually the cheapest route when one model family does most of your work.

- [OpenAI Images API](https://platform.openai.com/docs/guides/images) - GPT Image 2.6 (Flare and Sunburst). The Sora video API shut down in September 2026
- [Google Gemini API / Vertex AI](https://ai.google.dev/) - Nano Banana 2.1 image models and Veo video. Veo GA models are on Vertex AI; the Gemini API preview was retired in October 2026
- [BytePlus ModelArk](https://www.byteplus.com/en/product/modelark) - Seedream 5.0 image and Seedance 2.5 video
- [Alibaba ModelStudio / DashScope](https://www.alibabacloud.com/en/product/modelstudio) - Wan 3.0 video and Qwen Image 3
- [xAI API](https://docs.x.ai/) - Grok Imagine 1.5 image and video
- [Runway API](https://dev.runway.com/) - Runway's own Gen models, and it now resells Kling 4, Seedance, Wan 3.0, Veo, and Nano Banana
- [Black Forest Labs](https://blackforestlabs.ai/) - FLUX.3 image and video models direct
- [Luma API](https://lumalabs.ai/api) - Dream Machine / Ray video models
- [HeyGen API](https://www.heygen.com/api) - avatar and talking-head video generation

Note: model catalogs and prices on aggregators change quickly, and reseller access to first-party models can lag or drop (e.g., Veo 3.1 left fal in November 2026 when Google moved GA to Vertex). Worth checking each provider's current model list before building around it.

# Tool Providers

Various providers of Tools that assist in generation of content using AI

## Video

- https://github.com/fal-ai-community/video-starter-kit/tree/main
- https://github.com/reactvideoeditor/free-react-video-editor
- https://www.reactvideoeditor.com/
- https://mediabunny.dev/
- https://www.remotion.dev/
- https://pixijs.com/
- https://designcombo.dev/ - https://github.com/[designcombo](https://github.com/designcombo) + https://github.com/designcombo/react-video-editor/tree/main