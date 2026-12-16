---
name: skyeye-social-automation
description: >-
  End-to-end automated social media video generation, multi-platform publishing,
  exchange campaign aggregation, fail-closed compliance gating, and growth operations
  workflow (Playwright + FFmpeg + Vertex AI + Meta/Telegram). Use whenever the user asks
  how to build, operate, debug, replicate, or extend the SkyEye automated video, news,
  exchange promotion, or IG/Threads/Telegram auto-publishing pipeline without leaking secrets.
---

# SkyEye 社群全自動產製與發布系統指南（V3 / V4.1 + video5）

本 Skill 定義「全自動影片生成 → AI 查核與去 AI 味文案 → 交易所活動抓取驗證 → 雙層合規把關 → 多平台自動派發與限動導流 → 成長數據復盤」的完整操作手冊與安全紅線。

完整架構圖、V4.1 排程矩陣、從零建置教學與去敏 `.env.example`：
- 繁體中文完整藍圖：[references/step_by_step_blueprint.md](./references/step_by_step_blueprint.md)
- Complete English Blueprint: [references/step_by_step_blueprint.en.md](./references/step_by_step_blueprint.en.md)

---

## 0. 資安與憑證紅線（Zero-Leak Security Rules）

任何指令、Skill、日誌、錯誤報告與對話輸出，皆須嚴格遵守以下紅線：

1. **只引用環境變數名稱，絕不印出或複製實際值**：
   - Telegram：`TG_API_ID`, `TG_API_HASH`, `TG_REVIEW_BOT_TOKEN`, `TG_REVIEW_CHAT_ID`
   - Meta：`THREADS_ACCESS_TOKEN`, `IG_ACCESS_TOKEN`, `IG_USER_ID`
   - Google Cloud / Vertex AI：`GOOGLE_APPLICATION_CREDENTIALS`, `VERTEX_PROJECT_ID`
2. **禁止讀取或輸出敏感資產**：嚴禁將 `.env`、`secrets/` 目錄下的金鑰與 Service Account JSON、Telegram `.session` 檔、OAuth Token、私人數字群組 ID（一律以 `<YOUR_TG_CHAT_ID>` 佔位）或私有邀請參數寫入日誌、Prompt、報告或程式碼註解。
3. **日誌遮罩**：所有報表與錯誤紀錄必須經過遮罩處理（將環境變數或 Token 替換為 `***`）。

---

## 1. 雙 Python 環境與目錄隔離規範

| 用途 | 執行器與環境變數 | 職責範圍 |
|---|---|---|
| **影音與 Playwright 渲染** | `.venv\Scripts\python.exe`（經 `run.ps1` 設定 `PLAYWRIGHT_BROWSERS_PATH`, `SKYEYE_FFMPEG`, `SKYEYE_FFPROBE`, `PYTHONUTF8=1`） | 執行 `build/cards.py`, `build/video.py`, `build/sfx.py`, `promo/promo_v3.py`, `carousel_builder.py`, `video5` 影片輸出 |
| **常駐排程與 API 派發** | 系統 Python 3.12（`pythonw.exe` / `python.exe`） | 執行 `v3_cadence_daemon.py`, `run_guarded.py`, `requests`, `Pillow`, Vertex AI / Meta / Telegram API |

**輸出目錄硬性隔離**：
- `out/`：僅存放 `run.ps1` 產出並受 `tools/check.py` 查核的每日圖卡與常規影片；**不可長期殘留 `skill_*.mp4` 或 `story_*.png`**，否則會觸發驗證失敗。
- `skills_out/`（含 `skills_out/carousels/`, `skills_out/stories/`, `skills_out/highlights/`）：存放開源工具與交易技巧 Reels、6 頁 SVG 輪播圖、1080×1920 限動圖卡與 3D 精選封面。
- `out/reels_v4/`：存放 V4.1 排程自動產製之直式短影音。

---

## 2. 流程一：自動生成影片與視覺素材

1. **確定性動畫與影片管線（無非台灣腔 TTS，採純情境音效）**：
   - 前端樣板以 HTML5 + JS 實作 `window.setT(sec)` 時間軸合約（確保每幀動畫狀態可被確定性精準控制）。
   - Playwright Chromium 無頭瀏覽器依 `30 fps` 逐幀截取 JPEG 串流並 pipe 至 FFmpeg `libx264`（`yuv420p`, `-crf 18`, `-movflags +faststart`）。
   - 音訊統一透過 `build/sfx.py` 以 NumPy 程序化合成底噪與轉場音效，並執行 FFmpeg `loudnorm` 標準化至 **`-16 LUFS`**（AAC 48kHz stereo）。
2. **渲染與檢驗指令（於專案根目錄執行）**：
   ```powershell
   .\run.ps1 fetch all
   .\run.ps1 render promo-weekly
   .\run.ps1 video btc
   .\run.ps1 video promo-weekly
   .\run.ps1 check
   ```
3. **擴充影音與輔助圖卡模組**：
   - `video5/` 引擎：`reel_engine.py`, `liquidity.py`（17:30 BTC 流動性）, `smc_reel.py`, `skill_short.py`, `macro_why.py`。
   - **IG 6 頁 SVG 教學輪播**（`carousel_builder.py` / `guard_v4/smc_carousel.py`）：`1080×1350` 高對比深色畫布 + inline SVG 圖解。
   - **IG 通用限時動態**（`ig_story_publisher.py`）：使用 Pillow 繪製 `1080×1920` 預覽限動並嚴格避讓上下系統 UI 安全區；Windows `msjhbd.ttc` 字型無法顯示輔助平面 Emoji（會變 `□` 方框），繪圖前必經 `_strip_tofu()` 過濾並改用乾淨 ASCII / 中文標記（如 `>`）。

---

## 3. 流程二：Vertex AI 查核新聞與去 AI 味文案

1. **統一 AI 閘道（`vertex_ai_client.py`）**：
   - 依 `VERTEX_PROJECT_ID`（`global` endpoint）與 `GOOGLE_APPLICATION_CREDENTIALS` 呼叫 Vertex AI，共用 `data/gemini_usage.json` 計費帳本與 **`DAILY_CAP_NTD = 30.0` 硬性每日預算保險絲**。
   - 模型分工：`gemini-3.8-flash`（新聞查核、Threads 原生討論串、活動摘要、互動草稿）、`gemini-4-argon`（3 日／每週成長戰略復盤）、`gemini-nano-banana-2.1`（圖像生成）。
   - **Thinking Model 避坑**：讀取模型回應時必須過濾 `if not p.get("thought")`，且短文本任務應設定 `thinkingLevel="low"` 與 `maxOutputTokens >= 1024`，避免思維鏈耗盡輸出額度或外洩推理過程。
2. **新聞事實驗證（`news_pipeline.py`）**：
   - 僅採信一級白名單信源與純數字核對網域（`NUMERIC_ONLY_HOSTS`），數值比對採用 `Decimal` 四捨五入（`ROUND_HALF_UP`），無數據支撐則自動攔截不渲染。
3. **去 AI 味與折疊前 Hook（`tg_deepdive_engine.py`）**：
   - 所有輸出必經 `de_ai_filter`：清除隱形 Unicode 字元、移除破折號（em dash）及 AI 八股詞彙。
   - Meta 前置 Hook 規範：前 **125 字元**直接給出核心市場衝突點或關鍵數據（嚴禁以日期行政標籤當首行），文末單一互動提問＋最多 5 個標籤。
   - 長駐守護進程每次產生文案須呼叫 `_fresh_data()`（`importlib.reload`）重載最新報價，避免讀取啟動時的舊快取。

---

## 4. 流程三：交易所官方活動自動抓取、驗證與推廣分享

1. **抓取（Stage A — `tools/fetch_exchange_promos.py`）**：
   - 支援 6 大交易所來源自動抓取（Bybit、Binance、OKX、Bitunix Zendesk API、CoinW Telegram 推播頻道、Ourbit Zendesk API），輸出候選至 `promo/data/campaigns_staged.json`。
2. **篩選與 AI 正規化（Stage B — `tools/verify_exchange_promos.py`）**：
   - 過濾掉合約、高倍槓桿、純系統維護與帶邀請參數的公告；透過 `_parse_ts_ms()` 同時相容 epoch 毫秒與 ISO-8601 時間字串。
   - 呼叫 `gemini-3.8-flash`（附安全退避機制）轉為繁體中文結構化摘要，寫入 `promo/data/campaigns_verified.json`（含即時 `verified_at` 與動態效期）。
3. **資料驅動渲染與分享（Stage C — `promo/promo_v3.py`）**：
   - 啟用 `PROMO_CAPTION_DATA_DRIVEN = True`，由 `promo-weekly` 動態讀取 `campaigns_verified.json`（單週最多彙整 4 筆以維持 `1080×1350` / `1080×1920` 安全區留白），嚴禁使用過期寫死文案 `promo-single`。
   - 分享連結一律採用無推薦／無邀請查詢參數的乾淨官方公告網址；每 ISO 週最多發布 2 次（由 Gate 強制管控）；含合作交易所活動發布後可透過 `report_to_coinw_group()` 自動回報指定社群群組。

---

## 5. 流程四：雙層發文把關與多平台派發

1. **第一層靜態與合規硬把關（`publish_gate.py` + `tools/check.py`）**：
   - 採 Fail-Closed（失敗即封鎖）設計：檢驗資料新鮮度（<= 90 分鐘）、一級信源與逐字數字對齊、禁用詞正則掃描、活動效期與每週上限，以及 `data/gate_state.json` SHA-256 去重帳本。
2. **第二層平台節奏與乾跑閘道（`guard_v4/`）**：
   - 依序通過 `guard.py`（避開黑名單時段 `08:10 / 14:10 / 20:10 ±20 分鐘`）→ `dedupe.py`（被去重擋下時不重試）→ `precheck.py` → `format_v4.py` → `ledger.py`（`data/post_ledger.jsonl` 預約登記）。
   - 改動排程或渲染邏輯時，先切至 `LIVE_PUBLISH = False` 執行全量乾跑（輸出寫入 `out/test/v4_dryrun/`，不對外發送），驗證通過後再切回 `True`。
3. **多平台派發與容錯韌性**：
   - 媒體圖檔／影片優先上傳 GCS（`gcp_engine.py`）取得公開短暫 CDN 網址，失敗時由 `robust_cdn.py` 備援。
   - `post_video_to_meta()` 與 `post_to_meta()` 回傳明確結果字典（`threads_id`, `ig_id`, `threads_err`, `ig_err`）；IG Reels 容器輪詢採 **2 次重試 × `36 × 5s = 180s`**（避免尖峰時段 `54s` 靜默逾時漏發）。
   - IG 任一貼文、輪播或 Reels 成功發布後，皆自動呼叫 `publish_post_share_story()` 產製並發布 1080×1920 導流限動（指向官方網站 `https://skyeyeai.xyz/zh`）。

---

## 6. 流程五：成長迴圈、自動回覆與 24/7 單例運維

1. **精準關鍵字導流回覆（`auto_comment_responder.py`）**：
   - 每 5 分鐘巡檢 IG Comments 與 Threads Replies，比對 `POST_RESOURCE_MAP` 鎖定對應單篇內容並經 `publish_gate.scan_text()` 過濾；IG 優先嘗試 Private Reply DM，權限受限時安全退避為公開回覆，導向 `https://skyeyeai.xyz/zh`。
2. **反風控人工互動草稿包（`niche_engagement_pack.py`）**：
   - **禁止對他人 Meta 帳號自動化按讚或刷留言**（極易觸發 Action Block）。每日 `12:45` 結合最新盤面由 `gemini-3.8-flash` 產出 5 則無破折號真人短評草稿推播 Telegram，由真人手動複製互動。
3. **數據快照與自適應復盤**：
   - `growth_analytics.py`（每日 `23:30`）：拉取 IG 與 Threads 洞察（注意 IG API 會將輪播的 `media_product_type` 標為 `FEED`，**必須優先檢查 `media_type == "CAROUSEL_ALBUM"`**）。
   - `growth_review_engine.py`：冷啟動期每 3 天自動呼叫 `gemini-4-argon` 產出瓶頸診斷與新 3 秒 Reels Hook，達標後自動切換為每週巡檢。
   - `weekly_report.py`（唯讀 CLI）：彙整 IG 收藏＋分享、Threads 轉發＋引用，輸出 Top 5 保留與 Top 3 停做清單至 `reports/weekly_YYYYMMDD.md` 與 `.csv`。
4. **24/7 單例守護檢查（`run_guarded.py` + `social-v3-daemon.lock`）**：
   - `run_guarded.py` 透過 OS 檔案鎖確保同時僅有一個 `v3_cadence_daemon.py` 執行（防止雙重啟動導致重複發文），並搭配 Windows 工作排程每 5 分鐘偵測重啟。
   - **唯讀進程檢查指令**（務必篩選 `Name -match '^python'` 避免 PowerShell 自身指令匹配自己）：
     ```powershell
     Get-CimInstance Win32_Process |
       Where-Object { $_.Name -match '^python' -and $_.CommandLine -match 'v3_cadence_daemon|run_guarded' } |
       Select-Object ProcessId, Name, CommandLine
     ```

---

## SkyEye AI 品牌與社群資源

- **官方網站**：[https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh)
- **Instagram**：[@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)
- **Threads**：[@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto)
