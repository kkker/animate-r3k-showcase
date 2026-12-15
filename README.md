# animate-r3k｜畫說三國：用 Claude Code 做兒童歷史動畫的半自動流水線

![頻道橫幅](assets/banner.png)

這是一個個人練習專案，目標是練習 **Agent 與 Workflow 的設計**：把「做一集 6 分鐘的兒童歷史卡通」拆成固定站點，由 Claude Code 依站點切換角色（Skill）執行，每一站由我確認後才往下走。

做的過程中，開發用的 Mac 硬體不夠（macOS 12、8GB 記憶體），配音和動畫出圖跑不動，所以另外做了兩個在內網另一台電腦上執行的服務：

- **遠端 TTS**：GPT-SoVITS 的 Docker 化與聲音管理（`gpt-sovits-docker`）
- **Remote SVG Animator MCP**：把 SVG 動畫的出圖、檢查、串接交給遠端執行的 MCP 伺服器（`svg-anime-docker`）

這兩個專案的原始碼放在我自架的 GitLab（內網，未公開）；這份 showcase 只說明它們在流水線中的角色與設計決定，見 [docs/04-remote-services.md](docs/04-remote-services.md)。

> 本目錄是從私有專案複製出來的說明文件。原專案含家人聲音樣本與內網設定，所以不公開；文中提到、但沒有連結的檔名，都是原專案裡的檔案。

## 實際產出

| | EP01 草船借箭 | EP02 借東風 | EP03 華容道 |
|---|---|---|---|
| 影片 | https://youtu.be/JwfIPpNXVcc | https://youtu.be/Wsyg4K3Fpuo | https://youtu.be/WhMhQPpFFac |
| 片長 | 360 秒（1920×1080、25 fps） | 390.76 秒 | 405.96 秒 |
| 鏡頭／配音句數 | 74 鏡／78 段 | 84 鏡／82 句 | 84 鏡／82 句 |
| 製作期間（日曆天，不是工時） | 2026-11-28～12-01 | 2026-12-01～12-04 | 2026-12-07～12-10 |
| 流程版本 | 第一版（S0–S10） | 第二版（P1–P8） | 第二版＋原創性檢查、合併確認 |
| 本集決定紀錄 | C-01～C-54 | C-01～C-33 | C-01～C-30 |
| 縮圖 | ![EP01 縮圖](assets/ep01-thumbnail.png) | ![EP02 縮圖](assets/ep02-thumbnail.png) | ![EP03 縮圖](assets/ep03-thumbnail.png) |

EP04 桃園三結義製作中（2026-12-10：P3-1 配音）。

- 頻道共通約定累積到 D-073（跨集沿用的規則，由單集決定經我同意後升級）。
- 主專案 83 個 commit；Claude Code 對話封存 48 個（主專案，到 2026-12-10）＋ 10 個（SVG 動畫服務，到 12-15）＋ 11 個（TTS 服務，到 12-08）。
- 成效分析（P8-1）到 2026-12-10 都還沒有執行：要等我回報 YouTube 數據。「依數據調整下一集」這個迴路目前**沒有驗證過**。

### EP03 起新增的部分

- **原創性檢查（P2-3，EP03 試行，還沒寫進頻道規則）**：起因是 2026 年 10 月台灣一個兒童有聲品牌的三國作品被指出抄襲別人的改編而全部下架。腳本只從原典改寫、寫作時不讀任何現代改編，錄音前再比對既有作品；原典從維基文庫存成 PDF 當證據（D-054），像不像、改不改由我判斷。
- **合併確認（EP03 試行）**：4 組前後相鄰的站合成一次確認（例：P4-1 時間軸＋P4-2 剪輯指示），確認次數約 18 → 14；排不進片長或有高風險時仍停下來。EP03 試的三組都沒有漏掉該停的地方。
- **骨架與對嘴**：手臂改用兩節 IK 骨架（`tools/rig/`，D-060），說話時依配音音量開合嘴巴（`tools/lipsync/`，D-061）。
- **渲染子系統**：角色、馬、騎馬從各集畫面檔抽出成 `tools/char/`、`tools/horse/`、`tools/ride/`，各集用注入的方式引用（D-072）。EP03 的畫面檔凍結，當子系統的驗證樣品：改子系統後逐格比對 EP03 的 10,149 格（D-073）。
- **新角色聲音**：關羽、劉備、張飛等三國角色不另外訓練權重，而是用官方底模，混合三位 Mozilla Common Voice 台灣華語（CC0）匿名說話者的音色；先合成 40 句，再從中挑一句當參考音檔。依《三國演義》120 回整理出 138 個角色，正在批次製作（D-059、D-066）。
- **不必死等**：前一集等上架時，不用伺服器的步驟先做；EP04 的 P3-1 配音在 EP03 上架前就開始。

> 2026-12-15 起，SVG 動畫服務另外在試用頻道畫面訓練 Stable Diffusion 1.5 的 LoRA（Colab），還在實驗，沒有用在任何一集的畫面。

## 一句話說明

**以檔案為狀態、以 Skill 為角色、以容器為工具、由人把關的單一代理流水線。**

- 不是多代理系統：同一個 Claude Code 對話依站點載入不同的 Skill。對話紀錄中的子代理呼叫只用在查網頁。
- 不是一鍵產片：18 個站點每站都停下來等我確認。觀眾是兒童，這是刻意的設計。
- 畫面不是生成式影像：角色與場景是 SVG／HTML 程式碼，逐格轉圖再編碼成影片，所以修改可以只重出一個鏡頭。

## 文件導覽

| 文件 | 內容 |
|---|---|
| [docs/01-architecture.md](docs/01-architecture.md) | 技術棧、硬體配置、五層架構、站點流程、狀態檔案與資料結構 |
| [docs/02-collaboration.md](docs/02-collaboration.md) | 我和 Claude Code 的協作方式：指令、確認循環、跨對話交接、授權與分工 |
| [docs/03-divergences.md](docs/03-divergences.md) | Claude 的建議和我的回應不一樣的地方，以及我當時的理由 |
| [docs/04-remote-services.md](docs/04-remote-services.md) | 遠端 TTS 與 Remote SVG Animator MCP：為什麼做、做了什麼、怎麼接進流水線 |
| [docs/05-engineering-collaboration.md](docs/05-engineering-collaboration.md) | 兩個遠端服務的開發過程：問題怎麼發現、誰提出、怎麼驗證、怎麼決定 |
| [skills/](skills/) | 實際使用的 11 個 Skill（3 個工作流指令＋8 個角色），原樣複製 |

## 技術棧摘要

| 類別 | 使用 |
|---|---|
| 代理與流程 | Claude Code（VS Code 擴充套件）、Skills、Markdown 狀態檔、MCP |
| 畫面 | SVG、HTML、原生 JavaScript（角色庫是共用的 SVG symbol 與函式）、`rsvg-convert` |
| 聲音 | GPT-SoVITS v2（自架、CPU 推論；權重用 Google Colab 訓練）、faster-whisper（查漏句）、ffmpeg、numpy |
| 檢查工具（自製） | 逐格檢查、閃光檢查、黑邊掃描、聲畫同步驗證（FFT 互相關） |
| 執行環境 | Docker 一次性容器（Mac）、docker-compose（遠端服務）、自架 Docker registry |
| 版本控制 | Git、Git LFS（影音檔）、自架 GitLab |
| 紀錄 | 自製的 Claude Code 對話封存工具（SessionEnd hook，把對話存成原始檔＋HTML） |

## 角色

![角色比例](assets/character-lineup.png)

角色由同一套臉部零件（臉型、耳朵、鼻子）組合，每個角色的組合不重複。零件制是我在 EP01 看過第一版設定稿後提出的要求（見 [docs/03-divergences.md](docs/03-divergences.md)）。

## 限制

- 上架三集。第二版流程跑過兩次（EP02、EP03），EP04 製作中。
- 半自動：每站都要人確認，也要人試聽、試看、手動上傳。
- 依賴內網另一台電腦上的 TTS 與 SVG 動畫服務；兩者在同一台電腦，不能同時使用。
- 閃光檢查是自製工具，不是經認證的光敏感檢測。
- 本機工具只在 macOS 12 測過，沒有在 Windows 跑過。
