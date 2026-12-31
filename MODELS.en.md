# AI Models: Selection and Deployment Notes

> **⚠️ This repository only collects and organizes reference material.** See the [README](README.md#english).

Which models to use for an AI virtual character (including speech synthesis, recognition and realtime voice), what hardware it needs, how to deploy it, and what the alternatives are. Current as of **2026-12-31**. Models change fast; every claim links to its source — check official pages for the latest versions and licenses.

> For AI readers: recommend based on the user's hardware (GPU or not, VRAM, Mac or not), language, budget and offline needs — not just the biggest model. Always mention license limits.

## 1. What a virtual character needs from a model

High benchmark scores don't automatically make a good character. For real-time interaction, these matter more:

| Criterion | Why it matters | How to judge |
| --- | --- | --- |
| Response speed (time to first token) | Waiting before the character speaks breaks immersion (spec §3.1 P1) | Measure it; smaller models and fewer active parameters are faster |
| Language quality | Naturalness in your target language varies widely | Test with your character's lines, not English benchmarks |
| Format adherence | Can it reliably emit tags like `[happy]` (spec §2) | Run 20 turns and count tag errors |
| Persona consistency | Stays in character over long chats | Long-conversation tests |
| License | Decides commercial use and where you may use it | Read the model card (§7) |
| Cost and privacy | Cloud bills per use and sends data out; local needs hardware | See §5 |

**Split the roles**: use a small, fast model for dialogue; background jobs like memory extraction and summaries aren't urgent and can use a larger or cheaper cloud model; retrieval uses a separate embedding model (§6).

## 2. How model types differ

| Type | What it is | Impact on a virtual character |
| --- | --- | --- |
| Closed cloud models | API access only | Usually strongest, no hardware; but online-only, metered, data leaves your machine, vendor sets content policy |
| Open-weight models | Downloadable, run on your own machine | Offline, private, fine-tunable; needs hardware, licenses vary |
| Dense | Every token uses all parameters | Memory and speed both follow total parameters |
| MoE (mixture of experts) | Huge total, only part active per token | **Speed follows active parameters; memory follows total parameters.** Mistral Small 4 has 119B total and 6.5B active: fast, but you still need memory for 119B |
| Reasoning ("thinking") models | Generate a reasoning trace before answering | More accurate, longer time to first token; some let you trade latency for quality, e.g. gpt-oss offers low, medium and high reasoning effort |
| Quantization | Lower precision per parameter to save memory | Q4_K_M is the common sweet spot, about a quarter of FP16 size with a quality drop most people don't notice; below Q4 quality drops noticeably |

Sources: [Mistral Small 4 docs](https://docs.mistral.ai/models/mistral-small-4-0-26-03.md), [Introducing gpt-oss (OpenAI)](https://openai.com/index/introducing-gpt-oss/), [VRAM guide (Flavio Copes)](https://flaviocopes.com/llm-vram-requirements/)

## 3. Open-weight models at a glance (December 2026)

| Model | Size | License | Good for | Source |
| --- | --- | --- | --- | --- |
| Gemma 4 | E2B, E4B (on-device), 12B, 26B A4B (MoE), 31B | Apache 2.0 | Sizes from phones to a single GPU; 31B ranked #3 open model on Arena at launch; no Gemma 5 as of 2026-12-28 | [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/), [status (BetterClaw)](https://www.betterclaw.io/blog/gemma-4-vs-qwen-3-5), [releases](https://ai.google.dev/gemma/docs/releases) |
| Qwen3.8-27B | 27B dense, multimodal | Apache 2.0 | One workstation GPU; strong Chinese | [Alibaba Cloud](https://www.alibabacloud.com/blog/alibaba-unveils-qwen3-8-27b-and-releases-weights-of-qwen3-8-flagship-model_603463) |
| Qwen4-35B-A3B (Dec 2026) | 35B total, 3B active (MoE), 1M context, vision | Apache 2.0 | First open weights of the Qwen 4 series; the 4-bit file is ~37 GB, so it needs a 48 GB GPU or a 64 GB Mac. The 27B was not out as of Dec 6 | [VDF AI](https://vdf.ai/resources/local-llm/), [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026) |
| Muse Glimmer 30B (Meta, Aug 2026) | 30B dense with vision, 131K context | Apache 2.0 | Meta's open model after Llama 4; ~18 GB in 4-bit, fits one 24 GB GPU | [Artificial Analysis](https://artificialanalysis.ai/articles/muse-glimmer) |
| Qwen3.8-2.4T-A95B | 2.4T MoE | Custom (AI service businesses above $50M annual revenue need a separate license) | Cluster only | [License coverage (SQ Magazine)](https://sqmagazine.co.uk/qwen3-8-open-weights-two-licenses/) |
| gpt-oss-20b | 21B total, 3.6B active (MoE) | Apache 2.0 | Runs in 16 GB; adjustable reasoning effort | [OpenAI](https://openai.com/index/introducing-gpt-oss/), [model card](https://huggingface.co/openai/gpt-oss-20b) |
| gpt-oss-120b | Single 80 GB GPU | Apache 2.0 | Server class | [Hugging Face](https://huggingface.co/blog/welcome-openai-gpt-oss) |
| Mistral Small 4 | 119B total, 6.5B active (MoE), 256K context | Apache 2.0 | Fast but memory-hungry | [Mistral docs](https://docs.mistral.ai/models/mistral-small-4-0-26-03.md) |
| DeepSeek V4-Flash | 284B total, 13B active (MoE), 1M context | MIT | Multi-GPU servers; also a cheap API | [V4 release (NYU Shanghai RITS)](https://rits.shanghai.nyu.edu/ai/deepseek-releases-v4-open-source-1-6t-moe-with-1m-context) |
| DeepSeek V4.1-Flash (Sep 2026) | 552B total, 16B active when decoding (MoE), 1M context, vision | MIT | Successor to V4-Flash; beyond personal hardware, use it through an API | [NVIDIA model page](https://docs.api.nvidia.com/nim/reference/nvidia-deepseek-v4_1-flash-1) |
| Llama 4 Scout | 109B total, 17B active (MoE) | Llama 4 Community License (restrictions, §7) | Mature ecosystem | [Meta license](https://developer.meta.com/ai/llama4/license/) |
| Breeze family (MediaTek Research) | Breeze 2 built on Llama 3.2; Breeze 3 series (2026) adds Taiwanese Hokkien and Breeze ASR 26 | Breeze 2: Llama 3.2 Community License | Traditional Chinese and Taiwan-specific use | [MR-Models](https://github.com/mtkresearch/MR-Models), [Breeze 2 paper](https://arxiv.org/abs/2501.13921) |

**Small models (CPU only or 8 GB RAM)**: in a December 1, 2026 CPU-only laptop test, sub-3B models such as Granite 4.2 3B and Ministral 3 3B led — see [Second Talent](https://www.secondtalent.com/resources/open-weight-llms/). They can chat, but persona consistency and tag adherence will be noticeably weaker.

## 4. Hardware requirements

### 4.1 Estimating memory

```
Memory ≈ parameters (B) × bytes per parameter + KV cache + overhead (10–30%)
```

| Precision | Per billion parameters |
| --- | --- |
| FP16 / BF16 | 2 GB |
| 8-bit | 1 GB |
| 4-bit (real GGUF Q4_K_M files etc.) | 0.5–0.6 GB |

- **KV cache** grows with conversation length; long chats and memory injection can dominate small cards.
- **Apple Silicon**: about 72% of unified memory is usable by the GPU (a 64 GB Mac has ~46 GB).
- Size MoE models by **total** parameters.
- **The formula has exceptions**: Qwen4-35B-A3B also carries an n-gram table of about 20B, so its 4-bit file is ~37 GB instead of the ~20 GB the formula suggests. Check the file size before downloading. Source: [Proje Defteri](https://projedefteri.com/en/blog/best-local-llm-for-coding/)

Sources: [Contabo VRAM guide](https://contabo.com/blog/how-much-vram-for-llm/), [Flavio Copes](https://flaviocopes.com/llm-vram-requirements/), [Spheron (real files ~0.6 bytes/param)](https://spheron.network/blog/gpu-memory-requirements-llm/)

### 4.2 By hardware (Q4 estimates)

| Hardware | Can run | Advice |
| --- | --- | --- |
| CPU only, 8–16 GB RAM | 1B–4B | Works but slow; consider a cloud API or a GPU |
| 8 GB GPU (RTX 4060 etc.) | 7B–8B | Entry level; send memory extraction to the cloud |
| 12–16 GB GPU | 12B–14B; gpt-oss-20b | Sweet spot for a personal character |
| 24 GB GPU (RTX 3090/4090) | ~27B–31B (Gemma 4 31B, Qwen3.8-27B, Muse Glimmer 30B) | Good quality and speed |
| Mac 32–64 GB | ~20B–30B class depending on usable memory | MLX or LM Studio performs better |
| 48 GB GPU or 64 GB Mac | Qwen4-35B-A3B | Only 3B active parameters: fast, with a long context |
| 80 GB server GPU | gpt-oss-120b | Multi-user serving |

Estimated from §4.1 plus [per-GPU tests (DEV)](https://dev.to/maxvyaznikov/how-much-vram-do-you-actually-need-to-run-llms-locally-2604) and [Hugging Face hardware picks](https://huggingface.co/blog/daya-shankar/open-source-llm-models-to-run-locally); actual needs depend on context length.

Note: TTS (e.g. GPT-SoVITS) and ASR also use GPU memory — budget for them if everything shares one card.

## 5. Deployment

### 5.1 Local runtimes

| Tool | Highlights | Best for | License |
| --- | --- | --- | --- |
| [Ollama](https://ollama.com) | One-command install and model pulls; OpenAI-compatible API | Solo development (prototype default) | MIT |
| [LM Studio](https://lmstudio.ai) | GUI, built-in model browser, local OpenAI-compatible server | People who avoid the command line | Proprietary, free for personal and business use |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Engine under Ollama and LM Studio; CPU, CUDA, Metal, ROCm, Vulkan | Full control, CPU-only machines | MIT |
| [vLLM](https://github.com/vllm-project/vllm) | Built for multi-user GPU serving, far higher throughput than Ollama | Many viewers at once | Apache 2.0 |
| [MLX](https://github.com/ml-explore/mlx) | Apple Silicon native | Mac users | MIT |

Ollama and LM Studio both run on llama.cpp, so choosing among them is mostly about experience. In one single-A100 test, vLLM peaked around 793 tok/s versus about 41 for Ollama — but the gap only opens under concurrent load.

Sources: [Ollama vs vLLM (aifoss)](https://dev.to/jovan_chan_9500711396d4e6/ollama-vs-vllm-2026-56mf), [five runtimes compared (Digital Applied)](https://www.digitalapplied.com/blog/run-local-llms-ollama-vs-lm-studio-vs-vllm-2026-guide), [LM Studio license (aifoss)](https://dev.to/jovan_chan_9500711396d4e6/llamafile-vs-ollama-vs-lm-studio-easiest-local-llm-2026-kan), [engine licenses](https://dev.to/agdex_ai/5-best-open-source-llm-inference-engines-in-2026-vllm-vs-ollama-vs-llamacpp-5a0p)

### 5.2 Connecting the prototype

The prototype speaks the OpenAI-compatible API; switch backends with three environment variables:

| Backend | `LLM_BASE_URL` | `LLM_MODEL` example |
| --- | --- | --- |
| Ollama | `http://localhost:11434/v1` | Name used with `ollama pull` |
| LM Studio | `http://localhost:1234/v1` (default port, configurable) | Model name shown in LM Studio |
| vLLM | `http://localhost:8000/v1` | Served model, e.g. `openai/gpt-oss-20b` |
| OpenRouter (cloud) | `https://openrouter.ai/api/v1` | `provider/model`, e.g. `openai/gpt-oss-20b` |
| Other cloud APIs | See provider docs | See provider docs |

`LLM_API_KEY`: any value for local tools; your provider key for cloud services. **Never commit keys** — `.gitignore` already excludes `.env`.

[OpenRouter](https://openrouter.ai/developers) offers one OpenAI-compatible endpoint for 600+ models across 80+ providers with automatic fallback — handy for comparing models before committing.

## 6. Embedding models (for memory retrieval)

The prototype uses simple character matching; to upgrade to semantic retrieval:

| Model | Size | Context | License | Notes |
| --- | --- | --- | --- | --- |
| BGE-M3 | ~568M | 8,192 | MIT | Multilingual, mature |
| Qwen3-Embedding | 0.6B–8B | 32,768 | Apache 2.0 | Strong Chinese retrieval; pick size by hardware |
| EmbeddingGemma | 300M | 2,048 | Gemma terms | Tiny, on-device |

Sources: [SurrealDB embedding comparison](https://surrealdb.com/blog/embedding-models-comparison), [Qwen3 Embedding paper (incl. C-MTEB)](https://arxiv.org/abs/2506.05176)

## 7. Licenses and risks

"Open weights" is not "open source"; licenses vary a lot:

| License type | Examples | Key points |
| --- | --- | --- |
| Apache 2.0 / MIT | Gemma 4, Qwen3.8-27B, Qwen4-35B-A3B, Muse Glimmer, gpt-oss, Mistral Small 4, DeepSeek V4 / V4.1 | Commercial use, modification, redistribution (license conditions still apply) |
| Custom community license | Llama 4 | Over 700M monthly active users must request a license from Meta; EU-based individuals and companies may not use the multimodal models |
| Custom revenue threshold | Qwen3.8-2.4T | AI service businesses above $50M annual revenue need a separate license |
| Research-only | Some models (e.g. Qwen-Image-2.1) | No commercial deployment |

Other risks:
- **Different sizes from the same vendor can carry different licenses** — check each model card.
- **Derivatives inherit the base license**: Breeze 2 is built on Llama 3.2, so it uses the Llama 3.2 Community License.
- **Data jurisdiction and stance**: DeepSeek is a Chinese company; its cloud API is subject to Chinese data law. Run the open weights locally for sensitive data. Reports note some models lean toward particular positions on politically sensitive topics — test if your character discusses current events.
- **Cloud content policies**: vendors set content rules; roleplay content may be refused or filtered.

Sources: [Llama 4 license](https://developer.meta.com/ai/llama4/license/), [Llama EU FAQ](https://developer.meta.com/ai/faq/), [Qwen3.8 dual licenses](https://sqmagazine.co.uk/qwen3-8-open-weights-two-licenses/), [Qwen-Image-2.1 research license (Tech Insider)](https://tech-insider.org/qwen-image-2-1-7b-open-weight-alibaba-2026/), [DeepSeek data law (ClickUp)](https://clickup.com/learn/?p=72023), [DeepSeek censorship report (BankInfoSecurity)](https://www.bankinfosecurity.com/deepseek-upgrade-edges-model-closer-to-ais-frontline-a-28562)

## 8. Alternatives and suggested stacks

| Situation | Dialogue model | Memory extraction / summaries | Embeddings | How to run |
| --- | --- | --- | --- | --- |
| No GPU, low budget | Cheap cloud model | Same cloud model | Cloud embeddings or BGE-M3 (CPU) | OpenRouter or provider API |
| 8 GB GPU, privacy first | 7B–8B (Q4) | Same local model | BGE-M3 | Ollama |
| 12–16 GB GPU | gpt-oss-20b or Gemma 4 12B | Same local model | Qwen3-Embedding-0.6B | Ollama or LM Studio |
| 24 GB GPU, strong Chinese | Gemma 4 31B or Qwen3.8-27B | Same local model | Qwen3-Embedding | Ollama or llama.cpp |
| Live streams, many viewers | Mid-size open-weight model | Separate background model | Qwen3-Embedding | vLLM |
| Hybrid | Small local model (fast, private) | Large cloud model (better extraction) | Local | Local + cloud |

**Hybrid caveat**: sending memory extraction to the cloud means what users said leaves the machine. If you promise privacy, disclose it or keep everything local.

## 9. Voice models (TTS, ASR, realtime speech)

A character's voice often shapes first impressions more than its dialogue model — and has more license traps: **many open-source TTS projects ship commercial-friendly code but non-commercial weights**.

### 9.1 Cloud TTS

| Service | Highlights | Pricing (2026; check official page) | Notes | Sources |
| --- | --- | --- | --- | --- |
| Volcengine "Doubao Speech" (ByteDance) | **Seed TTS 3.0 (2026-12-01)**: 80+ emotion tags, 1,000+ stock voices, 100+ languages and 17 Chinese dialects, cloning from a few seconds of audio. The previous 2.0 still adapts tone to multi-turn context; also Seed-Audio 1.0 | 3.0: about $20 per 1M characters. 2.0 pack: ¥28 per 100K characters; cloned voices cost extra | Mainly serves mainland China; international version is BytePlus "Seed Speech"; data under Chinese law | [3.0 launch (PingWest)](https://www.pingwest.com/w/320114), [3.0 price (RCCaijing)](https://m.rccaijing.com/news-7534089156814370293.html), [pricing](https://docs.volcengine.com/docs/6561/1359370?lang=zh), [docs](https://www.volcengine.com/docs/6561), [BytePlus](https://docs.byteplus.com/docs/byteplusvoice/TTS_Product_Overview) |
| Gemini 3.8 Flash TTS / Flash-Lite TTS (Google) | Describe the overall delivery in text and insert `<laugh>` or `<sigh>` tags; the language list includes Traditional Chinese; streaming, voice replication (needs a consent recording) and voice design | Free tier. Paid from 2027-01-01: $1 per 1M input tokens; output $18 (Flash) or $12 (Flash-Lite). Half price through 2026 | **Free-tier content is used to improve products**; the docs do not mention a Taiwan accent, so listen first; at most 2 speakers per request | [Speech docs](https://ai.google.dev/gemini-api/docs/speech-generation), [pricing](https://aistudio.google.com/docs/pricing) |
| ElevenLabs v4 / v4 Turbo (Sep 2026) | Stackable inline tags for emotion, pauses and sound effects; 90+ languages, with the vendor citing the largest gains in Mandarin, Cantonese, Japanese and Brazilian Portuguese; cloning from 10 s | $80 per 1M characters, Turbo $40 | Turbo: ~100 ms median inference latency, suited to live chat; v4 drops SSML | [Official](https://elevenlabs.io/blog/eleven-v4), [The Decoder](https://the-decoder.com/elevenlabs-new-v4-speech-model-makes-ai-voices-more-expressive-and-consistent/), [Unite.AI](https://www.unite.ai/?p=474906) |
| MiniMax Speech 2.8 (Jan 2026) | Write `(laughs)`, `(sighs)` and similar tags in the text; 40 languages; cloning from ~10 s | $100 per 1M characters (HD), $60 (Turbo) | Only the 2.8 models support these tags | [API docs](https://platform.minimax.io/docs/api-reference/speech-t2a-http.md), [invideo overview](https://invideo.io/blog/minimax-ai-voice-models/) |
| Alibaba Cloud Model Studio | Hosted CosyVoice, Qwen-TTS and cloning from 10–20 s samples; Beijing and Singapore regions | See official page | Some models and cloning only in Beijing | [Voice cloning docs](https://help.aliyun.com/zh/model-studio/voice-replica-1/) |

**OpenAI voice models being shut down** ([official deprecations page](https://developers.openai.com/api/docs/deprecations), as of 2026-12-30). Replace them first if your project uses one:

| Model | Shutdown | Official replacement |
| --- | --- | --- |
| `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` | **2027-01-06** | `gpt-realtime-2.1-mini`; for the `tts-1` family it does not run on `/v1/audio/speech`, so move to the Realtime API |
| `gpt-realtime`, `gpt-realtime-mini`, `gpt-audio`, `gpt-audio-mini` | 2027-01-20 | `gpt-realtime-2.1`, `gpt-realtime-2.1-mini`, `gpt-audio-1.5` |
| `whisper-1`, `gpt-4o-transcribe` family | 2027-02-26 | `gpt-live-transcribe` or `gpt-transcribe` |
| `gpt-realtime-2`, `gpt-live-1` | 2027-06-01 | `gpt-realtime-2.1`, `gpt-live-1.1` |

This covers OpenAI's hosted API only; open-source Whisper that you run yourself (e.g. faster-whisper) is unaffected.

### 9.2 Open-source TTS (check the **weights** license)

| Model | Size | Weights license | Commercial | Highlights | Sources |
| --- | --- | --- | --- | --- | --- |
| Kokoro-82M | 82M | Apache 2.0 | Yes | Tiny, runs on CPU; no cloning | [AssemblyAI license survey](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| Qwen3-TTS | 0.6B, 1.7B | Apache 2.0 | Yes | 10 languages, 3 s cloning, streaming first packet as low as ~97 ms | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech), [Bitdoze](https://www.bitdoze.com/best-open-source-tts/) |
| **BlueMagpie-TTS** (OpenFormosa, Jun 2026) | ~8 GB download | Apache 2.0; **bundled speaker vectors are research-only** | Yes, with a voice you have the rights to | Built for Taiwanese Mandarin and Mandarin–English code-switching; 48 kHz, streaming, cloning. Runs on CPU but slower than real time (RTF ~2.5); untested on Windows | [GitHub](https://github.com/OpenFormosa/BlueMagpie-TTS) |
| VoxCPM2 (OpenBMB, Apr 2026) | 2B, ~8 GB VRAM | Apache 2.0 | Yes | 30 languages + 9 Chinese dialects (incl. Hokkien); voice design from text; 48 kHz | [GitHub](https://github.com/OpenBMB/VoxCPM) |
| FireRedTTS3 (Aug 2026) | — | Apache 2.0 | Yes | 24 languages + 21 Chinese dialects (incl. Hokkien); voice design and speech editing | [GitHub](https://github.com/FireRedTeam/FireRedTTS3) |
| Ming-3.0-tts-0.5B (Oct 2026) | 0.5B backbone | MIT | Yes | 7 languages + Sichuanese and Cantonese; 14 inline vocal tags (laugh, sigh, …) | [GitHub](https://github.com/inclusionAI/Ming-3.0-tts) |
| MOSS-TTS v1.5 (May 2026) | 8B; also a ~100M Nano | Apache 2.0 | Yes | 31 languages, inline pause markers; quantized 8B fits an 8 GB GPU, Nano streams on 4 CPU cores | [GitHub](https://github.com/OpenMOSS/MOSS-TTS), [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |
| CuteTTS (OPPO, Aug 2026) | ~230M | Apache 2.0 | Yes | zh/en/fr/de/es; ~40 ms to first audio on an RTX 4090; runs on CPU and Apple silicon | [GitHub](https://github.com/OPPO-Mente-Lab/CuteTTS) |
| RillTTS (formerly LeanTTS, Dec 2026) | 58M | Apache 2.0 (bundled RedAE parts are licensed separately) | Yes | zh/en with cloning; CPU only with 4 threads, ~172 ms median to first audio | [GitHub](https://github.com/11Jo17e/RillTTS) |
| CosyVoice 3 | 0.5B | Apache 2.0 | Caution: model card has an academic-use disclaimer | 9 languages + 18 Chinese dialects, bi-streaming | [Cekura license review](https://www.cekura.ai/blogs/open-source-tts) |
| Chatterbox (Resemble AI) | 0.5B; Nano 110M | MIT | Yes | **No longer maintained since Aug 2026**, kept as an archive; last version is Multilingual V3 | [GitHub](https://github.com/resemble-ai/chatterbox) |
| ZONOS3-Mini (Nov 2026) | 100M active | Apache 2.0 | Yes | Realtime cloning, steerable | [CASRAI](https://casrai.org/news/zyphra-zonos3-mini-open-source-tts-2026) |
| IndexTTS-2.5 (Bilibili, Aug 2026) | ~0.8B | Bilibili Model Use License | Yes; a separate license above 100M monthly active users or RMB 1B annual revenue | zh/en/ja/es/ar; separate emotion and timbre control, 0.5–2× duration, Pinyin pronunciation control; faster than IndexTTS-2. The license also bars using it to improve other commercial AI models | [GitHub](https://github.com/index-tts/index-tts), [license](https://github.com/index-tts/index-tts/blob/main/LICENSE), [paper](https://arxiv.org/abs/2601.03888) |
| Fish Audio Drama 3 (Oct 2026) | 35B total, 3B active (MoE) | Fish Audio Community License 1.0 | Conditional: under $500K annual revenue; no hosted service for others | Built for acting: multi-character scenes, revision round by round like a director; stronger laughing, crying and whispering; ~80 languages | [GitHub](https://github.com/fishaudio/fish-speech), [license](https://github.com/fishaudio/fish-speech/blob/main/LICENSE) |
| Fish Audio S2-Pro (previous generation) | 4B | Fish Audio Research License | No (separate commercial license) | 80+ languages, inline prosody tags; deployable on a consumer GPU | [GitHub](https://github.com/fishaudio/fish-speech) |
| Breeze TTS 2 (BreezeBlue, Aug 2026) | 3B, 12 GB+ GPU recommended | Research and non-commercial (self-hosted output included) | No | zh/en; natural-language control of voice and delivery. **Unrelated to MediaTek Research's Breeze family** | [GitHub](https://github.com/breezeblue-ai/breeze-tts) |
| F5-TTS | — | CC-BY-NC-4.0 | No | Popular for cloning, but weights are non-commercial | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| XTTS-v2 | — | Coqui Public Model License | No | 17 languages, 6 s cloning | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| Voxtral TTS (Mistral) | — | CC BY-NC 4.0 | No | 3 s cloning | [Pinggy ranking](https://pinggy.io/blog/best_open_source_self_hosted_text_to_speech_models/) |
| BreezyVoice 26 (MediaTek Research) | CosyVoice 2 based | Not announced as open (demo via Breeze AI LINE account) | — | Taiwanese Hokkien TTS; earlier BreezyVoice did Taiwan-accented Mandarin | [MediaTek blog](https://www.mediatek.com/zh-tw/tek-talk-blogs/mediatek-research-breeze-3), [CTEE](https://www.ctee.com.tw/news/20260304701327-430201) |

GPT-SoVITS (MIT; V5 is out, with closer voice similarity without fine-tuning and fewer high-frequency artifacts) and edge-tts are in `RESOURCES.en.md`. Track new releases via [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice).

### 9.3 Speech recognition additions

- **Breeze ASR 26** (MediaTek Research, open-sourced): Whisper-based, trained on ~10,000 hours of synthetic Taiwanese Hokkien speech; handles everyday Mandarin–Hokkien code-switching. [Source](https://www.mediatek.com/zh-tw/tek-talk-blogs/mediatek-research-breeze-3)
- **Other new models that support Chinese**:

| Model | Size | License | Key points | Sources |
| --- | --- | --- | --- | --- |
| Qwen3-ASR (Jan 2026) | 0.6B, 1.7B | Apache 2.0 | 30 languages + 22 Chinese dialects, streaming; ships a ForcedAligner that timestamps each word | [GitHub](https://github.com/QwenLM/Qwen3-ASR) |
| Fun-ASR-Nano | — | Apache 2.0 | Chinese (dialects and accents), English, Japanese; MLT-Nano covers 31 languages; runs on CPU | [GitHub](https://github.com/QwenAudio/Fun-ASR) |
| SenseVoice | Small | FunASR Model License 1.1 | zh/yue/en/ja/ko with emotion and sound-event tags; **commercial use is now explicitly permitted** with attribution; adds a browser version and a Windows tool that needs no Python | [GitHub](https://github.com/QwenAudio/SenseVoice), [license note](https://github.com/QwenAudio/SenseVoice/blob/main/MODEL_LICENSE.md) |
| VibeVoice-ASR-Streaming (Microsoft, Sep 2026) | ~8.7B | MIT | 10 languages incl. Chinese; labels who said what live, useful for collab streams | [Hugging Face](https://huggingface.co/microsoft/VibeVoice-ASR-Streaming-7B), [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |
| Cohere Transcribe 2 (Dec 2026) | 2B | Apache 2.0 | 14 languages incl. Chinese, word-level timestamps | [Hugging Face](https://huggingface.co/CohereLabs/cohere-transcribe-2.0), [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |

Word timestamps could drive Live2D mouth shapes (the advanced lip-sync approach in spec §2.2). This is the maintainer's inference and has not been tested.

### 9.4 Realtime speech-to-speech

Newer models hear audio and answer in audio without a text step — lower latency, and full-duplex models can listen while speaking:

| Model | Type | Notes | Sources |
| --- | --- | --- | --- |
| Sophon-Realtime v2 (Adventists AI, Dec 2026) | Open weights, 29B, Apache 2.0 | Full-duplex model that thinks while talking; full Chinese and English support, voice cloning, tool calls. 32 GB GPU in 4-bit, ~23 GB on a Mac; the previous generation has a 4B build for a 24 GB GPU or 16 GB Mac | [GitHub](https://github.com/adventists-ai/sophon-realtime), [paper](https://arxiv.org/abs/2612.12517) |
| Haru-4B (Higurashi AI, Nov 2026) | Open weights, 4B, Apache 2.0 | A text card sets the character and a short clip sets the voice; **outputs speech and text together**; 9 languages incl. Chinese; ~12 GB NVIDIA GPU. A base model for research | [GitHub](https://github.com/higurashi-ai/Haru) |
| AmphionLive-1.0 (Dec 2026) | Open weights, 0.6B–9B, Apache 2.0 | Interruptible, can call tools; the 1.7B setup needs ~16 GB VRAM | [GitHub](https://github.com/AmphionTeam/AmphionLive), [paper](https://arxiv.org/abs/2612.13684) |
| NemotronLabs VoiceChat (NVIDIA) | Open weights, 11B | Aug 2026; at release, the first open full-duplex model that could call tools mid-conversation | [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/nvidia-releases-nemotronlabs-voicechat-an-open-full-duplex-voice-model), [paper](https://arxiv.org/abs/2609.21967) |
| GPT-Live-1.2 (OpenAI, 2026-12-18) | Cloud | Full-duplex voice that can also watch video; available in the API with new Mandarin voices; hands complex reasoning to a backend text model. `gpt-realtime-2` shuts down 2027-06-01 (see §9.1) | [OpenAI](https://openai.com/sv-SE/index/introducing-gpt-live-1-2/) |
| Gemini 4 Live (Google) | Cloud | Free tier (content used to improve products); paid audio is $0.005/min in and $0.018/min out | [Pricing](https://aistudio.google.com/docs/pricing) |
| Doubao Realtime Voice 3.0 (Seeduplex) | Cloud | Natively full-duplex; judges when to listen and when to speak, calls tools mid-conversation; API opened for invited testing on 2026-06-18 | [Announcement (10jqka)](https://news.10jqka.com.cn/20260618/c677581210.shtml), [docs](https://www.volcengine.com/docs/6561) |
| Qwen-Audio-Realtime | Cloud | Alibaba Cloud realtime voice dialogue; cloned voices supported | [Alibaba Cloud docs](https://help.aliyun.com/zh/model-studio/recording-guide) |

**Impact on this spec**: expression tags (§2) and memory extraction (§3) depend on text. With speech-to-speech you need a transcript (models like Haru-4B output text alongside speech; otherwise run a separate ASR pass) to produce `[happy]` tags and write memories. Choose speech-to-speech only when latency is critical; otherwise the cascaded ASR → LLM → TTS pipeline is easier to control.

For turn detection, interruptions, echo cancellation and frameworks, see [VOICE-CHAT.en.md](VOICE-CHAT.en.md).

### 9.5 Voice rights

- **Clone only voices you have the right to use**: your own recordings or written consent from the voice owner; never clone celebrities, voice actors or other VTubers.
- **Cloud platforms have their own cloning agreements**: e.g. Volcengine's Voice Cloning Agreement and generative-model service terms; Alibaba Cloud reviews cloned voices before use.
- **Non-commercial weights** may make monetized streams using that voice a license violation.
- See `NOTICE.md`.

## 10. Test it yourself

Rankings change monthly. More reliable than copying recommendations:

1. Write 20 lines your character will face: small talk, references to the past, moments needing expressions.
2. Run each candidate once; record time to first token, tag errors, naturalness in your language, and persona breaks.
3. Compare the top 2–3 on a week of real conversations.
4. Evaluate memory with [LoCoMo](https://github.com/snap-research/locomo) or [LongMemEval](https://github.com/xiaowu0162/LongMemEval) (see `RESOURCES.en.md`).
