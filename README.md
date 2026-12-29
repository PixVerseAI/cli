# PixVerse CLI

Create videos, images, speech, and music from your terminal with the official
[PixVerse](https://app.pixverse.ai) CLI. Run commands interactively or use
`--json` to automate generation, track tasks, and download results.

[Installation](#installation) · [Skills and Plugin](#skills-and-plugin) · [Supported models](#supported-models) · [Usage](#usage) · [Command reference](#command-reference)

## Installation

Use Node.js 22.12 or later. Install the CLI and check the installed version.

```bash
npm install -g pixverse
pixverse --version
```

To try the CLI without a global install, run `npx pixverse --help`.

## Authentication

To generate media, sign in with a subscribed [PixVerse account](https://app.pixverse.ai).
Generation uses your account credits. See [plans and benefits](https://app.pixverse.ai/subscribe).

```bash
pixverse auth login
pixverse auth status
```

Run `pixverse auth login` and approve the request in your browser. Over SSH,
open the URL printed by the CLI on another device. The CLI stores the token locally.
`pixverse auth status` shows your account and credits. Run `pixverse auth logout`
to remove the stored token.

## Skills and Plugin

- Use **[PixVerse Skills](https://github.com/PixVerseAI/skills)** to teach an agent with terminal access how to choose CLI commands, check model limits, and combine steps into a workflow.
- Use the **[PixVerse Agent Plugin](https://github.com/PixVerseAI/agent-plugin)** to create and edit media in a supported assistant. Choose your assistant in the [PixVerse Agent Hub](https://app.pixverse.ai/plugin) for setup instructions.

To install the CLI skill in a compatible agent, run this command in your project.

```bash
npx skills add https://github.com/PixVerseAI/skills --skill pixverse-ai-image-and-video-generator
```

For local CLI workflows, check `pixverse auth status` in the terminal your agent
uses. A remote MCP connection has its own authorization.

## Supported Models

### Video Models (`--model <value>`)

PixVerse V7 (`pixverse-v7`) is the default for `create video`, `create transition`,
`create reference`, and `create edit`.

| Model | `--model` value | Supported create modes | Quality | Duration | Aspect Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PixVerse V7 | `pixverse-v7` | `video` (default), `transition` (default), `reference` (default), `edit` (default) | `480p` `720p` `1080p` `1440p` | `3`–`60`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` `auto` |
| PixVerse V7 Flash | `pixverse-v7-flash` | `video`, `transition`, `reference` | `480p` `720p` | `3`–`60`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` `auto` |
| PixVerse V7 (Draft Mode) | `pixverse-v7-480draft` | `video`, `transition`, `reference` | `480p` | `3`–`60`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` `auto` |
| PixVerse V6 | `v6` | `video`, `transition`, `reference` | `360p` `540p` `720p` `1080p` | `1`–`15`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` |
| PixVerse C1 | `pixverse-c1` | `video`, `transition`, `reference` | `360p` `540p` `720p` `1080p` | `1`–`15`s | `16:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` |
| Seedance 2.6 | `seedance-2.6` | `video`, `transition`, `reference` | `720p` `1080p` `2160p` | `4`–`30`s | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` `auto` |
| Seedance 2.6 Flash | `seedance-2.6-flash` | `video`, `transition`, `reference` | `720p` `1080p` | `4`–`30`s | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` `auto` |
| Seedance 2.5 | `seedance-2.5` | `video`, `transition`, `reference`, `edit` | `480p` `720p` `1080p` `2160p` | `4`–`30`s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` `auto` |
| Seedance 2.5 Flash | `seedance-2.5-flash` | `video`, `transition`, `reference`, `edit` | `720p` `480p` | `4`–`30`s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` `auto` |
| Seedance 2.5 Draft | `seedance-2.5-480draft` | `video`, `transition`, `reference` | `480p` | `4`–`30`s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` `auto` |
| Seedance 2.0 Standard | `seedance-2.0-standard` | `video`, `transition`, `reference`, `edit` | `480p` `720p` `1080p` `2160p` | `4`–`15`s | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Seedance 2.0 Fast | `seedance-2.0-fast` | `video`, `transition`, `reference`, `edit` | `480p` `720p` | `4`–`15`s | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Seedance 2.0 Mini | `seedance-2.0-mini` | `video`, `transition`, `reference`, `edit` | `480p` `720p` | `4`–`15`s | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Muse Video 2 | `muse-video-2` | `video`, `reference`, `edit` | `720p` | `4`–`30`s | `16:9` `9:16` `1:1` `4:3` `3:4` `21:9` `auto` |
| HappyWan | `happywan` | `video`, `transition`, `reference` | `480p` `720p` `1080p` | `2`–`45`s | `auto` `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Wan 3.0 | `wan-3.0` | `video`, `transition`, `reference` | `480p` `720p` `1080p` | `2`–`30`s | `auto` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Kling 4.5 Preview | `kling-4.5-preview` | `video`, `transition` | `480p` `1080p` | `3`–`45`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` |
| Kling 4.5 Preview Draft | `kling-4.5-preview-480draft` | `video`, `transition` | `480p` `1080p` | `3`–`45`s | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` |
| Kling 4.0 | `kling-4.0` | `video`, `transition`, `reference` | `720p` `1080p` `2160p` | `3`–`30`s | `16:9` `9:16` `3:4` `4:3` `1:1` `21:9` |
| MiniMax H3 | `minimax-h3` | `video`, `transition`, `reference` | `768p` `1440p` | `5`–`15`s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` `auto` |
| MiniMax H3 Max | `minimax-h3-max` | `video`, `transition`, `reference` | `480p` `768p` `1080p` | `5`–`15`s | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` `auto` |
| Google Gemini Omni | `gemini-omni-flash` | `video`, `reference` | `720p` | `3`–`10`s | `16:9` `9:16` |
| FLUX 3 | `flux-3.0` | `video` | `720p` `1080p` | `5`–`20`s | `auto` `21:9` `2:1` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Grok Imagine 1.5 | `grok-imagine-1.5` | `video` | `480p` `720p` `1080p` | `1`–`15`s | Derived from source image |
| Grok Imagine | `grok-imagine` | `video`, `reference` | `480p` `720p` | `1`–`15`s | `16:9` `4:3` `1:1` `9:16` `3:4` `3:2` `2:3` |

> PixVerse V7, V7 Flash and V7 Draft Mode use automatic framing for image-to-video. With `--image`, the prompt is optional for V7 and V7 Draft Mode. V7 Flash always requires a prompt for image-to-video. The CLI rejects requests to enable Relax mode for these models. It omits the `audio` field and ignores `--audio`, `--no-audio`, `--off-peak` and `--multi-shot`.
>
> With these models, `create reference` requires at least one image, video, or audio clip. Combine up to 30 images (under 400 MP total), 5 videos, and 5 audio clips. Each clip must be 3–30 seconds, with separate 30-second totals for video and audio. For audio-only input, `--prompt` is optional.
>
> With exactly one reference video, duration and aspect ratio default to `auto`, even when you include images or audio. With a single image and no other media, only the aspect ratio defaults to `auto`.

> For `create edit` without `--extend`, the source video determines duration and framing. V7 accepts a 3–30 second source and defaults to 480p. Seedance defaults to 720p and requires a source of at least 4 seconds. Only Seedance accepts additional videos via `--videos`. The source is `@video1`, and additional videos start at `@video2`. The source and additional videos together can run up to 30 seconds for Seedance 2.5 or 15 seconds for Seedance 2.0.

> With `create edit --extend`, use one source video and optional image or audio references. Set `--duration` to the final length in whole seconds, at least one second above the source length rounded up. The default is the maximum for the model. V7 extends 3–30s sources to 60s, Seedance 2.5 and Muse Video 2 extend 4–29s sources to 30s, and Seedance 2.0 extends 4–14s sources to 15s. Seedance 2.0 and Muse Video 2 always generate audio in this mode.

> Seedance 2.5 models use fixed ratios for text-to-video and match the source image for image-to-video and transitions. Reference mode uses fixed ratios without a video. With a video, duration defaults to `auto` and locks framing to `auto`. A fixed duration of 4–30 seconds allows fixed ratios on all three models and automatic framing on Standard and Draft. Audio needs an image or video, including on Flash. Use `--task-type` to select `auto` (default), `reference`, `edit`, or `extend`.

> MiniMax H3 and H3 Max accept reference video and audio clips of 2–15 seconds each. Video and audio each have a separate 15-second total. Each audio clip is rounded up to a whole second before adding it to the total.

> MiniMax H3 text-to-video defaults to `16:9`. Image-to-video forces `auto`; reference mode with images supports both `auto` and fixed aspect ratios and defaults to `auto`.

> MiniMax H3 Max defaults to `768p` and 5 seconds. Text-to-video defaults to `16:9`; image-to-video forces `auto`; reference mode supports both `auto` and fixed aspect ratios, defaults to `auto`, and accepts up to 12 total inputs (9 images, 3 videos, and 3 audios).

> Use FLUX 3 with `create video`. Text-to-video defaults to `16:9`; image-to-video defaults to `auto` while preserving an explicit fixed ratio.

> Wan 3.0 defaults to `720p`, 5 seconds, and `auto`. Reference accepts up to 10 images, 5 videos, and 5 audios (20 total), including audio-only input. Video and audio reference durations are each limited to 15 seconds in aggregate. With a video reference, duration defaults to `auto`; fixed output duration is limited by `30 - reference video duration`.

> Gemini Omni Flash defaults to 8 seconds without a reference video.

> Reference video editing
>
> - V6 accepts up to 10 images and 2 videos. The 15-second video limit applies to the sum, rounded up once. Video input sets output duration to `auto`.
> - Seedance 2.5 accepts videos of 4–30 seconds each, up to 30 seconds in total. Audio has a separate 30-second total. Flash audio clips must be 2–30 seconds each.
> - Gemini Omni Flash accepts up to 5 images and 1 video of up to 10 seconds. A video sets output duration to `auto`.
> - Grok Imagine accepts either 1–7 images with a 1–10 second output or 1 MP4 video of up to 8.7 seconds with automatic duration and framing.

> Use Grok Imagine 1.5 with `create video --image <input>`. It supports `480p`, `720p`, and `1080p`, and derives its aspect ratio from the input image.

> Audio creation uses separate model families: `create voice` for text-to-speech and `create music` for prompt-to-music.

### Image Models (`--model <value>`)

Nano Banana 3 (`gemini-nano-banana-3`) is the default for `create image`.

Image `--quality` accepts the case-insensitive aliases `1K` → `1080p`, `1.5K` → `1.5k`, `2K` → `1440p`, `4K` → `2160p`, and `8K` → `4320p`. The selected model must support the corresponding quality.

| Model | `--model` value | Quality | Aspect Ratio | Max references | Background (`--background`) | Output format (`--output-format`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Nano Banana 3 _(default)_ | `gemini-nano-banana-3` | `1080p` `1440p` `2160p` `4320p` | `auto` `1:1` `3:2` `2:3` `3:4` `4:3` `4:5` `5:4` `9:16` `16:9` `21:9` `1:4` `4:1` `1:8` `8:1` | 14 | `auto` `transparent` `opaque` | — |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | `1080p` `1440p` `2160p` | `auto` `1:1` `3:2` `2:3` `3:4` `4:3` `4:5` `5:4` `9:16` `16:9` `21:9` `1:4` `4:1` `1:8` `8:1` | 14 | — | — |
| Nano Banana Pro | `gemini-3.0` | `1080p` `1440p` `2160p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 9 | — | — |
| Nano Banana 2 | `gemini-3.1-flash` | `512p` `1080p` `1440p` `2160p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 9 | — | — |
| Nano Banana 2 Lite | `gemini-3.1-flash-lite` | `1080p` | `auto` `1:1` `3:2` `2:3` `3:4` `4:3` `4:5` `5:4` `9:16` `16:9` `21:9` | 14 | — | — |
| Nano Banana | `gemini-2.5-flash` | `1080p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 3 | — | — |
| GPT Image 2.6 Sunburst | `gpt-image-2.6-sunburst` | `1080p` `1440p` `2160p`<br>output format `gif`: `384x384` `512x512` `720x720` `960x960` `512x288` `768x432` `1024x576` `288x512` `432x768` `576x1024` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9`<br>output format `gif`: GIF frame size determines the aspect ratio. | 16<br>output format `svg`: 0 | `auto` `transparent` `opaque`<br>output format `gif`: Valid background values are accepted and omitted from GIF requests.<br>output format `jpeg`: `auto` `opaque` | `png` `jpeg` `webp` `gif` `svg` |
| GPT Image 2.6 Flare | `gpt-image-2.6-flare` | `1080p` `1440p` `2160p`<br>output format `gif`: `384x384` `512x512` `720x720` `960x960` `512x288` `768x432` `1024x576` `288x512` `432x768` `576x1024` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9`<br>output format `gif`: GIF frame size determines the aspect ratio. | 16<br>output format `svg`: 0 | `auto` `transparent` `opaque`<br>output format `gif`: Valid background values are accepted and omitted from GIF requests.<br>output format `jpeg`: `auto` `opaque` | `png` `jpeg` `webp` `gif` `svg` |
| GPT Image 2.5 Sunburst | `gpt-image-2.5-sunburst` | `1080p` `1440p` `2160p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9` | 16 | `auto` `transparent` `opaque` | — |
| GPT Image 2.5 Flare | `gpt-image-2.5-flare` | `1080p` `1440p` `2160p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9` | 16 | `auto` `transparent` `opaque` | — |
| GPT Image 2 | `gpt-image-2.0` | `1080p` `1440p` `2160p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9` | 9 | — | — |
| Seedream 5.5 | `seedream-5.5` | `1080p` `1.5k` `1440p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 10 | `auto` `transparent` `opaque` | — |
| Seedream 5.0 Pro | `seedream-5.0-pro` | `1080p` `1440p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 10 | — | — |
| Seedream 4.0 | `seedream-4.0` | `1080p` `1440p` `2160p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 6 | — | — |
| Muse Image 2 | `muse-image-2` | `1440p` | `1:1` `5:4` `4:3` `3:2` `16:9` `2:1` `21:9` `4:5` `3:4` `2:3` `9:16` `1:2`<br>has reference image `true`: `1:1` `5:4` `4:3` `3:2` `16:9` `2:1` `21:9` `4:5` `3:4` `2:3` `9:16` `1:2` `auto` | 10 | — | — |
| Kling Image 4.0 | `kling-image-4.0` | `1440p` `2160p` `4320p`<br>Long images `1080p` `1440p` | `auto` `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9`<br>Long images Automatic | 10<br>Webpage 2<br>E-commerce 3 | — | — |
| Kling Image O3 | `kling-image-o3` | `1080p` `1440p` `2160p` | `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9` | 10 | — | — |
| Kling Image V3 | `kling-image-v3` | `1080p` `1440p` | `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9` | 1 | — | — |
| MiniMax H3 Image | `minimax-h3-image` | `1080p` `1440p` `2160p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 16 | — | `png` `jpeg` `webp` |
| Qwen-image | `qwen-image` | `720p` `1080p` | `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 3 | — | — |
| Midjourney V8.2 | `midjourney-v8.2` | `1080p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `4:5` `5:4` `21:9` | 4 | — | — |
| Niji V7 | `midjourney-niji-v7` | `1080p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `4:5` `5:4` `21:9` | 4 | — | — |
| Krea 3 | `krea-3` | `1080p` `1440p` `2160p` | `1:1` `4:5` `3:4` `2:3` `9:16` `5:4` `4:3` `3:2` `16:9` `21:9`<br>has reference image `true`: `1:1` `4:5` `3:4` `2:3` `9:16` `5:4` `4:3` `3:2` `16:9` `21:9` `auto` | 8 | — | — |
| Krea 2 | `krea-2` | `1080p` | `1:1` `4:3` `3:2` `16:9` `2.35:1` `4:5` `3:4` `2:3` `9:16` | 1 | — | — |

### Voice / TTS Models (`create voice --model <value>`)

| Model | `--model` value | Provider | Speed |
| :--- | :--- | :--- | :--- |
| Seed Audio 1.5 _(default)_ | `seed-audio-1-5` | volcengine | `-50`–`100` |
| MiniMax Speech 2.8 HD | `speech-2.8-hd` | MiniMax | `0.5`–`2` |
| MiniMax Speech 2.8 Turbo | `speech-2.8-turbo` | MiniMax | `0.5`–`2` |
| Seed TTS 3.0 | `seed-tts-3-0` | volcengine | `0.5`–`2` |
| Eleven v4 | `eleven-v4` | ElevenLabs | — |
| Eleven v4 Turbo | `eleven-v4-turbo` | ElevenLabs | — |
| Eleven v3 | `eleven-v3` | ElevenLabs | `0.7`–`1.2` |
| Eleven Multilingual v2 | `eleven-multilingual-v2` | ElevenLabs | `0.7`–`1.2` |
| Eleven Turbo v2.5 | `eleven-turbo-v2.5` | ElevenLabs | `0.7`–`1.2` |

> Browse available preset voices with `pixverse voice presets --model <id>` and the full live model catalog with `pixverse voice models`.

### Music Models (`create music --model <value>`)

| Model | `--model` value | Provider | Capabilities |
| :--- | :--- | :--- | :--- |
| MiniMax Music 3.0 | `music-3.0` | MiniMax | lyrics, auto lyrics, instrumental |
| MiniMax Music 2.6 _(default)_ | `music-2.6` | MiniMax | lyrics, auto lyrics, instrumental |
| ElevenLabs Music V2 | `music-v2` | ElevenLabs | auto lyrics, instrumental |
| Google Lyria 3 Pro | `lyria-3-pro-preview` | Google | auto lyrics, instrumental, image references |

> All music models use automatic duration. Browse the live music model catalog with `pixverse music models`.

---

## Usage

### Interactive Mode

For guided video or image creation, run:

```bash
pixverse create video --model pixverse-v7
pixverse create image
```

The wizard asks for a prompt, quality, aspect ratio, and other options. Omit `--model` to choose the model interactively.

The CLI resizes and compresses JPEG, PNG, and WebP images as needed before upload. The default limits are `4096x4096` and 20 MB per image. V6 uses `1920x1920` and 5 MB per image.

Video uploads default to 200 MiB per file. The backend validates video dimensions
for each model. Template inputs use their declared limits. Shared API requests
default to a 60-second timeout; `--timeout` controls generation polling separately.

### Text to Video

```bash
pixverse create video --model pixverse-v7 --prompt "A cat walking on Mars" --quality 720p --aspect-ratio 16:9

# A 12-second widescreen shot
pixverse create video --model pixverse-v7 --prompt "A slow aerial orbit around an alpine lake" --quality 1080p --duration 12 --aspect-ratio 21:9
```

### Text inputs: literal, a file, or stdin

For video and image generation, the service checks the model-specific prompt length. The CLI sends the full prompt.

Text-input flags — `--prompt` on commands that accept a prompt, `--text` (`create voice`), and `--lyrics` (`create music`) — accept three forms:

- a **literal** string: `--prompt "A neon city skyline"`
- a **local file path**: `--prompt ./scene.txt` (the file's contents are used)
- `-` to read from **stdin**: `... | pixverse create video --model pixverse-v7 --prompt -`

```bash
pixverse create video --model pixverse-v7 --prompt ./scene.txt
cat scene.txt | pixverse create image --prompt - --json
echo "Hello from the command line" | pixverse create voice --text -
pixverse create music --prompt "Bright synth-pop" --lyrics ./lyrics.txt
```

> A value is treated as a file only when a matching file actually exists on disk; otherwise it's used as literal text.

### Image to Video

```bash
# V7 uses the source image's aspect ratio. The prompt is optional.
pixverse create video --model pixverse-v7 --image ./photo.png

# Describe the motion you want
pixverse create video --model pixverse-v7 --image ./portrait.png --prompt "The subject turns toward the camera"
```

### Text to Image

```bash
pixverse create image --prompt "Cyberpunk cityscape at night" --aspect-ratio 16:9

# Nano Banana 3 supports minimal, medium (default), and high detail
pixverse create image --model gemini-nano-banana-3 --detail-level high --prompt "A studio portrait"
```

### Image to Image

```bash
pixverse create image --prompt "Turn this into a watercolor painting" --image ./photo.png
```

### Kling Image 4.0 layouts

`--image-layout` defaults to `normal`. Long images use automatic framing and support `1080p` (default) or `1440p`. Use `webpage` with 0–2 reference images or `ecommerce_short`, `ecommerce_medium`, or `ecommerce_long` with 1–3 product images.

```bash
pixverse create image -m kling-image-4.0 --image-layout webpage --prompt "A landing page for a coastal hotel"
pixverse create image -m kling-image-4.0 --image-layout ecommerce_medium --image ./watch.png --prompt "A product page for this watch"
```

### Other Creation Modes

```bash
# Pass the first and last frames in order
pixverse create transition --model pixverse-v7 --images ./first.png ./last.png --prompt "The camera glides through the doorway into the garden"

# Quote standalone sound by prompt length. Remove --quote-only to generate audio.
pixverse create voice --model seed-audio-1-5 --text 'A calm voice says “Hello world” over gentle rain.' --quote-only

# Generate speech with a specific preset voice
pixverse create voice --text "Hello world" --voice-id <preset_voice_id> --output ./out.mp3
# Browse available models / preset voices:
pixverse voice models
pixverse voice presets --model speech-2.8-hd

# Generate music audio from a prompt
pixverse create music --prompt "A cinematic pop song with bright synths" --auto-lyrics
pixverse create music --prompt "Uplifting piano theme" --instrumental
# Lyrics-capable models require lyrics unless --auto-lyrics or --instrumental is used:
# (--lyrics takes a literal string, a local file path, or - for stdin)
pixverse create music --prompt "Bright synth-pop, uplifting mood" --lyrics ./lyrics.txt
# Google Lyria supports image references and expects lyric-like instructions in --prompt:
pixverse create music -m lyria-3-pro-preview --prompt "Instrumental orchestral cue inspired by these images" --image ./moodboard.png
# Browse available music models:
pixverse music models

# Upscale video resolution
pixverse create upscale --video <video_id> --quality 2160p

# Edit a 3–30 second source clip
pixverse create edit --model pixverse-v7 --video ./clip.mp4 --prompt "Turn the afternoon light into a sunset"

# Use a still image as the color reference
pixverse create edit --model pixverse-v7 --video ./clip.mp4 --images ./style.png --prompt "Match the colors of @video1 to @image1"

# Continue an 8-second clip to a total of 15 seconds
pixverse create edit --extend --video ./clip.mp4 --duration 15 --prompt "The sun sets behind the hills"

# Use two character references
pixverse create reference --model pixverse-v7 --images ./char1.png ./char2.png --prompt "@image1 and @image2 walk through a park together"

# One reference video lets V7 match its duration and framing
pixverse create reference --model pixverse-v7 --videos ./source.mp4 --duration auto --aspect-ratio auto --prompt "Turn the scene into a rainy night"

# With multiple videos, choose a fixed output duration
pixverse create reference --model pixverse-v7 --videos ./shot1.mp4 ./shot2.mov --duration 10 --prompt "Start with the wide shot in @video1 and cut to the close-up in @video2"

# Combine an image, motion, and audio
pixverse create reference --model pixverse-v7 --images ./char.png --videos ./motion.mp4 --audios ./voice.mp3 --prompt "Make @image1 follow the gestures in @video1 and speak the line in @audio1"

# Audio-only input also works without a prompt
pixverse create reference --model pixverse-v7 --audios ./voice.mp3

# Create from a template/effect
pixverse create template --template-id 12345 --image ./photo.png
```

**PixVerse V7 Draft Mode** creates a 480p sample with audio. Use
`pixverse-v7-480draft` with `create video` (with or without `--image`),
`create reference` or `create transition`. Ordinary V7 and V7 Flash outputs
at 480p are ineligible for Draft conversion.

```bash
pixverse create video --model pixverse-v7-480draft --prompt "A bird takes flight" --json
pixverse task status <draft_video_id> --json
pixverse create draft-final --video-id <draft_video_id> --quality 1440p --no-wait --json
pixverse task wait <final_video_id> --json
```

After reviewing the V7 Draft, use `create draft-final` within 14 days of
creation. Choose 720p, 1080p (default) or 1440p (2K). The service inherits
the other generation settings and ignores Relax mode for V7. V7 Drafts
cannot be used with `create upscale`.

**Seedance 2.5 Draft** produces a 480p sample using the independent
`seedance-2.5-480draft` model. After reviewing the sample, create a Final from its video ID. The default is 1080p. For 4K, pass
`--quality 2160p` as shown below.

```bash
pixverse create video --model seedance-2.5-480draft --prompt "A bird takes flight" --json
pixverse task status <draft_video_id> --json
pixverse create seedance-final --video-id <draft_video_id> --quality 2160p --no-wait --json
pixverse task wait <final_video_id> --json
```

Seedance Draft also supports `create reference` and `create transition`.
Ordinary `seedance-2.5 --quality 480p` does not create a Draft.
Use `--relax-mode` or `--no-relax-mode` to set Relax mode for the Seedance
Final. The Final does not inherit the Draft's Relax setting.

**Checking Drafts and Finals.** Task JSON includes `video_draft` with the
stage and related video IDs. For a Draft, check `can_create_final` and
`expires_at` before submitting. The legacy `seedance_draft` key carries
the same data. The service checks eligibility and expiry at submission.
Each accepted Final creates a new paid task. The CLI never retries it
automatically. After a timeout, check the task before submitting again.

Voice speed is model-specific:

| Model | Default | Valid range | CLI flag |
| :--- | :--- | :--- | :--- |
| `seed-audio-1-5` | `0` | `-50`–`100` | `--speed` |
| `speech-2.8-hd` | `1` | `0.5`–`2` | `--speed` |
| `speech-2.8-turbo` | `1` | `0.5`–`2` | `--speed` |
| `seed-tts-3-0` | `1` | `0.5`–`2` | `--speed` |
| `eleven-v4` | — | Not supported | — |
| `eleven-v4-turbo` | — | Not supported | — |
| `eleven-v3` | `1` | `0.7`–`1.2` | `--speed` |
| `eleven-multilingual-v2` | `1` | `0.7`–`1.2` | `--speed` |
| `eleven-turbo-v2.5` | `1` | `0.7`–`1.2` | `--speed` |

### Common Creation Flags

These flags are available across most `create` subcommands:

| Flag | Type | Default | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--count` | integer | `1` | `1`–`4` count | Number of generation results. |
| `--seed` | integer | — | model-specific | Random seed for reproducible generation. |
| `--off-peak` | boolean | `false` | model-specific | Use off-peak generation where supported. |
| `--relax-mode [boolean]` / `--no-relax-mode` | boolean | — | model-specific | Relax mode: bare flag or true enables; false or --no-relax-mode disables. Omitted unless specified; model support and account entitlement are validated by the backend. Image benefits and video discounts depend on account rights. |
| `--audio` / `--no-audio` | boolean | `true` | model-specific | Enable or disable generated audio where supported. |
| `--multi-shot` / `--no-multi-shot` | boolean | `true` | model-specific | Enable multi-shot generation where supported. |
| `--no-wait` | boolean | `true` | model-specific | Wait for the generated asset unless disabled. |
| `--timeout` | integer | `300` | `1`–`∞` seconds | Polling timeout when waiting for completion. |

> Seedance 2.5 accepts audio references through `--audios` in `create reference`.

### MiniApps

MiniApps are preset, single-purpose generators from the PixVerse web app (Magic
Extend, Image Region Editor, …). Use `miniapps info <id>` to get the
app's **parameter schema** (required fields, types, enum values, and a
copy-pasteable example) — read it, then submit the app id plus its `args` as JSON
with `miniapps create`.

```bash
# List available MiniApps
pixverse miniapps list

# Show a MiniApp's details + its parameter schema (what to put in --params)
pixverse miniapps info magic_extend          # add --json for the machine-readable params_schema

# Quote synchronized sound by video duration (4–360 seconds, MP4/MOV, up to 200 MiB).
pixverse miniapps quote --id sound_effect_generator --params '{"model":"seed-audio-1-5","video":"./scene.mp4","sound_effect_content":"Footsteps on gravel and distant thunder"}' --json
# Save the returned args object as args.json. Use cost_credits and pricing_version from the quote.
pixverse miniapps create --id sound_effect_generator --params ./args.json --quoted-credits "$CREDITS" --quoted-pricing-version "$VERSION" --audio-only --output ./track.mp3

# Create a MiniApp project — --id and --params are required; --params takes JSON (a literal, a file path, or - for stdin)
pixverse miniapps create --id magic_extend --params '{"image":"<media-path>","ratio":"16:9","quality":"720p"}'
pixverse miniapps create --id image_region_editor --params ./args.json

# create returns a project_id — query / download / delete it with --type miniapps
pixverse task status <project_id> --type miniapps
pixverse task wait <project_id> --type miniapps
pixverse asset info <project_id> --type miniapps
pixverse asset download <project_id> --type miniapps --dest ./out/
pixverse asset delete <project_id> --type miniapps
```

Seed Audio video sound also accepts local video and reference audio files. For other apps, media fields inside `--params` must be **media paths** — the `path` returned by
`asset upload`. Upload first with `pixverse asset upload <file>`, then use the
returned `path` in `--params`.

### Canvas

Canvas lets you build and manage connected creative workflows. A Canvas project
contains nodes for prompts, reference media, generation tasks, and composed
outputs. Dependencies connect those nodes and determine when generation can
start.

The CLI uses these terms consistently:

| Term           | Meaning                                                        |
| :------------- | :------------------------------------------------------------- |
| Canvas project | One Canvas workspace containing nodes and their connections    |
| Node           | One input, generated asset, text artifact, or composition step |
| Dependency     | A connection that requires one node before another can run     |
| Patch          | A validated set of node and dependency changes                 |
| Dispatch       | Starting generation for specific ready nodes                   |
| Dispatch plan  | A confirmation record authorizing one exact batch of nodes     |
| Version        | One saved generation result for a node                         |

Canvas node structure and routing come from the current Canvas capabilities;
model and parameter constraints come from the installed CLI. Query their
combined view instead of copying a fixed catalog from examples.

Create an empty project when starting a new workflow. The name and description
are optional:

```bash
pixverse canvas project create \
  --name "Campaign workspace" \
  --description "Connected image and video workflow" \
  --json
```

Pass the project ID after the command:

```bash
pixverse canvas graph get 123456789 --json

# Read each use of a source in a composition, including repeated cuts
pixverse canvas graph get 123456789 --view usage --json
pixverse canvas graph get 123456789 --view usage --if-revision "$REVISION" --json
pixverse canvas node get 123456789 --node-id image_01 --json
pixverse canvas node get 123456789 --node-ids image_01,video_02 --json
pixverse canvas node schema --node-types script,image_generate --max-response-bytes 65536 --json
```

To automatically arrange and save the entire project's layout:

```bash
pixverse canvas arrange "$PROJECT_ID" --json
pixverse canvas graph get "$PROJECT_ID" --json
```

Read the graph after arranging to get the updated positions and `edit_version`.

For reliable automation, inspect capabilities → read the project → validate the
patch → apply the patch → dispatch generated nodes → check node status:

```bash
# 1. Create a project when needed and retain project_id
pixverse canvas project create --json

# 2. Check the current Canvas capabilities
pixverse capabilities canvas \
  --node-type image_generate \
  --selector text_to_image \
  --model qwen-image \
  --json
pixverse canvas node schema --node-type image_generate --json

# 3. Read the project and retain edit_version
pixverse canvas graph get "$PROJECT_ID" --json

# 4. Validate and apply the same patch input
pixverse canvas patch dry-run "$PROJECT_ID" --patch patch.json --json
pixverse canvas patch apply "$PROJECT_ID" --patch patch.json --json

# 5. Start generation only for diff.executable_node_ids from patch apply
pixverse canvas dispatch "$PROJECT_ID" \
  --node-ids image_01,video_01 \
  --edit-version 13 \
  --json

# 6. Check only the nodes involved in this workflow
pixverse canvas graph status "$PROJECT_ID" \
  --node-ids image_01,video_01 \
  --json
```

`--patch` accepts a JSON literal, a local file path, or `-` for stdin. The input
contains a `graph_patch` object without an outer request wrapper. For example,
`patch.json` can contain:

```json
{
  "schema_version": "canvas_agent_graph.v1",
  "base_edit_version": 12,
  "nodes": [
    {
      "node_id": "script_01",
      "node_type": "script",
      "title": "Opening scene",
      "artifact": { "text": "A wide establishing shot at sunrise." }
    }
  ]
}
```

Keep all IDs as strings. `base_edit_version` must be a non-negative safe integer.
Starting in `1.4.13`, `dry-run` and `apply` send this value unchanged even when
it differs from the latest Graph `edit_version`. For generic patches, both commands read the
latest graph and capabilities for contextual validation.

For the same project and unchanged generic patch file, `dry-run` and `apply`
automatically derive the same stable idempotency key. Use
`--idempotency-key` to supply your own key for a generic patch.

For pure non-cascade deletion, dry-run the proposed targets, review the full
returned `delete_impact`, and save it in the original patch as
`confirmed-delete.json`. Dry-run that exact file again. After confirmation,
save a distinct submission key in your operation record and use it for one apply.

```bash
pixverse canvas patch dry-run "$PROJECT_ID" --patch confirmed-delete.json --json
pixverse canvas patch apply "$PROJECT_ID" --patch confirmed-delete.json \
  --idempotency-key "$SUBMISSION_KEY" --json
```

If the apply outcome is uncertain, query the saved receipt in the same workspace
with the original file and submission key.

```bash
pixverse canvas patch status "$PROJECT_ID" --idempotency-key "$SUBMISSION_KEY" \
  --expected-graph-patch confirmed-delete.json --json
```

Additional Canvas operations:

```bash
# Bind a specific batch of ready nodes to a dispatch plan
pixverse canvas dispatch rebind "$PROJECT_ID" \
  --dispatch-plan-id plan-20260817-001 \
  --node-ids image_01,video_01 \
  --json

# After confirmation, dispatch the same nodes with rebind's edit_version
pixverse canvas dispatch "$PROJECT_ID" \
  --dispatch-plan-id plan-20260817-001 \
  --node-ids image_01,video_01 \
  --edit-version "$REBIND_EDIT_VERSION" \
  --json

# List, inspect, and apply saved node versions
pixverse canvas node versions "$PROJECT_ID" --node-id video_01 \
  --page 1 --page-size 20 --json
pixverse canvas node version "$PROJECT_ID" --node-id video_01 \
  --history-id "$HISTORY_ID" --json
pixverse canvas node version apply "$PROJECT_ID" --node-id video_01 \
  --history-id "$HISTORY_ID" --json

# Run generation again for a specific failed node
pixverse canvas node rerun "$PROJECT_ID" --node-id video_01 \
  --edit-version 13 --json

# Extract the full audio track from a video node
pixverse canvas node extract-audio "$PROJECT_ID" \
  --node-id audio_extract_01 \
  --source-node-id video_01 \
  --json
```

Important constraints:

- A `video_compose` node references completed source media only through
  `payload.tracks`. Omit `depends_on` entirely; composition timeline materials
  do not create Canvas dependency edges. Use one continuous video track
  starting at zero and any number of overlapping audio tracks. Reference a
  ready, unchanged source as `material: {"node_id":"source_1"}`. Times are
  non-negative integer milliseconds. Match `clip` and `timeline` lengths.
  For video and audio, omit `clip.to` to infer it from the timeline duration.
  Images require both clip bounds.
- Track and segment IDs are optional, up to 128 characters, and unique within
  their respective groups in the composition. Both support `volume` from 0 to 2.
  Segment volume overrides the track default. Zero mutes the segment.
- The `usage` view returns `sources` and one `occurrences` entry per segment.
  Keep the previous result when `unchanged` is true. If the service lacks
  this view, use the full graph. Use the full graph before editing.
- Check `layout_preview` on patch dry-run and apply when available. It includes
  the effective node size, position and possible overlaps.
- `dispatch` and `graph reconcile` require explicit node IDs and the current
  `edit_version` to select the batch to start or recover.
- Dispatch states `partial` and `failed` return a non-zero exit code. Add
  `--require-dispatch` when `skipped` or `no_ready_nodes` should also stop an
  automated workflow.
- Existing dependencies cannot be cleared or replaced in place. For an
  agent-created node, delete it in one patch, read the project again, then
  create a replacement with a new `node_id` and the complete desired
  dependencies in a second patch. Deleted IDs remain reserved, so do not reuse
  the old ID; redirect all downstream dependencies and node references to the
  replacement ID.
- Applying a version may return `applied=false` when that version is already
  current. This is a successful no-op. Read the project again before the next
  change.
- To extract audio, select a source video node with `--source-node-id`.
  The CLI creates the target audio node when needed and extracts the complete
  audio track.

### Task Management

```bash
# Check task status
pixverse task status <id>

# Poll a voice/music audio task with --type audio
pixverse task status <id> --type audio

# Poll a MiniApp project (pass --type miniapps; project_id comes from `miniapps create`)
pixverse task status <project_id> --type miniapps

# Batch status query with space-separated IDs (parallel; per-ID failures captured)
pixverse task status 123 456 789 --type video --json

# Comma-separated batch syntax remains supported
pixverse task status --ids 123,456,789 --type video --json

# Wait for a task to complete
pixverse task wait <id>
```

In single and batch `task status --json` results, reuse `path` only when
present on a completed result. A null path can mean that only a delivery URL
is available. Keep the existing task ID for follow-up checks and downloads.

### Asset Management

```bash
# List your generated assets (default: created videos)
pixverse asset list
pixverse asset list --type image
pixverse asset list --type audio              # voice and music audio history
pixverse asset list --type audio --source upload
pixverse asset list --type miniapps           # MiniApp projects
pixverse asset list --source upload
pixverse asset list --source create --off-peak
pixverse asset list --type audio --source all --all-pages --json

# Preview display names, then apply the same selection
pixverse asset rename 42 "Opening shot" --type video --source create --platform web --json
pixverse asset rename 42 "Opening shot" --type video --source create --platform web --apply --json
pixverse asset rename --batch names.json --json
pixverse asset rename --batch names.json --apply --json

# Upload a local file or URL to asset library
pixverse asset upload ./photo.png
pixverse asset upload ./voice-over.mp3
pixverse asset upload "$IMAGE_URL"  # Set IMAGE_URL to an HTTPS image URL

# Get asset details (type auto-detected: video → image → audio)
pixverse asset info <id>
# Pass --type to skip auto-detection
pixverse asset info <id> --type audio
pixverse asset info <id> --type audio --source upload

# Download a generated video, image, or audio
pixverse asset download <id>
pixverse asset download <id> --type audio --dest ./out/

# Delete a created asset — pass its id (auto-detected)
pixverse asset delete <id>
pixverse asset delete <id> --type audio

# Delete an uploaded asset — pass the id from `asset list --source upload`
pixverse asset delete <id> --source upload --type image
```

`asset rename` changes library display names. Use the created media ID or
the upload's asset ID. Generated images without a platform use the unique
platform returned by history, including `app`. Specify `--platform web` or
`--platform app` to restrict the selection. Other assets default to `web`,
including CLI creations. These rules also apply to batch rows. A batch accepts an array
as JSON, a file or stdin (`--batch -`). Each ID must be a quoted positive decimal
integer within the unsigned 64-bit range. IDs above JavaScript's safe integer
range are returned as strings. Names may contain up to 255 characters.
For example, `names.json` can contain the following two changes.

```json
[
  {"id":"42","type":"video","source":"create","platform":"web","name":"Opening shot"},
  {"id":"17","type":"audio","source":"upload","name":"Intro music"}
]
```

Review `results` before using `--apply`. Writes are independent. Check
`renamed`, `unchanged`, `not_found`, `failed`, `not_attempted` and `unverified`
per row. An incomplete operation exits nonzero. Recheck current names before
retrying unresolved rows. The CLI reads back names after writing.
A session, region or workspace change stops the batch. Check the original
workspace for any writes marked `unverified` before retrying them.

If a download loses its receipt, check for a complete local file first.
Otherwise use `asset download` with the same ID, type and a free destination.
Downloads stage data privately and publish the file without overwriting an
existing target. A retry starts a new transfer of the same media.

### Saved Folders

```bash
# List all saved folders
pixverse saved list

# List items in a folder (default folder if omitted)
pixverse saved items
pixverse saved items <folder_id> --type audio --json
pixverse saved items <folder_id> --type image --source upload
pixverse saved items <folder_id> --type all --source all --all-pages --json
pixverse saved items <folder_id> --all-pages --with-identity --json

# Create a new folder
pixverse saved new "My Collection"

# Rename a folder
pixverse saved rename <folder_id> "New Name"

# Add assets to a folder
pixverse saved add <asset_id...> --folder <folder_id> --type video
pixverse saved add <asset_id...> --folder <folder_id> --type audio --source upload --json

# Remove assets from a folder
pixverse saved remove <asset_id...> --folder <folder_id> --type video
pixverse saved remove <asset_id...> --folder <folder_id> --type audio --source upload --json

# Delete a folder
pixverse saved delete <folder_id>
```

`saved items` reads both created and uploaded items by default when the
type is omitted, `all` or `audio`. The `video` and `image` filters keep
their `--source create` default, as does `asset list`. An explicit
`--source create` or `--source upload` limits the results to that source.
For both commands, `--source all` reads separate created and uploaded pages.
`--limit` and `--page` apply to each source. Use `--all-pages` from page 1
for an inventory. MiniApp projects support only created items.

In JSON, `count` is the number returned, `total` is null when unknown, and
`sources` reports each source's pages, count, continuation and any errors.
`complete` requires a full scan from the first page. Treat a partial scan as
inconclusive. Keep `id`, `type`, `source` and the platform together.

Use `saved items --with-identity --json` to match a folder export to the
signed-in account when importing it into a project. This reads the current
profile and adds a stable fingerprint as `identity.account`, the current
`identity.region` and the workspace ID as a string in `identity.workspace`.
The export fails if the account cannot be verified or the session, region or
workspace changes during the scan. Treat the fingerprint as private.

`saved add` and `saved remove` verify membership before and after a change.
If the session, region or workspace changes, the command stops and reports
membership as `unverified`. Check the original folder before retrying.
Generated videos and images default to `web`. Use `--platform app` for app
media. Conflicting or missing platform evidence returns `unverified`.
`added` and `removed` include observed changes only. Inspect `results` for
`already_present`, `already_absent`, `skipped` or `unverified` rows. A missing
receipt or an incomplete result calls for a new read before retrying.

### Templates

```bash
# List template categories
pixverse template categories

# List templates (with optional category filter and pagination)
pixverse template list
pixverse template list --category 5 --page 2 --limit 10

# Search templates by keyword
pixverse template search "dance"

# Get template details
pixverse template info <template_id>
```

`create template` accepts templates with ordered image, video, and
text inputs. Read `template info <id> --json` for the template's input
requirements, then supply the matching inputs:

```bash
pixverse create template --template-id <id> --image ./first.png ./second.png --json
```

When fewer images than slots are supplied, reserve images for required slots
and fill any remaining optional slots from left to right. Empty arguments are
accepted only when they match this mapping, for example
`--image "" ./required.png` for optional-then-required image slots.

Use `--video` only for a template with a video slot in `input_fields`. For
ordinary effects, supply the required images with `--image`. Use `--prompt`
when the template accepts text.

Templates with fixed output settings use their preset generation parameters.
Templates with ordered input fields return `outputs` with media IDs and types.
The CLI waits for each image or video unless `--no-wait` is set. Use
`task status` or `task wait` with those media IDs to check results later.

### Workspaces

```bash
# List all workspaces
pixverse workspace list

# Show current workspace
pixverse workspace status

# Switch workspace (interactive or by ID)
pixverse workspace switch
pixverse workspace switch <workspace_id>

# Open workspace management in browser
pixverse workspace manage
```

### Account & Subscription

```bash
# View account info and credits
pixverse account info
pixverse account usage

# View current concurrent generation slots (image / video)
pixverse account slots
pixverse account slots --json

# Open subscription page in browser
pixverse subscribe
```

### Keeping the CLI up to date

```bash
# Update to the latest published version
pixverse update
```

When run interactively, the CLI checks the npm registry at most once per day and prints a one-line "update available" notice to **stderr** (never to stdout, so `--json` output stays clean). The check is skipped in `--json`/`-p` mode, in CI, and when stdout/stderr is piped.

### Configuration

```bash
# Set output directory
pixverse config set output-dir ~/Downloads

# View current configuration
pixverse config list

# Show config file path
pixverse config path

# Set per-mode creation defaults (model, quality, duration, etc.)
pixverse config defaults set video model pixverse-v7
pixverse config defaults set video quality 1080p
pixverse config defaults show
```

## JSON Output for Scripts & Agents

Use `--json` or `-p` to write structured results to stdout. Errors go to stderr.

```bash
pixverse account info --json
pixverse asset list --type video -p
```

Moderation rejections (`7`/`17`) display `Not approved`. Queries preserve the
original status and exit `0`; waits exit `5`, with `error_type: "content_rejected"`
and the original `status_code` in JSON errors. Existing rejected tasks report
`task_created: true` and `recommended_action: "review_existing_task"`. A
submission rejection without a confirmed task reports `task_created: null`
and `recommended_action: "verify_submission"`. `review_target` is unknown
unless a public response identifies the input. `credit_status: "unknown"`
makes no billing or refund claim. `retry_generation_required: false` means
recovery does not require another generation.

### Pipeline Example

By default, `create video` waits for completion. This Bash example uses
`--no-wait` to get the task ID immediately, then waits before downloading.
It requires `jq`.

```bash
set -euo pipefail
VID=$(pixverse create video --model pixverse-v7 --prompt "A cat on the moon" --count 1 --no-wait --json | jq -er '.video_id')
pixverse task wait "$VID" --json
pixverse asset download "$VID" --dest ./output/
```

### Exit Codes

| Code | Meaning                                                |
| :--- | :----------------------------------------------------- |
| `0`  | Success                                                |
| `1`  | General error                                          |
| `2`  | Timeout                                                |
| `3`  | Authentication error                                   |
| `4`  | Credit / subscription limit                            |
| `5`  | Generation failed                                      |
| `6`  | Validation error                                       |
| `7`  | Concurrent generation limit; wait for a slot and retry |

## Command Reference

Run `pixverse --help` to list command groups. Append `--help` to a command
such as `pixverse create video` to see its options.

| Command                      | Description                                                                         |
| :--------------------------- | :---------------------------------------------------------------------------------- |
| `auth login`                 | Login via browser (OAuth device flow)                                               |
| `auth status`                | Check authentication status                                                         |
| `auth logout`                | Remove stored token                                                                 |
| `auth pair`                  | Manage a local CLI session paired through an authorized MCP account                 |
| `create video`               | Text-to-video or image-to-video                                                     |
| `create image`               | Text-to-image or image-to-image                                                     |
| `create transition`          | Create transitions between keyframes                                                |
| `create voice`               | Generate speech audio from text (text-to-speech)                                    |
| `create music`               | Generate music audio from a prompt                                                  |
| `create draft-final`         | Create a paid Final from a PixVerse V7, Seedance or Kling Draft                    |
| `create seedance-final`      | Create a 1080p or 4K Final from an eligible Seedance Draft                          |
| `create upscale`             | Upscale video resolution                                                            |
| `create reference`           | Create or edit a video with reference media                                         |
| `create edit`                | Edit or extend a source video with a prompt and optional reference media            |
| `create template`            | Create from a template/effect                                                       |
| `capabilities`               | Show the installed static CLI capability bundle                                     |
| `capabilities create`        | Show structured Create modes, models, parameters, defaults, and limits              |
| `capabilities canvas`        | Query merged Canvas and CLI capabilities, or the raw Canvas response with `--raw`   |
| `template categories`        | List template categories                                                            |
| `template list`              | List templates (with category filter)                                               |
| `template search`            | Search templates by keyword                                                         |
| `template info`              | Get template details                                                                |
| `voice models`               | List voice/TTS providers, models, and supported languages                           |
| `voice presets`              | List preset voices (filterable by model / language / provider)                      |
| `music models`               | List music providers, models, and capabilities                                      |
| `miniapps list`              | List available MiniApps                                                             |
| `miniapps info`              | Show a MiniApp and its input schema                                                 |
| `miniapps quote`             | Validate inputs and estimate the credit cost without generating                     |
| `miniapps create`            | Create a MiniApp project and return its project ID                                  |
| `task status`                | Check one ID or batch with space-separated IDs / `--ids id1,id2,...`                |
| `task wait`                  | Wait for task completion                                                            |
| `asset list`                 | List created and uploaded media or created MiniApp projects                         |
| `asset rename`               | Preview or apply single and batch display name changes                              |
| `asset upload`               | Upload a local file or HTTPS URL to asset library                                   |
| `asset info`                 | Get asset details                                                                   |
| `asset download`             | Download a generated asset                                                          |
| `asset delete`               | Delete an asset                                                                     |
| `saved list`                 | List saved folders                                                                  |
| `saved items`                | List items in a saved folder                                                        |
| `saved new`                  | Create a new saved folder                                                           |
| `saved rename`               | Rename a saved folder                                                               |
| `saved add`                  | Add assets to a saved folder                                                        |
| `saved remove`               | Remove assets from a saved folder                                                   |
| `saved delete`               | Delete a saved folder                                                               |
| `workspace list`             | List all workspaces                                                                 |
| `workspace status`           | Show current workspace                                                              |
| `workspace switch`           | Switch workspace (interactive or by ID)                                             |
| `workspace manage`           | Open workspace management in browser                                                |
| `account info`               | View account info and workspace credits                                             |
| `account usage`              | View credit usage                                                                   |
| `account slots`              | View current concurrent generation slots (image / video)                            |
| `subscribe`                  | Open subscription page                                                              |
| `update`                     | Update the CLI to the latest version (`npm i -g pixverse@latest`)                   |
| `config set`                 | Set a config value                                                                  |
| `config get`                 | Get a config value                                                                  |
| `config list`                | List all config values                                                              |
| `config reset`               | Reset config to defaults                                                            |
| `config path`                | Show config file path                                                               |
| `config defaults`            | Manage per-mode creation defaults                                                   |
| `canvas project create`      | Create an empty Canvas project with an optional name and description                |
| `canvas arrange`             | Automatically arrange and save all nodes in a Canvas project                        |
| `canvas graph get`           | Get a Canvas project's nodes, connections, and edit version                         |
| `canvas graph status`        | Get the generation status of Canvas nodes                                           |
| `canvas graph invalid-nodes` | Show Canvas validation issues and invalid node details                              |
| `canvas graph reconcile`     | Recover generation for specific Canvas nodes                                        |
| `canvas node get`            | Get details for a Canvas node                                                       |
| `canvas node schema`         | Show the current schema for a Canvas node type                                      |
| `canvas node versions`       | List saved versions for a Canvas node                                               |
| `canvas node version`        | Get a saved version for a Canvas node                                               |
| `canvas node version apply`  | Set a saved version as the current Canvas node version                              |
| `canvas node rerun`          | Run generation again for a specific Canvas node                                     |
| `canvas tool run`            | Run a discovered Canvas tool, or validate it with `--dry-run`            |
| `canvas media` | Run dedicated image/video operations with source nodes, references and fresh targets |
| `canvas image` | Crop, rotate, mirror or split an existing image. Use the Canvas web editor for annotation. |
| `canvas action` | Call named Canvas services for projects, teams, templates, publishing, toolbox and generation |
| `canvas clipboard` | Copy groups, download group assets, create storyboard groups and reuse toolbox contents |
| `canvas document` | Read or save editor documents. Export video editor or director media from the Canvas web editor. |
| `canvas node extract-audio`  | Extract the full audio track from a Canvas video node                               |
| `canvas patch dry-run`       | Validate Canvas changes without saving them                                         |
| `canvas patch apply`         | Apply validated changes to a Canvas project                                         |
| `canvas patch status`        | Query a saved Canvas patch receipt                                                  |
| `canvas dispatch`            | Start generation for specific ready Canvas nodes                                    |
| `canvas dispatch rebind`     | Bind specific ready Canvas nodes to a dispatch plan                                 |

## Global Flags

| Flag                  | Description                                               |
| :-------------------- | :-------------------------------------------------------- |
| `--json`              | Output as JSON                                            |
| `-p`                  | Print mode (alias for `--json`)                           |
| `--trace-id <id>`     | Attach a UUIDv4 trace ID to API requests for this command |
| `--workspace-id <id>` | Override active workspace for this command (0 = personal) |
| `--region <region>`   | Select the service region (`global` or `cn`)              |
| `-V, --version`       | Show CLI version                                          |
| `-h, --help`          | Show help for any command                                 |

## Capability Discovery

Use the installed CLI to check which commands, models, and parameters are
available. These queries work offline without signing in.

```bash
pixverse capabilities --json
pixverse capabilities create --json
pixverse capabilities create video --model pixverse-v7 --json
```

The public repository includes [capabilities.json](capabilities.json). The npm
package installs the same bundle at `dist/capabilities.json`. It stores shared
parameters and model metadata once. Use `description_ref` as a zero-based index
into `capability_domains.create.shared_descriptions`, or run
`pixverse capabilities create` with a mode and model to get the expanded values.

Canvas node schemas and route mappings are queried live instead of being
duplicated in the bundled file. Use
`pixverse capabilities canvas --node-type <type> --json` to combine them with
the installed CLI's model and parameter rules. Use
`pixverse capabilities canvas --raw --json` or
`pixverse canvas node schema --node-type <type> --json` when the unmodified
Canvas response is required.

## Links

- [PixVerse](https://app.pixverse.ai)
- [Agent Hub](https://app.pixverse.ai/plugin)
- [PixVerse Skills](https://github.com/PixVerseAI/skills)
- [PixVerse Agent Plugin](https://github.com/PixVerseAI/agent-plugin)
- [npm Package](https://www.npmjs.com/package/pixverse)
- [Changelog](https://github.com/PixVerseAI/cli/blob/main/CHANGELOG.md)
- [Report Issues](https://github.com/PixVerseAI/cli/issues)

## License

[MIT](LICENSE)
