# Booming Bulls — Strategy Reverse-Engineering Project

Reverse-engineering the live-trading strategy of **Booming Bulls (Anish Singh Thakur, @boomingbulls)** from his live streams, as a proper project with every small detail captured — not a one-off task.

## Scope

- **Streams:** last one month of live streams (20 Nov – 20 Dec 2026 window; 20 streams found, 25 Nov – 18 Dec, ~39 hours).
- **Instruments:** all of them — gold (primary), Bitcoin, and forex sessions (Gate 1 approved by Anand, 2026-12-20).
- **Goal:** identify the pattern, extract the exact rules (session timing, indicators + settings, entry triggers, confirmation, stop loss, targets, position sizing, news handling, no-trade conditions), then code and backtest them (Pine Script + MT5 spec).

## Workflow — who does what

Anand handles everything from **WhatsApp** and is the final reviewer, never the relay between tools.

1. **Anand (WhatsApp)** — sends the task and expectations.
2. **Muse (chief / orchestrator)** — collects inputs (streams, transcripts, files) and prepares the brief.
3. **Anand** — approves the brief at each gate with one "yes".
4. **Delegate (Claude Duet / Astra 6.3)** — first creates its **best optimized prompt** for the task and returns it. No execution before that.
5. **Muse** — reviews the optimized prompt; approves it or sends it back for fixes.
6. **Delegate executes** based on the optimized prompt, in the background (laptop off):
   - **Claude Duet** — rule extraction from the Hindi transcripts (long-context strength).
   - **Astra 6.3 / Codex** — Pine Script + MT5 logic and backtesting (coding strength). Astra prepares its setup in parallel while Duet extracts; coding starts after Duet's rules are reviewed.
7. **Cross-review** — Muse checks Duet's rules against transcripts; Astra flags anything not codeable; Duet cross-checks Astra's code matches the rules; Muse verifies backtest results.
8. **Anand** — final review of one consolidated report on WhatsApp.

## Files in this repo

| File | What it is |
|---|---|
| `PROJECT.md` | Full project plan: 6 phases, owner per phase, delegation flow, 21-item small-details checklist, 5 WhatsApp approval gates, definition of done |
| `streams-authoritative.md` | Authoritative stream list (yt-dlp channel pull): 20 streams, dates, durations, video IDs |
| `phase1-report.md` | Phase 1 collection report: coverage, evidence clues, blockers, readiness |
| `brief-for-duet.md` | Delegation brief for Claude Duet (rule extraction), optimized-prompt-first mandatory |
| `brief-for-astra.md` | Delegation brief for Astra 6.3 / Codex (Pine + MT5 + honest backtest), optimized-prompt-first mandatory |

## Transcripts (Google Drive, not in GitHub)

All 20 cleaned Hindi transcripts (~287K words) live in the Drive folder, along with copies of the project docs:

**https://drive.google.com/drive/folders/1dSDP19xNFe6VKXpePkUre0DJaUPIyBRa**

## Status

- ✅ Phase 1 collection complete: 20/20 transcripts (Hindi auto-captions), no transcription cost needed.
- 🔎 Early evidence: "liquidity" in 19/20 streams; VWAP in only 2; Stochastic RSI / Fibonacci pivots 0 mentions — current live method looks ICT/liquidity-leaning, not the old stated system. Phase 2 must verify; briefs forbid force-fitting old rules.
- ⏭️ Next: Phase 2 Duet handoff (optimized prompt first, Muse reviews, then extraction).
