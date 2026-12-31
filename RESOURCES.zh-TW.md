# 實際資源清單

> **⚠️ 本儲存庫僅作為資料收集及整理。** 詳見 [README](README.md)。

打造 AI 虛擬角色時可直接使用的開源專案、函式庫、模型與資料。以下資源於 2026-12-31 重新查證，各專案的版本與維護狀態見 §8；授權與功能會變動，使用前請以各專案頁面為準。

> 給 AI：依使用者的作業系統、硬體（有無 GPU）、語言與預算挑選，不要一次推薦全部。

## 1. 完整 AI VTuber 專案（可直接參考或使用）

| 專案 | 特色 | 語言／授權 | 連結 |
| --- | --- | --- | --- |
| Open-LLM-VTuber | 語音對話、可隨時用聲音打斷、Live2D、LLM／ASR／TTS 可替換、可完全離線、跨平台。**長期記憶功能目前暫時移除**，只保留聊天紀錄；v2 重寫規劃中 | Python＋Electron／MIT | https://github.com/Open-LLM-VTuber/Open-LLM-VTuber |
| AIRI（Project AIRI） | 自架 AI 角色，支援即時語音、玩 Minecraft／Factorio；網頁、Windows、macOS、Linux；支援 Live2D 與 VRM | TypeScript／MIT | https://github.com/moeru-ai/airi |
| AITuber OnAir | 一行指令產生 AITuber 範本，可讀 YouTube／Twitch 留言；支援 PNG、VRM、Live2D 等角色與多家 LLM、TTS。瀏覽器版會把 API 金鑰存在瀏覽器裡，不要直接公開部署 | TypeScript／MIT | https://github.com/shinshin86/aituber-onair |
| Awesome AI VTubers | AI VTuber 相關專案整理清單 | 清單 | https://github.com/proj-airi/awesome-ai-vtubers |

## 2. Live2D 控制與顯示

| 資源 | 用途 | 連結 |
| --- | --- | --- |
| VTube Studio Public API | 官方 WebSocket API：驗證、熱鍵、參數注入（規格 §2.2） | https://github.com/DenchiSoft/VTubeStudio |
| pyvts | VTube Studio 的 Python 函式庫（MIT） | https://github.com/Genteki/pyvts |
| PyTubeStudio | VTube Studio 的 Python 函式庫，請求以 Pydantic 驗證 | https://github.com/jaarfi/PyTubeStudio |
| VTS-Sharp | VTube Studio 的 C# 函式庫，可用於 Unity | https://github.com/FomTarro/VTS-Sharp |
| pixi-live2d-display | 在網頁用 PixiJS 顯示 Live2D（Cubism 2.1／3／4）；主分支自 2023-12 起未更新 | https://github.com/guansss/pixi-live2d-display |
| pixi-live2d-display（lipsync 分支） | 社群分支，加入口型同步；npm 套件 `pixi-live2d-display-lipsyncpatch` | https://github.com/RaSan147/pixi-live2d-display |
| Live2D Cubism SDK | 官方 SDK 與手冊。Web 版最新為 5-r.6（2026-12-24），修正部分裝置模型顯示不全與縮放閃爍；Editor 正式版為 5.3，5.4 曾於 2026-07 釋出 alpha | https://docs.live2d.com/ |
| PSD2Live | 從 PSD 製作 2D 模型的開源編輯器，含輕量自動綁定；支援 AI Agent／MCP，可輸出 Cubism 相容格式（編輯器 GPL-3.0，執行元件 MIT） | https://github.com/tsunehimatoi/psd2live |
| Mesh Avatar Studio | 只有一張插圖也能做出會眨眼、說話、轉頭的角色；由 AI 編碼代理協助製作（MIT） | https://github.com/shinshin86/mesh-avatar-studio |
| Inochi2D | 開源的 2D 骨架動畫格式與工具 | https://github.com/Inochi2D |

**免費測試模型**：Live2D 官方提供免費範例模型（如 Hiyori、Epsilon），一般使用者與年營收未滿 1000 萬日圓的小型事業可免費使用。使用前必須同意《Free Material License Agreement》與範例資料使用條款，且部分角色（如 Hiyori）不允許更改設計。下載頁：https://www.live2d.com/en/learn/sample/

## 3. 語音合成（TTS）

| 資源 | 特色 | 注意 | 連結 |
| --- | --- | --- | --- |
| edge-tts | 呼叫微軟 Edge 線上語音服務，不需 API 金鑰；安裝最簡單 | 需連網；函式庫為 LGPL-3.0（部分檔案 MIT）；屬非官方用法 | https://github.com/rany2/edge-tts |
| GPT-SoVITS | 5 秒樣本零樣本語音、1 分鐘資料微調；中英日韓粵；V5 不微調也更像原聲 | 建議有 GPU；MIT | https://github.com/RVC-Boss/GPT-SoVITS |
| CosyVoice | 阿里巴巴開源，多語、低延遲串流 | 建議有 GPU | https://github.com/FunAudioLLM/CosyVoice |
| Fish Speech | 多語 TTS；最新的 Drama 3 偏多角色演出，S2-Pro 較小 | 兩者授權不同，商用前看 `MODELS.zh-TW.md` §9.2 | https://github.com/fishaudio/fish-speech |
| BlueMagpie-TTS 藍鵲 | 專為台灣華語與中英夾雜設計，可串流、可複刻 | 權重 Apache 2.0，內附語者向量僅限研究 | https://github.com/OpenFormosa/BlueMagpie-TTS |
| Qwen3-TTS | 10 種語言、3 秒複刻、串流 | 權重 Apache 2.0 | https://github.com/QwenLM/Qwen3-TTS |
| Kokoro-82M | 82M、CPU 可跑，不支援複刻 | 權重 Apache 2.0 | https://github.com/hexgrad/kokoro |
| 火山引擎豆包語音（雲端） | Seed TTS 3.0、聲音複刻、實時語音 3.0 | 主要服務中國大陸，國際版為 BytePlus | https://www.volcengine.com/docs/6561 |
| Gemini 3.8 Flash TTS（雲端） | 用文字描述語氣，有免費層 | 免費層內容會用於改進產品 | https://ai.google.dev/gemini-api/docs/speech-generation |
| ElevenLabs v4（雲端） | 行內標籤控制情緒，Turbo 版低延遲 | 按字元計費 | https://elevenlabs.io/blog/eleven-v4 |

更多模型、授權比較與即時語音對話模型，見 `MODELS.zh-TW.md` §9。

## 4. 語音辨識（ASR）

| 資源 | 特色 | 連結 |
| --- | --- | --- |
| SenseVoice | 中文與粵語表現佳；10 秒音訊約 70ms，比 Whisper-Large 快約 15 倍；含情緒辨識；可在瀏覽器或 Windows 離線執行，官方明文允許商用 | https://github.com/QwenAudio/SenseVoice |
| FunASR | SenseVoice、Paraformer（串流）等模型的工具組，含 VAD 與標點；MIT | https://github.com/modelscope/FunASR |
| faster-whisper | Whisper 的加速實作，多語通用 | https://github.com/SYSTRAN/faster-whisper |
| Qwen3-ASR | 30 種語言＋22 種中文方言，可串流；附逐字時間對齊工具；Apache 2.0 | https://github.com/QwenLM/Qwen3-ASR |
| Fun-ASR | Nano 支援中（含方言）、英、日，MLT-Nano 支援 31 種語言；CPU 可跑；Apache 2.0 | https://github.com/QwenAudio/Fun-ASR |
| Breeze ASR 26 | 聯發創新基地開源，可辨識國台語夾雜對話 | https://github.com/mtkresearch/MR-Models |

即時對話需要的斷句、插話、回音消除與串接框架，見 [VOICE-CHAT.zh-TW.md](VOICE-CHAT.zh-TW.md)。

## 5. 記憶系統（可替換原型的記憶層）

| 資源 | 特色 | 連結 |
| --- | --- | --- |
| Letta（前身 MemGPT） | 把 context 視為記憶體，讓代理自己管理記憶階層。開發已移到 letta-code，舊的 V1 API 伺服器已退役 | https://github.com/letta-ai/letta-code |
| Mem0 | 記憶萃取與檢索服務（規格 §3、§8 注意事項） | https://github.com/mem0ai/mem0 |
| Graphiti | 時序知識圖譜，保留事實有效期間（Zep 核心） | https://github.com/getzep/graphiti |
| A-MEM | Zettelkasten 式互相連結的記憶 | https://github.com/agiresearch/A-mem |

## 6. 記憶評測基準

| 資源 | 內容 | 連結 |
| --- | --- | --- |
| LoCoMo（ACL 2024） | 每段對話平均 300 輪、最多 35 次對話；問答、事件摘要、多模態 | https://github.com/snap-research/locomo |
| LongMemEval | 500 題，測萃取、跨對話推理、時間推理、知識更新、拒答 | https://github.com/xiaowu0162/LongMemEval |
| RoleMemo（2026-12） | 角色扮演專用：2,052 個人設、最長 256K token 對話，測角色能否從零散事實得出符合人設的見解（規格 §9.5） | https://github.com/Collab-Gen/RoleMemo |
| MemForget（2026-12） | 測記憶系統能不能「真的忘記」：過期、撤回、隱私刪除等 5 種情境（規格 §9.5） | https://arxiv.org/abs/2612.44150 |

## 7. LLM 執行環境

| 資源 | 用途 | 連結 |
| --- | --- | --- |
| Ollama | 本機執行開源模型，提供 OpenAI 相容 API（原型預設） | https://ollama.com |

## 8. 版本與維護狀態（2026-12-31 查證）

「最後提交」是預設分支的最新提交日期，可用來判斷專案是否還有人維護。

| 專案 | 版本 | 最後提交 | 備註 |
| --- | --- | --- | --- |
| [AIRI](https://github.com/moeru-ai/airi) | v0.17.2 | 2026-12-30 | 活躍 |
| [AITuber OnAir](https://github.com/shinshin86/aituber-onair) | v0.14.0 | 2026-12-30 | 活躍 |
| [Mesh Avatar Studio](https://github.com/shinshin86/mesh-avatar-studio) | 0.11.1 | 2026-12-30 | 活躍 |
| [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | v1.2.1 | 2026-05-15 | v1 不再收新功能，v2 重寫規劃中 |
| [PSD2Live](https://github.com/tsunehimatoi/psd2live) | v4.1.4 | 2026-12-31 | 活躍 |
| [Cubism Web Framework](https://github.com/Live2D/CubismWebFramework) | 5-r.6 | 2026-12-24 | 官方 SDK |
| [VTube Studio API](https://github.com/DenchiSoft/VTubeStudio) | — | 2026-11-09 | 文件儲存庫 |
| [VTS-Sharp](https://github.com/FomTarro/VTS-Sharp) | v2.4.1 | 2026-08-18 | — |
| [Inochi2D](https://github.com/Inochi2D/inochi2d) | v0.8.7 | 2026-11-25 | — |
| [pyvts](https://github.com/Genteki/pyvts) | v0.3.3 | 2025-07-24 | 超過一年未更新 |
| [PyTubeStudio](https://github.com/jaarfi/PyTubeStudio) | — | 2024-09-26 | 超過兩年未更新 |
| [pixi-live2d-display](https://github.com/guansss/pixi-live2d-display) | v0.5.0-beta | 2023-12-15 | 主分支三年未更新 |
| [pixi-live2d-display（lipsync）](https://github.com/RaSan147/pixi-live2d-display) | v0.5.0-ls-8 | 2025-06-23 | 超過一年未更新 |
| [edge-tts](https://github.com/rany2/edge-tts) | 7.4.3 | 2026-12-29 | 活躍 |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | V5 | 2026-11-12 | — |
| [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) | Fun-CosyVoice 3.0 | 2026-12-11 | — |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | v3.0.0-beta | 2026-10-30 | — |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | — | 2026-03-17 | — |
| [BlueMagpie-TTS](https://github.com/OpenFormosa/BlueMagpie-TTS) | V1 | 2026-12-07 | — |
| [SenseVoice](https://github.com/QwenAudio/SenseVoice) | v2026.12.27 | 2026-12-31 | 已移到 QwenAudio 組織 |
| [FunASR](https://github.com/modelscope/FunASR) | — | 2026-12-31 | 活躍 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | v1.2.1 | 2026-12-21 | — |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | v1.19.0 | 2026-12-30 | 活躍 |
| [Smart Turn](https://github.com/pipecat-ai/smart-turn) | v3.2 | 2026-11-09 | — |
| [LiveKit Agents](https://github.com/livekit/agents) | — | 2026-12-30 | 活躍 |
| [speech-to-speech](https://github.com/huggingface/speech-to-speech) | v1.1.0 | 2026-12-26 | 活躍 |
| [Silero VAD](https://github.com/snakers4/silero-vad) | v6.3 | 2026-11-26 | — |
| [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT) | v1.2.0 | 2026-12-27 | 活躍 |
| [RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) | v0.9.0rc7 | 2026-12-22 | 活躍 |
| [RealtimeVoiceChat](https://github.com/KoljaB/RealtimeVoiceChat) | — | 2026-11-12 | 原作者停止主動維護 |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | v2.0.4 | 2026-12-31 | 活躍 |
| [Letta](https://github.com/letta-ai/letta-code) | v0.34.134 | 2026-12-30 | 舊的 V1 API 伺服器已退役 |
| [Mem0](https://github.com/mem0ai/mem0) | v2.2.1 | 2026-12-16 | — |
| [Graphiti](https://github.com/getzep/graphiti) | v1.0.1 | 2026-12-30 | 活躍 |
| [A-MEM](https://github.com/agiresearch/A-mem) | — | 2025-12-12 | 約一年未更新 |

## 選用建議

| 情境 | 建議組合 |
| --- | --- |
| 最快看到成果、不想寫程式 | 直接裝 AIRI 或 Open-LLM-VTuber；想做直播互動可看 AITuber OnAir |
| 沒有 GPU | Ollama 小模型＋edge-tts＋SenseVoice（CPU） |
| 想要台灣口音 | BlueMagpie-TTS（本機）；雲端服務須自行試聽口音 |
| 有 GPU、想要自訂聲音 | Ollama＋GPT-SoVITS 或 CosyVoice＋SenseVoice |
| 用自己的 Live2D 模型直播 | VTube Studio＋本 repo 原型的 VTS 連接 |
