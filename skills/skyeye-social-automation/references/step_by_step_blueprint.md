# SkyEye 社群全自動產製與發布系統 — 完整架構與實作藍圖（V4.1 + `video5`）

> 本文件為 `skyeye-social-automation` Skill 的深度操作手冊與從零建置教學。所有範例皆採去敏處理，僅包含環境變數名稱與安全佔位符，絕不含任何金鑰、Token 或私人帳號／群組 ID。
> 實戰範例與官方量化工具：[SkyEye AI](https://skyeyeai.xyz/zh) · Instagram & Threads：[@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)

---

## 1. 系統端對端資料流架構圖

```mermaid
flowchart TD
    S["定時觸發 / run_guarded.py (OS 單一檔案鎖 + Task Scheduler)"] --> F["資料抓取與活動聚合 (spot / deriv / options / news / 6 交易所)"]
    F --> AI["Vertex AI 查核 + V4.1 三行文案 + 五題 23 術語白話檢查 (NT$30 保險絲)"]
    AI --> G1["第一層前置核驗 (publish_gate.py: 90 分新鮮度 / 一級信源 / Decimal / 禁用詞)"]
    G1 -->|"通過"| R["雙引擎渲染 (Engine A: Playwright setT / Engine B: video5 Pillow + -16 LUFS SFX)"]
    G1 -->|"攔截"| L["記錄原因並依上限退避"]
    R --> CHK["run.ps1 check (字型 / ffprobe / LUFS / 300-380px 安全區查核)"]
    CHK --> G2["第二層 guard_v4 (8 TH / 5 IG / 3 Reels 上限 / 黑名單 / SHA-256 去重)"]
    G2 --> CDN["媒體託管 (GCS 主 CDN / robust_cdn 備援)"]
    CDN --> PUB["多平台派發 (TG / Threads / IG Feed / IG Reels 2x180s 輪詢)"]
    PUB -->|"IG 貼文 ID 確認後"| STY["自動產製並發布 1080x1920 導流限動 (每日上限 4 則)"]
    PUB --> ENG["成長迴圈 (5 分鐘關鍵字 DM 30/hr / 12:45 人工草稿 / 23:30 復盤週報)"]
```

---

## 2. 完整每日／每週自動排程矩陣（V4.1 + `video5` 線上實況）

**全系統禁發黑名單時段（UTC+8）**：`07:50–08:30`、`13:50–14:30`、`19:50–20:30`（避開盤前速覽重疊）。
**平台每日上限（`guard_v4/format_v4.py`）**：Threads `<= 8 篇/日` · IG `<= 5 篇/日` · IG Reels 嚴格限定 `17:00–20:00` 且 `<= 3 支/日` · IG 限動 `<= 4 則/日`。

| 時段 (UTC+8) | 動作代碼 (`action`) | 頻率 | 發布平台與媒體型態 | 核心職責 |
|---|---|---|---|---|
| `07:30` | `am_news` | 每日 | TG (`photo`), Threads (`image`), IG (`image` + Story) | 早盤金融／宏觀／加密要聞圖卡 |
| `09:00` | `promo_fetch` | 每日 | 背景排程（不公開） | `fetch_exchange_promos.py` 刷新 6 間交易所候選活動 |
| `11:30` | `smc_carousel` | 週二、四、日 | Threads (`image`), IG (`CAROUSEL_ALBUM` + Story) | `guard_v4/smc_carousel.py` 6 組輪替 SMC/ICT 教學輪播 |
| `12:00` | `dashboard` | 每日 | TG (`photo`) | BTC / ETH 盤面儀表板 |
| `12:45` | `engagement_pack` | 每日 | TG 內部草稿推播 | `niche_engagement_pack.py` 產出 5 則無破折號真人互動短評 |
| `15:00` | `noon_news` | 每日 | TG (`photo`), Threads (`image`) | 午盤市場要聞圖卡 |
| `17:00` | `maxpain` | 每日 | TG (`photo`), Threads (`image`) | 選擇權最大痛點面板（含 `options.json` 當日新鮮度檢查） |
| `17:30` | `market_card` | 每日 | Threads (`reel`), IG (`reel` + Story) | 60 秒看懂今天 BTC 流動性（`video5/liquidity.py` 每日主力） |
| `18:00` | `promo` | 週三、週六 | TG (`photo`), Threads (`image`), 合作群回報 | 交易所官方活動合規彙整（週上限 2 次，純官方連結） |
| `18:30` | `smc_reel` | 週三、週五 | IG (`reel` + Story) | SMC 教學輪播轉直式短影音（`video5/smc_reel.py`，週最多 2 組） |
| `19:30` | `skill_short` | 每日 | Threads (`reel`), IG (`reel` + Story) | 交易技巧與風控短片（`video5/skill_short.py`，取代舊 `skill_reel`） |
| `20:30` | `macro_why` | 週一至五（週 1 則） | TG, Threads | 100% 數據驅動「為什麼漲／跌」（`\|BTC 24h\| >= 3%` 或週五保底，免 AI） |
| `21:00` | `pm_news` | 每日 | TG (`photo`), Threads (`image`), IG (`image` + Story) | 晚盤要聞（週一附帶宏觀行事曆），受金融主題過濾器把關 |
| `22:00` | `calendar_builder` | 週日 | 背景建置 + 審核通知 | 自動建置下週官方總經大事行事曆 |
| `23:30` | `self_audit` | 每日 | 內部報表與審查通知 | `growth_analytics.py` ＋ 3 天／每週 AI 復盤（另可執行 `weekly_report.py`） |
| 每 5 分鐘 | `keyword_reply` | 背景輪詢 | IG Private DM / Threads Reply | `video5/keyword_reply.py` 依 `keyword_replies.json` 開關與關鍵字回覆 |

> 註：週六 `11:00 explainer`（總經深度解說）列入 `CADENCE`，目前屬手動準備素材項目，未備妥時由前置檢查自動攔截跳過。

---

## 3. 從零到一實作教學（5 大核心模組建置 SOP）

若要將這套自動化系統複製到全新品牌或頻道，依下列順序實作即可完成端對端上線：

### 模組 A：雙引擎確定性直式短影音管線
1. **Engine A — HTML5 + Playwright（`.venv` 渲染）**：
   - 在樣板 HTML 實作全域 `window.setT(tSec)` 時間軸合約，確保每幀 K 線與動畫皆由 `tSec` 確定性決定。
   - Playwright Chromium（`1080×1920`, `30fps`）截取 JPEG bytes 透過標準輸入 pipe 至 FFmpeg `libx264`（`yuv420p`, `-crf 18`, `-movflags +faststart`）。
2. **Engine B — `video5/reel_engine.py`（每日主力短片引擎）**：
   - 使用 Pillow 載入 `NotoSansTC-wght.ttf`，將標題開場卡、編號字幕格（自動縮字防截字）與結尾提問圖卡合成微縮放直式影片，並自動產製亮底大字封面（Cover）。
   - **UI 安全區硬規範**：保留 **`SAFE_TOP = 300px`** 與 **`SAFE_BOTTOM = H - 380px`**，避開 IG / Threads 介面遮擋。
3. **純情境音效與響度標準化**：
   - 使用 NumPy 程序化合成底噪與轉場音效（無旁白、無非台灣腔 TTS），經 FFmpeg `loudnorm=I=-16:TP=-1.5:LRA=11`（AAC 48kHz stereo）封裝並以 `ffprobe` / `check.py` 驗證。

### 模組 B：Vertex AI 查核、V4.1 三行文案與五題質檢
1. **共享客戶端（`vertex_ai_client.py`）**：
   - 透過 Service Account 呼叫 Vertex AI `generateContent`，於 `data/gemini_usage.json` 累計費用並受 `DAILY_CAP_NTD = 30.0` 保護。
   - **必加過濾**：僅串接 `not part.get("thought")` 文本片段，短任務設 `thinkingLevel="low"` 與 `maxOutputTokens >= 1024`。
2. **V4.1 三行文案與 `Decimal` 對齊（`guard_v4/format_v4.py` + `news_pipeline.py`）**：
   - 所有貼文嚴格套用 `three_lines(conclusion, numbers, question)`：第 1 行結論、第 2 行已核實數字（`Decimal ROUND_HALF_UP`）、第 3 行單一輪替提問＋「僅供參考，非投資建議」，內文不放 Hashtag。
3. **五題檢查與 23 術語白話機制（`video5/qmn_shadow.py`）**：
   - 依陌生人可讀性、結論、具體好處、收藏理由、同類水準評分（1–5 分），並檢查 23 個交易術語首次出現是否附白話解釋；未通過可觸發 Gemini 重寫最多 3 次（禁止新增原文沒有的數字、標的或誇大承諾，並為核心新聞預留 `NT$15` 預算）。

### 模組 C：交易所活動自動抓取與合規分享管線
1. **多源抓取器（`tools/fetch_exchange_promos.py`）**：每日 `09:00` 抓取 Bybit、Binance、OKX、Bitunix Zendesk API、Ourbit Zendesk API 與 CoinW 指定 TG 頻道，` _parse_ts_ms()` 統一解析毫秒與 ISO-8601 時間。
2. **合規篩選與 AI 正規化（`tools/verify_exchange_promos.py`）**：排除合約、槓桿、維護與推薦碼字樣，清除網址邀請參數保留乾淨官方連結，經 `gemini-3.8-flash` 彙整至 `campaigns_verified.json`。
3. **動態圖卡與週報渲染（`promo/promo_v3.py`）**：`promo-weekly` 動態讀取前 4 筆活躍活動渲染 `1080×1350` 圖卡與短影音；透過 `publish_gate` 鎖定效期與每 ISO 週最多 2 次鐵律。

### 模組 D：雙層把關、CDN 上傳與多平台自動發布
1. **第一／二層 Fail-Closed 把關**：`publish_gate.py` 驗資料新鮮度與禁用詞；`guard_v4/` 依序執行節奏與篇數上限檢查（`8 TH / 5 IG / 3 Reels`）→ 去重（擋下不重試）→ 前置核驗 → 帳本預約，開發期間維持 `LIVE_PUBLISH = False` 寫入 `out/test/v4_dryrun/`。
2. **Meta API 穩定派發與連鎖限動**：
   - GCS（`gcp_engine.py`）為主 CDN、`robust_cdn.py` 為備援；IG Reels 採 **2 輪 × `36 × 5s = 180s`** 輪詢回傳結構化 ID／錯誤字典。
   - 每次 IG 貼文、輪播或 Reels 確認回傳 `ig_id` 後，透過 Pillow（搭配 `_strip_tofu()` 防 Windows 方框）自動發布 1080×1920 導流限動（每日獨立上限 `4` 則）。

### 模組 E：關鍵字回覆、成效週報與 24/7 單例守護
1. **可控式關鍵字私訊／回覆（`video5/keyword_reply.py`）**：
   - 由 `data/keyword_replies.json` 控制 `enabled` 開關；IG 優先發 Private Reply DM（`30/時`，7 天窗期且 7 天內同帳號去重），Threads 公開回覆（`20/時`），遭遇權限錯誤 `PERM_ERR` 自動寫回停用。
2. **成長洞察與唯讀週報（`growth_analytics.py` / `weekly_report.py`）**：
   - 抓取 IG 洞察時優先判定 `media_type == "CAROUSEL_ALBUM"`；`weekly_report.py` 輸出近 30 篇收藏／分享排行與 5 保留／3 停做模式至 `reports/weekly_YYYYMMDD.md` 與 `.csv`（含 token 遮罩 `_san()`）。
3. **Windows 24/7 單例守護**：使用 OS 層級鎖檔包覆於 `run_guarded.py`，配合 Windows Task Scheduler 每 5 分鐘喚醒，徹底杜絕雙重進程重複發文。

---

## 4. 去敏環境變數範本（`.env.example`）

複製此範本填入本機環境變數，切勿將填有真實憑證的 `.env` 提交至任何公開倉庫或貼入對話：

```env
# --- Google Cloud / Vertex AI ---
VERTEX_PROJECT_ID=<YOUR_GCP_PROJECT_ID>
GOOGLE_APPLICATION_CREDENTIALS=<PATH_TO_SERVICE_ACCOUNT_JSON>
GCS_PUBLIC_BUCKET=<YOUR_PUBLIC_MEDIA_BUCKET>

# --- Telegram ---
TG_API_ID=<YOUR_TG_API_ID>
TG_API_HASH=<YOUR_TG_API_HASH>
TG_SESSION_PATH=<PATH_TO_TELETHON_SESSION>
TG_GROUP_ID=<YOUR_TARGET_TG_GROUP_ID>
TG_TOPIC_ID=<YOUR_TARGET_TOPIC_ID>
TG_PARTNER_REPORT_CHAT_ID=<YOUR_PARTNER_GROUP_CHAT_ID>
TG_REVIEW_BOT_TOKEN=<YOUR_REVIEW_BOT_TOKEN>
TG_REVIEW_CHAT_ID=<YOUR_REVIEW_CHAT_ID>

# --- Meta Graph API (Instagram & Threads) ---
IG_USER_ID=<YOUR_IG_BUSINESS_USER_ID>
IG_ACCESS_TOKEN=<YOUR_IG_LONG_LIVED_TOKEN>
THREADS_USER_ID=<YOUR_THREADS_USER_ID>
THREADS_ACCESS_TOKEN=<YOUR_THREADS_ACCESS_TOKEN>

# --- 品牌導流設定 ---
BRAND_SITE_URL=https://skyeyeai.xyz/zh
```
