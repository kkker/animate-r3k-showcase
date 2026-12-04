# 04｜遠端 TTS 與 Remote SVG Animator MCP

這個專案原本只打算練習 Agent 與 Workflow。開發用的 Mac 是 macOS 12、8GB 記憶體，跑 TTS 和逐格出圖都不夠，所以把這兩件事搬到內網另一台 Windows 筆電（i7-8565U、16GB、MX150 2GB），各自做成一個 Docker 化的服務。兩個專案的原始碼都在我自架的 GitLab（內網，未公開），各自也用 Claude Code 開發。

```mermaid
flowchart LR
  subgraph Mac["Mac（macOS 12、8GB）"]
    CC["Claude Code<br/>animate-r3k 主專案"]
    MIX["Docker 一次性容器<br/>混音、語音辨識、存證 PDF"]
  end
  subgraph Win["Windows 筆電（內網，Docker）"]
    TTS["gpt-sovits-docker<br/>HTTP API"]
    SVG["svg-anime-docker<br/>MCP 伺服器"]
  end
  COLAB["Google Colab<br/>訓練聲音權重"]
  CC -->|HTTP：voice＋台詞| TTS
  CC -->|MCP：上傳 HTML、出圖、檢查| SVG
  SVG -->|影片網址| CC
  TTS -->|WAV| CC
  CC --> MIX
  COLAB -.權重檔.-> TTS
```

兩個服務在同一台筆電，**不同時使用**：產配音時不出圖。

---

## 1. 遠端 TTS（gpt-sovits-docker）

### 為什麼做

| 方案 | 結論 | 原因 |
|---|---|---|
| 現成的台灣腔開源模型（Bert-VITS2 系） | 不採用（D-010） | 只有一位女聲，做不出主持人的年輕男聲；換聲線要自備錄音重新訓練，Mac 無法訓練；用真人 VTuber 的聲音做營利頻道有權利風險 |
| 雲端 TTS 產生語料再訓練 | 不採用 | 服務條款不允許用產出訓練類似模型，也限制用在以未成年人為對象的服務 |
| **自架 GPT-SoVITS，用自己與家人的錄音訓練** | 採用（D-011） | 聲音來源清楚、可以取得書面同意；程式與底模是 MIT 授權 |

### 做了什麼

- **Docker 化 GPT-SoVITS v2**，CPU 推論（MX150 只有 2GB 顯示記憶體，驅動也不支援 CUDA 12）。
- **用名稱指定聲音**：這是我看到 README 寫「權重是整個服務共用的」之後提出的（過程見 [05-engineering-collaboration.md](05-engineering-collaboration.md) 1-1）。在官方 `api_v2` 外面包一層 `voice_api.py`，官方程式不改。`voices.json` 對應「聲音名稱 → GPT 權重、SoVITS 權重、參考音檔」，請求只要帶 `voice`：
  ```
  POST /tts   {"voice": "male", "text": "……", "text_lang": "zh"}
  GET  /voices                ← 列出所有聲音與目前載入的權重
  ```
  - 切換權重和合成排在同一個佇列，中間不會被別的請求換掉權重。
  - 每個回應帶 `X-Voice`、`X-GPT-Weights`、`X-SoVITS-Weights` 標頭，可以確認實際用了哪組權重。
- **固定的新增聲音流程**：同一份 40 句錄音文案 → `make_dataset.py` 產生訓練資料 → 照文件在 Colab 用免費 GPU 訓練 → 權重放回筆電、加進 `voices.json`。目前有 3 個訓練過的聲音（我本人、兩位家人）。
- **漏句偵測**：GPT-SoVITS 偶爾會漏念分句或產生無聲檔。服務端合成後先做檢查（含有聲長度），疑似漏念時重試；主專案這邊再用語音辨識對照腳本檢查一次，最後由人試聽。
- **可重現的建置**：上游程式鎖定 commit 與套件版本、字典檔用 SHA-256 鎖定；發佈版映像檔推到自架 registry，另附「別台機器 pull 下來驗證」的步驟與腳本。
- **授權**：錄音前簽書面同意書（範本存在專案裡）；未成年錄音者另有監護人同意。

### 在流水線中的用法（P3-1 配音）

1. 一次只處理一個聲音：該角色本集的台詞全部產生、取回，才換下一個（伺服器是共用的，切換權重要時間）。
2. 角色比聲音多時，用語速和降音高拉開差別（降音高在 Mac 端用容器 ffmpeg 處理）。
3. 語音辨識查漏句 → 我試聽 → 量每句有聲長度，交給 P4-1 排時間軸。

EP01：5 個角色、78 段；EP02：5 個角色、82 句。CPU 推論下，30 秒的音檔約要 40–60 秒合成。

---

## 2. Remote SVG Animator MCP（svg-anime-docker）

### 為什麼做

最初的構想是「把寫 SVG 的工作交給遠端」。開工前讓 Claude 讀了 EP01 的製作紀錄後，結論是瓶頸在**算力**，不在寫 SVG：

| EP01 在 Mac 上的情況 | 出處 |
|---|---|
| 全片 9,000 格，單核出圖估計約 9 小時 | EP01 交接檔 |
| 段落逐格檢查跑到逾時沒完成 | 工具說明 |
| 製作期間 Docker 變慢、重啟 3 次 | EP01 交接檔 |

所以服務的範圍改成：**Mac 上的 Claude 寫畫面程式碼，遠端負責逐格出圖、檢查、串接**。聲音不在範圍內（我的決定，見 [03-divergences.md](03-divergences.md) 第 4 節）。

### 做了什麼

MCP 伺服器（Python），在 Docker 中執行，出圖沿用主專案的逐格產生與編碼方式，確保兩邊結果一致。

| 工具 | 用途 |
|---|---|
| `write_file`、`read_file`、`edit_file`、`list_files`、`delete_file` | 檔案透過 MCP 傳，不用 git。改既有檔要帶 `base_version`，避免蓋掉別人改過的版本 |
| `sweep_check`、`check_part` | 逐格檢查 NaN、缺少的 SVG symbol、字幕對腳本 |
| `preview_frames` | 指定秒數輸出畫面，回傳總覽圖，Claude 可以直接看 |
| `render_segment`、`job_status`、`cancel_job` | 背景出圖與編碼，可中斷續跑，內容相同的格只畫一次 |
| `flash_check` | 閃光檢查 |
| `concat_segments`、`splice_segment` | 五段無損串接；只重出幾個鏡頭時無損換入 |

- **使用說明跟著伺服器走**：用 MCP 的 `instructions` 在連線時把使用流程送給 Claude，並做了 4 個 prompts（例：檢查一段、出圖並檢查、串成整集、只重出指定鏡頭）。Mac 端不必在 `CLAUDE.md` 另外維護說明。
- **畫法筆記**：遠端保存 `notes/drawing-notes.md`（手臂分上臂與前臂分層、扇子在前臂之前、緊彎手勢的遮罩做法等），Mac 端畫既有角色前先讀。

### 量到的效果

- 測速：EP01 一段 675 格（27 秒影片），從上傳到出片 69 秒，和 EP01 成片同段比對平均 PSNR 51 dB。全片依此推估約 15–20 分鐘（推估值，各段複雜度不同）。
- EP02 五段畫面都在遠端出圖，`concat_segments` 串成 9,769 格，逐格封包雜湊和來源相同；成片複查要修的 S58 只重出 122 格換入。
- 寫進頻道約定 D-050：出圖、閃光檢查、串接、局部換入交給遠端；Mac 本機出圖改為備案。

### 遇到的問題

- 服務讀畫面時，如果程式碼接在 `<script id="…">` 同一行，整段腳本會被無聲略過，檢查工具仍顯示通過。由主專案寫成「現象、最小重現、驗證方法」的問題單，服務端修好後用同一頁驗證（EP02 C-23、C-24）。主專案的組頁腳本保留換行檢查當保險。
- 曾考慮讓 Mac 端透過 MCP 提出修改需求、由遠端自動啟動背景 Claude 修改。看過規劃（用量、沒有前後脈絡、需要權杖與權限限制）後決定不做，遠端維持「只做運算」。

---

## 3. 兩個服務共同的做法

- 都用 Docker／docker-compose；TTS 容器設為不隨 Docker 自動啟動，需要時才開。
- 都用自製的對話封存工具留下開發紀錄。
- 內網 IP 會變動、筆電可能在睡眠：主專案連不上時，Claude 先問我目前的 IP 與服務狀態。
