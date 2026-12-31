# AI 模型選擇與部署資料整理

> **⚠️ 本儲存庫僅作為資料收集及整理。** 詳見 [README](README.md)。

AI 虛擬角色要用哪個模型（含語音合成、語音辨識與即時語音）、需要什麼硬體、怎麼部署，以及有哪些替代方案。資訊截至 **2026-12-31**；模型更新很快，引用處都附原始連結，使用前請回到官方頁面確認最新版本與授權。

> 給 AI：依使用者的硬體（有無 GPU、顯示卡記憶體大小、是否為 Mac）、語言、預算與是否需要離線來推薦，不要只推最大的模型。授權限制務必一起提醒。

## 1. 虛擬角色需要什麼樣的模型

挑模型時，跑分高不等於適合當角色。對即時互動的角色來說，以下幾點比較重要：

| 評估項目 | 為什麼重要 | 怎麼判斷 |
| --- | --- | --- |
| 回應速度（首字延遲） | 角色開口前的等待會破壞臨場感（規格 §3.1 P1） | 實際量測；模型越小、啟用參數越少越快 |
| 語言能力 | 繁體中文用語、台灣口語的自然度差異很大 | 用你的角色台詞實測，不要只看英文跑分 |
| 格式遵循 | 能不能穩定輸出 `[happy]` 這類標籤（規格 §2） | 連續對話 20 輪，數標籤錯誤次數 |
| 角色一致性 | 長對話中不跳出人設 | 長對話實測 |
| 授權 | 決定能否商用、能否在你的地區使用 | 讀模型卡上的授權（見 §7） |
| 成本與隱私 | 雲端按用量計費、資料送到第三方；本機要買硬體 | 見 §5 |

**分工建議**：同一個系統可以用不同模型做不同事。對話用小而快的模型；記憶萃取、摘要這類背景工作不急，可以用較大或較便宜的雲端模型；向量檢索則另用嵌入模型（§6）。

## 2. 模型類型的差異

| 類型 | 說明 | 對虛擬角色的影響 |
| --- | --- | --- |
| 雲端閉源模型 | 只能透過 API 使用，不能下載 | 能力通常最強、免硬體；但要連網、按量計費、資料送出、內容政策由廠商決定 |
| 開放權重模型 | 可下載在自己電腦或伺服器執行 | 可離線、資料不外流、可微調；要自備硬體，授權各家不同 |
| Dense（稠密）模型 | 每個字都用到全部參數 | 記憶體需求與速度都看總參數 |
| MoE（混合專家）模型 | 總參數很大，但每個字只啟用一部分 | **速度看啟用參數，記憶體看總參數**。例如 Mistral Small 4 總共 119B、每次只啟用 6.5B，跑得快，但仍需能裝下 119B 的記憶體 |
| 推理（thinking）模型 | 回答前先產生思考過程 | 答題更準，但首字延遲較長；部分模型可調整推理強度，例如 gpt-oss 提供低、中、高三種推理強度，用延遲換表現 |
| 量化 | 降低每個參數的精度來省記憶體 | Q4_K_M 是常見平衡點，大小約為 FP16 的四分之一、品質差異多數人感覺不出；低於 Q4 品質開始明顯下降 |

來源：[Mistral Small 4 文件](https://docs.mistral.ai/models/mistral-small-4-0-26-03.md)、[OpenAI gpt-oss 介紹](https://openai.com/index/introducing-gpt-oss/)、[VRAM 估算說明（Flavio Copes）](https://flaviocopes.com/llm-vram-requirements/)

## 3. 開放權重模型一覽（2026-12）

| 模型 | 規模 | 授權 | 適合 | 來源 |
| --- | --- | --- | --- | --- |
| Gemma 4 | E2B、E4B（裝置端）、12B、26B A4B（MoE）、31B | Apache 2.0 | 從手機到單張顯示卡都有對應尺寸；31B 曾列 Arena 開放模型第 3 名；截至 2026-12-28 尚無 Gemma 5 | [Google 部落格](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)、[近況（BetterClaw）](https://www.betterclaw.io/blog/gemma-4-vs-qwen-3-5)、[版本紀錄](https://ai.google.dev/gemma/docs/releases) |
| Qwen3.8-27B | 27B（Dense、多模態） | Apache 2.0 | 單張工作站顯示卡；中文能力強 | [阿里雲公告](https://www.alibabacloud.com/blog/alibaba-unveils-qwen3-8-27b-and-releases-weights-of-qwen3-8-flagship-model_603463) |
| Qwen4-35B-A3B（2026-12） | 35B 總、3B 啟用（MoE），1M 上下文、可看圖 | Apache 2.0 | Qwen 4 系列第一個開放權重；4-bit 檔約 37GB，需 48GB 顯示卡或 64GB Mac。27B 版截至 12-06 尚未釋出 | [VDF AI](https://vdf.ai/resources/local-llm/)、[Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026) |
| Muse Glimmer 30B（Meta，2026-08） | 30B Dense（含視覺），131K 上下文 | Apache 2.0 | Meta 在 Llama 4 之後的開放模型；4-bit 約 18GB，單張 24GB 顯示卡可跑 | [Artificial Analysis](https://artificialanalysis.ai/articles/muse-glimmer) |
| Qwen3.8-2.4T-A95B | 2.4T（MoE） | 自訂授權（年營收逾 5000 萬美元的 AI 服務業者須另取授權） | 需要叢集，個人不適用 | [授權說明（SQ Magazine）](https://sqmagazine.co.uk/qwen3-8-open-weights-two-licenses/) |
| gpt-oss-20b | 21B 總、3.6B 啟用（MoE） | Apache 2.0 | 16GB 記憶體可跑；推理強度可調 | [OpenAI](https://openai.com/index/introducing-gpt-oss/)、[模型卡](https://huggingface.co/openai/gpt-oss-20b) |
| gpt-oss-120b | 單張 80GB GPU | Apache 2.0 | 伺服器級 | [Hugging Face 介紹](https://huggingface.co/blog/welcome-openai-gpt-oss) |
| Mistral Small 4 | 119B 總、6.5B 啟用（MoE），256K 上下文 | Apache 2.0 | 速度快但記憶體需求大 | [Mistral 文件](https://docs.mistral.ai/models/mistral-small-4-0-26-03.md) |
| DeepSeek V4-Flash | 284B 總、13B 啟用（MoE），1M 上下文 | MIT | 多 GPU 伺服器；也有便宜 API | [V4 發布報導（NYU Shanghai RITS）](https://rits.shanghai.nyu.edu/ai/deepseek-releases-v4-open-source-1-6t-moe-with-1m-context) |
| DeepSeek V4.1-Flash（2026-09） | 552B 總、輸出時 16B 啟用（MoE），1M 上下文、可看圖 | MIT | V4-Flash 的後繼；個人硬體跑不動，適合用 API | [NVIDIA 模型頁](https://docs.api.nvidia.com/nim/reference/nvidia-deepseek-v4_1-flash-1) |
| Llama 4 Scout | 109B 總、17B 啟用（MoE） | Llama 4 社群授權（有限制，見 §7） | 生態系成熟 | [Meta 授權](https://developer.meta.com/ai/llama4/license/) |
| Breeze 系列（聯發創新基地） | Breeze 2 基於 Llama 3.2；Breeze 3 系列 2026 年發布，含台語能力與 Breeze ASR 26 | Breeze 2 為 Llama 3.2 社群授權 | 針對繁體中文與台灣在地 | [MR-Models](https://github.com/mtkresearch/MR-Models)、[Breeze 2 論文](https://arxiv.org/abs/2501.13921) |

**小模型（只有 CPU 或 8GB 記憶體）**：一份 2026-12-01 的純 CPU 筆電測試中，Granite 4.2 3B、Ministral 3 3B 等 3B 以下模型表現領先，見 [Second Talent 測試](https://www.secondtalent.com/resources/open-weight-llms/)。這類模型能聊天，但角色一致性與標籤遵循會明顯較弱。

## 4. 硬體需求

### 4.1 估算公式

```
所需記憶體 ≈ 參數量（B）× 每參數位元組 ＋ KV 快取 ＋ 額外開銷（10～30%）
```

| 精度 | 每 10 億參數約需 |
| --- | --- |
| FP16／BF16 | 2 GB |
| 8-bit | 1 GB |
| 4-bit（GGUF Q4_K_M 等實際檔案） | 0.5～0.6 GB |

- **KV 快取**隨對話長度增加；長對話與記憶注入會吃掉大量記憶體，小顯示卡尤其明顯。
- **Mac（Apple Silicon）**：統一記憶體約 72% 可給 GPU 使用，例如 64GB 的 Mac 約有 46GB 可用。
- MoE 模型一律用**總參數**估算記憶體。
- **公式也有例外**：Qwen4-35B-A3B 另帶約 20B 的 n-gram 表，4-bit 檔實際約 37GB，遠大於公式算出的 20GB 左右。下載前先看檔案大小。來源：[Proje Defteri](https://projedefteri.com/en/blog/best-local-llm-for-coding/)

來源：[Contabo VRAM 指南](https://contabo.com/blog/how-much-vram-for-llm/)、[Flavio Copes](https://flaviocopes.com/llm-vram-requirements/)、[Spheron（實際檔案約 0.6 位元組／參數）](https://spheron.network/blog/gpu-memory-requirements-llm/)

### 4.2 依硬體建議（以 Q4 量化估算）

| 你的硬體 | 可以跑 | 建議 |
| --- | --- | --- |
| 只有 CPU、8～16GB 記憶體 | 1B～4B 模型 | 能動但慢；建議改用雲端 API 或加 GPU |
| 8GB 顯示卡（RTX 4060 等） | 7B～8B | 入門可用；記憶萃取建議交給雲端 |
| 12～16GB 顯示卡 | 12B～14B；gpt-oss-20b | 個人虛擬角色的甜蜜點 |
| 24GB 顯示卡（RTX 3090／4090） | 約 27B～31B（Gemma 4 31B、Qwen3.8-27B、Muse Glimmer 30B） | 中文品質與速度兼顧 |
| Mac 32～64GB | 視可用記憶體約 20B～30B 級 | 用 MLX 或 LM Studio 效能較好 |
| 48GB 顯示卡或 64GB Mac | Qwen4-35B-A3B | 啟用參數只有 3B，速度快、上下文長 |
| 80GB 伺服器 GPU | gpt-oss-120b | 多人服務 |

上表依 §4.1 公式與 [各級顯示卡實測整理（DEV）](https://dev.to/maxvyaznikov/how-much-vram-do-you-actually-need-to-run-llms-locally-2604)、[Hugging Face 依硬體推薦](https://huggingface.co/blog/daya-shankar/open-source-llm-models-to-run-locally) 估算，實際仍依上下文長度而定。

注意：TTS（如 GPT-SoVITS）與 ASR 也要佔 GPU 記憶體，全部放同一張卡時要一起算進去。

## 5. 部署方法

### 5.1 本機執行工具

| 工具 | 特色 | 適合 | 授權 |
| --- | --- | --- | --- |
| [Ollama](https://ollama.com) | 一行指令安裝與下載模型；提供 OpenAI 相容 API | 個人開發（原型預設） | MIT |
| [LM Studio](https://lmstudio.ai) | 圖形介面、內建模型瀏覽器、本機 OpenAI 相容伺服器 | 不想用指令列的人 | 專有軟體，個人與商業免費使用 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Ollama 與 LM Studio 底層的推論引擎；支援 CPU、CUDA、Metal、ROCm、Vulkan | 想要完全掌控、或只有 CPU | MIT |
| [vLLM](https://github.com/vllm-project/vllm) | 為 GPU 多人服務設計，吞吐量遠高於 Ollama | 同時服務多位觀眾 | Apache 2.0 |
| [MLX](https://github.com/ml-explore/mlx) | Apple Silicon 專用 | Mac 使用者 | MIT |

Ollama 和 LM Studio 底層都是 llama.cpp，三者之間的選擇主要是使用體驗的差異。一份單張 A100 的測試中，vLLM 峰值吞吐量約 793 tok/s，Ollama 約 41 tok/s；但差距只在多人同時使用時才明顯。

來源：[Ollama vs vLLM（aifoss）](https://dev.to/jovan_chan_9500711396d4e6/ollama-vs-vllm-2026-56mf)、[五種執行環境比較（Digital Applied）](https://www.digitalapplied.com/blog/run-local-llms-ollama-vs-lm-studio-vs-vllm-2026-guide)、[LM Studio 授權（aifoss）](https://dev.to/jovan_chan_9500711396d4e6/llamafile-vs-ollama-vs-lm-studio-easiest-local-llm-2026-kan)、[引擎授權比較](https://dev.to/agdex_ai/5-best-open-source-llm-inference-engines-in-2026-vllm-vs-ollama-vs-llamacpp-5a0p)

### 5.2 接上本 repo 原型

原型使用 OpenAI 相容 API，只要改三個環境變數就能換後端：

| 後端 | `LLM_BASE_URL` | `LLM_MODEL` 範例 |
| --- | --- | --- |
| Ollama | `http://localhost:11434/v1` | `ollama pull` 下載的模型名稱 |
| LM Studio | `http://localhost:1234/v1`（預設埠，可在設定中修改） | LM Studio 顯示的模型名稱 |
| vLLM | `http://localhost:8000/v1` | 啟動時指定的模型，例如 `openai/gpt-oss-20b` |
| OpenRouter（雲端） | `https://openrouter.ai/api/v1` | `供應商/模型`，例如 `openai/gpt-oss-20b` |
| 其他雲端 API | 依各家文件 | 依各家文件 |

`LLM_API_KEY`：本機工具隨便填即可；雲端服務填各自的金鑰。**金鑰不要寫進程式碼或上傳 GitHub**，`.gitignore` 已排除 `.env`。

[OpenRouter](https://openrouter.ai/developers) 用一個 OpenAI 相容端點提供 80 多家供應商、600 多個模型，並支援自動備援，適合正式決定前先比較多個模型。

## 6. 嵌入模型（記憶檢索用）

原型目前用簡單的字元比對；要升級成語意檢索時可選：

| 模型 | 規模 | 上下文 | 授權 | 備註 |
| --- | --- | --- | --- | --- |
| BGE-M3 | 約 568M | 8,192 | MIT | 多語、成熟 |
| Qwen3-Embedding | 0.6B～8B | 32,768 | Apache 2.0 | 中文檢索表現強，可依硬體選尺寸 |
| EmbeddingGemma | 300M | 2,048 | Gemma 條款 | 很小，適合裝置端 |

來源：[SurrealDB 嵌入模型比較](https://surrealdb.com/blog/embedding-models-comparison)、[Qwen3 Embedding 論文（含 C-MTEB 中文評測）](https://arxiv.org/abs/2506.05176)

## 7. 授權與風險

「開放權重」不等於「開源」，授權差異很大：

| 授權類型 | 例子 | 重點 |
| --- | --- | --- |
| Apache 2.0／MIT | Gemma 4、Qwen3.8-27B、Qwen4-35B-A3B、Muse Glimmer、gpt-oss、Mistral Small 4、DeepSeek V4／V4.1 | 可商用、可修改、可再散布（仍須遵守授權條件） |
| 自訂社群授權 | Llama 4 | 月活躍用戶超過 7 億須向 Meta 申請授權；歐盟境內的個人與公司不得使用多模態模型 |
| 自訂商用門檻 | Qwen3.8-2.4T | 年營收逾 5000 萬美元的 AI 服務業者須另取授權 |
| 研究用授權 | 部分模型（例如 Qwen-Image-2.1） | 不可商業部署 |

其他風險：
- **同一家廠商、不同尺寸可能授權不同**，每個模型都要看自己的模型卡。
- **衍生模型繼承原授權**：例如 Breeze 2 基於 Llama 3.2，因此使用 Llama 3.2 社群授權。
- **資料與內容立場**：DeepSeek 是中國公司，使用其雲端 API 時資料受中國法規管轄；敏感資料可改為本機執行開放權重版本。有報導指出部分模型在政治敏感話題上的回答會偏向特定立場，角色若會談到時事請先實測。
- **雲端內容政策**：閉源 API 的內容規範由廠商決定，角色扮演內容可能被拒絕或過濾。

來源：[Llama 4 授權](https://developer.meta.com/ai/llama4/license/)、[Llama 歐盟限制 FAQ](https://developer.meta.com/ai/faq/)、[Qwen3.8 雙授權](https://sqmagazine.co.uk/qwen3-8-open-weights-two-licenses/)、[Qwen-Image-2.1 研究授權（Tech Insider）](https://tech-insider.org/qwen-image-2-1-7b-open-weight-alibaba-2026/)、[DeepSeek 資料法規（ClickUp）](https://clickup.com/learn/?p=72023)、[DeepSeek 審查報導（BankInfoSecurity）](https://www.bankinfosecurity.com/deepseek-upgrade-edges-model-closer-to-ais-frontline-a-28562)

## 8. 替代方案與建議組合

| 情境 | 對話模型 | 記憶萃取／摘要 | 嵌入 | 執行方式 |
| --- | --- | --- | --- | --- |
| 沒有 GPU、預算有限 | 雲端便宜模型 | 同一個雲端模型 | 雲端嵌入或 BGE-M3（CPU） | OpenRouter 或各家 API |
| 8GB 顯示卡、重視隱私 | 7B～8B（Q4） | 同一個本機模型 | BGE-M3 | Ollama |
| 12～16GB 顯示卡 | gpt-oss-20b 或 Gemma 4 12B | 同一個本機模型 | Qwen3-Embedding-0.6B | Ollama 或 LM Studio |
| 24GB 顯示卡、要繁中品質 | Gemma 4 31B 或 Qwen3.8-27B | 同一個本機模型 | Qwen3-Embedding | Ollama 或 llama.cpp |
| 直播、多位觀眾同時互動 | 開放權重中型模型 | 獨立的背景模型 | Qwen3-Embedding | vLLM |
| 混合式 | 本機小模型（快、私密） | 雲端大模型（萃取品質較好） | 本機 | 本機＋雲端 |

**混合式的注意事項**：記憶萃取送到雲端，代表使用者說過的話會離開本機。若主打隱私，請在使用說明中告知，或全部留在本機。

## 9. 語音模型（TTS、ASR、即時語音）

虛擬角色的「聲音」通常比對話模型更影響第一印象，授權陷阱也更多：**很多開源 TTS 的程式碼可商用，但模型權重不行**。

### 9.1 雲端語音合成

| 服務 | 特色 | 計費（2026，以官方頁為準） | 注意 | 來源 |
| --- | --- | --- | --- | --- |
| 火山引擎「豆包語音」（字節跳動） | **Seed TTS 3.0（2026-12-01）**：80 多種情緒標籤、1000 多個官方音色、100 多種語言與 17 種中文方言，數秒錄音即可複刻。前一代 2.0 仍可依多輪語境調整語氣；另有音頻生成模型 Seed-Audio 1.0 | 3.0 約每百萬字元 20 美元；2.0 資源包 10 萬字 28 元人民幣，複刻音色另收費 | 主要服務中國大陸；國際版為 BytePlus「Seed Speech」；資料受中國法規管轄 | [3.0 發布（品玩）](https://www.pingwest.com/w/320114)、[3.0 價格（瑞財經）](https://m.rccaijing.com/news-7534089156814370293.html)、[計費說明](https://docs.volcengine.com/docs/6561/1359370?lang=zh)、[文件中心](https://www.volcengine.com/docs/6561)、[BytePlus](https://docs.byteplus.com/docs/byteplusvoice/TTS_Product_Overview) |
| Gemini 3.8 Flash TTS／Flash-Lite TTS（Google） | 整段語氣用文字描述，笑聲、嘆氣用 `<laugh>`、`<sigh>` 標籤插入；語言清單含繁體中文；支援串流、聲音複刻（須附本人同意錄音）與文字設計聲音 | 有免費層。付費自 2027-01-01 起：輸入每百萬 token 1 美元，輸出 Flash 18 美元、Flash-Lite 12 美元（2026 年底前為半價） | **免費層的內容會被用來改進產品**；文件沒寫是否為台灣口音，要自己試聽；一次最多 2 位說話者 | [語音文件](https://ai.google.dev/gemini-api/docs/speech-generation)、[價格](https://aistudio.google.com/docs/pricing) |
| ElevenLabs v4／v4 Turbo（2026-09） | 行內標籤可疊加，控制情緒、停頓與音效；90 多種語言，官方稱中文、粵語、日語進步最多；10 秒音檔可複刻 | v4 每百萬字元 80 美元，Turbo 40 美元 | Turbo 推論延遲中位數約 100 ms，適合即時對話；v4 不再支援 SSML | [官方](https://elevenlabs.io/blog/eleven-v4)、[The Decoder](https://the-decoder.com/elevenlabs-new-v4-speech-model-makes-ai-voices-more-expressive-and-consistent/)、[Unite.AI](https://www.unite.ai/?p=474906) |
| MiniMax Speech 2.8（2026-01） | 文字中直接寫 `(laughs)`、`(sighs)` 等語氣標籤；40 種語言；約 10 秒音檔可複刻 | HD 每百萬字元 100 美元，Turbo 60 美元 | 語氣標籤只有 2.8 系列支援 | [API 文件](https://platform.minimax.io/docs/api-reference/speech-t2a-http.md)、[invideo 整理](https://invideo.io/blog/minimax-ai-voice-models/) |
| 阿里雲百炼 | 提供 CosyVoice、Qwen-TTS 等模型的雲端版本與聲音複刻，10～20 秒樣本即可複刻；有北京與新加坡區域 | 依官方 | 部分模型與複刻功能只在北京區域 | [聲音複刻文件](https://help.aliyun.com/zh/model-studio/voice-replica-1/) |

**即將停用的 OpenAI 語音模型**（[官方棄用頁](https://developers.openai.com/api/docs/deprecations)，2026-12-30 版本）。現有專案若用到，要先換掉：

| 模型 | 停用日 | 官方建議替代 |
| --- | --- | --- |
| `tts-1`、`tts-1-hd`、`gpt-4o-mini-tts` | **2027-01-06** | `gpt-realtime-2.1-mini`；`tts-1` 系列不能沿用 `/v1/audio/speech`，須改接 Realtime API |
| `gpt-realtime`、`gpt-realtime-mini`、`gpt-audio`、`gpt-audio-mini` | 2027-01-20 | `gpt-realtime-2.1`、`gpt-realtime-2.1-mini`、`gpt-audio-1.5` |
| `whisper-1`、`gpt-4o-transcribe` 系列 | 2027-02-26 | `gpt-live-transcribe` 或 `gpt-transcribe` |
| `gpt-realtime-2`、`gpt-live-1` | 2027-06-01 | `gpt-realtime-2.1`、`gpt-live-1.1` |

停用的是 OpenAI 的雲端 API；自己下載執行的開源 Whisper（例如 faster-whisper）不受影響。

### 9.2 開源語音合成（重點看「權重授權」）

| 模型 | 規模 | 權重授權 | 可商用 | 特色 | 來源 |
| --- | --- | --- | --- | --- | --- |
| Kokoro-82M | 82M | Apache 2.0 | 是 | 很小、CPU 可跑；不支援聲音複刻 | [AssemblyAI 授權整理](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| Qwen3-TTS | 0.6B、1.7B | Apache 2.0 | 是 | 10 種語言、3 秒複刻、串流首包最低約 97ms | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech)、[Bitdoze](https://www.bitdoze.com/best-open-source-tts/) |
| **BlueMagpie-TTS 藍鵲**（OpenFormosa，2026-06） | 下載約 8GB | Apache 2.0；**內附語者向量僅限研究** | 是，但須換成自己有權使用的聲音 | 專為台灣華語與中英夾雜設計；48 kHz、可串流與複刻。CPU 可跑但比即時慢（RTF 約 2.5）；Windows 未經測試 | [GitHub](https://github.com/OpenFormosa/BlueMagpie-TTS) |
| VoxCPM2（OpenBMB，2026-04） | 2B，約 8GB 顯示卡記憶體 | Apache 2.0 | 是 | 30 種語言＋9 種中文方言（含閩南話）；可用文字設計聲音；48 kHz | [GitHub](https://github.com/OpenBMB/VoxCPM) |
| FireRedTTS3（2026-08） | — | Apache 2.0 | 是 | 24 種語言＋21 種中文方言（含閩南話）；可用文字設計聲音、修改已生成的語音 | [GitHub](https://github.com/FireRedTeam/FireRedTTS3) |
| Ming-3.0-tts-0.5B（2026-10） | 主幹 0.5B | MIT | 是 | 7 種語言＋四川話、粵語；14 種行內語氣標籤（笑、嘆氣等） | [GitHub](https://github.com/inclusionAI/Ming-3.0-tts) |
| MOSS-TTS v1.5（2026-05） | 8B；另有約 100M 的 Nano | Apache 2.0 | 是 | 31 種語言、行內停頓標記；量化後 8B 可放進 8GB 顯示卡，Nano 用 4 核 CPU 就能串流 | [GitHub](https://github.com/OpenMOSS/MOSS-TTS)、[awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |
| CuteTTS（OPPO，2026-08） | 約 230M | Apache 2.0 | 是 | 中英法德西；RTX 4090 首段音訊約 40 ms；CPU 與 Apple 晶片可跑 | [GitHub](https://github.com/OPPO-Mente-Lab/CuteTTS) |
| RillTTS（原名 LeanTTS，2026-12） | 58M | Apache 2.0（隨附的 RedAE 元件另有授權） | 是 | 中英、可複刻；只用 CPU 4 執行緒，首段音訊中位數約 172 ms | [GitHub](https://github.com/11Jo17e/RillTTS) |
| CosyVoice 3 | 0.5B | Apache 2.0 | 需留意：模型卡附學術用途聲明 | 9 種語言＋18 種中文方言、雙向串流 | [Cekura 授權逐一檢查](https://www.cekura.ai/blogs/open-source-tts) |
| Chatterbox（Resemble AI） | 0.5B；Nano 110M | MIT | 是 | **2026-08 起停止維護**，只保留封存；最後版本為 Multilingual V3 | [GitHub](https://github.com/resemble-ai/chatterbox) |
| ZONOS3-Mini（2026-11） | 100M 啟用參數 | Apache 2.0 | 是 | 即時聲音複刻、可控風格 | [CASRAI 報導](https://casrai.org/news/zyphra-zonos3-mini-open-source-tts-2026) |
| IndexTTS-2.5（嗶哩嗶哩，2026-08） | 約 0.8B | 嗶哩嗶哩模型使用授權 | 是；月活躍用戶逾 1 億或年營收逾 10 億人民幣須另取授權 | 中英日西阿 5 種語言；情緒與音色分開控制、語速 0.5～2 倍、可用拼音指定發音；比 IndexTTS-2 快。授權另禁止用來改進其他商用 AI 模型 | [GitHub](https://github.com/index-tts/index-tts)、[授權](https://github.com/index-tts/index-tts/blob/main/LICENSE)、[論文](https://arxiv.org/abs/2601.03888) |
| Fish Audio Drama 3（2026-10） | 35B 總、3B 啟用（MoE） | Fish Audio 社群授權 1.0 | 有條件：年營收 50 萬美元以下；不得對外提供託管服務 | 偏「演戲」：多角色場景、可像導演一樣逐輪修改；笑、哭、低語更明顯；約 80 種語言 | [GitHub](https://github.com/fishaudio/fish-speech)、[授權](https://github.com/fishaudio/fish-speech/blob/main/LICENSE) |
| Fish Audio S2-Pro（前一代） | 4B | Fish Audio 研究授權 | 否（須另洽商用授權） | 80 多種語言、行內標籤控制語氣；消費級顯示卡可部署 | [GitHub](https://github.com/fishaudio/fish-speech) |
| Breeze TTS 2（BreezeBlue，2026-08） | 3B，建議 12GB 以上顯示卡 | 研究與非商用授權（輸出的語音也受限） | 否 | 中英；用自然語言指定聲音與語氣，中文語氣寫 `[笑]`。**與聯發創新基地的 Breeze 系列無關** | [GitHub](https://github.com/breezeblue-ai/breeze-tts) |
| F5-TTS | — | CC-BY-NC-4.0 | 否 | 聲音複刻熱門，但權重不可商用 | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| XTTS-v2 | — | Coqui Public Model License | 否 | 17 種語言、6 秒複刻 | [AssemblyAI](https://www.assemblyai.com/blog/free-open-source-text-to-speech) |
| Voxtral TTS（Mistral） | — | CC BY-NC 4.0 | 否 | 3 秒複刻 | [Pinggy 排行](https://pinggy.io/blog/best_open_source_self_hosted_text_to_speech_models/) |
| BreezyVoice 26（聯發創新基地） | 基於 CosyVoice 2 | 未宣布開源（可在 Breeze AI LINE 官方帳號體驗） | — | 台語語音合成；前一代 BreezyVoice 為台灣口音中文 | [聯發科部落格](https://www.mediatek.com/zh-tw/tek-talk-blogs/mediatek-research-breeze-3)、[工商時報](https://www.ctee.com.tw/news/20260304701327-430201) |

GPT-SoVITS（MIT，已推出 V5：不微調也更像原聲、高頻雜訊更少）與 edge-tts 見 `RESOURCES.zh-TW.md`。新模型持續出現，可追蹤 [awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) 清單。

### 9.3 語音辨識補充

- **Breeze ASR 26**（聯發創新基地，已開源）：以 Whisper 為基礎、約 1 萬小時台語合成語音訓練，能辨識國台語夾雜的日常對話。[來源](https://www.mediatek.com/zh-tw/tek-talk-blogs/mediatek-research-breeze-3)
- **其他支援中文的新模型**：

| 模型 | 規模 | 授權 | 重點 | 來源 |
| --- | --- | --- | --- | --- |
| Qwen3-ASR（2026-01） | 0.6B、1.7B | Apache 2.0 | 30 種語言＋22 種中文方言，可串流；另附 ForcedAligner，能標出每個字的時間 | [GitHub](https://github.com/QwenLM/Qwen3-ASR) |
| Fun-ASR-Nano | — | Apache 2.0 | 中（含方言與口音）、英、日；MLT-Nano 支援 31 種語言；CPU 可跑 | [GitHub](https://github.com/QwenAudio/Fun-ASR) |
| SenseVoice | Small | FunASR 模型授權 1.1 | 中、粵、英、日、韓，附情緒與聲音事件標籤；**官方已明文允許商用**，須標註出處；新增瀏覽器版與免裝 Python 的 Windows 工具 | [GitHub](https://github.com/QwenAudio/SenseVoice)、[授權說明](https://github.com/QwenAudio/SenseVoice/blob/main/MODEL_LICENSE.md) |
| VibeVoice-ASR-Streaming（Microsoft，2026-09） | 約 8.7B | MIT | 10 種語言含中文；即時標出「誰說了什麼」，適合多人連動 | [Hugging Face](https://huggingface.co/microsoft/VibeVoice-ASR-Streaming-7B)、[awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |
| Cohere Transcribe 2（2026-12） | 2B | Apache 2.0 | 14 種語言含中文，附逐字時間 | [Hugging Face](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)、[awesome-ai-voice](https://github.com/wildminder/awesome-ai-voice) |

逐字時間戳可拿來對齊 Live2D 口型（規格 §2.2 的進階口型做法）；這是整理者的推論，尚未實測。

### 9.4 即時語音對話（Speech-to-Speech）

新一代模型直接「聽聲音、回聲音」，不經過文字，延遲更低、能邊聽邊說（全雙工）：

| 模型 | 類型 | 說明 | 來源 |
| --- | --- | --- | --- |
| Sophon-Realtime v2（Adventists AI，2026-12） | 開放權重，29B，Apache 2.0 | 邊說邊想的全雙工模型；中英完整支援、可複刻聲音與呼叫工具。4-bit 需 32GB 顯示卡，Mac 約 23GB；前一代另有 4B 版，可在 24GB 顯示卡或 16GB Mac 執行 | [GitHub](https://github.com/adventists-ai/sophon-realtime)、[論文](https://arxiv.org/abs/2612.12517) |
| Haru-4B（Higurashi AI，2026-11） | 開放權重，4B，Apache 2.0 | 用文字卡設定角色、短音檔設定聲音，並**同時輸出語音與文字**；9 種語言含中文；約 12GB NVIDIA 顯示卡。屬研究用基礎模型 | [GitHub](https://github.com/higurashi-ai/Haru) |
| AmphionLive-1.0（2026-12） | 開放權重，0.6B～9B，Apache 2.0 | 可隨時打斷、能呼叫工具；1.7B 組合約需 16GB 顯示卡記憶體 | [GitHub](https://github.com/AmphionTeam/AmphionLive)、[論文](https://arxiv.org/abs/2612.13684) |
| NemotronLabs VoiceChat（NVIDIA） | 開放權重，11B | 2026-08 發布，發布時是第一個能在對話中呼叫工具的開放全雙工模型 | [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/nvidia-releases-nemotronlabs-voicechat-an-open-full-duplex-voice-model)、[論文](https://arxiv.org/abs/2609.21967) |
| GPT-Live-1.2（OpenAI，2026-12-18） | 雲端 | 全雙工語音，並能同時看影像；API 已開放，中文新增音色；複雜推理會轉交後端文字模型。`gpt-realtime-2` 將於 2027-06-01 停用（見 §9.1） | [OpenAI](https://openai.com/sv-SE/index/introducing-gpt-live-1-2/) |
| Gemini 4 Live（Google） | 雲端 | 有免費層（內容會用於改進產品）；付費語音輸入每分鐘 0.005 美元、輸出 0.018 美元 | [價格](https://aistudio.google.com/docs/pricing) |
| 豆包實時語音模型 3.0（Seeduplex） | 雲端 | 原生全雙工，能判斷何時該聽、何時該說，對話中可呼叫工具；API 於 2026-06-18 開放邀測 | [同花順轉載官方公告](https://news.10jqka.com.cn/20260618/c677581210.shtml)、[文件中心](https://www.volcengine.com/docs/6561) |
| Qwen-Audio-Realtime | 雲端 | 阿里雲百炼的即時語音對話模型，可用複刻音色 | [阿里雲文件](https://help.aliyun.com/zh/model-studio/recording-guide) |

**對本規格的影響**：規格的表情標籤（§2）與記憶萃取（§3）都依賴「文字」。改用語音直出的模型時，需要另外取得對話文字稿（Haru-4B 這類會同時輸出文字的模型可直接取用，否則另跑 ASR），才能產生 `[happy]` 標籤和寫入記憶。延遲要求極高才考慮語音直出；否則「ASR → LLM → TTS」串接式架構較好控制。

斷句、插話、回音消除與串接框架，見 [VOICE-CHAT.zh-TW.md](VOICE-CHAT.zh-TW.md)。

### 9.5 聲音的權利

- **只複刻你有權使用的聲音**：本人錄音或取得聲音提供者的書面同意；不要複刻名人、配音員或其他 VTuber 的聲音。
- **雲端平台有自己的複刻協議**：例如火山引擎有「聲音複刻協議」與生成式模型服務條款，阿里雲的複刻音色需通過審核。
- **權重不可商用的模型**，產生的聲音拿去直播營利也可能違反授權。
- 詳見 repo 的 `NOTICE.md`。

## 10. 實測建議

模型排名每月都在變，比起照抄別人的推薦，更可靠的做法是：

1. 準備 20 句你的角色會遇到的對話，包含閒聊、提到過去的事、需要表情的情境。
2. 換不同模型各跑一次，記錄首字延遲、標籤錯誤次數、繁中用語是否自然、有沒有跳出人設。
3. 再挑 2～3 個候選用一週的真實對話比較。
4. 記憶品質可用 [LoCoMo](https://github.com/snap-research/locomo) 或 [LongMemEval](https://github.com/xiaowu0162/LongMemEval) 評測（見 `RESOURCES.zh-TW.md`）。
