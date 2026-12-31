# Voice Conversation Notes

> **⚠️ This repository only collects and organizes reference material.** See the [README](README.md#english).

Talking to an AI character by voice takes more than hearing and speaking. It also has to know when it is its turn, what to do when interrupted, and how not to hear itself. These notes cover approaches and tools for each part, current as of **2026-12-31**. For individual voice models and their licenses, see [MODELS.en.md](MODELS.en.md) §9.

> For AI readers: ask whether the user is on headphones or speakers, has a GPU, and accepts cloud services before recommending a stack. Items marked "maintainer's suggestion" are inferences that have not been tested.

## 1. Three architectures

| Architecture | Flow | Strengths | Weaknesses | Good for |
| --- | --- | --- | --- | --- |
| Cascaded | Speech → ASR → LLM → TTS → speech | Every stage is swappable; text in the middle feeds expression tags and memory directly | Latency adds up; ASR drops tone of voice | Most virtual-character projects |
| Speech-to-speech | Speech → one model → speech | Hears tone, can listen while speaking | Fewer models; voice and persona are harder to control; some output no text | Presence above all else |
| Hybrid | A voice model talks and hands hard questions to a text model | Quick replies with reasoning and tools | More complex; two models to pay for or host | Characters that look things up or use tools |

Neither of the first two is always faster: a well-tuned cascade can beat some speech-to-speech models. Hybrids are a 2026 trend. GPT-Live hands reasoning to a backend model, and Pipecat ships a "voice model + backend model" example.

Sources: [Inworld comparison](https://inworld.ai/resources/cascaded-vs-speech-to-speech-voice-architecture), [JustCall comparison](https://justcall.io/blog/speech-to-speech-vs-cascaded-voice-agents.html), [Pipecat](https://github.com/pipecat-ai/pipecat), [OpenAI GPT-Live-1.2](https://openai.com/sv-SE/index/introducing-gpt-live-1-2/)

## 2. One turn, and where the time goes

```
Microphone → echo cancellation → voice activity (VAD) → finished talking? → ASR
                                                                             ↓
Speaker ← sentence-by-sentence TTS ← parse expression tags ← LLM stream ← prompt (with memory)
```

Twilio's starting targets for a cascade (phone calls, Nov 2025; a local setup has no phone network delay, but its models may be slower):

| Stage | Target | Upper limit |
| --- | --- | --- |
| User stops → reply heard (total) | 1,115 ms | 1,400 ms |
| ASR | 350 ms | 500 ms |
| LLM first token | 375 ms | 750 ms |
| TTS first audio | 100 ms | 250 ms |

To cut latency: stream both the LLM and TTS, start synthesis at the first sentence, keep one sample rate throughout, and avoid ASR and TTS competing for the same machine. Source: [Twilio latency guide](https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents)

## 3. Deciding whether the user has finished

This is where voice chat most often fails: wait too long and the character feels slow, answer too soon and it cuts people off. It usually takes two layers.

### 3.1 Layer one: VAD (is anyone speaking?)

| Tool | License | Key points | Source |
| --- | --- | --- | --- |
| Silero VAD | MIT | The most common choice; under 1 ms per chunk on one CPU thread | [GitHub](https://github.com/snakers4/silero-vad) |
| FireRedVAD (Mar 2026) | Apache 2.0 | 100+ languages; tells speech, singing and music apart; lower false-alarm rate than Silero in the authors' own test | [GitHub](https://github.com/FireRedTeam/FireRedVAD) |
| TEN VAD | **Apache 2.0 with extra conditions** | Authors report catching pauses sooner than Silero; has a browser build. The license bars uses that compete with Agora | [GitHub](https://github.com/TEN-framework/ten-vad), [license](https://github.com/TEN-framework/ten-vad/blob/main/LICENSE) |
| vad (ricky0123) | ISC | Runs Silero in the browser, for web-based characters | [GitHub](https://github.com/ricky0123/vad) |

### 3.2 Layer two: semantic turn detection (is the thought complete?)

People pause mid-sentence ("I want… um…"). VAD alone misreads that, so a small model makes the call.

| Tool | Size and needs | License | Key points | Source |
| --- | --- | --- | --- | --- |
| Smart Turn v3.2 (Pipecat) | 8 MB, runs on CPU | BSD-2-Clause | Listens to audio directly; 23 languages incl. Chinese; easiest to adopt | [GitHub](https://github.com/pipecat-ai/smart-turn) |
| LiveKit TurnDetector | Built into livekit-agents | Code Apache 2.0; models use LiveKit's own license, check first | Replaces the older text-only plugin (deprecated); cloud and local execution | [GitHub](https://github.com/livekit/agents) |
| Fish Audio ATD (Dec 2026) | ~4.9B, ~9.3 GB VRAM | Fish Audio Community License 1.1 | 10 languages incl. Chinese; tracks five states at once (§4) | [Hugging Face](https://huggingface.co/fishaudio/realtime1-mini-atd), [paper](https://arxiv.org/abs/2612.21921) |
| VoxTurn (Oct 2026) | 0.8B | Paper is CC BY-NC-SA; weights license to be confirmed | Built on Qwen3-ASR; also judges whether speech is an interruption | [Paper](https://arxiv.org/abs/2610.21150) |
| TEN Turn Detection | 7B, text only | Apache 2.0 with extra conditions | Chinese and English; recognizes when the user asks the character to wait | [GitHub](https://github.com/TEN-framework/ten-turn-detection) |

**Test Chinese specifically.** The VoxTurn paper measured how often a 300 ms pause was wrongly treated as the end of a turn (lower is better; run by VoxTurn's authors):

| Model | False cut-offs, Chinese |
| --- | --- |
| LiveKit v1 | 20.6% |
| VoxTurn v1 | 22.9% |
| LiveKit v1-mini | 27.5% |
| Smart Turn v3.2 | 42.9% |

Maintainer's suggestion: for Chinese, start with Smart Turn and a slightly longer wait, then move to a larger model if it still cuts people off.

## 4. Interruptions, backchannels and drafting ahead

Fish Audio ATD's five states make a useful design framework even without its model:

| State | Situation | What the character should do |
| --- | --- | --- |
| Turn taken | The user starts speaking | Stop playback at once |
| Backchannel | The user only says "mm-hm" while the character talks | Keep talking |
| Probably done | A pause after a complete thought | Draft a reply in the background, don't play it |
| Resumed | The user carries on | Discard the draft |
| Done | Still silent after a short confirmation window | Play the reply |

Source: [Fish Audio ATD paper](https://arxiv.org/abs/2612.21921)

## 5. Echo: the character hears itself

On speakers, the microphone picks up the character's voice, and it interrupts itself.

| Approach | Notes |
| --- | --- |
| Headphones | Simplest and most reliable |
| Browser echo cancellation | On the web, enable `echoCancellation` when requesting the microphone |
| WebRTC AEC3 | For desktop apps; Hugging Face speech-to-speech uses it for `--echo-cancellation`. It can also turn the user down while the character speaks, and results depend on devices, volume and room |
| Mute the microphone during playback | Least effort, but no interruptions |

Source: [speech-to-speech echo cancellation docs](https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md)

When streaming, also capture game audio and music separately from the microphone, or the VAD will keep triggering (maintainer's suggestion).

## 6. Frameworks and ready-made projects

### 6.1 Ready-to-use characters

| Project | Voice features | Source |
| --- | --- | --- |
| Open-LLM-VTuber | Interruptible without headphones; the character can start talking on its own; ASR options include sherpa-onnx and FunASR | [GitHub](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) |
| AIRI | Client-side speech recognition, many TTS providers | [GitHub](https://github.com/moeru-ai/airi) |
| AITuber OnAir | Stream-oriented: reads comments and answers by voice | [GitHub](https://github.com/shinshin86/aituber-onair) |

### 6.2 Build your own

| Tool | License | Key points | Source |
| --- | --- | --- | --- |
| Pipecat | BSD-2-Clause | Python framework with many ASR/LLM/TTS integrations; Smart Turn built in, plus an example where the TTS performs the LLM's emotion tags | [GitHub](https://github.com/pipecat-ai/pipecat) |
| LiveKit Agents | Apache 2.0 | Pairs with LiveKit's WebRTC server, fully self-hostable; suits many simultaneous users | [GitHub](https://github.com/livekit/agents) |
| Hugging Face speech-to-speech | Apache 2.0 | One command starts a local conversation; speaks the OpenAI Realtime protocol. **The default ASR does not support Chinese**: switch to Qwen3-ASR or Paraformer. Windows is outside its compatibility tests | [GitHub](https://github.com/huggingface/speech-to-speech) |
| RealtimeSTT / RealtimeTTS | Apache 2.0 (engines licensed separately) | Python building blocks for many engines; RealtimeTTS currently recommends Qwen3-TTS | [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT), [RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) |
| sherpa-onnx | Apache 2.0 | Offline speech toolkit: ASR, TTS, VAD, wake words, speaker ID; mobile, desktop and web | [GitHub](https://github.com/k2-fsa/sherpa-onnx) |
| FastRTC | MIT | Quick web voice interfaces in Python | [GitHub](https://github.com/gradio-app/fastrtc) |
| TEN Framework | **Apache 2.0 with extra conditions** | Has a Live2D voice assistant example. **The license forbids hosting the framework on end-user devices** and competing with Agora, so it does not suit local desktop characters | [GitHub](https://github.com/TEN-framework/ten-framework), [license](https://github.com/TEN-framework/ten-framework/blob/main/LICENSE) |
| RealtimeVoiceChat | Apache 2.0 | A complete local voice chat example; its author has stopped active maintenance, so treat it as a reference | [GitHub](https://github.com/KoljaB/RealtimeVoiceChat) |
| xiaozhi-esp32-server | MIT | Backend for ESP32 devices, for a physical desk companion | [GitHub](https://github.com/xinnan-tech/xiaozhi-esp32-server) |

For speech-to-speech models (Sophon-Realtime, Haru-4B, AmphionLive, GPT-Live, Gemini Live and others), see [MODELS.en.md](MODELS.en.md) §9.4.

## 7. Suggested stacks (maintainer's suggestion, untested)

Estimated from each project's stated requirements. Add up the memory of every model that runs at the same time.

| Situation | Stack |
| --- | --- |
| No coding | Open-LLM-VTuber or AIRI |
| No GPU | Silero VAD + Smart Turn → SenseVoice (CPU) → cloud LLM → edge-tts or RillTTS |
| 8 GB GPU | ASR on CPU (SenseVoice); keep either the LLM or the TTS local and use the cloud for the other |
| 12–16 GB GPU | Cascade with a small LLM + Qwen3-TTS 0.6B, or try the speech-to-speech Haru-4B |
| 24 GB GPU | Hugging Face speech-to-speech with Qwen3-ASR as the ASR |
| Taiwanese accent first | BlueMagpie-TTS for speech; live conversation needs a GPU |
| Fastest prototype, cloud accepted | GPT-Live-1.2 or Gemini 4 Live |

## 8. Fitting in Live2D and memory (maintainer's suggestion)

| Moment | Live2D | Memory |
| --- | --- | --- |
| User is talking | Look at the user, nod now and then | No writes |
| Thinking | Play a thinking motion to cover latency | Retrieve long-term memory in parallel |
| Character is talking | Mouth follows audio, expression follows tags | No writes |
| Interrupted | Stop the mouth, fade to a listening expression | **Log only what was actually played**; unspoken text was never said |
| Turn ends | Back to idle | Extract facts in the background (spec §3) |

- **ASR mishears**: a misheard line written to memory becomes a false fact. Keep low-confidence text in the hot buffer until the user mentions it again (spec §9.2).
- **Tone is information too**: SenseVoice adds emotion tags that can drive the character's expression, but do not store a guessed emotion as a fact about the user.
- **Collab streams**: identify the speaker before writing memory, so a guest's words are not filed under the host.

## 9. Privacy and rights

- **Always-on microphones**: show clearly when audio is being captured and offer a mute button; other people in the room get recorded too.
- **Cloud ASR and voice models** send audio to third parties. Voices are personal data, so tell users first.
- **Keep API keys on the server**, never in a web page.
- **Get consent before capturing other people on stream**; for voice cloning rules see [MODELS.en.md](MODELS.en.md) §9.5.

## 10. Test checklist

1. Play the character through speakers and see whether it interrupts itself.
2. Say a sentence with a one-second pause in the middle and see whether it jumps in.
3. Say "mm-hm" while it talks and see whether it stops by mistake.
4. Interrupt it halfway, then ask where it left off; it should recall only what it actually said.
5. Try mixed-language sentences and names, then check the transcript.
6. Talk for 20 minutes and log whether latency creeps up.
