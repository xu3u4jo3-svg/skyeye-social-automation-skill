<div align="center">
  <img src="./assets/hero-banner.svg" alt="SkyEye Social Automation Skill 橫幅" width="100%" />

  <br/><br/>

  [English](./README.md) | **繁體中文**
  &nbsp;·&nbsp;
  [系統架構](#系統端對端架構圖) ·
  [線上實戰](#線上實戰展示--skyeye-ai-天眼量化正在運行) ·
  [影音渲染管線](#雙引擎直式短影音渲染管線) ·
  [排程總覽](#每日每週自動排程總覽v41--video5) ·
  [安裝方式](#安裝與使用方式)

  <br/><br/>

  [![SkyEye AI](https://img.shields.io/badge/官網-SkyEye%20AI%20天眼量化-F5B73B?style=for-the-badge&logo=googlechrome&logoColor=0B101B)](https://skyeyeai.xyz/zh)
  [![Instagram](https://img.shields.io/badge/Instagram-@dragon__smc__crypto-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dragon_smc_crypto/)
  [![Threads](https://img.shields.io/badge/Threads-@dragon__smc__crypto-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@dragon_smc_crypto)
  [![狀態](https://img.shields.io/badge/狀態-開源公開版-38BDF8?style=for-the-badge)](https://github.com/xu3u4jo3-svg/skyeye-social-automation-skill)
  [![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)
</div>

---

## 專案簡介

**SkyEye Social Automation Skill** 將目前線上穩定運行的 **V4.1 + `video5`** 全自動影音產製與多平台社群營運架構，封裝為可直接給 AI Agent（**Antigravity**、**Claude Code** 與支援標準 `SKILL.md` 規範的工具）載入執行的標準技能套件。

### 最新 V4.1 + `video5` 規格一覽

| 核心面向 | 線上運行規格 |
|---|---|
| **雙引擎短影音產製** | **Engine A**（`HTML5 setT` → Playwright `30fps` → FFmpeg `libx264`）與 **Engine B**（`video5/reel_engine.py` Pillow 圖卡微縮放＋亮底封面，`300px`/`380px` 安全區），統一混入 NumPy 程序化 `-16 LUFS` 音效（無旁白、無非台灣腔 TTS） |
| **V4.1 三行文案規範** | 嚴格採 **3 行結構（`three_lines`）**：①結論 ②關鍵數字 ③單一輪替提問＋「僅供參考，非投資建議」；**內文不堆疊 Hashtag** |
| **平台每日頻次上限** | Threads 每日上限 `8` 篇 · IG 每日上限 `5` 篇 · IG Reels 嚴格限定 `17:00–20:00` 且每日上限 `3` 支 · IG 限動每日上限 `4` 則（發文成功後自動跟發）· Telegram 不限 |
| **五題檢查與術語白話** | `qmn_shadow.py` 檢查 **5 題可讀性**＋**23 個 SMC／衍生品術語**首次出現必附白話（最多重寫 3 次，禁止捏造數字與承諾字眼，預留 `NT$15` 給核心發文管線） |
| **關鍵字自動回覆** | `video5/keyword_reply.py`（由 `data/keyword_replies.json` 控制開關，5 分鐘巡檢，IG 私訊回覆上限 `30/時`、Threads 公開回覆 `20/時`，遇到權限錯誤自動停用） |
| **資安與單例守護** | Fail-Closed `publish_gate.py` ＋ `guard_v4`（`LIVE_PUBLISH = False` 乾跑沙盒）＋ `run_guarded.py` OS 單例檔案鎖，儲存庫 **0 金鑰外洩** |

---

## 系統端對端架構圖

<div align="center">
  <img src="./assets/pipeline-architecture.svg" alt="SkyEye 六階段全自動架構圖" width="100%" />
</div>

### 六大核心階段明細

| 階段 | 核心模組 | 職責說明 |
|---|---|---|
| **01 · 資料與活動抓取** | `fetch*.py`, `tools/fetch_exchange_promos.py`, `calendar_builder.py` | 抓取即時現貨／衍生品／選擇權最大痛點、一級財經要聞、週日 22:00 宏觀行事曆與 6 大交易所公告。 |
| **02 · AI 查核與五題把關** | `vertex_ai_client.py`, `news_pipeline.py`, `guard_v4/format_v4.py`, `video5/qmn_shadow.py` | 過濾 `thought` 推理片段、`Decimal` 數字核對、產出三行結構文案並強制檢查 **23 個專業術語是否附白話解釋**。 |
| **03 · 雙引擎影音與圖卡** | `run.ps1`, `build/video.py`, `video5/reel_engine.py`, `guard_v4/smc_carousel.py`, `ig_story_publisher.py` | Engine A（Playwright `setT` 串流）＋ Engine B（`video5` Pillow 圖卡微縮放＋亮底封面），搭配 `-16 LUFS` 音效與 6 組 SMC 輪播。 |
| **04 · 雙層合規把關** | `publish_gate.py`, `tools/check.py`, `guard_v4/`（`guard.py`, `dedupe.py`, `precheck.py`, `ledger.py`） | 執行 90 分鐘新鮮度、禁用詞正則、盤前黑名單時段（`08:10 / 14:10 / 20:10 ±20 分鐘`）、每日篇數上限與 SHA-256 去重帳本。 |
| **05 · 多平台自動派發** | `gcp_engine.py`, `robust_cdn.py`, `v3_cadence_daemon.py` | GCS 主 CDN 上傳、TG／Threads／IG 發布、IG Reels `2×180s` 長輪詢重試與成功後自動發布導流限動。 |
| **06 · 成長與單例維運** | `video5/keyword_reply.py`, `niche_engagement_pack.py`, `weekly_report.py`, `run_guarded.py` | 5 分鐘關鍵字私訊／公開回覆、12:45 防風控人工草稿包、每週唯讀收藏分享排行與 OS 單例守護。 |

---

> ### 線上實戰展示 — SkyEye AI 天眼量化正在運行
>
> 本架構目前已於實際帳號穩定運行，每天自動產製「60 秒看懂今天 BTC 流動性」短片、SMC／ICT 教學輪播與 Reels、數據驅動漲跌分析與合規交易所活動彙整，並將社群自然流量精準導向 **SkyEye AI 量化官方網站**：
>
> - **SkyEye AI 官方網站（量化工具與即時數據）**：[https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh)
> - **Instagram（Reels 短影音・SVG 教學輪播・限動導流）**：[@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)
> - **Threads（三行要聞圖卡・流動性與技巧短片）**：[@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto)

---

## 雙引擎直式短影音渲染管線

<div align="center">
  <img src="./assets/video-render-flow.svg" alt="雙引擎直式短影音渲染管線" width="100%" />
</div>

### 雙層把關與派發決策流程（Mermaid 圖解）

```mermaid
flowchart TD
    T["排程觸發 (run_guarded.py 單一檔案鎖守護)"] --> D["抓取盤面 / 選擇權 / 新聞 / 6 大交易所活動"]
    D --> AI["Vertex AI 查核與文案 (Gemini 3.8 Flash + 三行文案 + 五題 23 術語白話檢核)"]
    AI --> G1{"第一層把關: publish_gate.py"}
    G1 -->|"攔截: 過期 / 無數字依據 / 禁用詞"| STOP["封鎖發布並記錄原因"]
    G1 -->|"通過"| REN["雙引擎渲染: .venv Playwright 或 video5 Pillow + -16 LUFS 音效"]
    REN --> CHK{"run.ps1 check (字型 / ffprobe / 安全區)"}
    CHK -->|"通過"| G2{"第二層把關: guard_v4 (8 TH / 5 IG / 3 Reels 上限 / 黑名單 / 去重)"}
    G2 -->|"LIVE_PUBLISH = False"| DRY["寫入乾跑沙盒目錄 (不對外發送)"]
    G2 -->|"LIVE_PUBLISH = True"| PUB["GCS 上傳 -> 派發 TG / Threads / IG Reels (2x180s 輪詢)"]
    PUB -->|"取得真實 IG 貼文 ID"| STY["自動產製並發布 1080x1920 導流限動 (每日上限 4 則)"]
```

---

## 每日／每週自動排程總覽（V4.1 + `video5`）

| 時段 (UTC+8) | 動作代碼 | 頻率 | 發布平台與媒體型態 | 內容重點 |
|---|---|---|---|---|
| `07:30` | `am_news` | 每日 | TG (`photo`) · Threads (`image`) · IG (`image`＋限動) | 早盤總經與金融要聞圖卡 |
| `09:00` | `promo_fetch` | 每日 | 背景執行 | 更新 6 大交易所候選活動清單（`campaigns_staged.json`） |
| `11:30` | `smc_carousel` | 週二／四／日 | Threads (`image`) · IG (`CAROUSEL_ALBUM`＋限動) | 6 組輪替 SMC／ICT 實戰交易觀念 SVG 教學 |
| `12:00` | `dashboard` | 每日 | TG (`photo`) | BTC／ETH 即時盤面與衍生品儀表板 |
| `12:45` | `engagement_pack` | 每日 | TG 內部推播 | 5 則無破折號真人互動草稿（反風控人工執行） |
| `15:00` | `noon_news` | 每日 | TG (`photo`) · Threads (`image`) | 午盤市場焦點要聞圖卡 |
| `17:00` | `maxpain` | 每日 | TG (`photo`) · Threads (`image`) | 選擇權最大痛點面板（含當日新鮮度檢查） |
| `17:30` | `market_card` | 每日 | Threads (`reel`) · IG (`reel`＋限動) | 60 秒看懂今天 BTC 流動性（`video5/liquidity.py`） |
| `18:00` | `promo` | 週三／六 | TG (`photo`) · Threads (`image`)＋合作群回報 | 交易所官方活動合規彙整（每週 &lt;= 2 次、純官方連結） |
| `18:30` | `smc_reel` | 週三／五 | IG (`reel`＋限動) | SMC 教學輪播轉直式 Reels（`video5/smc_reel.py`） |
| `19:30` | `skill_short` | 每日 | Threads (`reel`) · IG (`reel`＋限動) | 交易技巧與風控短片（`video5/skill_short.py`） |
| `20:30` | `macro_why` | 週一至五（週 1 則） | TG · Threads | 100% 數據驅動「為什麼漲／跌」（BTC 單日波幅 &gt;= 3% 或週五保底） |
| `21:00` | `pm_news` | 每日 | TG (`photo`) · Threads (`image`) · IG (`image`＋限動) | 晚盤要聞（週一加發宏觀經濟行事曆） |
| `22:00` | `calendar_builder` | 週日 | 背景＋審核通知 | 自動建置下週總經大事行事曆 |
| `23:30` | `self_audit` | 每日 | 內部報表 | `growth_analytics.py` ＋ 3 天／每週 AI 復盤（另附 `weekly_report.py`） |

> **手動保護時段**：週六 `11:00 explainer`（總經深度解說）預設由前置檢查保護，需人工備妥圖卡後再放行。

---

## 安裝與使用方式

### 方式一：透過 Skills CLI 安裝
```bash
npx skills add xu3u4jo3-svg/skyeye-social-automation-skill
```

### 方式二：手動安裝至本機 Agent Skill 目錄
將 `skills/skyeye-social-automation/` 資料夾複製到對應路徑：
- **Antigravity (Windows)**：`C:\Users\<使用者>\.gemini\config\skills\skyeye-social-automation\`
- **Claude Code / macOS / Linux**：`~/.claude/skills/skyeye-social-automation/`

Skill 內部包含完整雙語對照手冊：
- [skills/skyeye-social-automation/SKILL.md](./skills/skyeye-social-automation/SKILL.md) — 核心規範與 V4.1 / `video5` 執行守則
- [skills/skyeye-social-automation/references/step_by_step_blueprint.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.md) — 繁體中文從零建置完整藍圖
- [skills/skyeye-social-automation/references/step_by_step_blueprint.en.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.en.md) — English Step-by-Step Blueprint

---

## 資安零外洩規範

本儲存庫僅收錄自動化系統架構、流程設計與開發手冊，**絕不含任何真實 API 金鑰、Token、私鑰、群組數字 ID 或私有推薦參數**：
1. 僅提供去敏後的 [.env.example](./.env.example) 環境變數名稱範例。
2. [.gitignore](./.gitignore) 預設排除 `.env`、`secrets/`、`*.session` 與各類憑證 JSON。
3. 開發或調整排程時，維持 `LIVE_PUBLISH = False` 乾跑模式與 `keyword_replies.json` `enabled: false`，避免任何誤觸發對外請求。

---

## 關注與品牌生態

| 平台 | 帳號 / 連結 | 內容特色 |
|---|---|---|
| **官方網站** | [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh) | SkyEye 天眼量化策略系統、即時盤面數據與資源彙整 |
| **Instagram** | [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/) | 每日 BTC 流動性 Reels、SMC 圖解輪播與限動導流 |
| **Threads** | [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto) | 三行盤勢快訊、宏觀要聞整理與交易技巧短片 |

> **免責聲明**：本專案僅供自動化工程與社群系統架構研究分享，所有範例與產出內容均不構成任何投資或金融操作建議。
