# 語音對話整理

> **⚠️ 本儲存庫僅作為資料收集及整理。** 詳見 [README](README.md)。

用聲音和 AI 虛擬角色對話時，除了「聽得懂、會說話」，還要處理三件事：什麼時候輪到角色說、被插話怎麼辦、角色會不會聽到自己的聲音。本文整理這些環節的做法與工具，資訊截至 **2026-12-31**。單一語音模型的比較與授權見 [MODELS.zh-TW.md](MODELS.zh-TW.md) §9。

> 給 AI：先問使用者用耳機還是喇叭、有沒有 GPU、能不能接受雲端，再推薦組合。標示「整理者建議」的內容是推論，未經實測。

## 1. 三種架構

| 架構 | 流程 | 優點 | 缺點 | 適合 |
| --- | --- | --- | --- | --- |
| 串接式 | 語音 → ASR → LLM → TTS → 語音 | 每一段都能換；中間有文字，表情標籤與記憶直接可用 | 延遲逐段累加；ASR 會丟掉語氣 | 多數虛擬角色專案 |
| 語音直出（Speech-to-Speech） | 語音 → 單一模型 → 語音 | 聽得出語氣，能邊聽邊說 | 可選模型少、聲音與人設較難控制；有些模型不輸出文字 | 極重視臨場感 |
| 混合式 | 語音模型負責對話，複雜問題轉交文字模型 | 反應快，又保有推理與工具能力 | 架構較複雜，兩個模型都要計費或佔資源 | 需要查資料、操作工具的角色 |

哪一種比較快沒有定論：調校良好的串接式可以贏過部分語音直出模型。混合式是 2026 年的新趨勢，例如 GPT-Live 會把推理轉交後端模型，Pipecat 也內建「語音模型＋後端模型」的範例。

來源：[Inworld 架構比較](https://inworld.ai/resources/cascaded-vs-speech-to-speech-voice-architecture)、[JustCall 比較](https://justcall.io/blog/speech-to-speech-vs-cascaded-voice-agents.html)、[Pipecat](https://github.com/pipecat-ai/pipecat)、[OpenAI GPT-Live-1.2](https://openai.com/sv-SE/index/introducing-gpt-live-1-2/)

## 2. 一輪對話的流程與延遲

```
麥克風 → 回音消除 → 偵測人聲（VAD）→ 判斷說完沒（斷句）→ ASR
                                                              ↓
喇叭 ← TTS 逐句合成 ← 解析表情標籤 ← LLM 串流輸出 ← 組合提示詞（含記憶）
```

Twilio 給串接式的起步目標（電話情境，2025-11；本機沒有電話線路延遲，但模型可能較慢）：

| 環節 | 目標 | 上限 |
| --- | --- | --- |
| 使用者說完 → 聽到回覆（總計） | 1,115 ms | 1,400 ms |
| ASR | 350 ms | 500 ms |
| LLM 首字 | 375 ms | 750 ms |
| TTS 首段音訊 | 100 ms | 250 ms |

降低延遲的重點：LLM 與 TTS 都用串流、收到第一句就開始合成、統一取樣率避免重複轉換、ASR 與 TTS 不要搶同一台機器的資源。來源：[Twilio 延遲指南](https://www.twilio.com/en-us/blog/developers/best-practices/guide-core-latency-ai-voice-agents)

## 3. 判斷「說完了沒」

這是語音對話最容易出錯的地方：等太久顯得遲鈍，太急會打斷使用者。通常分兩層。

### 3.1 第一層：VAD（有沒有人聲）

| 工具 | 授權 | 重點 | 來源 |
| --- | --- | --- | --- |
| Silero VAD | MIT | 最普及；單一 CPU 執行緒處理一小段不到 1 ms | [GitHub](https://github.com/snakers4/silero-vad) |
| FireRedVAD（2026-03） | Apache 2.0 | 支援 100 多種語言，能分辨說話、唱歌與音樂；作者自測的誤報率低於 Silero | [GitHub](https://github.com/FireRedTeam/FireRedVAD) |
| TEN VAD | **Apache 2.0＋附加限制** | 作者稱比 Silero 更快偵測到停頓；有瀏覽器版。授權禁止用於與 Agora 競爭的用途 | [GitHub](https://github.com/TEN-framework/ten-vad)、[授權](https://github.com/TEN-framework/ten-vad/blob/main/LICENSE) |
| vad（ricky0123） | ISC | 在瀏覽器執行 Silero，網頁版角色適用 | [GitHub](https://github.com/ricky0123/vad) |

### 3.2 第二層：語意斷句（話說完了沒）

使用者說「我想要…那個…」時會停頓，但還沒說完。只靠 VAD 會誤判，所以再用小模型判斷。

| 工具 | 規模與需求 | 授權 | 重點 | 來源 |
| --- | --- | --- | --- | --- |
| Smart Turn v3.2（Pipecat） | 8MB，CPU 可跑 | BSD-2-Clause | 直接聽聲音；23 種語言含中文；最容易導入 | [GitHub](https://github.com/pipecat-ai/smart-turn) |
| LiveKit TurnDetector | 內建於 livekit-agents | 程式 Apache 2.0；模型另採 LiveKit 自家授權，使用前確認 | 取代舊的純文字版外掛（已棄用）；分雲端與本機執行 | [GitHub](https://github.com/livekit/agents) |
| Fish Audio ATD（2026-12） | 約 4.9B，需約 9.3GB 顯示卡記憶體 | Fish Audio 社群授權 1.1 | 10 種語言含中文；一次判斷五種狀態（見 §4） | [Hugging Face](https://huggingface.co/fishaudio/realtime1-mini-atd)、[論文](https://arxiv.org/abs/2612.21921) |
| VoxTurn（2026-10） | 0.8B | 論文為 CC BY-NC-SA；權重授權待確認 | 以 Qwen3-ASR 為基礎；同時判斷是否為插話 | [論文](https://arxiv.org/abs/2610.21150) |
| TEN Turn Detection | 7B，只看文字 | Apache 2.0＋附加限制 | 中英文；可辨識使用者叫角色「等一下」 | [GitHub](https://github.com/TEN-framework/ten-turn-detection) |

**中文要特別測試**。VoxTurn 論文測量「使用者停頓 300 ms 時被誤切」的比例（越低越好，由 VoxTurn 作者測試）：

| 模型 | 中文誤切率 |
| --- | --- |
| LiveKit v1 | 20.6% |
| VoxTurn v1 | 22.9% |
| LiveKit v1-mini | 27.5% |
| Smart Turn v3.2 | 42.9% |

整理者建議：中文先用 Smart Turn 起步，並把等待時間調長一點；如果常被打斷，再換較大的模型。

## 4. 插話、附和與「邊想邊等」

Fish Audio ATD 的五種狀態是很實用的設計框架，不用它的模型也能照著做：

| 狀態 | 情況 | 角色該怎麼做 |
| --- | --- | --- |
| 接話或插話 | 使用者開始說話 | 立刻停止播放 |
| 附和 | 角色說話時，使用者只說「嗯嗯」 | 繼續說，不要停 |
| 可能說完 | 語意完整的停頓 | 先在背景產生回覆，暫不播放 |
| 又繼續說 | 使用者接著講 | 丟掉剛才的草稿 |
| 確定說完 | 短暫確認後沒有再開口 | 播放回覆 |

來源：[Fish Audio ATD 論文](https://arxiv.org/abs/2612.21921)

## 5. 回音：角色聽到自己

用喇叭時，麥克風會收到角色的聲音，角色就會被自己打斷。

| 做法 | 說明 |
| --- | --- |
| 戴耳機 | 最簡單、最可靠 |
| 瀏覽器內建回音消除 | 網頁版在取得麥克風時開啟 `echoCancellation` |
| WebRTC AEC3 | 桌面程式適用；例如 Hugging Face speech-to-speech 的 `--echo-cancellation` 就用它。角色說話時，使用者的音量也可能被壓低，效果受裝置、音量與房間影響 |
| 播放時關掉麥克風 | 最省事，但無法插話 |

來源：[speech-to-speech 回音消除說明](https://github.com/huggingface/speech-to-speech/blob/main/docs/echo-cancellation.md)

直播時還要把遊戲聲、背景音樂和麥克風分開收音，否則 VAD 會一直誤觸（整理者建議）。

## 6. 框架與現成專案

### 6.1 直接能用的虛擬角色

| 專案 | 語音對話能力 | 來源 |
| --- | --- | --- |
| Open-LLM-VTuber | 不戴耳機也能插話；角色可主動開口；ASR 可選 sherpa-onnx、FunASR 等 | [GitHub](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) |
| AIRI | 可在瀏覽器端辨識語音，支援多家 TTS | [GitHub](https://github.com/moeru-ai/airi) |
| AITuber OnAir | 偏直播互動，讀留言後用語音回應 | [GitHub](https://github.com/shinshin86/aituber-onair) |

### 6.2 自己組裝

| 工具 | 授權 | 重點 | 來源 |
| --- | --- | --- | --- |
| Pipecat | BSD-2-Clause | Python 框架，串接大量 ASR／LLM／TTS；內建 Smart Turn，並有「情緒標籤交給 TTS 演出」的範例 | [GitHub](https://github.com/pipecat-ai/pipecat) |
| LiveKit Agents | Apache 2.0 | 搭配自家 WebRTC 伺服器，可全部自架；適合多人同時連線 | [GitHub](https://github.com/livekit/agents) |
| Hugging Face speech-to-speech | Apache 2.0 | 一行指令在本機開始對話，並相容 OpenAI Realtime 協定。**預設 ASR 不支援中文**，要改用 Qwen3-ASR 或 Paraformer；官方相容性測試未涵蓋 Windows | [GitHub](https://github.com/huggingface/speech-to-speech) |
| RealtimeSTT／RealtimeTTS | Apache 2.0（各引擎另計） | Python 積木，可接多種引擎；RealtimeTTS 目前推薦 Qwen3-TTS | [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT)、[RealtimeTTS](https://github.com/KoljaB/RealtimeTTS) |
| sherpa-onnx | Apache 2.0 | 離線語音工具箱：ASR、TTS、VAD、喚醒詞、說話者辨識；支援手機、桌面與網頁 | [GitHub](https://github.com/k2-fsa/sherpa-onnx) |
| FastRTC | MIT | 用 Python 快速做出網頁語音介面 | [GitHub](https://github.com/gradio-app/fastrtc) |
| TEN Framework | **Apache 2.0＋附加限制** | 有 Live2D 語音助理範例。**授權禁止把框架放在使用者裝置上執行**，也不得與 Agora 競爭，本機桌面角色不適用 | [GitHub](https://github.com/TEN-framework/ten-framework)、[授權](https://github.com/TEN-framework/ten-framework/blob/main/LICENSE) |
| RealtimeVoiceChat | Apache 2.0 | 完整的本機語音聊天範例；原作者已停止主動維護，適合拿來學架構 | [GitHub](https://github.com/KoljaB/RealtimeVoiceChat) |
| xiaozhi-esp32-server（小智） | MIT | ESP32 實體裝置的後端，想做「桌上小夥伴」可參考 | [GitHub](https://github.com/xinnan-tech/xiaozhi-esp32-server) |

語音直出模型（Sophon-Realtime、Haru-4B、AmphionLive、GPT-Live、Gemini Live 等）見 [MODELS.zh-TW.md](MODELS.zh-TW.md) §9.4。

## 7. 建議組合（整理者建議，未實測）

依各專案標示的需求推估；同時執行多個模型時，記憶體要全部加總。

| 情境 | 組合 |
| --- | --- |
| 不想寫程式 | Open-LLM-VTuber 或 AIRI |
| 沒有 GPU | Silero VAD＋Smart Turn → SenseVoice（CPU）→ 雲端 LLM → edge-tts 或 RillTTS |
| 8GB 顯示卡 | ASR 放 CPU（SenseVoice）；LLM 與 TTS 擇一放本機，另一個用雲端 |
| 12～16GB 顯示卡 | 串接式：小型 LLM＋Qwen3-TTS 0.6B；或試語音直出的 Haru-4B |
| 24GB 顯示卡 | Hugging Face speech-to-speech（ASR 換成 Qwen3-ASR） |
| 台灣口音優先 | TTS 用 BlueMagpie-TTS；要即時對話需有 GPU |
| 最快做出原型、可接受雲端 | GPT-Live-1.2 或 Gemini 4 Live |

## 8. 與 Live2D、記憶整合（整理者建議）

| 時機 | Live2D | 記憶 |
| --- | --- | --- |
| 使用者說話中 | 視線看向使用者、偶爾點頭 | 不寫入 |
| 思考中 | 播放思考動作，掩蓋延遲 | 平行檢索長期記憶 |
| 角色說話 | 口型跟音訊，表情跟標籤 | 不寫入 |
| 被插話 | 停止口型，表情淡出到傾聽 | **只記錄實際播出的部分**，沒說出口的不能當成說過 |
| 一輪結束 | 回到待機 | 背景萃取事實（規格 §3） |

- **ASR 會聽錯**：聽錯的內容寫進記憶，就成了錯誤事實。辨識信心低時先放進暫存區，等使用者再次提到才升格（規格 §9.2）。
- **語氣也是資訊**：SenseVoice 會附情緒標籤，可用來決定角色表情，但不要把推測的情緒存成使用者的事實。
- **多人連動**：先分辨說話者再寫記憶，避免把來賓說的話記到主人身上。

## 9. 隱私與權利

- **麥克風常開**：要讓使用者看得出來正在收音，並提供靜音鍵；同房間的人也會被錄到。
- **雲端 ASR 或語音模型**會把聲音送到第三方。聲音屬於個人資料，使用前要告知。
- **API 金鑰**放在伺服器端，不要寫進網頁。
- **直播收錄他人聲音**前先取得同意；複刻聲音的規則見 [MODELS.zh-TW.md](MODELS.zh-TW.md) §9.5。

## 10. 實測清單

1. 用喇叭播放角色說話，看它會不會打斷自己。
2. 說一句中間停頓 1 秒的話，看它會不會搶話。
3. 角色說話時說「嗯嗯」，看它會不會誤停。
4. 角色說到一半插話，再問「你剛剛說到哪」，看它記得的是不是實際說出口的部分。
5. 說出中英夾雜的句子與人名，檢查辨識結果。
6. 連續聊 20 分鐘，記錄延遲有沒有越來越長。
