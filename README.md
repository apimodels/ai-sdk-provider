# apimodels.app provider for the Vercel AI SDK

[![APIMODELS 30d Reliability](https://apimodels.app/api/v1/badge/overall.svg)](https://apimodels.app/reliability) [![Kling 4.5 Rate & Status](https://apimodels.app/api/v1/badge/kling-4.5.svg)](https://apimodels.app/models/kling-4.5) [![Seedance 2.0 Mini](https://apimodels.app/api/v1/badge/seedance-2.0-mini.svg)](https://apimodels.app/access/seedance-2-0-mini-fast-api) [![Nano Banana 3](https://apimodels.app/api/v1/badge/nano-banana-3.svg)](https://apimodels.app/models/nano-banana-3) [![GPT-6 Luna](https://apimodels.app/api/v1/badge/gpt-6-luna.svg)](https://apimodels.app/models/gpt-6-luna)

[APIMODELS (apimodels.app)](https://apimodels.app) serves 190+ chat, image, video, audio, OCR and SVG models from one API key and one endpoint, paid per use with multi-channel automatic failover. Failed generations are not billed ($0.00).

This package lets you use those models with the [Vercel AI SDK](https://ai-sdk.dev) (version 7 and later):

- **Chat** with `generateText` / `streamText`: Claude, GPT, Gemini, Qwen, DeepSeek, GLM and Grok, plus `unlimited-ocr-2` ($0.001/page PDF OCR) and `unlimited-svg` ($0.01/image)
- **Embeddings** with `embed` / `embedMany`
- **Images** with `generateImage`: **Nano Banana 3 (`nano-banana-3`, 0.5K–8K up to 10880px, `$0.02–$0.10`, native RGBA PNG, 3–6 layer split, `mask_url` inpainting & editable SVG)**, GPT Image 2.6, GPT Image 2, Nano Banana 2.1, Gemini 3 Pro Image, Seedream 5.5, Kling Image 4.0, Qwen Image, FLUX.2 Klein and more, including edits from reference images
- **Video** with `experimental_generateVideo`: **Full ByteDance Seedance Series (`seedance-2.6` 4–30s 720p/1080p/native 4K w/ 50 refs from `~$0.254/s`, `seedance-2.6-flash` `~$0.102/s` 720p & `~$0.207/s` 1080p — 50.6%–60.0% below EvoLink, `seedance-2.5` / `2.5-flash`, `seedance-2.0-fast` `$0.050/s` 10% below official, `seedance-2.0-mini` `$0.028/s` 20% below official w/ real-person `asset://`, and `dreamina-seedance-2-0-mini` `$0.0225/s` — `$0.11` per 5s clip inside `$0.20` free trial)**, **PixVerse V7 (`pixverse-v7` / `pixverse-7`, #1 Artificial Analysis T2V w/ Audio `Elo 1209`, 3–60s single-pass 480p–2K from `$0.043/s`)**, **Full Kling Suite (`kling-4.5` 3–45s cinema at `$0.065/s` 480p & `$0.25/s` 1080p w/ 14-day `draft_task_id` upgrade, `kling-4.0`, `kling-3.0-motion-control`, `kling-lip-sync`, `kling-avatar`)**, **HappyWan / Wan 4.0 (`happywan` & `happywan-prime`, 2–45s single-pass audio & 70 refs)**, **Muse Video 2 (`muse-video-2`, `$0.037/s`)**, **Wan 3.0 Spicy (`wan-3.0-spicy`, relaxed-moderation 2–30s w/ audio from `$0.06/s`)**, **Grok Imagine Video 1.5 / 1.5 Lite**, **Veo 3.1 Lite**, **MiniMax H3 / H3 Lite (`$0.01/s+`)**, **LTX 2.5** and more, with native synchronized audio, multi-keyframe timelines, motion transfer, lip sync, and async `webhookUrl` (`callback_url`) support

## Setup

```bash
pnpm add apimodels-ai-sdk-provider ai
```

Create an API key at [apimodels.app/console/api-keys](https://apimodels.app/console/api-keys) and set it as an environment variable:

```bash
APIMODELS_API_KEY=sk_...
```

## Provider instance

Import the default instance, which reads `APIMODELS_API_KEY`:

```ts
import { apimodels } from 'apimodels-ai-sdk-provider';
```

Or create one with your own settings:

```ts
import { createApimodels } from 'apimodels-ai-sdk-provider';

const apimodels = createApimodels({
  apiKey: process.env.MY_APIMODELS_KEY,
});
```

Settings:

- `apiKey`: sent as a Bearer token. Defaults to the `APIMODELS_API_KEY` environment variable.
- `baseURL`: defaults to `https://api.apimodels.app/v1`.
- `headers`: extra headers for every request.
- `fetch`: a custom fetch implementation.

## Chat

```ts
import { apimodels } from 'apimodels-ai-sdk-provider';
import { generateText, streamText } from 'ai';

const { text } = await generateText({
  model: apimodels('claude-sonnet-5-5'),
  prompt: 'Write a haiku about paper boats.',
});

const result = streamText({
  model: apimodels('gemini-3.5-flash'),
  prompt: 'Explain diffusion models in three sentences.',
});
for await (const part of result.textStream) process.stdout.write(part);
```

`apimodels(id)` is the same as `apimodels.languageModel(id)` and `apimodels.chatModel(id)`. Any chat model id listed at [apimodels.app/models](https://apimodels.app/models) works, for example `claude-opus-5-5`, `gpt-6.1-sol`, `gemini-4-carbon`, `qwen4-max`, `deepseek-v4-pro` or `grok-4.6`.

## Embeddings

```ts
import { apimodels } from 'apimodels-ai-sdk-provider';
import { embed } from 'ai';

const { embedding } = await embed({
  model: apimodels.embeddingModel('text-embedding-3-small'),
  value: 'a paper boat on a pond',
});
```

## Images

Flagship 2026 image & design models (benchmarks at [Nano Banana 3 6-Test Review](https://apimodels.app/blog/nano-banana-3-deep-review) and [Nano Banana 3 API Pricing](https://apimodels.app/access/nano-banana-3-api-pricing)):

| Model ID | Resolution | APIMODELS Rate | Key Capabilities |
|---|---|---|---|
| `nano-banana-3` | `0.5K` / `1K` / `2K` / `4K` / `8K` (`10880px`) | **$0.02** (`0.5K`/`1K`) · **$0.03** (`2K`) · **$0.06** (`4K`) · **$0.10** (`8K`) | 40.5%–70.6% below official list; native 4-channel RGBA PNG (`background: 'transparent'`), 3–6 layer split (`layers`), `mask_url` inpainting & editable layered SVG (`output_format: 'svg'`, token-settled from ~$0.042) |
| `gpt-image-2` / `gpt-image-2.6-flare` | `1K`–`2K` | From **$0.02 / img** | Multi-image editing, typography & UI product shots |
| `nano-banana-2-1` | `1K`–`4K` | From **$0.02 / img** | Rapid conversational image edits |

```ts
import { apimodels } from 'apimodels-ai-sdk-provider';
import { generateImage } from 'ai';

const { image, providerMetadata } = await generateImage({
  model: apimodels.image('nano-banana-3'),
  prompt: 'Isometric frosted-glass wireless earbuds case with copper accents, studio lighting',
  aspectRatio: '1:1',
  providerOptions: {
    apimodels: { resolution: '2K', background: 'transparent' },
  },
});

// image.uint8Array holds the file. The hosted URL (kept for 30 days), task id
// and the amount charged are in the provider metadata:
const [meta] = providerMetadata.apimodels.images as Array<{ url: string; taskId: string; credits: number }>;
console.log(meta.url, meta.credits);
```

Edit or combine images by passing them in the prompt. URLs are passed through; inline bytes are uploaded to apimodels.app file storage first.

```ts
const { image } = await generateImage({
  model: apimodels.image('gpt-image-2'),
  prompt: {
    images: ['https://example.com/product.png'],
    text: 'Place this product on a marble counter in soft window light',
  },
});
```

Image generation runs as a task on apimodels.app: the provider submits it, polls until it finishes and downloads the result. `n` images are requested one task each.

## Video

Flagship 2026 native-audio video models (checked 2026-12-26 — full Seedance benchmarks at [Seedance Full Series Pricing](https://apimodels.app/access/seedance-api-pricing), [Two-Stage Mini/Fast -> 2.6 Cost Guide](https://apimodels.app/compare/seedance-2-0-mini-fast-vs-seedance-2-6), and [Seedance 2.6 vs EvoLink & Kie.ai](https://apimodels.app/compare/seedance-2-6-api-pricing)):

| Model ID | Duration | APIMODELS Rate | Best For |
|---|---|---|---|
| `seedance-2.6` | **4–30s** (`-1`) | **~$0.254/s** (720p) · **~$0.630/s** (1080p) · **~$1.023/s** (4K) | ByteDance flagship: native 4K, up to 50 multimodal refs (30 img + 10 vid + 10 aud), video edit/extend, 18%–19% below EvoLink ([10-Tier Pricing](https://apimodels.app/compare/seedance-2-6-api-pricing)) |
| `seedance-2.6-flash` | **4–30s** (`-1`) | **~$0.102/s** (720p) · **~$0.207/s** (1080p) | High-speed 1080p multi-shot generation & 20 multimodal refs, **50.6%–60.0% below EvoLink** ([40 Prompts](https://apimodels.app/seedance-2-6-prompts)) |
| `seedance-2.0-mini` / `dreamina-seedance-2-0-mini` | **4–15s** | **$0.028/s** (480p, 20% below official) · Dreamina **$0.0225/s** (44% below official) | Stage-1 prompt/camera drafts (`$0.11–$0.14` per 5s clip inside `$0.20` free trial; `seedance-2.0-mini` supports real-person photos & `asset://`) |
| `seedance-2.0-fast` | **4–15s** | **$0.050/s** (480p) · **$0.106/s** (720p) *(10% below official)* | Official Direct 720p motion iteration & real-person `asset://` character continuity ([Two-Stage Guide](https://apimodels.app/compare/seedance-2-0-mini-fast-vs-seedance-2-6)) |
| `pixverse-v7` | **3–60s** | **$0.043/s** (480p) · **$0.085/s** (720p) · **$0.17/s** (1080p) · **$0.32/s** (2K) | #1 Artificial Analysis T2V w/ Audio (`Elo 1209`): 60s single-pass, `0.1s` `[0.0s]` cuts & 1–9 `@image` refs at `$0` surcharge ([Pricing](https://apimodels.app/access/pixverse-v7-api-pricing)) |
| `kling-4.5` | **3–45s** (`auto`) | **$0.065/s** (480p) · **$0.25/s** (1080p) | Kuaishou Kling 4.5: 45s stereo audio, 2D/3D AI anime physics, 52k-char scripts & 14-day `draft_task_id` 1080p upgrade ([Pricing](https://apimodels.app/access/kling-4-5-api-pricing)) |
| `wan-3.0-spicy` | **2–30s** | **$0.06/s** (480p) · **$0.12/s** (720p) · **$0.24/s** (1080p) | Relaxed-moderation 30s synced-audio video & automatic fallback on `CONTENT_MODERATION` ([Spicy Matrix](https://apimodels.app/access/relaxed-moderation-video-api)) |
| `happywan` | **2–45s** | **$0.05/s** (480P) · **$0.10/s** (720P) · **$0.20/s** (1080P) | Alibaba Wan 4.0 GA: 45s single-pass native audio, Last-Frame-Only, 70 refs & 1080P video edit |
| `happywan-prime` | **2–45s** | **$0.0816 / $0.168 / $0.336/s** out | High-speed priority queue & discounted input reference video billing |
| `grok-imagine-video-1.5-lite` | 1–15s | **$0.01/s** (480p) · **$0.015/s** (720p) | Rapid synced-audio drafts (50–64% below SpaceXSI list) |
| `grok-imagine-video-1.5` | 1–15s | **$0.03/s** (480p) · **$0.04/s** (720p) · **$0.08/s** (1080p) | Up to 7 reference images ($0 image input fee) |
| `kling-4.0-flash` | 3–20s | **$0.094/s** (720p) | Cost-efficient `@subject` & reference video clips, no monthly subscription |
| `kling-4.0` | 3–30s | **$0.157/s** (720p) · **$0.235/s** (1080p) | Up to 10 keyframes (`@first_frame`..`@last_frame`), `@Subject` & `@Voice` |
| `kling-3.0-motion-control` / `kling-motion-control` | 3–30s | **$0.06/s** (2.6 720p) · **$0.10/s** (3.0 720p) | Transfer dance, acting & gestures from reference video onto a character image |
| `kling-lip-sync` | 2–60s | **$0.067 / 5s** (`$0.0134/s`) | Single-call multi-face dubbing & dialogue re-voicing (`face_index`, `insert_at_ms`) |
| `kling-avatar` | 2–300s (5 min) | **$0.054/s** (720p) · **$0.11/s** (1080p) | Long-form talking presenter from 1 portrait + audio + acting prompt |
| `seedance-2.5-lite` | 15s / 30s | **$2.50 flat / clip** (720p) | 30s narrative scenes (<=9 ref images, $0.083/s) |
| `seedance-2.5` | 4–30s | **$0.120/s** (480p) · **$0.270/s** (720p) · **$0.669/s** (1080p) | Up to 50 multimodal reference assets, video edit/extend, 98.8% 30d success |
| `veo-3.1-lite` | 8s | **$0.08–$0.16 flat per clip** | Synced-audio 720p / 1080p clips with zero Vertex AI setup |

```ts
import { apimodels } from 'apimodels-ai-sdk-provider';
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: apimodels.video('grok-imagine-video-1.5-lite'),
  prompt: 'Raindrops rippling across a neon-lit Tokyo puddle at night, soft rain audio',
  aspectRatio: '16:9',
  duration: 4,
});
```

Image-to-video, first and last frames, and reference images:

```ts
// Animate a first frame
await generateVideo({
  model: apimodels.video('kling-4.0'),
  prompt: { image: 'https://example.com/first-frame.png', text: 'The camera slowly pushes in' },
  duration: 5,
});

// Two-stage Seedance pipeline: iterate drafts on seedance-2.0-mini ($0.14 / 5s), then render final on seedance-2.6
await generateVideo({
  model: apimodels.video('seedance-2.0-mini'),
  prompt: 'Handheld 35mm tracking shot through a lantern-lit alley in Kyoto at rain dusk',
  aspectRatio: '16:9',
  duration: 5,
  providerOptions: { apimodels: { resolution: '480p' } },
});

await generateVideo({
  model: apimodels.video('seedance-2.6'),
  prompt: 'Handheld 35mm tracking shot through a lantern-lit alley in Kyoto at rain dusk',
  aspectRatio: '16:9',
  duration: 5,
  providerOptions: { apimodels: { resolution: '1080p' } },
});

// First and last frame
await generateVideo({
  model: apimodels.video('seedance-2.5'),
  prompt: 'The door opens and light floods the room',
  frameImages: [
    { image: 'https://example.com/start.png', frameType: 'first_frame' },
    { image: 'https://example.com/end.png', frameType: 'last_frame' },
  ],
});

// Kling 3.0 Motion Control (character photo + driving choreography video)
await generateVideo({
  model: apimodels.video('kling-3.0-motion-control'),
  prompt: { image: 'https://example.com/character.png', text: 'Smooth studio lighting' },
  inputReferences: ['https://example.com/dance.mp4'],
  providerOptions: { apimodels: { mode: '720p', character_orientation: 'video' } },
});

// Kling AI Lip Sync (existing video + new speech audio)
await generateVideo({
  model: apimodels.video('kling-lip-sync'),
  prompt: 'lip sync',
  inputReferences: ['https://example.com/shot.mp4', 'https://example.com/dub-es.mp3'],
  providerOptions: { apimodels: { face_index: 0, original_audio_volume: 0.25 } },
});

// Kling AI Avatar (1 portrait + up to 300s driving speech audio)
await generateVideo({
  model: apimodels.video('kling-avatar'),
  prompt: { image: 'https://example.com/presenter.jpg', text: 'Speaks warmly, subtle head nods' },
  inputReferences: [{ data: 'https://example.com/voiceover.mp3', mediaType: 'audio/mpeg' }],
  providerOptions: { apimodels: { mode: 'pro' } },
});
```

- `resolution` such as `'1280x720'` is sent as the API's tier (`720p`); you can also pass `providerOptions.apimodels.resolution` directly.
- `aspectRatio: 'adaptive'` (or leaving it out on image-to-video) lets the output follow the input image.
- `generateAudio` turns sound on or off on models that support it (Veo, Seedance, Kling 4.0).
- A video takes about 2.5 minutes at the median, and 9 in 10 finish within 8 minutes. Set `poll: { timeoutMs }` on `generateVideo` to wait longer than the default 10 minutes.

## Provider options

Keys under `providerOptions.apimodels` are sent to the API as-is, so any model-specific parameter from the model's page in the [apimodels.app docs](https://apimodels.app/docs) can be used, for example:

```ts
providerOptions: {
  apimodels: {
    resolution: '4K',          // image resolution tier: 1K, 2K or 4K (model-dependent)
    quality: 'high',           // GPT Image models
    output_format: 'webp',
    negative_prompt: 'text, watermark', // video models that support it
  },
}
```

Image models also accept `pollIntervalMs` (default 2000) and `pollTimeoutMs` (default 600000).

## Errors and billing

- API errors (invalid key, insufficient balance, rejected prompt) are thrown as `APICallError` with the message from apimodels.app.
- A task that fails on the model side throws `ApimodelsTaskFailedError` (images) or rejects `generateVideo` with the reason. Failed tasks are not billed.
- The amount charged for each image or video is returned in `providerMetadata.apimodels` (`credits`, in USD).

## Links

- Models and prices: [apimodels.app/models](https://apimodels.app/models)
- Seedance Series API Pricing, Two-Stage Mini/Fast -> 2.6 Guide & 40-Case Gallery: [apimodels.app/access/seedance-api-pricing](https://apimodels.app/access/seedance-api-pricing) · [apimodels.app/compare/seedance-2-0-mini-fast-vs-seedance-2-6](https://apimodels.app/compare/seedance-2-0-mini-fast-vs-seedance-2-6) · [apimodels.app/compare/seedance-2-6-api-pricing](https://apimodels.app/compare/seedance-2-6-api-pricing) · [apimodels.app/seedance-2-6-prompts](https://apimodels.app/seedance-2-6-prompts)
- Kling 4.5 45s Video API, 553 X Prompts & 3-Way Comparison: [apimodels.app/models/kling-4.5](https://apimodels.app/models/kling-4.5) · [apimodels.app/kling-4-5-prompts](https://apimodels.app/kling-4-5-prompts) · [apimodels.app/compare/kling-4-5-vs-happywan-vs-seedance-2-5](https://apimodels.app/compare/kling-4-5-vs-happywan-vs-seedance-2-5)
- Nano Banana 3 API, Pricing & 6-Test Benchmark: [apimodels.app/models/nano-banana-3](https://apimodels.app/models/nano-banana-3) · [apimodels.app/access/nano-banana-3-api-pricing](https://apimodels.app/access/nano-banana-3-api-pricing) · [apimodels.app/blog/nano-banana-3-deep-review](https://apimodels.app/blog/nano-banana-3-deep-review)
- HappyWan (Wan 4.0) 45s Video API & Prompting Guide: [apimodels.app/docs/happywan](https://apimodels.app/docs/happywan) · [apimodels.app/happywan-guide](https://apimodels.app/happywan-guide)
- 2026 AI Video API leaderboard & live reliability: [apimodels.app/compare/ai-video-api-pricing](https://apimodels.app/compare/ai-video-api-pricing)
- Seedance 2.5 vs Kling 4.0 vs Grok Imagine Video 1.5 guide: [apimodels.app/blog/grok-imagine-vs-seedance-vs-kling](https://apimodels.app/blog/grok-imagine-vs-seedance-vs-kling)
- API documentation: [apimodels.app/docs](https://apimodels.app/docs)
- Support: support@apimodels.app

## License

MIT
