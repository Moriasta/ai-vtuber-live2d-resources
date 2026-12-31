# AI VTuber Live2D Resources

> **⚠️ 本儲存庫僅作為資料收集及整理。**
> 內容彙整自公開的論文、專案頁面與官方文件，並附整理者的歸納。這裡不是產品、官方規格或專業建議；各項技術與數據的權利屬於原作者，使用前請以原始來源為準。
>
> **⚠️ This repository only collects and organizes reference material.**
> It gathers public papers, project pages and official docs, plus the maintainer's own summaries. It is not a product, an official specification or professional advice. Rights belong to the original authors; check the original sources before relying on anything here.

**繁體中文** | [English](#english)

AI 虛擬角色（Live2D 表現＋長期記憶）的技術資料整理：專案、語音模型、語言模型、論文與授權，附一個示範用的小原型。文件同時寫給人與 AI 閱讀。

## 檔案說明

| 檔案 | 內容 |
| --- | --- |
| [spec.zh-TW.md](spec.zh-TW.md)／[spec.en.md](spec.en.md) | 設計概念與論文整理（中／英），其他文件簡稱「規格」 |
| [RESOURCES.zh-TW.md](RESOURCES.zh-TW.md)／[RESOURCES.en.md](RESOURCES.en.md) | 實際資源清單：開源專案、函式庫、語音合成與辨識、記憶系統、評測基準，以及各專案的版本與維護狀態 |
| [MODELS.zh-TW.md](MODELS.zh-TW.md)／[MODELS.en.md](MODELS.en.md) | AI 模型指南：模型差異、硬體需求、部署方法、替代方案、授權 |
| [VOICE-CHAT.zh-TW.md](VOICE-CHAT.zh-TW.md)／[VOICE-CHAT.en.md](VOICE-CHAT.en.md) | 語音對話：架構、延遲、斷句、插話、回音消除、框架與硬體組合 |
| [prototype/](prototype/) | 示範用的最小 Python 原型，可選擇連接 VTube Studio |
| [NOTICE.md](NOTICE.md) | 權益聲明：授權、商標、第三方條款、引用原則 |

## 內容重點

- **Live2D 驅動**：參數控制權分配、表情標籤、串流輸出、口型同步、VTube Studio API
- **長期記憶**：六項常見問題、四層記憶架構、提示詞排列順序、記憶資料格式
- **整合資料流**：記憶如何回頭決定 Live2D 的表情與語氣
- **數十年尺度**：記憶拉長後的工程、認知與未解問題
- **六大研究題**：並針對 R6（幻覺固化）與 R3（語意擁擠）整理 2024～2026 年文獻與設計規則
- **模型指南**：含語音合成／辨識與即時語音對話模型的授權比較；開源與雲端模型差異、MoE 與量化、各級硬體可跑的模型、Ollama／LM Studio／vLLM 部署、嵌入模型、模型授權風險
- **語音對話**：何時輪到角色說、被插話怎麼辦、如何避免角色聽到自己，以及各框架的授權限制
- **原型**：寫入閘門、暫存區、取代不刪除、實體優先檢索、背景寫入、離線整併與矛盾稽核，以及 VTube Studio 熱鍵連接

## 更新紀錄

**2026-12-31**

- 改為資料收集與整理用途，儲存庫由 `ai-vtuber-live2d-memory-spec` 改名。
- 語音合成：新增 BlueMagpie-TTS（台灣華語）、VoxCPM2、FireRedTTS3、Ming-3.0-tts、MOSS-TTS、CuteTTS、RillTTS、Drama 3，以及雲端的 Seed TTS 3.0、Gemini 3.8 Flash TTS、ElevenLabs v4、MiniMax Speech 2.8。
- 語音辨識與即時語音：新增 Qwen3-ASR、Sophon-Realtime v2、Haru-4B、AmphionLive、GPT-Live-1.2、Gemini 4 Live 等。
- 新增「語音對話整理」：斷句、插話、回音消除、框架與硬體組合。
- 語言模型：新增 Qwen4-35B-A3B、Muse Glimmer 30B、DeepSeek V4.1-Flash。
- 更正過期內容：Chatterbox 停止維護、Letta 搬家、Open-LLM-VTuber 暫時移除長期記憶、IndexTTS 與 edge-tts 的授權說明。
- 新增 OpenAI 語音模型停用時程，最早一批為 2027-01-06。
- 合併重複的子資料夾，並補上 `.gitignore`。

## 如何搭配 AI 使用

把 `spec.zh-TW.md`（或英文版）丟進和 AI 助理的對話，請它協助你實作或討論。規格開頭有寫給 AI 的說明，它會把內容當背景知識，並依你的需求調整。

## 快速試用原型

```bash
cd prototype
pip install -r requirements.txt
LLM_MODEL=mock python main.py --debug
```

接真實模型與 VTube Studio 的步驟見 [prototype/README.md](prototype/README.md)。

## 狀態與限制

- 內容與 AI 助理協作整理，**未經同儕審查**。
- §1～§4 是已整理的工程做法；§5～§6 是推論與開放研究題。
- 工具、模型與授權於 2026-12-31 查證，論文於 2026 年 12 月查證；多數效能數字來自開發者自己的說明，未經本專案實測。
- 原型的 VTube Studio 連接只用模擬伺服器測試過。

歡迎回報錯誤或發 Pull Request。

## 權益與引用

- 所有引用都附原始連結，完整清單見規格 §8；本專案只轉述與摘要，不轉載原文。
- 本 repo **不包含** Live2D 模型、Cubism SDK 或 VTube Studio；使用它們須遵守各自條款，重點整理於 [NOTICE.md](NOTICE.md)。
- Live2D、Cubism 為 Live2D Inc. 的商標；本專案與 Live2D Inc.、DenchiSoft 無合作或授權關係。

## 授權

- 文件：[CC BY 4.0](LICENSE)，可自由分享與改編（含商業用途），須標註出處。
- 程式碼（`prototype/`）：[MIT](prototype/LICENSE)。

引用格式範例：

```
Moriasta, AI VTuber Live2D Resources, https://github.com/Moriasta/ai-vtuber-live2d-resources, CC BY 4.0
```

---

<a id="english"></a>

## English

Collected notes on AI virtual characters that **express themselves through Live2D** and **remember their user over the long term**: projects, voice models, language models, papers and licenses, plus a small demo prototype. Written for both people and AI assistants.

### Files

| File | Contents |
| --- | --- |
| [spec.en.md](spec.en.md) / [spec.zh-TW.md](spec.zh-TW.md) | Design concepts and paper notes (EN / zh-TW), called "the spec" elsewhere |
| [RESOURCES.en.md](RESOURCES.en.md) / [RESOURCES.zh-TW.md](RESOURCES.zh-TW.md) | Practical resources: projects, libraries, TTS/ASR, memory systems, benchmarks, with versions and maintenance status |
| [MODELS.en.md](MODELS.en.md) / [MODELS.zh-TW.md](MODELS.zh-TW.md) | Model guide: differences, hardware, deployment, alternatives, licenses |
| [VOICE-CHAT.en.md](VOICE-CHAT.en.md) / [VOICE-CHAT.zh-TW.md](VOICE-CHAT.zh-TW.md) | Voice conversation: architectures, latency, turn detection, interruptions, echo cancellation, frameworks, stacks by hardware |
| [prototype/](prototype/) | Minimal Python demo prototype with optional VTube Studio bridge |
| [NOTICE.md](NOTICE.md) | Licensing, trademarks, third-party terms, citation policy |

### Highlights

- Driving Live2D from an LLM: parameter ownership, expression tags, streaming, lip-sync, VTube Studio API
- Long-term memory: six common problems, a four-tier architecture, prompt ordering, record schemas
- Data flow tying memory and Live2D together
- Decades-scale memory and six open research questions, with a 2024–2026 literature deep dive on R6 and R3
- Model guide (including TTS/ASR and realtime speech-to-speech, with license comparison): open vs cloud, MoE and quantization, what runs on which hardware, deployment with Ollama / LM Studio / vLLM, embeddings, license risks
- Voice conversation: turn-taking, interruptions, keeping the character from hearing itself, and license limits of each framework
- Prototype: write gate, hot buffer, supersede-not-delete, entity-first retrieval, background writes, offline consolidation and contradiction audit, VTube Studio hotkeys

### Changelog

**2026-12-31**

- Refocused as a reference collection and renamed from `ai-vtuber-live2d-memory-spec`.
- TTS: added BlueMagpie-TTS (Taiwanese Mandarin), VoxCPM2, FireRedTTS3, Ming-3.0-tts, MOSS-TTS, CuteTTS, RillTTS and Drama 3, plus the cloud models Seed TTS 3.0, Gemini 3.8 Flash TTS, ElevenLabs v4 and MiniMax Speech 2.8.
- ASR and realtime voice: added Qwen3-ASR, Sophon-Realtime v2, Haru-4B, AmphionLive, GPT-Live-1.2, Gemini 4 Live and others.
- Added voice conversation notes: turn detection, interruptions, echo cancellation, frameworks and stacks by hardware.
- LLMs: added Qwen4-35B-A3B, Muse Glimmer 30B and DeepSeek V4.1-Flash.
- Corrected stale entries: Chatterbox is no longer maintained, Letta moved, Open-LLM-VTuber temporarily dropped long-term memory, and the IndexTTS and edge-tts license notes were wrong.
- Added the shutdown schedule for OpenAI voice models, starting 2027-01-06.
- Merged a duplicated subfolder and added `.gitignore`.

### Using it with an AI

Drop `spec.en.md` into a conversation with your AI assistant. The spec opens with instructions addressed to the AI so it treats the content as background and adapts to your needs.

### Status

Written collaboratively with an AI assistant and not peer-reviewed. Tools, models and licenses checked 2026-12-31, papers in December 2026; most performance figures are the developers' own and were not tested here. The VTube Studio bridge has only been tested against a mock server. Corrections and pull requests welcome.

### Rights and attribution

Every citation links to its original source (full list in spec §8); content is summarized, not reproduced. This repo does not include Live2D models, the Cubism SDK or VTube Studio — see [NOTICE.md](NOTICE.md) for their terms. Live2D and Cubism are trademarks of Live2D Inc.; this project is not affiliated with Live2D Inc. or DenchiSoft.

### License

Documents: [CC BY 4.0](LICENSE). Code in `prototype/`: [MIT](prototype/LICENSE).
