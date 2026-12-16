# SkyEye 社群全自動產製與發布系統 — 完整架構與實作藍圖

> 本文件為 `skyeye-social-automation` Skill 的深度操作手冊與從零建置教學。所有範例皆採去敏處理，僅包含環境變數名稱與安全佔位符，絕不含任何金鑰、Token 或私人帳號／群組 ID。
> 實戰範例與官方量化工具：[SkyEye AI](https://skyeyeai.xyz/zh) · Instagram & Threads：[@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)

---

## 1. 系統端對端資料流架構圖

```mermaid
flowchart TD
    S["定時觸發 / run_guarded.py (單一檔案鎖 + Task Scheduler)"] --> F["資料抓取與活動聚合 (spot / deriv / options / news / 6 交易所活動)"]
    F --> AI["Vertex AI 查核與摘要 (gemini-3.8-flash + de_ai_filter + 每日 NT$30 保險絲)"]
    AI --> G1["第一層前置核驗 (publish_gate.py: 新鮮度 / 一級信源 / Decimal 數字 / 禁用詞)"]
    G1 -->|"通過"| R["素材渲染 (.venv: HTML setT -> Playwright -> FFmpeg libx264 + NumPy SFX -16 LUFS)"]
    G1 -->|"攔截"| L["記錄原因並依重試上限退避"]
    R --> CHK["run.ps1 check (字型 / ffprobe / LUFS / 安全區查核)"]
    CHK --> G2["第二層平台把關 (guard_v4: 黑名單時段 / 去重 / 格式檢查 / post_ledger)"]
    G2 --> CDN["媒體託管 (GCS 主 CDN / robust_cdn 備援)"]
    CDN --> PUB["多平台派發 (Telegram / Threads / IG Feed / IG Reels 2x180s 輪詢)"]
    PUB -->|"IG 成功後"| STY["自動產製並發布 1080x1920 導流限動 (ig_story_publisher.py)"]
    PUB --> ENG["成長迴圈 (5 分鐘自動留言導流 / 12:45 人工草稿包 / 23:30 洞察與週報)"]
```

---

## 2. 完整每日／每週自動排程矩陣（V4.1 + video5）

**全系統禁發黑名單時段（Blackout Windows，UTC+8）**：`07:50–08:30`、`13:50–14:30`、`19:50–20:30`（避開盤前速覽高峰重疊）。

| 時段 (UTC+8) | 動作代碼 (`action`) | 頻率 | 發布平台與媒體型態 | 核心職責 |
|---|---|---|---|---|
| `07:30` | `am_news` | 每日 | TG (`photo`), Threads (`image`), IG (`image` + Story) | 早盤金融／宏觀／加密要聞圖卡 |
| `09:00` | `promo_fetch` | 每日 | 背景排程（不公開） | `fetch_exchange_promos.py` 刷新 6 間交易所候選活動 |
| `11:30` | `smc_carousel` | 週二、四、日 | Threads, IG (`CAROUSEL_ALBUM` + Story) | SMC / ICT 觀念教學 6 頁 SVG 輪播圖 |
| `12:00` | `dashboard` | 每日 | TG (`photo`) | BTC / ETH 盤面儀表板 |
| `12:45` | `engagement_pack` | 每日 | TG 內部草稿推播 | `niche_engagement_pack.py` 產出 5 則無破折號真人互動短評 |
| `15:00` | `noon_news` | 每日 | TG (`photo`), Threads (`image`) | 午盤市場要聞圖卡 |
| `17:00` | `maxpain` | 每日 | TG (`photo`), Threads (`image`) | 選擇權最大痛點面板（含 `options.json` 當日新鮮度檢查） |
| `17:30` | `market_card` | 每日 | Threads (`reel`), IG (`reel` + Story) | 60 秒看懂今天 BTC 4H 流動性直式短片（IG 每日主力行情 Reel） |
| `18:00` | `promo` | 週三、週六 | TG (`photo`), Threads (`image`), 合作群回報 | 交易所官方活動合規彙整（週上限 2 次，無推薦碼參數） |
| `18:30` | `smc_reel` | 週三、週五 | Threads (`reel`), IG (`reel` + Story) | SMC 教學輪播轉直式短影音（每週最多 2 組） |
| `19:30` | `skill_short` | 依設定啟閉 | Threads (`reel`), IG (`reel` + Story) | 交易實戰指標與量化框架短片輪播（2 交易工具 : 1 AI 量化交錯） |
| `20:30` | `macro_why` | 週間擇一 | Threads, IG（依設定） | 每週一則「為什麼漲／跌」深度短片 |
| `21:00` | `pm_news` | 每日 | TG (`photo`), Threads (`image`), IG (`image` + Story) | 晚盤要聞（週一附帶宏觀行事曆），受金融主題過濾器把關 |
| `23:30` | `growth_analytics` | 每日／定期 | 內部檔案與審查通知 | 拉取 IG/Threads 近況快照；每 3 天（達標後轉每週日）觸發 AI 復盤 |
| 隨需 (5m) | `auto_comment_responder` | 每 5 分鐘 | IG Comments / DM + Threads Replies | 比對 `POST_RESOURCE_MAP` 自動派送對應專案／教學連結與官網入口 |

---

## 3. 從零到一實作教學（5 大核心模組建置 SOP）

若要將這套自動化系統複製到全新品牌或頻道，依下列順序實作即可完成端對端上線：

### 模組 A：確定性 HTML+JS 自動生成影片引擎
1. **建立動畫時間合約**：在影片樣板 HTML 中實作全域函式 `window.setT(tSec)`，所有 K 線繪製、字幕進場、指標數字動畫都必須完全由傳入的秒數 `tSec` 決定（不可依賴非確定性的 `requestAnimationFrame` 或系統時鐘）。
2. **安全區邊距（1080×1920 直式 Reels）**：上方保留 >= `180px`、下方保留 >= `320px`、左右各保留 `>= 64px` 給 IG/Threads UI 按鈕與字幕區；文字容器務必設定自動換行（如 `.kt2`）以免觸發 `[safe-area]` 邊界裁切警告。
3. **無頭瀏覽器截幀串流進 FFmpeg**：
   - 使用 Playwright Chromium 開啟本地樣板 HTML（`viewport=1080x1920`, `device_scale_factor=1`）。
   - 依 `frame in range(total_frames)` 執行 `await page.evaluate(f"window.setT({frame/30:.6f})")`，抓取 JPEG bytes 直接寫入 `ffmpeg` 的 `-f image2pipe -vcodec mjpeg -r 30 -i -` 標準輸入。
   - 視訊編碼採 `libx264`、`yuv420p`、`-crf 18`、`-movflags +faststart`。
4. **程序化音效與響度標準化**：
   - 用 NumPy 產生低頻環境底噪、數據彈出 Pop 與轉場 Whoosh 音軌，混音後寫入 WAV。
   - 透過 FFmpeg `loudnorm=I=-16:TP=-1.5:LRA=11` 與視訊軌無損合併（`-c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2`），並以 `ffprobe` 驗證影片長度、解析度與音軌串流存在。

### 模組 B：Vertex AI 查核新聞與去 AI 味文案引擎
1. **建立共享客戶端（`vertex_ai_client.py`）**：
   - 以 Service Account 取得 OAuth Bearer Token 呼叫 Vertex AI `generateContent`（`VERTEX_PROJECT_ID`, `location="global"`）。
   - 每次呼叫前後讀寫本地 `data/gemini_usage.json`，估算費用累計達 `DAILY_CAP_NTD`（例如 `30.0`）即拋出受控異常，停止新增 AI 生成。
   - **必加過濾**：解析 `candidates[0].content.parts` 時，只串接 `not part.get("thought")` 的文字，並預設帶入 `thinkingConfig: {"thinkingLevel": "low"}`（復盤分析除外）與足夠的 `maxOutputTokens`。
2. **數字與信源核驗（`news_pipeline.py`）**：
   - 建立一級媒體網域白名單與純數字來源（`NUMERIC_ONLY_HOSTS`）。
   - 將新聞內的價格與百分比抽出後，使用 `Decimal.quantize(..., rounding=ROUND_HALF_UP)` 與即時抓取的 `spot.json` / `deriv.json` 比對，無法核實者一律捨棄。
3. **去 AI 味過濾（`de_ai_filter`）**：
   - 用正則清除零寬空白（`\u200b` 等）、長破折號（`—`）、以及常見機械轉折詞；將首行 125 字元保留給市場衝突／核心結論，避免浪費版面在日期標籤。

### 模組 C：交易所活動自動抓取與合規分享管線
1. **多源抓取器（`fetch_exchange_promos.py`）**：
   - 針對支援公開 Help Center / Announcement API（如 Zendesk JSON sections、Binance CMS JSON、OKX v5、Bybit 公告 API）的交易所發送帶逾時保護的 `GET` 請求；無公開網頁 API 的合作夥伴可透過 Telethon 唯讀監聽指定推播頻道。
   - **統一時間解析**：以 `_parse_ts_ms()` 同時支援整數 epoch 毫秒與 ISO-8601 字串（Zendesk API 常見格式）。
2. **關鍵字與合規過濾（`verify_exchange_promos.py`）**：
   - 排除含「合約、槓桿、永續、下架、維護、推薦碼、邀請」等字樣的項目；清除 URL 上任何推薦查詢參數，只保留乾淨官方公告網址。
   - 呼叫 `gemini-3.8-flash` 萃取「交易所名稱、活動標題、簡短亮點、截止日期」寫入 `campaigns_verified.json`（保留即時 `verified_at`）。
3. **動態圖卡與週報渲染（`promo_v3.py`）**：
   - `promo-weekly` 讀取 `campaigns_verified.json` 前 4 筆活躍活動渲染 `1080×1350` 圖卡與約 14.6 秒短影音；透過 `publish_gate` 鎖定「僅在有效活動窗內」與「每 ISO 週最多 2 次」兩條鐵律。

### 模組 D：雙層把關、CDN 上傳與多平台自動發布
1. **前置合規門禁（Fail-Closed）**：
   - Gate 必須預設「只要任一檢查失敗或資料檔案遺失即回傳 `ok=False`」。檢查項目包含：檔案存在性、時間戳新鮮度、禁止詞彙正則、SHA-256 內容雜湊（防重複發同一新聞或圖卡）。
2. **Meta API 穩定派發關鍵細節**：
   - **CDN 圖床**：IG/Threads API 需要公開可存取的 HTTPS 網址；實作多層上傳（GCS Signed/Public Object 為主，免費臨時圖床為備援），確保上傳後回傳可立即被 Meta 爬蟲下載的 URL。
   - **IG Reels 輪詢策略**：上傳影片 Container 後切勿僅等待 50–60 秒；實測晚間尖峰期轉碼耗時較長，應配置 **最多 2 輪重試、每輪輪詢 `36 次 × 5 秒 = 180 秒`**，並回傳結構化字典 `{ig_id, threads_id, ig_err, threads_err}` 供外層排程判斷是否需排入重試隊列。
   - **IG 發文即轉限動**：每次 IG Feed、Carousel 或 Reels 確認回傳真實 `ig_id` 後，呼叫 Pillow 繪製帶安全區邊距的 1080×1920 預覽圖卡並自動發布至 `media_type="STORIES"`，放大首頁觸及與官網導流。
3. **安全乾跑模式**：
   - 永遠在守護進程頂層保留 `LIVE_PUBLISH = False` 開關，切換時自動將 tracker、ledger、log 導向隔離目錄（如 `out/test/v4_dryrun/`），新功能必須先跑完一整輪無錯誤乾跑才切換上線。

### 模組 E：成長迴圈、自動回覆與 24/7 單例運維
1. **單篇精準資源回覆（`auto_comment_responder.py`）**：
   - 維護 `POST_RESOURCE_MAP`（關鍵詞特徵 → 對應資源標題、開源連結、官網導流連結）。
   - 巡檢未回覆留言時，先抓該篇貼文的原文 `caption` / `text` 匹配出唯一對應條目，再依使用者留言決定回覆話術；IG 端優先呼叫 Private Reply DM 端點，若無權限則安全退避為公開留言回覆。
2. **成效指標與報告（`growth_analytics.py` / `weekly_report.py`）**：
   - IG API 抓取輪播洞察時必須先判斷 `media_type == "CAROUSEL_ALBUM"`（切勿只看 `media_product_type`）；指標抓不到時保留空白並記錄缺失欄位名稱，不補 0、不估算。
   - 每 3 天（冷啟動期）或每週日產出「收藏率＋分享率」排行，選出表現最佳與最差格式，讓 `gemini-4-argon` 提出具體前 3 秒鉤子調整方向。
3. **Windows 24/7 單實例守護**：
   - 使用 OS 層級檔案鎖（`msvcrt.locking` 或專用鎖檔）包覆主守護進程於 `run_guarded.py`，確保任何情況下系統最多僅有一個排程實例運行；搭配 Windows Task Scheduler 每 5 分鐘檢查喚醒，兼顧自癒能力與零重複發文。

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
