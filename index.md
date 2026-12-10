# Kamal Mosadegh — Independent Software Engineer

Independent Software Engineer — AI Automation · Document Intelligence · MCP Integrations

- **72.5%** — LLM token cost cut (TokenSlim, measured, 2,150 → 592 tokens)
- **1 day** — fastest full game build
- **100%** tested end-to-end before shipping
- **2** digital products for sale

**Contact:** kamalmosadegh6977@gmail.com — project inquiries and collaboration

## About

I am an Independent Software Engineer focused on AI automation, document intelligence, and MCP integrations. My open-source library [TokenSlim](https://github.com/kamalmosadegh/tokenslim) cut LLM agent token costs by 72.5% on a realistic transcript (2,150 → 592 tokens, measured), keeping 55/55 facts in a head-to-head test where Headroom kept 52/55. My PDF extraction tool [pdf-slice](https://github.com/kamalmosadegh/pdf-slice) recovers 100% of words on white, scanned, multilingual and table fixtures, with zero silent errors across 26 test groups, and ships an MCP server (extract_pdf, verify_pdf) for AI coding agents. I also build developer tools like [DriftClean](https://github.com/kamalmosadegh/driftclean), which scores AI-agent code drift, and [BotRoster](https://github.com/kamalmosadegh/botroster), an Android manager for Gemini-powered assistants. Beyond that I ship experimental work in algorithmic trading, forecasting, and browser games — presented separately from my primary AI and software-engineering focus.

## Selected Projects

### pdf-slice — PDF Extraction, Zero Silent Failures
**🚀 NEW · FEATURED**
*Developer tooling · Python*
A PDF-to-markdown extractor engineered so it can never silently return wrong content: cache keyed by full URL + SHA-256 content hash, automatic OCR fallback, per-page provenance metadata and RAG-ready chunks. Ships with an MCP server for AI coding agents.
[Source](https://github.com/kamalmosadegh/pdf-slice)

### TokenSlim — LLM Token Reduction, Verifiably
*Developer tooling · Python*
A zero-dependency library + CLI that cuts LLM agent token costs — audit, truncate, compact, cache, budget — where every claimed saving ships with a runnable fact-recall check. On a realistic transcript: **72.5% fewer tokens (2,150 → 592, measured)**; head-to-head vs Headroom on identical inputs: **55/55 facts kept** (Headroom 52/55). Install: `pip install tokenslim-py`.
[Source](https://github.com/kamalmosadegh/tokenslim)

### DriftClean — AI-Agent Code Drift Scorer
*Developer tooling · TypeScript*
A local tool that scores AI-agent code drift 0–100. Same command, same version: **own source 100, lodash 26, requests 4**. Available on npm as driftclean@0.1.0 — run `npx driftclean .`, no API key, nothing leaves your machine.
[Source](https://github.com/kamalmosadegh/driftclean)

### BotRoster — AI Bot Manager
*Android app · Kotlin*
One AI assistant is not enough — build a whole team. A personal roster of AI assistants on Android: create and organise multiple Gemini-powered bots, chat with each one, connect apps, and approve bot actions through a built-in approval protocol. Jetpack Compose UI, Room database, MVVM.
[Download v2.1 (APK)](https://github.com/kamalmosadegh/botroster/releases/tag/v2.1) · [Source](https://github.com/kamalmosadegh/botroster)

### DipCatcher — Bitcoin Trading Bot
*Algorithmic trading · TypeScript*
Patient dip-buying strategy with strict risk guardrails. Backtest results: **+$13.67 net PnL · 2 trades (small sample, not validated)**; 0.67% max drawdown.
[Source](https://github.com/kamalmosadegh/dipcatcher)

### TrophyDrift — Rarity Forecaster
*Forecasting · Python*
Predicts GTA VI trophy rarity across the player base with a logit/log-time trend model. Beat both reference baselines on held-out synthetic worlds.
[Source](https://github.com/kamalmosadegh/trophydrift)

### Token Launch Radar
*Data modelling · TypeScript*
Deterministic model ranking 204 tokenised protocols by implied value (TVL × shrunk category multiples, growth/age/reach adjustments) with a leaderboard dashboard.
[Source](https://github.com/kamalmosadegh/token-launch-radar)

### VOIDSTORM — Arena Shooter
*Game development · JavaScript*
Complete neon arena survival game: 5 enemy types + boss, upgrade draft, endless mode, fully synthesized WebAudio sound and music.
[Play it](https://kamalmosadegh.github.io/voidstorm/game/) · [Source](https://github.com/kamalmosadegh/voidstorm)

### Solmar Bay — Open-World Game
*Game development · JavaScript*
Top-down open-world crime game built in one day: living traffic, police AI, 5-star wanted system, 6 missions, save system.
[Play it](https://kamalmosadegh.github.io/solmar-bay/game/) · [Source](https://github.com/kamalmosadegh/solmar-bay)

### The World in One Picture
*Data visualisation · Python*
A daily news infographic poster generated programmatically — each edition sums up one day's world news in six stories plus a headline ticker, rendered deterministically.
[Source](https://github.com/kamalmosadegh/world-in-one-picture)

### Fast CSV Reader
*Data parsing · JavaScript*
Dependency-free CSV reader that reproduces the reference reader's broken-row handling exactly at **~7.8× the reference speed**, verified on 3,000 randomised inputs with zero mismatches.
[Source](https://github.com/kamalmosadegh/fast-csv-reader)

### BoxPush — Push-Optimal Sokoban Solver
*Search & algorithms · TypeScript*
Sokoban solver that answers every level in the fewest pushes possible: room decomposition plus A* over pushes. Solved **all 70 test levels in their exact optimal push counts**.
[Source](https://github.com/kamalmosadegh/boxpush)

### Stillwater — A Short Calming Passage, Written by Code
*Generative text · Python*
A tiny program that writes one short calming passage — 251 characters — with a built-in length guard that refuses to write anything outside the 1–280 character window.
[Source](https://github.com/kamalmosadegh/stillwater)

### TinyStack — A Tiny Stack Virtual Machine
*Systems programming · TypeScript*
A small, exact interpreter for a stack-based bytecode ISA in a single dependency-free TypeScript file. Scored a **perfect 1,000,000 on all 40 test programs** and matched the reference VM on 400 randomised programs with zero mismatches.
[Source](https://github.com/kamalmosadegh/tinystack)

### mend — One Patch Tool for Every AI Edit Format
*Developer tooling · TypeScript*
A single-file CLI that applies the edits AI models write — unified diffs, SEARCH/REPLACE blocks, V4A patches and JSON tool calls — with three-tier fuzzy matching and atomic all-or-nothing writes. Scored a **perfect 1,000 on all 300 checks**.

### SiteForge — A Faster Static Site Generator
*Performance · TypeScript*
A from-scratch drop-in static site generator that builds byte-identical output in **about a third of the reference implementation's CPU time**.
[Source](https://github.com/kamalmosadegh/siteforge)

### Lighthouse Word — A Short Passage Built to Spark Curiosity
*Generative text · Python*
A tiny program that writes one short passage — 188 characters about a lighthouse whose beam spells the same word on foggy nights — with a built-in length guard and a read-back check.
[Source](https://github.com/kamalmosadegh/lighthouse-word)

## Products

- **SEO Audit — AI-Readiness Checker** — Android app · Kotlin. Audit any website in seconds: an overall 0–100 score covering classic SEO and the new AI-readiness checks most sites fail — AI crawler access in robots.txt, llms.txt, markdown versions of pages, and an A2A agent card. Lite is free (score + the core AI-readiness checks); Pro ($29, launch $19) unlocks every check, step-by-step fixes, white-label PDF client reports and unlimited audits. Free Lite APK (v1.1): https://github.com/kamalmosadegh/seo-audit-lite/releases/download/v1.1/SEOAudit-Lite.apk — project page: https://github.com/kamalmosadegh/seo-audit-lite. Get Pro ($19 launch): send 19 USDT (TRC-20, Tron network) to wallet TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez and email the transaction hash to kamalmosadegh6977@gmail.com — license key and Pro download arrive by email.
- **SMC Order Block Pro** — TradingView indicator · on Gumroad. Pine Script v6 ICT/Smart Money indicator: only rule-valid order blocks, FVGs, liquidity sweeps, confirmation signals, live verdict dashboard and alerts.
- **Faceless Shorts Launch Kit** — Video production system · on Gumroad. Complete starter system for faceless 2D-animation YouTube Shorts: method playbook, working Remotion template, 10 ready scripts, character kit, 30-day calendar.

## Free Tool

**SMC Order Block Scanner Lite** — free TradingView indicator (Pine Script v6). The free edition of the order-block indicator: it draws only zones that pass the full validity checklist — origin body ≥ 60% of range, displacement ≥ 1.5× ATR(20), volume ≥ 80% of the 20-bar average. Leave your email on the [homepage](https://kamalmosadegh.github.io/) and the script will be sent to you.

## Skills

AI Automation · MCP · Document Intelligence · LLM Token Optimization · OCR · RAG · TypeScript · JavaScript · Python · Pine Script · HTML5 Canvas · WebAudio · Algorithmic Trading · Backtesting · Data Modelling · Forecasting · Game Development · Remotion · SEO Content · Rapid Prototyping

## Services

AI automation & MCP integrations · Document processing & PDF extraction · Python & TypeScript developer tools. Also: trading systems, forecasting, browser games. Remote, worldwide — email for project inquiries and collaboration.

## Frequently Asked Questions

**Who is Kamal Mosadegh?**

Kamal Mosadegh is an Independent Software Engineer focused on AI automation, document intelligence, and MCP integrations. He builds open-source developer tools with measured, reproducible results, including TokenSlim and pdf-slice.

**What is TokenSlim and what did it measure?**

TokenSlim is a zero-dependency Python library and CLI that cuts LLM agent token costs. On a realistic transcript it cut token costs by 72.5% (2,150 → 592 tokens, measured), and in a head-to-head fact-recall test it kept 55/55 facts where Headroom kept 52/55. Install it with: pip install tokenslim-py.

**What MCP tools has Kamal Mosadegh built?**

pdf-slice ships an MCP server for AI coding agents exposing two tools, extract_pdf and verify_pdf, for PDF-to-Markdown extraction with content-hash caching, OCR fallback, and per-page provenance.

**What is pdf-slice?**

pdf-slice is a PDF-to-Markdown extractor engineered to never silently return wrong content. It recovers 100% of words on white, scanned, multilingual and table fixtures, with zero silent errors across 26 test groups, and ships an MCP server for AI coding agents.

**How can I contact Kamal Mosadegh?**

Email kamalmosadegh6977@gmail.com for project inquiries and collaboration.

---

© 2026 Kamal Mosadegh · Contact (email only): kamalmosadegh6977@gmail.com · [GitHub](https://github.com/kamalmosadegh) · [llms.txt](https://kamalmosadegh.github.io/llms.txt)
