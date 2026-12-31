# Practical Resources

> **⚠️ This repository only collects and organizes reference material.** See the [README](README.md#english).

Open-source projects, libraries, models and data you can use directly when building an AI virtual character. All entries were rechecked on 2026-12-31 (versions and maintenance status in §8); licenses and features change, so check each project page before relying on details.

> For AI readers: choose based on your user's OS, hardware (GPU or not), language and budget. Don't recommend everything at once.

## 1. Complete AI VTuber projects

| Project | Highlights | Stack / License | Link |
| --- | --- | --- | --- |
| Open-LLM-VTuber | Voice chat with voice interruption, Live2D, swappable LLM/ASR/TTS, fully offline capable, cross-platform. **Long-term memory is temporarily removed**; only chat logs persist. A v2 rewrite is being planned | Python + Electron / MIT | https://github.com/Open-LLM-VTuber/Open-LLM-VTuber |
| AIRI (Project AIRI) | Self-hosted AI character with realtime voice, plays Minecraft/Factorio; Web, Windows, macOS, Linux; Live2D and VRM | TypeScript / MIT | https://github.com/moeru-ai/airi |
| AITuber OnAir | One command scaffolds an AITuber app that reads YouTube/Twitch comments; PNG, VRM and Live2D avatars, many LLM and TTS providers. The browser version keeps API keys in the browser, so do not deploy it publicly as is | TypeScript / MIT | https://github.com/shinshin86/aituber-onair |
| Awesome AI VTubers | Curated list of AI VTuber projects | List | https://github.com/proj-airi/awesome-ai-vtubers |

## 2. Live2D control and rendering

| Resource | Use | Link |
| --- | --- | --- |
| VTube Studio Public API | Official WebSocket API: auth, hotkeys, parameter injection (spec §2.2) | https://github.com/DenchiSoft/VTubeStudio |
| pyvts | Python library for VTube Studio (MIT) | https://github.com/Genteki/pyvts |
| PyTubeStudio | Python library for VTube Studio with Pydantic-validated requests | https://github.com/jaarfi/PyTubeStudio |
| VTS-Sharp | C# library for VTube Studio, usable in Unity | https://github.com/FomTarro/VTS-Sharp |
| pixi-live2d-display | Render Live2D (Cubism 2.1/3/4) on the web with PixiJS; main branch untouched since December 2023 | https://github.com/guansss/pixi-live2d-display |
| pixi-live2d-display (lipsync fork) | Community fork with lip-sync; npm `pixi-live2d-display-lipsyncpatch` | https://github.com/RaSan147/pixi-live2d-display |
| Live2D Cubism SDK | Official SDK and manuals. Latest for Web is 5-r.6 (2026-12-24), fixing models cut off on some devices and flicker on resize; the stable Editor is 5.3, with a 5.4 alpha released in July 2026 | https://docs.live2d.com/ |
| PSD2Live | Open-source editor that builds 2D models from PSD with light auto-rigging; AI Agent / MCP control; exports Cubism-compatible formats (editor GPL-3.0, runtime MIT) | https://github.com/tsunehimatoi/psd2live |
| Mesh Avatar Studio | Turns a single illustration into an avatar that blinks, talks and turns its head, prepared with an AI coding agent (MIT) | https://github.com/shinshin86/mesh-avatar-studio |
| Inochi2D | Open 2D puppet animation format and tools | https://github.com/Inochi2D |

**Free test models**: Live2D provides free sample models (e.g. Hiyori, Epsilon). General users and small businesses (annual sales under 10 million yen) may use them free of charge, after agreeing to the Free Material License Agreement and the sample data terms; some characters (e.g. Hiyori) may not have their design changed. Download: https://www.live2d.com/en/learn/sample/

## 3. Text-to-speech

| Resource | Highlights | Notes | Link |
| --- | --- | --- | --- |
| edge-tts | Uses Microsoft Edge's online TTS without an API key; easiest setup | Online only; LGPL-3.0 (one file MIT); unofficial use | https://github.com/rany2/edge-tts |
| GPT-SoVITS | Zero-shot from 5 s of audio, fine-tune with 1 min; zh/en/ja/ko/yue; V5 sounds closer to the source voice without fine-tuning | GPU recommended; MIT | https://github.com/RVC-Boss/GPT-SoVITS |
| CosyVoice | Alibaba open source; multilingual, low-latency streaming | GPU recommended | https://github.com/FunAudioLLM/CosyVoice |
| Fish Speech | Multilingual TTS; the latest Drama 3 targets multi-character acting, S2-Pro is smaller | Different licenses; see `MODELS.en.md` §9.2 before commercial use | https://github.com/fishaudio/fish-speech |
| BlueMagpie-TTS | Built for Taiwanese Mandarin and Mandarin–English code-switching; streaming and cloning | Apache 2.0 weights; bundled speaker vectors are research-only | https://github.com/OpenFormosa/BlueMagpie-TTS |
| Qwen3-TTS | 10 languages, 3 s cloning, streaming | Apache 2.0 weights | https://github.com/QwenLM/Qwen3-TTS |
| Kokoro-82M | 82M, runs on CPU, no cloning | Apache 2.0 weights | https://github.com/hexgrad/kokoro |
| Volcengine Doubao Speech (cloud) | Seed TTS 3.0, voice cloning, Realtime Voice 3.0 | Mainly mainland China; international version is BytePlus | https://www.volcengine.com/docs/6561 |
| Gemini 3.8 Flash TTS (cloud) | Describe the delivery in text; free tier | Free-tier content is used to improve products | https://ai.google.dev/gemini-api/docs/speech-generation |
| ElevenLabs v4 (cloud) | Inline tags for emotion; low-latency Turbo version | Billed per character | https://elevenlabs.io/blog/eleven-v4 |

More models, license comparison and realtime speech-to-speech: `MODELS.en.md` §9.

## 4. Speech recognition

| Resource | Highlights | Link |
| --- | --- | --- |
| SenseVoice | Strong on Chinese/Cantonese; ~70 ms per 10 s of audio, ~15× faster than Whisper-Large; emotion detection; runs offline in a browser or on Windows; commercial use explicitly permitted | https://github.com/QwenAudio/SenseVoice |
| FunASR | Toolkit for SenseVoice, Paraformer (streaming), VAD, punctuation; MIT | https://github.com/modelscope/FunASR |
| faster-whisper | Accelerated Whisper, general multilingual | https://github.com/SYSTRAN/faster-whisper |
| Qwen3-ASR | 30 languages + 22 Chinese dialects, streaming, with a word-level alignment tool; Apache 2.0 | https://github.com/QwenLM/Qwen3-ASR |
| Fun-ASR | Nano covers Chinese (with dialects), English and Japanese; MLT-Nano covers 31 languages; runs on CPU; Apache 2.0 | https://github.com/QwenAudio/Fun-ASR |
| Breeze ASR 26 | Open-sourced by MediaTek Research; Mandarin–Taiwanese Hokkien code-switching | https://github.com/mtkresearch/MR-Models |

For turn detection, interruptions, echo cancellation and frameworks, see [VOICE-CHAT.en.md](VOICE-CHAT.en.md).

## 5. Memory systems (drop-in replacements for the prototype's memory layer)

| Resource | Highlights | Link |
| --- | --- | --- |
| Letta (formerly MemGPT) | Treats context like RAM; the agent manages its own memory hierarchy. Development moved to letta-code and the old V1 API server is retired | https://github.com/letta-ai/letta-code |
| Mem0 | Memory extraction and retrieval service (see spec §8 note) | https://github.com/mem0ai/mem0 |
| Graphiti | Temporal knowledge graph with fact validity periods (core of Zep) | https://github.com/getzep/graphiti |
| A-MEM | Zettelkasten-style interlinked memories | https://github.com/agiresearch/A-mem |

## 6. Memory benchmarks

| Resource | Contents | Link |
| --- | --- | --- |
| LoCoMo (ACL 2024) | ~300 turns per conversation, up to 35 sessions; QA, event summarization, multimodal | https://github.com/snap-research/locomo |
| LongMemEval | 500 questions on extraction, multi-session reasoning, temporal reasoning, knowledge updates, abstention | https://github.com/xiaowu0162/LongMemEval |
| RoleMemo (Dec 2026) | For role-play: 2,052 personas, histories up to 256K tokens; tests whether a character can turn scattered facts into in-character insights (spec §9.5) | https://github.com/Collab-Gen/RoleMemo |
| MemForget (Dec 2026) | Tests whether memory systems really forget, across 5 scenarios such as outdated facts, revoked preferences and privacy erasure (spec §9.5) | https://arxiv.org/abs/2612.44150 |

## 7. LLM runtime

| Resource | Use | Link |
| --- | --- | --- |
| Ollama | Run open models locally with an OpenAI-compatible API (prototype default) | https://ollama.com |

## 8. Versions and maintenance status (checked 2026-12-31)

"Last commit" is the newest commit on the default branch, a quick sign of whether a project is still maintained.

| Project | Version | Last commit | Notes |
| --- | --- | --- | --- |
| [AIRI](https://github.com/moeru-ai/airi) | v0.17.2 | 2026-12-30 | Active |
| [AITuber OnAir](https://github.com/shinshin86/aituber-onair) | v0.14.0 | 2026-12-30 | Active |
| [Mesh Avatar Studio](https://github.com/shinshin86/mesh-avatar-studio) | 0.11.1 | 2026-12-30 | Active |
| [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | v1.2.1 | 2026-05-15 | v1 takes no new features; v2 rewrite being planned |
| [PSD2Live](https://github.com/tsunehimatoi/psd2live) | v4.1.4 | 2026-12-31 | Active |
| [Cubism Web Framework](https://github.com/Live2D/CubismWebFramework) | 5-r.6 | 2026-12-24 | Official SDK |
| [VTube Studio API](https://github.com/DenchiSoft/VTubeStudio) | — | 2026-11-09 | Documentation repo |
| [VTS-Sharp](https://github.com/FomTarro/VTS-Sharp) | v2.4.1 | 2026-08-18 | — |
| [Inochi2D](https://github.com/Inochi2D/inochi2d) | v0.8.7 | 2026-11-25 | — |
| [pyvts](https://github.com/Genteki/pyvts) | v0.3.3 | 2025-07-24 | No commits for over a year |
| [PyTubeStudio](https://github.com/jaarfi/PyTubeStudio) | — | 2024-09-26 | No commits for over two years |
| [pixi-live2d-display](https://github.com/guansss/pixi-live2d-display) | v0.5.0-beta | 2023-12-15 | Main branch untouched for three years |
| [pixi-live2d-display (lipsync)](https://github.com/RaSan147/pixi-live2d-display) | v0.5.0-ls-8 | 2025-06-23 | No commits for over a year |
| [edge-tts](https://github.com/rany2/edge-tts) | 7.4.3 | 2026-12-29 | Active |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | V5 | 2026-11-12 | — |
| [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) | Fun-CosyVoice 3.0 | 2026-12-11 | — |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | v3.0.0-beta | 2026-10-30 | — |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | — | 2026-03-17 | — |
| [BlueMagpie-TTS](https://github.com/OpenFormosa/BlueMagpie-TTS) | V1 | 2026-12-07 | — |
| [SenseVoice](https://github.com/QwenAudio/SenseVoice) | v2026.12.27 | 2026-12-31 | Moved to the QwenAudio organization |
| [FunASR](https://github.com/modelscope/FunASR) | — | 2026-12-31 | Active |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | v1.2.1 | 2026-12-21 | — |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | v1.19.0 | 2026-12-30 | Active |
| [Smart Turn](https://github.com/pipecat-ai/smart-turn) | v3.2 | 2026-11-09 | — |
| [LiveKit Agents](https://github.com/livekit/agents) | — | 2026-12-30 | Active |
| [speech-to-speech](https://github.com/huggingface/speech-to-speech) | v1.1.0 | 2026-12-26 | Active |
| [Silero VAD](https://github.com/snakers4/silero-vad) | v6.3 | 2026-11-26 | — |
| [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT) | v1.2.0 | 2026-12-27 | Active |
| [RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) | v0.9.0rc7 | 2026-12-22 | Active |
| [RealtimeVoiceChat](https://github.com/KoljaB/RealtimeVoiceChat) | — | 2026-11-12 | No longer actively maintained by its author |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | v2.0.4 | 2026-12-31 | Active |
| [Letta](https://github.com/letta-ai/letta-code) | v0.34.134 | 2026-12-30 | The old V1 API server is retired |
| [Mem0](https://github.com/mem0ai/mem0) | v2.2.1 | 2026-12-16 | — |
| [Graphiti](https://github.com/getzep/graphiti) | v1.0.1 | 2026-12-30 | Active |
| [A-MEM](https://github.com/agiresearch/A-mem) | — | 2025-12-12 | No commits for about a year |

## Suggested combinations

| Situation | Stack |
| --- | --- |
| Fastest result, no coding | Install AIRI or Open-LLM-VTuber; for interactive streams, look at AITuber OnAir |
| No GPU | Small Ollama model + edge-tts + SenseVoice (CPU) |
| Taiwanese accent | BlueMagpie-TTS (local); listen to cloud voices before choosing |
| GPU, custom voice | Ollama + GPT-SoVITS or CosyVoice + SenseVoice |
| Streaming with your own Live2D model | VTube Studio + this repo's prototype VTS bridge |
