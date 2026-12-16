---
name: skyeye-social-automation
description: >-
  End-to-end automated social media video generation, multi-platform publishing,
  exchange campaign aggregation, fail-closed compliance gating, and growth operations
  workflow (Playwright + video5 Pillow + FFmpeg + Vertex AI + Meta/Telegram). Use whenever
  the user asks how to build, operate, debug, replicate, or extend the SkyEye V4.1 + video5
  automated video, news, exchange promotion, or IG/Threads/Telegram auto-publishing pipeline
  without leaking secrets.
---

# SkyEye 社群全自動產製與發布系統指南（V4.1 + `video5` 線上最新架構）

本 Skill 定義「雙引擎短影音產製 → AI 查核與 V4.1 三行文案＋五題術語白話把關 → 交易所活動抓取驗證 → 雙層合規閘道 → 多平台自動派發與限動導流 → 關鍵字私訊與成長復盤」的完整操作手冊與安全紅線。

完整架構圖、V4.1 + `video5` 排程矩陣、從零建置教學與去敏 `.env.example`：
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
3. **日誌遮罩**：所有報表、錯誤紀錄與關鍵字命中紀錄（如 `keyword_reply_hits.jsonl`）皆不得含 Token，並須將敏感字串替換為 `***`。

---

## 1. 雙 Python 環境與目錄隔離規範

| 用途 | 執行器與環境變數 | 職責範圍 |
|---|---|---|
| **影音與 Playwright 渲染** | `.venv\Scripts\python.exe`（經 `run.ps1` 設定 `PLAYWRIGHT_BROWSERS_PATH`, `SKYEYE_FFMPEG`, `SKYEYE_FFPROBE`, `PYTHONUTF8=1`） | 執行 `build/cards.py`, `build/video.py`, `build/sfx.py`, `promo/promo_v3.py`, `news2/news2_v3.py` |
| **常駐排程、`video5` 與 API 派發** | 系統 Python 3.12（`pythonw.exe` / `python.exe`） | 執行 `v3_cadence_daemon.py`, `run_guarded.py`, `video5/` 引擎、`guard_v4/`、Pillow、`requests`、Vertex AI / Meta / TG API |

**輸出目錄硬性隔離**：
- `out/`：僅存放 `run.ps1` 產出並受 `tools/check.py` 查核的每日圖卡與常規影片；**不可長期殘留 `skill_*.mp4` 或 `story_*.png`**，否則會觸發驗證失敗。
- `out/reels_v4/`：存放 V4.1 + `video5` 守護進程每日產製之直式短影音。
- `skills_out/`（含 `skills_out/carousels_smc_v4/`, `skills_out/carousels/`, `skills_out/stories/`, `skills_out/highlights/`）：存放 SMC/ICT 輪播 PNG、通用 1080×1920 限動圖卡與 3D 精選封面。

---

## 2. 流程一：雙引擎短影音與視覺素材產製

1. **雙影片引擎設計（全程零非台灣腔 TTS、零配樂，純程序合成 `-16 LUFS` 音效）**：
   - **Engine A（HTML5 + Playwright，`.venv` / `run.ps1`）**：樣板以 `window.setT(sec)` 驅動 Playwright 30fps JPEG 串流進 FFmpeg `libx264`（`yuv420p`, `-crf 18`, `+faststart`），主要用於 BTC 行情、總經行事曆與 `promo-weekly` 活動影片。
   - **Engine B（`video5/reel_engine.py`，每日主力）**：採用固定版面 Pillow（`NotoSansTC-wght.ttf`）渲染開場卡／字幕格／結尾提問＋微縮放＋亮底大字封面＋NumPy 程序合成音效。嚴守 **`SAFE_TOP = 300px`、`SAFE_BOTTOM = H - 380px`** 安全區，驅動 `17:30 market_card`（`video5/liquidity.py`）、`18:30 smc_reel`（`video5/smc_reel.py`）與 `19:30 skill_short`（`video5/skill_short.py`）。
2. **渲染與檢驗指令（於專案根目錄執行）**：
   ```powershell
   .\run.ps1 fetch all
   .\run.ps1 render promo-weekly
   .\run.ps1 video btc
   .\run.ps1 video promo-weekly
   .\run.ps1 check
   ```
3. **輪播圖與 IG 通用限動**：
   - **SMC/ICT 教學輪播**（`guard_v4/smc_carousel.py`）：`1080×1350` 6 組輪替（含 BOS/CHoCH、Premium/Discount+OTE、Killzone 台灣時間等），每週二／四／日 `11:30` 派發至 Threads 與 IG，週三／五 `18:30` 轉製為直式 Reels。
   - **IG 通用限時動態**（`ig_story_publisher.py`）：Pillow 繪製 `1080×1920` 預覽限動並嚴格避讓安全區；Windows `msjhbd.ttc` 無法顯示輔助平面 Emoji（會變 `□` 方框），繪圖前必經 `_strip_tofu()` 過濾並改用乾淨 ASCII / 中文標記（如 `>`）。

---

## 3. 流程二：Vertex AI 查核、V4.1 三行文案與五題白話把關

1. **統一 AI 閘道（`vertex_ai_client.py`）**：
   - 依 `VERTEX_PROJECT_ID`（`global` endpoint）與 `GOOGLE_APPLICATION_CREDENTIALS` 呼叫 Vertex AI，共用 `data/gemini_usage.json` 計費帳本與 **`DAILY_CAP_NTD = 30.0` 硬性每日預算保險絲**。
   - 模型分工：`gemini-3.8-flash`（新聞查核、活動摘要、五題品質檢查、互動草稿）、`gemini-4-argon`（3 日／每週成長戰略復盤）、`gemini-nano-banana-2.1`（圖像生成）。
   - **Thinking Model 避坑**：讀取模型回應時必須過濾 `if not p.get("thought")`，且短文本任務應設定 `thinkingLevel="low"` 與 `maxOutputTokens >= 1024`。
2. **V4.1 三行文案與數字對齊（`guard_v4/format_v4.py` + `news_pipeline.py`）**：
   - 全面升級為 **`three_lines` 三行制**：①結論 ②已核實關鍵數字 ③單一輪替提問（`video5/questions.py`）＋「僅供參考，非投資建議」免責收尾；**內文不放 Hashtag**（取代早期 125 字＋5 標籤與 `1/2` 投票模板）。
   - 數值比對採用 `Decimal` 四捨五入（`ROUND_HALF_UP`），並只採信一級白名單與 `NUMERIC_ONLY_HOSTS`；長駐程式每次須呼叫 `_fresh_data()` 重載最新報價。
3. **五題檢查與 23 術語白話規範（`video5/qmn_shadow.py`）**：
   - 針對 `smc_carousel`、`smc_reel`、`skill_short`、`market_card` 檢驗 5 題（陌生人可讀性、明確結論、具體好處、收藏／分享理由、同類競爭力；需全部 `>= 3` 分）。
   - 自動掃描 **23 個專業術語**（`OB`, `FVG`, `IFVG`, `BOS`, `CHoCH`, `MSS`, `VWAP`, `OI`, `資金費率` 等）首次出現是否附白話解釋；未過可透過 Gemini 重寫最多 3 次（禁止新增數字、標的或承諾字眼），並保留 `NT$15` 給核心發文管線、自身上限 `NT$8/日`。

---

## 4. 流程三：交易所官方活動自動抓取、驗證與推廣分享

1. **抓取（Stage A — `tools/fetch_exchange_promos.py`）**：每日 `09:00` 刷新 6 大來源（Bybit、Binance、OKX、Bitunix Zendesk API、CoinW Telegram 推播頻道、Ourbit Zendesk API）至 `promo/data/campaigns_staged.json`。
2. **篩選與正規化（Stage B — `tools/verify_exchange_promos.py`）**：剔除合約、槓桿、維護與推薦碼項目，`_parse_ts_ms()` 同時相容 epoch ms 與 ISO-8601；經 `gemini-3.8-flash` 彙整寫入 `promo/data/campaigns_verified.json`。
3. **資料驅動渲染與分享（Stage C — `promo/promo_v3.py`）**：啟用 `PROMO_CAPTION_DATA_DRIVEN = True`，每週三／六 `18:00` 由 `promo-weekly` 動態渲染最多 4 筆活躍活動；一律採無推薦／邀請參數的乾淨官方公告網址（每 ISO 週最多 2 次），含合作交易所活動後可由 `report_to_coinw_group()` 自動回報指定群組。

---

## 5. 流程四：雙層發文把關、上限控管與多平台派發

1. **第一層靜態把關（`publish_gate.py` + `tools/check.py`）**：Fail-Closed 驗證 90 分鐘新鮮度、一級信源、禁用詞正則與 SHA-256 去重。
2. **第二層 `guard_v4/` 與每日篇數硬上限（`format_v4.py POLICY`）**：
   - 依序通過 `guard.py`（黑名單時段 `08:10 / 14:10 / 20:10 ±20 分鐘`）→ `dedupe.py`（被擋下不重試）→ `precheck.py` → `ledger.py`（`data/post_ledger.jsonl`）。
   - **平台上限**：Threads 每日最多 `8` 篇；IG 每日最多 `5` 篇；**IG Reels 僅限 `17:00–20:00` 且每日最多 `3` 支**；IG 限時動態獨立計數每日最多 `4` 則；Telegram 不限。
   - **安全乾跑**：設定 `LIVE_PUBLISH = False` 時，所有紀錄與輸出皆隔離至 `out/test/v4_dryrun/`，不連任何外部發布 API。
3. **CDN 與 Meta API 容錯韌性**：GCS 主上傳（`gcp_engine.py`）＋ `robust_cdn.py` 備援；IG Reels 輪詢採 **2 次重試 × `36 × 5s = 180s`**；IG 成功回傳真實 ID 後由 `story_after_ig()` / `publish_post_share_story()` 自動發布 1080×1920 導流限動（導向 `https://skyeyeai.xyz/zh`）。

---

## 6. 流程五：成長迴圈、關鍵字私訊與 24/7 單例運維

1. **關鍵字導流回覆（`video5/keyword_reply.py`，取代舊版 `auto_comment_responder`）**：
   - 由 `data/keyword_replies.json` 的 `enabled` 旗標控制開關（預設 `false`＝僅唯讀紀錄命中不送出）；遇到權限／Token 錯誤（`PERM_ERR`）自動寫回 `enabled=false` 避免無意義重試。
   - 每 5 分鐘巡檢近 7 天貼文：IG 呼叫 Private Reply DM（`POST /{ig-user-id}/messages`，每小時上限 `30` 則、7 天內同帳號不重複）；Threads 採公開 `reply_to_id`（每小時上限 `20` 則）；透過 `zlib.crc32` 固定輪替多版回覆並通過禁用詞把關。
2. **反風控人工互動草稿包（`niche_engagement_pack.py`）**：禁止對他人帳號自動按讚或留言；每日 `12:45` 產出 5 則無破折號真人短評草稿推播 Telegram 供人工複製互動。
3. **數據快照與唯讀週報**：`growth_analytics.py`（注意先判 `media_type == "CAROUSEL_ALBUM"`）、`growth_review_engine.py`（3 天冷啟動 → 達標自動轉每週日 `gemini-4-argon` 復盤），以及唯讀 CLI `weekly_report.py`（依收藏＋分享／轉發＋引用輸出 Top 5 保留與 3 停做清單至 `reports/weekly_YYYYMMDD.md` 與 `.csv`）。
4. **24/7 單例守護檢查（`run_guarded.py` + `social-v3-daemon.lock`）**：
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
