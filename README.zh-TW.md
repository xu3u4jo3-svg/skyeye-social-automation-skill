<div align="center">
  <img src="./assets/hero-banner.svg" alt="SkyEye Social Automation Skill 橫幅" width="100%" />

  <br/><br/>

  [English](./README.md) | **繁體中文**

  <br/>

  [![SkyEye AI](https://img.shields.io/badge/官網-SkyEye%20AI%20天眼量化-F5B73B?style=for-the-badge&logo=googlechrome&logoColor=0B101B)](https://skyeyeai.xyz/zh)
  [![Instagram](https://img.shields.io/badge/Instagram-@dragon__smc__crypto-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dragon_smc_crypto/)
  [![Threads](https://img.shields.io/badge/Threads-@dragon__smc__crypto-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@dragon_smc_crypto)
  [![Visibility](https://img.shields.io/badge/狀態-私人預覽審核版-38BDF8?style=for-the-badge)](#)
  [![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)
</div>

---

## 專案簡介

**SkyEye Social Automation Skill** 將實戰驗證的全自動影音產製與多平台社群營運架構，封裝為可直接給 AI Agent（**Antigravity**、**Claude Code** 與支援標準 `SKILL.md` 規範的工具）載入執行的標準技能套件。

透過這套 Skill，AI 助手與開發者可以從零建置、除錯並穩定維運一整套低成本、高合規的自動化媒體引擎：

- **確定性直式／橫式短影音生成**：以 `HTML5 + window.setT(sec)` 驅動 Playwright 無頭 Chromium 逐幀截取 `30fps` JPEG 串流，透過 FFmpeg `libx264` 壓製並結合 NumPy 程序化合成 `-16 LUFS` 純情境音效（不依賴非台灣腔 TTS）。
- **Vertex AI 事實驗證與去 AI 味文案**：串接 `gemini-3.8-flash` 與 `gemini-4-argon`，落實 `Decimal ROUND_HALF_UP` 數字對齊、前 125 字元折疊前 Hook 規範與每日預算保險絲。
- **6 大交易所官方活動自動抓取與篩選**：自動彙整 Bybit、Binance、OKX、Bitunix、CoinW TG 與 Ourbit 最新合規活動，經關鍵字過濾與 AI 結構化後動態渲染 `1080×1350` 週報圖卡與短片。
- **雙層 Fail-Closed 合規把關**：結合 `publish_gate.py` 與 `guard_v4`（禁發黑名單時段、SHA-256 去重帳本、`LIVE_PUBLISH = False` 隔離乾跑沙盒）。
- **多平台派發與自適應成長迴圈**：GCS 主圖床託管、Telegram／Threads／IG 圖文輪播與 Reels（`2×180s` 輪詢防逾時）、IG 發文自動轉發 `1080×1920` 導流限動、5 分鐘留言自動派送私訊／回覆，以及每週收藏分享排行復盤。

---

## 系統端對端架構圖

<div align="center">
  <img src="./assets/pipeline-architecture.svg" alt="SkyEye 六階段全自動架構圖" width="100%" />
</div>

### 六大核心階段一覽

| 階段 | 核心模組 | 職責說明 |
|---|---|---|
| **01 · 資料與活動抓取** | `fetch*.py`, `tools/fetch_exchange_promos.py` | 抓取即時現貨／衍生品／選擇權最大痛點、一級財經要聞與 6 大交易所公告。 |
| **02 · AI 查核與去 AI 味** | `vertex_ai_client.py`, `news_pipeline.py`, `tg_deepdive_engine.py` | 過濾 `thought` 推理片段、驗證數字與信源、套用 `de_ai_filter` 與每日預算控管。 |
| **03 · 視覺與影音渲染** | `run.ps1`, `build/video.py`, `build/sfx.py`, `video5/`, `carousel_builder.py`, `ig_story_publisher.py` | `window.setT(sec)` 零抖動渲染、`-16 LUFS` 音效混音、6 頁 SVG 教學輪播與限動圖卡。 |
| **04 · 雙層合規把關** | `publish_gate.py`, `tools/check.py`, `guard_v4/` | 檢查 90 分鐘新鮮度、禁用詞正則、盤前禁發黑名單時段與 SHA-256 重複發文防護。 |
| **05 · 多平台自動派發** | `gcp_engine.py`, `robust_cdn.py`, `v3_cadence_daemon.py` | GCS 主 CDN 上傳、TG／Threads／IG 發布、IG Reels 長輪詢重試與發文連鎖限動分享。 |
| **06 · 成長與單例維運** | `auto_comment_responder.py`, `niche_engagement_pack.py`, `weekly_report.py`, `run_guarded.py` | 5 分鐘精準留言／私訊導流、12:45 防風控人工互動草稿、每週數據排行與 OS 單例鎖。 |

---

> ### 線上實戰展示 — SkyEye AI 天眼量化正在運行
>
> 本架構目前已在實際帳號日更運行，每天自動產製 BTC 流動性解析短片、SMC／ICT 教學輪播、宏觀財經快訊與合規交易所活動整理，並將社群自然流量精準導向 **SkyEye AI 量化官方網站**：
>
> - **SkyEye AI 官方網站（量化工具與即時數據）**：[https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh)
> - **Instagram（Reels 短影音・SVG 教學輪播・限動導流）**：[@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)
> - **Threads（盤面討論串・要聞快訊）**：[@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto)

---

## 確定性自動影片渲染管線

<div align="center">
  <img src="./assets/video-render-flow.svg" alt="確定性自動短影音渲染管線" width="100%" />
</div>

### 雙層把關與派發決策流程（Mermaid 圖解）

```mermaid
flowchart TD
    T["排程觸發 (run_guarded.py 單一檔案鎖守護)"] --> D["抓取盤面 / 選擇權 / 新聞 / 6 大交易所活動"]
    D --> AI["Vertex AI 查核與去 AI 味 (Gemini 3.8 Flash + 每日預算鎖)"]
    AI --> G1{"第一層把關: publish_gate.py"}
    G1 -->|"攔截: 過期 / 無數字依據 / 禁用詞"| STOP["封鎖發布並記錄原因"]
    G1 -->|"通過"| REN[".venv 渲染 (Playwright 30fps + FFmpeg -16 LUFS 音效)"]
    REN --> CHK{"run.ps1 check (字型 / ffprobe / 安全區)"}
    CHK -->|"通過"| G2{"第二層把關: guard_v4 (禁發時段 / 去重 / 帳本)"}
    G2 -->|"LIVE_PUBLISH = False"| DRY["寫入乾跑沙盒目錄 (不對外發送)"]
    G2 -->|"LIVE_PUBLISH = True"| PUB["GCS 上傳 -> 派發 TG / Threads / IG Reels"]
    PUB -->|"取得真實 IG 貼文 ID"| STY["自動產製並發布 1080x1920 導流限動"]
```

---

## 每日／每週自動排程總覽（V4.1 + video5）

| 時段 (UTC+8) | 動作代碼 | 頻率 | 發布平台 | 內容重點 |
|---|---|---|---|---|
| `07:30` | `am_news` | 每日 | TG · Threads · IG（＋限動） | 早盤總經與加密貨幣要聞圖卡 |
| `09:00` | `promo_fetch` | 每日 | 背景執行 | 更新 6 大交易所候選活動清單 |
| `11:30` | `smc_carousel` | 週二／四／日 | Threads · IG（6 頁輪播＋限動） | SMC／ICT 實戰交易觀念 SVG 教學 |
| `12:00` | `dashboard` | 每日 | TG | BTC／ETH 即時盤面與衍生品儀表板 |
| `12:45` | `engagement_pack` | 每日 | TG 內部推播 | 5 則無破折號真人互動草稿（反風控人工執行） |
| `15:00` | `noon_news` | 每日 | TG · Threads | 午盤市場焦點要聞圖卡 |
| `17:00` | `maxpain` | 每日 | TG · Threads | 選擇權最大痛點面板（含當日新鮮度檢查） |
| `17:30` | `market_card` | 每日 | Threads · IG（Reels＋限動） | 60 秒看懂今日 BTC 4H 流動性直式短片 |
| `18:00` | `promo` | 週三／六 | TG · Threads | 交易所官方活動合規彙整（每週 <= 2 次、純官方連結） |
| `18:30` | `smc_reel` | 週三／五 | Threads · IG（Reels＋限動） | SMC 教學輪播轉直式短影音 |
| `19:30` | `skill_short` | 依開關啟閉 | Threads · IG（Reels＋限動） | 實戰交易指標與 AI 量化工具短片輪播 |
| `20:30` | `macro_why` | 每週一次 | Threads · IG | 週度深度「為什麼漲／跌」專題短片 |
| `21:00` | `pm_news` | 每日 | TG · Threads · IG（＋限動） | 晚盤要聞（週一加發宏觀經濟行事曆） |
| `23:30` | `growth_analytics` | 每日／週日 | 內部報表 | 成效數據快照與自適應 AI 復盤（3 天／每週） |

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

Skill 內部包含雙語對照手冊：
- [skills/skyeye-social-automation/SKILL.md](./skills/skyeye-social-automation/SKILL.md) — 核心規範與執行守則
- [skills/skyeye-social-automation/references/step_by_step_blueprint.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.md) — 繁體中文從零建置完整藍圖
- [skills/skyeye-social-automation/references/step_by_step_blueprint.en.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.en.md) — English Step-by-Step Blueprint

---

## 資安零外洩規範

本儲存庫僅收錄自動化系統架構、流程設計與開發手冊，**絕不含任何真實 API 金鑰、Token、私鑰、群組數字 ID 或私有推薦參數**：
1. 僅提供去敏後的 [.env.example](./.env.example) 環境變數名稱範例。
2. [.gitignore](./.gitignore) 預設排除 `.env`、`secrets/`、`*.session` 與各類憑證 JSON。
3. 所有程式改動皆須先於 `LIVE_PUBLISH = False` 乾跑沙盒驗證後，方可切換正式上線。

---

## 關注與品牌生態

| 平台 | 帳號 / 連結 | 內容特色 |
|---|---|---|
| **官方網站** | [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh) | SkyEye 天眼量化策略系統、即時盤面數據與資源彙整 |
| **Instagram** | [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/) | 每日 BTC 流動性 Reels、SMC 圖解輪播與限動導流 |
| **Threads** | [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto) | 盤勢觀點討論串、宏觀要聞整理與交易員互動 |

> **免責聲明**：本專案僅供自動化工程與社群系統架構研究分享，所有範例與產出內容均不構成任何投資或金融操作建議。
