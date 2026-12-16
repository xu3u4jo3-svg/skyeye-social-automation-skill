<div align="center">
  <img src="./assets/hero-banner.svg" alt="SkyEye Social Automation Skill Banner" width="100%" />

  <br/><br/>

  **English** | [繁體中文](./README.zh-TW.md)

  <br/>

  [![SkyEye AI](https://img.shields.io/badge/Platform-SkyEye%20AI-F5B73B?style=for-the-badge&logo=googlechrome&logoColor=0B101B)](https://skyeyeai.xyz/zh)
  [![Instagram](https://img.shields.io/badge/Instagram-@dragon__smc__crypto-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dragon_smc_crypto/)
  [![Threads](https://img.shields.io/badge/Threads-@dragon__smc__crypto-000000?style=for-the-badge&logo=threads&logoColor=white)](https://www.threads.com/@dragon_smc_crypto)
  [![Visibility](https://img.shields.io/badge/Repo-Private%20Preview-38BDF8?style=for-the-badge)](#)
  [![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)
</div>

---

## Overview

**SkyEye Social Automation Skill** packages an end-to-end, production-tested autonomous media and social operations architecture into a portable AI Agent Skill (compatible with **Antigravity**, **Claude Code**, and standard `SKILL.md` workflows).

It gives AI coding agents a deterministic blueprint to build, debug, and operate:

- **Zero-jitter vertical & horizontal video generation** (`HTML5 + window.setT(sec)` → headless Playwright `30fps` pipe → FFmpeg `libx264` + NumPy procedural `-16 LUFS` SFX, no non-native TTS).
- **Vertex AI grounded finance news & de-AI copywriting** (`gemini-3.8-flash` / `gemini-4-argon`, `Decimal ROUND_HALF_UP` numeric verification, 125-char mobile Hook rule, daily budget fuse).
- **6-Exchange official campaign aggregator** (Bybit, Binance, OKX, Bitunix, CoinW TG, Ourbit → compliance keyword filtering → AI normalization → data-driven `1080×1350` cards & Reels).
- **Dual fail-closed compliance gates** (`publish_gate.py` + `guard_v4` blackout windows, SHA-256 duplicate ledger, isolated `LIVE_PUBLISH = False` dry-run sandbox).
- **Multi-platform publishing & adaptive growth loop** (GCS primary CDN, Telegram, Threads, IG Feed/Carousels/Reels with `2×180s` poll retries, automatic Pillow `1080×1920` IG Story share, 5-minute keyword DM/comment responder, and weekly saved/shares audit).

---

## End-to-End Architecture

<div align="center">
  <img src="./assets/pipeline-architecture.svg" alt="SkyEye 6-Stage Automation Architecture" width="100%" />
</div>

### Core Modules at a Glance

| Stage | Key Components | Primary Responsibility |
|---|---|---|
| **01 · Data & Exchange Fetch** | `fetch*.py`, `tools/fetch_exchange_promos.py` | Real-time spot/deriv/options snapshots, tier-1 finance news, and 6-exchange official campaign scraping. |
| **02 · AI Grounding & De-AI** | `vertex_ai_client.py`, `news_pipeline.py`, `tg_deepdive_engine.py` | Filters `thought` chain leakage, enforces `Decimal` number grounding, applies `de_ai_filter` & 125-char Hooks under a strict daily spend cap. |
| **03 · Visual & Video Render** | `run.ps1`, `build/video.py`, `build/sfx.py`, `video5/`, `carousel_builder.py`, `ig_story_publisher.py` | Deterministic `window.setT(sec)` frame pipe, `-16 LUFS` procedural SFX, 6-slide SVG Carousels, and safe-area `1080×1920` Stories. |
| **04 · Fail-Closed Gates** | `publish_gate.py`, `tools/check.py`, `guard_v4/` | Enforces 90m freshness, banned-word regex, market-brief blackouts (`08:10 / 14:10 / 20:10 ±20m`), and SHA-256 dedupe ledger. |
| **05 · Multi-Platform Delivery** | `gcp_engine.py`, `robust_cdn.py`, `v3_cadence_daemon.py` | GCS CDN primary upload, TG/Threads/IG publishing, `2×180s` IG Reels container polling, and automatic IG Story cross-posting. |
| **06 · Growth & Supervision** | `auto_comment_responder.py`, `niche_engagement_pack.py`, `weekly_report.py`, `run_guarded.py` | 5m keyword DM/reply routing, anti-ban manual comment drafts, weekly saved/shares ranking, and OS file-lock single-instance supervision. |

---

> ### Live in Production — Powered by SkyEye AI
>
> This exact workflow runs in live production every day—publishing real-time BTC/ETH liquidity Reels, SMC/ICT educational carousels, macro briefs, and verified exchange updates across **@dragon_smc_crypto** while routing organic traffic directly to the **SkyEye AI Quantitative Platform**.
>
> - **Quant Platform & Tools**: [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh)
> - **Instagram (Reels · Carousels · Stories)**: [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/)
> - **Threads (Trader Polls & Market Threads)**: [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto)

---

## Deterministic Video Rendering Flow

<div align="center">
  <img src="./assets/video-render-flow.svg" alt="Deterministic Short-Video Render Pipeline" width="100%" />
</div>

### Fail-Closed Compliance & Publish Gate Flow

```mermaid
flowchart TD
    T["Scheduled Slot (run_guarded.py Single-Lock Daemon)"] --> D["Fetch Spot / Options / News / 6-Exchange Promos"]
    D --> AI["Vertex AI Grounding (Gemini 3.8 Flash + de_ai_filter + Daily Cap)"]
    AI --> G1{"Layer 1: publish_gate.py"}
    G1 -->|"Fail: Stale / Unverified / Banned"| STOP["Block Release & Log Reason"]
    G1 -->|"Pass"| REN["Render in .venv (Playwright + FFmpeg -16 LUFS SFX)"]
    REN --> CHK{"run.ps1 check (LUFS / Fonts / Safe-Area)"}
    CHK -->|"Pass"| G2{"Layer 2: guard_v4 (Blackout / Dedupe / Ledger)"}
    G2 -->|"LIVE_PUBLISH = False"| DRY["Write to out/test/v4_dryrun/ (Zero External Calls)"]
    G2 -->|"LIVE_PUBLISH = True"| PUB["Upload GCS CDN -> Publish TG / Threads / IG Reels"]
    PUB -->|"IG Media ID Confirmed"| STY["Auto-Generate & Publish 1080x1920 IG Story"]
```

---

## Daily & Weekly Automation Cadence (V4.1 + video5)

| Time (UTC+8) | Action | Frequency | Channels | Purpose |
|---|---|---|---|---|
| `07:30` | `am_news` | Daily | TG · Threads · IG (+ Story) | Morning macro & crypto briefing card |
| `09:00` | `promo_fetch` | Daily | Background | Refresh 6-exchange official campaign staging |
| `11:30` | `smc_carousel` | Tue / Thu / Sun | Threads · IG (`CAROUSEL_ALBUM`) | 6-slide SVG SMC/ICT educational deck |
| `12:00` | `dashboard` | Daily | TG | Live BTC / ETH spot & derivatives dashboard |
| `12:45` | `engagement_pack` | Daily | TG Internal Drafts | 5 manual de-AI trader comment drafts (anti-ban) |
| `15:00` | `noon_news` | Daily | TG · Threads | Midday market catalyst card |
| `17:00` | `maxpain` | Daily | TG · Threads | Options Max Pain panel with same-day freshness gate |
| `17:30` | `market_card` | Daily | Threads · IG (`reel` + Story) | 60s BTC 4H liquidity vertical Reel |
| `18:00` | `promo` | Wed / Sat | TG · Threads | Verified official exchange summary (<=2/wk, clean URLs) |
| `18:30` | `smc_reel` | Wed / Fri | Threads · IG (`reel` + Story) | Vertical SMC educational video |
| `19:30` | `skill_short` | Configurable | Threads · IG (`reel` + Story) | Rotating open-source trading & quant tool Reels |
| `20:30` | `macro_why` | 1x / Week | Threads · IG | Deep-dive price driver breakdown |
| `21:00` | `pm_news` | Daily | TG · Threads · IG (+ Story) | Evening news brief + Monday macro calendar |
| `23:30` | `growth_analytics` | Daily / Sun | Reports & Review | Snapshot + 3-day cold-start / weekly AI review |

---

## Installation

### Option 1: Skills CLI (`npx skills`)
```bash
npx skills add xu3u4jo3-svg/skyeye-social-automation-skill
```

### Option 2: Manual Installation (Antigravity / Claude Code)
Copy the `skills/skyeye-social-automation/` folder into your global agent skills directory:
- **Antigravity (Windows)**: `C:\Users\<USER>\.gemini\config\skills\skyeye-social-automation\`
- **Claude Code / POSIX**: `~/.claude/skills/skyeye-social-automation/`

Inside the skill package:
- [skills/skyeye-social-automation/SKILL.md](./skills/skyeye-social-automation/SKILL.md) — Core skill rules & operations playbook
- [skills/skyeye-social-automation/references/step_by_step_blueprint.en.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.en.md) — Complete English from-scratch blueprint
- [skills/skyeye-social-automation/references/step_by_step_blueprint.md](./skills/skyeye-social-automation/references/step_by_step_blueprint.md) — 繁體中文從零建置完整藍圖

---

## Zero-Leak Security Rules

This repository contains **architecture instructions only**—zero real API keys, tokens, chat IDs, GCP project IDs, or private referral links:
1. Reference only environment variable names (see [.env.example](./.env.example)).
2. Keep `.env`, `secrets/`, `*.session`, and service account JSON files excluded via [.gitignore](./.gitignore).
3. Always test schedule or template changes under `LIVE_PUBLISH = False` dry-run mode before enabling live publishing.

---

## Connect with SkyEye AI

| Channel | Handle / Link | What You'll Find |
|---|---|---|
| **Official Website** | [https://skyeyeai.xyz/zh](https://skyeyeai.xyz/zh) | Quantitative strategy tools, market dashboards & SkyEye ecosystem |
| **Instagram** | [@dragon_smc_crypto](https://www.instagram.com/dragon_smc_crypto/) | Daily BTC liquidity Reels, SMC SVG carousels & market Stories |
| **Threads** | [@dragon_smc_crypto](https://www.threads.com/@dragon_smc_crypto) | Real-time market takes, trader discussions & news cards |

> **Disclaimer**: This repository documents an engineering and content-automation workflow for educational and technical reference only. Nothing in this skill or its generated templates constitutes financial or investment advice.
