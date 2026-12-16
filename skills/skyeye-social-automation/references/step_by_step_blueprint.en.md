# SkyEye Social Automation — Full Architecture & Step-by-Step Blueprint (V4.1 + `video5`)

> Deep engineering manual and from-scratch replication guide for the `skyeye-social-automation` skill. Every example is strictly sanitized with environment variable names and safe placeholders—zero real API keys, tokens, or private chat/account IDs.
> Live Showcase & Platform: [SkyEye AI](https://skyeyeai.xyz/zh) · Instagram & Threads: [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)

---

## 1. End-to-End System Flow

```mermaid
flowchart TD
    S["Scheduled Trigger / run_guarded.py (OS Single-Lock + Task Scheduler)"] --> F["Data & Campaign Fetch (Spot / Deriv / Options / News / 6 Exchanges)"]
    F --> AI["Vertex AI Grounding + 3-Line Copy + 5-Q / 23-Term Gloss (NT$30 Fuse)"]
    AI --> G1["Gate Layer 1 (publish_gate.py: 90m Freshness / Tier-1 / Decimal / Banned Words)"]
    G1 -->|"Pass"| R["Dual Renderers (Engine A: Playwright setT / Engine B: video5 Pillow + -16 LUFS SFX)"]
    G1 -->|"Block"| L["Log Rejection Reason & Apply Backoff"]
    R --> CHK["run.ps1 check (Fonts / ffprobe / LUFS / 300-380px Safe-Area QA)"]
    CHK --> G2["Gate Layer 2 (guard_v4: 8 TH / 5 IG / 3 Reels Cap / Blackouts / Dedupe)"]
    G2 --> CDN["Media Hosting (GCS Primary CDN / robust_cdn Fallback)"]
    CDN --> PUB["Multi-Platform Delivery (Telegram / Threads / IG Feed / IG Reels 2x180s Poll)"]
    PUB -->|"After IG Media ID Confirmed"| STY["Auto-Render & Publish 1080x1920 IG Story (Max 4/day)"]
    PUB --> ENG["Growth Loop (5m Keyword DM 30/hr / 12:45 Manual Drafts / 23:30 Weekly Report)"]
```

---

## 2. Daily & Weekly Automation Cadence (V4.1 + `video5` Live State)

**System-Wide Blackout Windows (UTC+8)**: `07:50–08:30`, `13:50–14:30`, `19:50–20:30` (avoids overlapping peak market-brief slots).
**Daily Caps (`guard_v4/format_v4.py`)**: Threads `<= 8/day` · IG `<= 5/day` · IG Reels strictly within `17:00–20:00` and `<= 3/day` · IG Stories `<= 4/day` (independent counter).

| Time (UTC+8) | Action Key | Frequency | Channels & Media Formats | Core Responsibility |
|---|---|---|---|---|
| `07:30` | `am_news` | Daily | TG (`photo`), Threads (`image`), IG (`image` + Story) | Morning macro, finance & crypto briefing card |
| `09:00` | `promo_fetch` | Daily | Background (Non-public) | `fetch_exchange_promos.py` refreshes 6-exchange staging pool |
| `11:30` | `smc_carousel` | Tue / Thu / Sun | Threads (`image`), IG (`CAROUSEL_ALBUM` + Story) | `guard_v4/smc_carousel.py` 6-deck rotating SMC/ICT carousels |
| `12:00` | `dashboard` | Daily | TG (`photo`) | BTC / ETH live spot & derivatives dashboard |
| `12:45` | `engagement_pack` | Daily | TG Internal Drafts | `niche_engagement_pack.py` generates 5 de-AI manual comment drafts |
| `15:00` | `noon_news` | Daily | TG (`photo`), Threads (`image`) | Midday market catalyst card |
| `17:00` | `maxpain` | Daily | TG (`photo`), Threads (`image`) | Options Max Pain panel (enforces same-day `options.json` freshness) |
| `17:30` | `market_card` | Daily | Threads (`reel`), IG (`reel` + Story) | 60s BTC 4H liquidity vertical Reel (`video5/liquidity.py`) |
| `18:00` | `promo` | Wed / Sat | TG (`photo`), Threads (`image`), Partner Report | Compliant exchange summary (max 2/ISO week, zero referral params) |
| `18:30` | `smc_reel` | Wed / Fri | IG (`reel` + Story) | Vertical SMC educational video (`video5/smc_reel.py`, max 2 decks/wk) |
| `19:30` | `skill_short` | Daily | Threads (`reel`), IG (`reel` + Story) | Trading & risk tips vertical Reels (`video5/skill_short.py`) |
| `20:30` | `macro_why` | Mon–Fri (1x/wk) | TG, Threads | 100% data-driven "Why It Moved" brief (`\|BTC 24h\| >= 3%` or Fri fallback, zero AI) |
| `21:00` | `pm_news` | Daily | TG (`photo`), Threads (`image`), IG (`image` + Story) | Evening news brief + Monday macro calendar (finance semantic filter) |
| `22:00` | `calendar_builder` | Sun | Background + Audit Bot | Auto-builds next week's official macro event calendar |
| `23:30` | `self_audit` | Daily | Reports & Audit Bot | `growth_analytics.py` + 3-day/weekly AI review (`weekly_report.py` CLI) |
| Every 5m | `keyword_reply` | Polling | IG Private DM / Threads Reply | `video5/keyword_reply.py` config-gated keyword DM & reply routing |

> Note: `Sat 11:00 explainer` remains in `CADENCE` as a precheck-guarded slot until macro explainer slides are staged manually.

---

## 3. From-Scratch Implementation Guide (5 Core Modules)

Follow these 5 implementation stages to replicate this autonomous media pipeline for a new brand or channel:

### Module A: Dual Deterministic Short-Video Rendering Pipeline
1. **Engine A — HTML5 + Playwright (`.venv` via `run.ps1`)**:
   - Expose a global `window.setT(tSec)` function inside every HTML/SVG motion template so every frame renders deterministically without wall-clock `requestAnimationFrame` jitter.
   - Stream `1080×1920` `30fps` JPEG captures from Playwright Chromium into FFmpeg stdin (`libx264`, `yuv420p`, `-crf 18`, `-movflags +faststart`).
2. **Engine B — `video5/reel_engine.py` (Daily Production Reel Engine)**:
   - Render fixed-layout Pillow cards (`NotoSansTC-wght.ttf`) covering intro badge/headline, auto-scaling numbered caption panels, closing question card, subtle zoom motion, and a bright-contrast Reel cover.
   - Enforce **`SAFE_TOP = 300px`** and **`SAFE_BOTTOM = H - 380px`** margins so IG/Threads UI overlays never clip captions.
3. **Procedural SFX & Loudness Normalization**:
   - Synthesize subtle ambient beds and transition cues via NumPy (zero narration, zero music, zero non-native TTS), normalize and mux via FFmpeg (`loudnorm=I=-16:TP=-1.5:LRA=11`, AAC 48kHz stereo), and validate with `ffprobe` / `check.py`.

### Module B: Vertex AI Grounding, 3-Line Copy & 5-Question Quality Gate
1. **Shared Gateway (`vertex_ai_client.py`)**:
   - Authenticate via Service Account (`GOOGLE_APPLICATION_CREDENTIALS`) to Vertex AI `generateContent` (`VERTEX_PROJECT_ID`, `location="global"`), tracking estimated spend in `data/gemini_usage.json` under a `DAILY_CAP_NTD = 30.0` fuse.
   - **Critical Filter**: Concatenate only parts where `not part.get("thought")`, and set `thinkingConfig: {"thinkingLevel": "low"}` with `maxOutputTokens >= 1024` for short-copy tasks.
2. **V4.1 3-Line Format & Numeric Grounding (`guard_v4/format_v4.py` + `news_pipeline.py`)**:
   - Strictly output `three_lines(conclusion, numbers, question)`—Line 1 takeaway, Line 2 verified numbers (`Decimal ROUND_HALF_UP` against live `spot.json`/`deriv.json`), Line 3 rotating question (`video5/questions.py`) + mandatory disclaimer—with **zero hashtags in the post body**.
3. **5-Question Quality Check & 23-Term Jargon Glossing (`video5/qmn_shadow.py`)**:
   - Score educational and market Reels (`1–5` across readability, conclusion clarity, benefit, save/share trigger, niche competitiveness) and verify **23 SMC/ICT/derivatives terms** (`OB`, `FVG`, `IFVG`, `BOS`, `CHoCH`, `MSS`, `VWAP`, `OI`, `Funding Rate`, etc.) carry plain-language explanations on first mention. Allow up to 3 guarded rewrites (zero invented numbers/tickers/promises) while reserving `NT$15` for core news/dedupe flows.

### Module C: Exchange Campaign Fetcher & Compliant Sharing
1. **Multi-Source Scraper (`tools/fetch_exchange_promos.py`)**: Daily `09:00` scrape across Bybit, Binance, OKX, Bitunix Zendesk API, Ourbit Zendesk API, and partner CoinW TG feed, using `_parse_ts_ms()` for both epoch ms and ISO-8601 strings.
2. **Compliance Filtering & Normalization (`tools/verify_exchange_promos.py`)**: Strip futures/leverage/maintenance notices and any invite/referral query params; normalize clean official URLs via `gemini-3.8-flash` into `campaigns_verified.json`.
3. **Data-Driven Weekly Cards & Reels (`promo/promo_v3.py`)**: Render up to 4 active campaigns (`promo-weekly`, `1080×1350` + short video) while `publish_gate` enforces active date windows and max 2 releases per ISO week.

### Module D: Dual Fail-Closed Gates, CDN & Multi-Platform Publishing
1. **Fail-Closed Gate & Daily Platform Caps**:
   - `publish_gate.py` blocks stale (`>90m`), unverified, or banned-phrase drafts; `guard_v4/` enforces cadence blackouts, daily caps (`8 TH / 5 IG / 3 IG Reels in 17:00–20:00`), SHA-256 dedupe (no retries when skipped by dedupe), and `post_ledger.jsonl` reservation.
   - Keep `LIVE_PUBLISH = False` during changes so outputs stay isolated in `out/test/v4_dryrun/`.
2. **Resilient Meta Graph API Delivery**:
   - Upload media to GCS (`gcp_engine.py`) with `robust_cdn.py` fallback; poll IG Reels containers across **2 attempts × `36 × 5s = 180s`** and return structured `{ig_id, threads_id, ig_err, threads_err}` results.
   - After any confirmed IG post/carousel/Reel ID, call `ig_story_publisher.py` (with `_strip_tofu()` anti-emoji-box sanitization) to cross-post a `1080×1920` Story (`max 4/day`) routing users to `https://skyeyeai.xyz/zh`.

### Module E: Config-Gated Keyword DM, Weekly Reports & 24/7 Supervision
1. **Config-Gated Keyword Auto-Responder (`video5/keyword_reply.py`)**:
   - Controlled via `data/keyword_replies.json` (`enabled=false` logs read hits without sending); polls 7-day media every 5 minutes, sends IG Private Reply DMs (`30/hr`, 7-day per-user dedupe) and Threads public replies (`20/hr`), rotates variants deterministically via `zlib.crc32`, passes banned-word checks, and auto-disables on `PERM_ERR`.
2. **Read-Only Analytics & Weekly Review (`growth_analytics.py` / `weekly_report.py`)**:
   - Always check `media_type == "CAROUSEL_ALBUM"` first; `weekly_report.py` ranks top 5 formats to keep and bottom 3 to drop by saved/shares & reposts/quotes into `reports/weekly_YYYYMMDD.md` & `.csv` (token-redacted via `_san()`).
3. **24/7 Windows Single-Instance Supervision**:
   - Wrap the cadence daemon in `run_guarded.py` with an OS-level lock file plus a 5-minute Windows Task Scheduler respawn rule for self-healing recovery with zero duplicate posts.

---

## 4. Sanitized `.env.example` Template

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

# --- Brand Funnel ---
BRAND_SITE_URL=https://skyeyeai.xyz/zh
```
