<div align="center">
  <img src="./assets/hero-banner.svg" alt="SkyEye Social Automation Skill Banner" width="100%" />

  <br/><br/>

  **English** | [繁體中文](./README.zh-TW.md)
  &nbsp;·&nbsp;
  [Architecture](#end-to-end-architecture) ·
  [Live Showcase](#live-in-production--powered-by-skyeye-ai) ·
  [Video Pipeline](#dual-short-video-rendering-pipeline) ·
  [Cadence](#daily--weekly-automation-cadence-v41--video5) ·
  [Install](#installation)

  <br/><br/>

  [![SkyEye AI](https://img.shields.io/badge/Platform-SkyEye%20AI-F5B73B?style=for-the-badge&logo=googlechrome&logoColor=0B101B)](https://skyeyeai.xyz/zh)
  [![Instagram](https://img.shields.io/badge/Instagram-@dragon__smc__crypto-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dragon_smc_crypto/)
  [![Threads](https://img.shields.io/badge/Threads-@dragon__smc__crypto-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@dragon_smc_crypto)
  [![Status](https://img.shields.io/badge/Status-Open%20Source%20Public-38BDF8?style=for-the-badge)](https://github.com/xu3u4jo3-svg/skyeye-social-automation-skill)
  [![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)
</div>

---

## Overview

**SkyEye Social Automation Skill** packages an end-to-end, live-production **V4.1 + `video5`** media and social operations architecture into a portable AI Agent Skill (compatible with **Antigravity**, **Claude Code**, and standard `SKILL.md` workflows).

### Live V4.1 + `video5` Spec Snapshot

| Dimension | Production Specification |
|---|---|
| **Dual Video Engines** | **Engine A** (`HTML5 setT` → Playwright `30fps` → FFmpeg `libx264`) &amp; **Engine B** (`video5/reel_engine.py` Pillow cards + zoom + bright cover, `300px`/`380px` UI safe zone), muxed with procedural NumPy `-16 LUFS` SFX (zero unnatural TTS) |
| **V4.1 Copy Standard** | Strict **3-line format (`three_lines`)**: Conclusion / Verified Numbers / Single Rotating Question + disclaimer (`僅供參考，非投資建議`), zero hashtags in post body |
| **Platform Daily Caps** | Threads max `8/day` · IG max `5/day` · IG Reels max `3/day` strictly in `17:00–20:00` · IG Story max `4/day` (auto-shared after IG posts) · Telegram unlimited |
| **Quality &amp; AI Gate** | **5-Question Quality Gate** + **23-term SMC/derivatives plain-language gloss checker** (`qmn_shadow.py`, max 3 rewrites, `NT$15` reserved for core pipeline inside `NT$30/day` Vertex AI fuse) |
| **Keyword Auto-Reply** | `video5/keyword_reply.py` (config-gated `data/keyword_replies.json`, 5m poll, IG Private Reply DM `30/hr` + Threads public reply `20/hr`, auto-disables on `PERM_ERR`) |
| **Zero-Leak Compliance** | Fail-closed `publish_gate.py` + `guard_v4` (`LIVE_PUBLISH = False` dry-run sandbox) + OS file-lock single-instance daemon (`run_guarded.py`) + 0 secrets in repo |

---

## End-to-End Architecture

<div align="center">
  <img src="./assets/pipeline-architecture.svg" alt="SkyEye 6-Stage Automation Architecture" width="100%" />
</div>

### Core Modules at a Glance

| Stage | Key Components | Primary Responsibility |
|---|---|---|
| **01 · Data &amp; Exchange Fetch** | `fetch*.py`, `tools/fetch_exchange_promos.py`, `calendar_builder.py` | Real-time spot/deriv/options snapshots, tier-1 finance news, Sunday 22:00 macro calendar build, and 6-exchange official campaign scraping. |
| **02 · AI Grounding &amp; 5-Q Gate** | `vertex_ai_client.py`, `news_pipeline.py`, `guard_v4/format_v4.py`, `video5/qmn_shadow.py` | Filters `thought` chain leakage, enforces `Decimal ROUND_HALF_UP` grounding, formats strict 3-line copy, and verifies **23 jargon terms** have plain-language glosses. |
| **03 · Dual Visual &amp; Video Render** | `run.ps1`, `build/video.py`, `video5/reel_engine.py`, `guard_v4/smc_carousel.py`, `ig_story_publisher.py` | Engine A (Playwright `setT` pipe) + Engine B (`video5` Pillow zoom + bright covers, `300px`/`380px` safe margins), `-16 LUFS` procedural SFX, and 6-deck SMC carousels. |
| **04 · Fail-Closed Gates** | `publish_gate.py`, `tools/check.py`, `guard_v4/` (`guard.py`, `dedupe.py`, `precheck.py`, `ledger.py`) | Enforces 90m freshness, banned-word regex, market-brief blackouts (`08:10 / 14:10 / 20:10 ±20m`), daily caps (`8 TH / 5 IG / 3 Reels`), and SHA-256 dedupe ledger. |
| **05 · Multi-Platform Delivery** | `gcp_engine.py`, `robust_cdn.py`, `v3_cadence_daemon.py` | GCS CDN primary upload, TG/Threads/IG publishing, `2×180s` IG Reels container polling, and automatic Pillow IG Story cross-posting (`max 4/day`). |
| **06 · Growth &amp; Supervision** | `video5/keyword_reply.py`, `niche_engagement_pack.py`, `weekly_report.py`, `run_guarded.py` | Config-gated 5m keyword DM (`30/hr` IG / `20/hr` Threads), anti-ban manual comment drafts (`12:45`), read-only weekly saved/shares report, and OS-lock single-instance daemon. |

---

> ### Live in Production — Powered by SkyEye AI
>
> This exact V4.1 + `video5` workflow runs in live production every day—publishing 60s BTC liquidity Reels, SMC/ICT educational carousels &amp; Reels, data-driven macro analyses, and verified exchange updates across **@dragon_smc_crypto**, routing organic traffic straight to the **SkyEye AI Quantitative Platform**.
>
> - **Quant Platform &amp; Tools**: [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh)
> - **Instagram (Reels · Carousels · Stories)**: [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)
> - **Threads (Market Cards &amp; Reels)**: [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto)

---

## Dual Short-Video Rendering Pipeline

<div align="center">
  <img src="./assets/video-render-flow.svg" alt="Dual Short-Video Render Pipeline" width="100%" />
</div>

### Fail-Closed Compliance &amp; Publish Decision Flow

```mermaid
flowchart TD
    T["Scheduled Slot (run_guarded.py OS-Lock Daemon)"] --> D["Fetch Spot / Options / News / 6-Exchange Promos"]
    D --> AI["Vertex AI Grounding (Gemini 3.8 Flash + 3-Line Copy + 5-Q / 23-Term Gloss)"]
    AI --> G1{"Layer 1: publish_gate.py"}
    G1 -->|"Fail: Stale / Unverified / Banned"| STOP["Block Release & Log Reason"]
    G1 -->|"Pass"| REN["Dual Renderers: .venv Playwright OR video5 Pillow + -16 LUFS SFX"]
    REN --> CHK{"run.ps1 check (LUFS / Fonts / Safe-Area)"}
    CHK -->|"Pass"| G2{"Layer 2: guard_v4 (8 TH / 5 IG / 3 Reels Cap / Blackout / Dedupe)"}
    G2 -->|"LIVE_PUBLISH = False"| DRY["Write to out/test/v4_dryrun/ (Zero External Calls)"]
    G2 -->|"LIVE_PUBLISH = True"| PUB["Upload GCS CDN -> Publish TG / Threads / IG Reels (2x180s Poll)"]
    PUB -->|"IG Media ID Confirmed"| STY["Auto-Render & Publish 1080x1920 IG Story (Max 4/day)"]
```

---

## Daily &amp; Weekly Automation Cadence (V4.1 + `video5`)

| Time (UTC+8) | Action | Frequency | Channels &amp; Format | Purpose |
|---|---|---|---|---|
| `07:30` | `am_news` | Daily | TG (`photo`) · Threads (`image`) · IG (`image` + Story) | Morning macro &amp; finance briefing card |
| `09:00` | `promo_fetch` | Daily | Background | Refresh 6-exchange official campaign staging (`campaigns_staged.json`) |
| `11:30` | `smc_carousel` | Tue / Thu / Sun | Threads (`image`) · IG (`CAROUSEL_ALBUM` + Story) | 6-deck rotating SVG SMC/ICT educational carousels |
| `12:00` | `dashboard` | Daily | TG (`photo`) | Live BTC / ETH spot &amp; derivatives dashboard |
| `12:45` | `engagement_pack` | Daily | TG Internal Drafts | 5 manual de-AI trader comment drafts (anti-ban protection) |
| `15:00` | `noon_news` | Daily | TG (`photo`) · Threads (`image`) | Midday market catalyst card |
| `17:00` | `maxpain` | Daily | TG (`photo`) · Threads (`image`) | Options Max Pain panel with same-day freshness gate |
| `17:30` | `market_card` | Daily | Threads (`reel`) · IG (`reel` + Story) | 60s BTC 4H liquidity vertical Reel (`video5/liquidity.py`) |
| `18:00` | `promo` | Wed / Sat | TG (`photo`) · Threads (`image`) + Partner Report | Verified exchange summary (&lt;=2/ISO week, clean official URLs) |
| `18:30` | `smc_reel` | Wed / Fri | IG (`reel` + Story) | SMC carousel concepts rendered as vertical Reels (`video5/smc_reel.py`) |
| `19:30` | `skill_short` | Daily | Threads (`reel`) · IG (`reel` + Story) | Rotating trading &amp; risk-management tip Reels (`video5/skill_short.py`) |
| `20:30` | `macro_why` | Mon–Fri (1x/wk) | TG · Threads | 100% data-driven "Why It Moved" brief on `\|BTC 24h\| >= 3%` or Fri fallback |
| `21:00` | `pm_news` | Daily | TG (`photo`) · Threads (`image`) · IG (`image` + Story) | Evening news brief + Monday macro calendar |
| `22:00` | `calendar_builder` | Sun | Background + Audit Bot | Auto-builds next week's official macro event calendar |
| `23:30` | `self_audit` | Daily | Reports &amp; Review Engine | `growth_analytics.py` + adaptive 3-day/weekly `gemini-4-argon` review |

> **Manual / Guarded Slot**: `Sat 11:00 explainer` remains in `CADENCE` as a precheck-guarded slot until macro explainer slides are staged manually.

---

## Installation

### Option 1: Skills CLI (`npx skills`)
```bash
npx skills add xu3u4jo3-svg/skyeye-social-automation-skill
```

### Option 2: Manual Installation (Antigravity / Claude Code)
Copy `skills/skyeye-social-automation/` into your global agent skills directory:
- **Antigravity (Windows)**: `C:\Users\<USER>\.gemini\config\skills\skyeye-social-automation\`
- **Claude Code / POSIX**: `~/.claude/skills/skyeye-social-automation/`

Inside the skill package:
- [skills/skyeye-social-automation/SKILL.md](./skills/skyeye-social-automation/SKILL.md) — Core skill rules &amp; V4.1/`video5` operations playbook
- [skills/skyeye-social-automation/references/step_by_step_blueprint.en.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.en.md) — Complete English from-scratch blueprint
- [skills/skyeye-social-automation/references/step_by_step_blueprint.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.md) — 繁體中文從零建置完整藍圖

---

## Zero-Leak Security Rules

This repository contains **architecture instructions only**—zero real API keys, tokens, chat IDs, GCP project IDs, or private referral links:
1. Reference only environment variable names (see [.env.example](./.env.example)).
2. Keep `.env`, `secrets/`, `*.session`, and service account JSON files excluded via [.gitignore](./.gitignore).
3. Keep `data/keyword_replies.json` and `LIVE_PUBLISH` toggled off (`false` / dry-run) during any development or template testing.

---

## Connect with SkyEye AI

| Channel | Handle / Link | What You'll Find |
|---|---|---|
| **Official Website** | [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh) | Quantitative strategy tools, market dashboards &amp; SkyEye ecosystem |
| **Instagram** | [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/) | Daily BTC liquidity Reels, SMC carousels &amp; market Stories |
| **Threads** | [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto) | Real-time market cards, macro takes &amp; trading tip Reels |

> **Disclaimer**: This repository documents an engineering and content-automation workflow for educational and technical reference only. Nothing in this skill or its generated templates constitutes financial or investment advice.
