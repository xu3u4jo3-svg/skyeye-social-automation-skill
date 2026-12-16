# SkyEye Social Automation — Full Architecture & Step-by-Step Blueprint

> Deep engineering manual and from-scratch replication guide for the `skyeye-social-automation` skill. Every example is strictly sanitized with environment variable names and safe placeholders—zero real API keys, tokens, or private chat/account IDs.
> Live Showcase & Platform: [SkyEye AI](https://skyeyeai.xyz/zh) · Instagram & Threads: [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)

---

## 1. End-to-End System Flow

```mermaid
flowchart TD
    S["Scheduled Trigger / run_guarded.py (Single-Lock + Task Scheduler)"] --> F["Data & Campaign Fetch (Spot / Deriv / Options / News / 6 Exchanges)"]
    F --> AI["Vertex AI Grounding (Gemini 3.8 Flash + de_ai_filter + Daily NT$30 Fuse)"]
    AI --> G1["Gate Layer 1 (publish_gate.py: Freshness / Tier-1 / Decimal / Banned Words)"]
    G1 -->|"Pass"| R["Asset Rendering (.venv: HTML setT -> Playwright -> FFmpeg libx264 + NumPy SFX -16 LUFS)"]
    G1 -->|"Block"| L["Log Rejection Reason & Apply Retry Backoff"]
    R --> CHK["run.ps1 check (Fonts / ffprobe / LUFS / Safe-Area QA)"]
    CHK --> G2["Gate Layer 2 (guard_v4: Blackouts / SHA-256 Dedupe / Precheck / Post Ledger)"]
    G2 --> CDN["Media Hosting (GCS Primary CDN / robust_cdn Fallback)"]
    CDN --> PUB["Multi-Platform Delivery (Telegram / Threads / IG Feed / IG Reels 2x180s Poll)"]
    PUB -->|"After IG Media ID Confirmed"| STY["Auto-Render & Publish 1080x1920 IG Story (ig_story_publisher.py)"]
    PUB --> ENG["Growth Loop (5m Comment Auto-Reply / 12:45 Manual Drafts / 23:30 Weekly Review)"]
```

---

## 2. Daily & Weekly Automation Cadence (V4.1 + video5)

**System-Wide Blackout Windows (UTC+8)**: `07:50–08:30`, `13:50–14:30`, `19:50–20:30` (avoids overlapping peak market-brief slots).

| Time (UTC+8) | Action Key | Frequency | Channels & Media Formats | Core Responsibility |
|---|---|---|---|---|
| `07:30` | `am_news` | Daily | TG (`photo`), Threads (`image`), IG (`image` + Story) | Morning macro, finance & crypto briefing card |
| `09:00` | `promo_fetch` | Daily | Background (Non-public) | `fetch_exchange_promos.py` refreshes 6-exchange staging pool |
| `11:30` | `smc_carousel` | Tue / Thu / Sun | Threads, IG (`CAROUSEL_ALBUM` + Story) | 6-slide SVG SMC / ICT educational carousel |
| `12:00` | `dashboard` | Daily | TG (`photo`) | BTC / ETH live spot & derivatives dashboard |
| `12:45` | `engagement_pack` | Daily | TG Internal Drafts | `niche_engagement_pack.py` generates 5 de-AI manual comment drafts |
| `15:00` | `noon_news` | Daily | TG (`photo`), Threads (`image`) | Midday market catalyst card |
| `17:00` | `maxpain` | Daily | TG (`photo`), Threads (`image`) | Options Max Pain panel (enforces same-day `options.json` freshness) |
| `17:30` | `market_card` | Daily | Threads (`reel`), IG (`reel` + Story) | 60s BTC 4H liquidity vertical Reel (daily flagship IG Reel) |
| `18:00` | `promo` | Wed / Sat | TG (`photo`), Threads (`image`), Partner Report | Compliant exchange summary (max 2/ISO week, zero referral params) |
| `18:30` | `smc_reel` | Wed / Fri | Threads (`reel`), IG (`reel` + Story) | Vertical SMC educational video converted from carousel concepts |
| `19:30` | `skill_short` | Configurable | Threads (`reel`), IG (`reel` + Story) | Rotating trading indicator & AI quant Reels (2 trading : 1 AI quant ratio) |
| `20:30` | `macro_why` | 1x / Week | Threads, IG (Configurable) | Weekly deep-dive "Why It Moved" video |
| `21:00` | `pm_news` | Daily | TG (`photo`), Threads (`image`), IG (`image` + Story) | Evening news brief + Monday macro calendar (finance semantic filter) |
| `23:30` | `growth_analytics` | Daily / Sun | Reports & Audit Bot | Metrics snapshot + 3-day cold-start / weekly AI strategic review |
| Every 5m | `auto_comment_responder` | Polling | IG Comments / DM + Threads Replies | Matches `POST_RESOURCE_MAP` to deliver project links & website funnel |

---

## 3. From-Scratch Implementation Guide (5 Core Modules)

Follow these 5 implementation stages to replicate this autonomous media pipeline for a new brand or channel:

### Module A: Deterministic HTML+JS Short-Video Engine
1. **Timeline Contract**: Expose a global `window.setT(tSec)` function inside every HTML/SVG motion template. Every candlestick draw, text reveal, and KPI counter must be purely derived from `tSec` (never rely on non-deterministic `requestAnimationFrame` wall-clock loops).
2. **1080×1920 Safe-Area Margins**: Reserve `>= 180px` at top, `>= 320px` at bottom, and `>= 64px` horizontally to clear IG/Threads UI overlays. Force clean text wrapping (e.g., `.kt2`) to eliminate `[safe-area]` clipping warnings.
3. **Headless Frame Pipe to FFmpeg**:
   - Launch Playwright Chromium (`viewport=1080x1920`, `device_scale_factor=1`).
   - Loop `frame in range(total_frames)`, call `await page.evaluate(f"window.setT({frame/30:.6f})")`, capture JPEG bytes, and stream directly to FFmpeg stdin (`-f image2pipe -vcodec mjpeg -r 30 -i -`).
   - Encode with `libx264`, `yuv420p`, `-crf 18`, `-movflags +faststart`.
4. **Procedural SFX & Loudness Normalization**:
   - Synthesize subtle ambient beds, data pop cues, and transition whooshes via NumPy into a WAV track.
   - Normalize and mux with FFmpeg (`loudnorm=I=-16:TP=-1.5:LRA=11`, `-c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2`), then assert duration, resolution, and audio streams via `ffprobe`.

### Module B: Vertex AI Grounded News & De-AI Copywriting
1. **Shared Gateway (`vertex_ai_client.py`)**:
   - Authenticate via Service Account (`GOOGLE_APPLICATION_CREDENTIALS`) to Vertex AI `generateContent` (`VERTEX_PROJECT_ID`, `location="global"`).
   - Track estimated spend in `data/gemini_usage.json` and raise a controlled stop once `DAILY_CAP_NTD` is reached.
   - **Critical Filter**: Concatenate only parts where `not part.get("thought")`, and configure `thinkingConfig: {"thinkingLevel": "low"}` with `maxOutputTokens >= 1024` for short-copy tasks.
2. **Numeric & Source Grounding (`news_pipeline.py`)**:
   - Maintain a strict tier-1 domain allowlist and numeric-only verification hosts (`NUMERIC_ONLY_HOSTS`).
   - Extract quoted prices/percentages and verify against live `spot.json` / `deriv.json` using `Decimal(..., rounding=ROUND_HALF_UP)`. Drop unverified stories immediately.
3. **De-AI & Above-the-Fold Hook (`de_ai_filter`)**:
   - Strip zero-width Unicode characters, em dashes (`—`), and robotic filler phrases; place the core market tension or verified data inside the first **125 characters**.

### Module C: Exchange Campaign Fetcher & Compliant Sharing
1. **Multi-Source Scraper (`fetch_exchange_promos.py`)**:
   - Poll public announcement/help-center JSON endpoints (Zendesk sections, Binance CMS, OKX v5, Bybit announcements) with timeouts, plus read-only Telethon channel monitoring where needed.
   - **Unified Timestamp Parsing**: Implement `_parse_ts_ms()` to support both integer epoch milliseconds and ISO-8601 strings cleanly.
2. **Compliance Filtering & Normalization (`verify_exchange_promos.py`)**:
   - Filter out futures, high-leverage, perpetuals, delistings, maintenance notices, and referral-gated promos; strip any invite/referral query parameters so only clean official URLs remain.
   - Summarize via `gemini-3.8-flash` (with safe fallback) into `campaigns_verified.json` stamped with live `verified_at`.
3. **Data-Driven Weekly Cards & Reels (`promo_v3.py`)**:
   - Render up to 4 active campaigns per `1080×1350` card / `14.6s` SFX video (`promo-weekly`), while `publish_gate` enforces active date windows and max 2 releases per ISO week.

### Module D: Dual Fail-Closed Gates, CDN & Multi-Platform Publishing
1. **Fail-Closed Pre-Publish Gate**:
   - Default to `ok=False` if any data source is stale (`>90m`), missing, unverified, hits banned-word regex, or matches an existing SHA-256 content hash.
2. **Resilient Meta Graph API Delivery**:
   - **Public HTTPS Media Hosting**: Upload primary assets to GCS (`gcp_engine.py`) with fallback CDN adapters (`robust_cdn.py`).
   - **IG Reels Long Polling**: Transcoding spikes in the evening routinely exceed 60 seconds; configure **2 attempts × `36 × 5s = 180s`** container status polling and return structured status dicts (`{ig_id, threads_id, ig_err, threads_err}`).
   - **Automatic IG Story Amplification**: Whenever any IG Feed, Carousel, or Reel returns a confirmed `ig_id`, render a safe-area `1080×1920` preview card with Pillow (sanitized via `_strip_tofu()`) and publish it to `media_type="STORIES"`.
3. **Isolated Dry-Run Sandbox**:
   - Keep a top-level `LIVE_PUBLISH = False` switch that redirects trackers, ledgers, and logs to `out/test/v4_dryrun/` with zero external network posts.

### Module E: Growth Loop, Keyword Auto-Responder & 24/7 Supervision
1. **Per-Post Resource Routing (`auto_comment_responder.py`)**:
   - Maintain `POST_RESOURCE_MAP` (caption fingerprint → specific repo/tool URL + website funnel `https://skyeyeai.xyz/zh`).
   - On unread comments, inspect the parent post caption/text first, filter reply text with `publish_gate.scan_text()`, attempt IG Private Reply DM first, and fall back safely to public comment reply.
2. **Read-Only Analytics & Weekly Review (`growth_analytics.py` / `weekly_report.py`)**:
   - Always check `media_type == "CAROUSEL_ALBUM"` before `media_product_type` (Meta labels carousels as `FEED`). Leave unavailable insight metrics blank rather than estimating zero.
   - Rank top 5 formats to keep and bottom 3 to drop by `(saved + shares)` / `(reposts + quotes)` and generate next-cycle hooks via `gemini-4-argon`.
3. **24/7 Windows Single-Instance Supervision**:
   - Wrap the main cadence loop in `run_guarded.py` using an OS-level lock file plus a 5-minute Windows Task Scheduler respawn rule—guaranteeing self-healing recovery with zero duplicate posts.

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
