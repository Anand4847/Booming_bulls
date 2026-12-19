# Booming Bulls Reverse-Engineering — Project Plan

Started 2026-12-20 at Anand's instruction. This is a proper project, not a small task:
every smaller detail is captured, nothing is ignored, and Anand handles everything from
WhatsApp. Research/education only — no financial advice, no profit claims.

## 1. Objective

Reverse-engineer the actual, repeatable trading strategy Anish Singh Thakur
(Booming Bulls, @boomingbulls) uses in his live streams — mainly gold — from the last
one month of streams (20 Nov – 20 Dec 2026), and turn it into:
1. A strategy rules document where every rule cites evidence (stream date + timestamp/quote).
2. A reconstructed trade log of trades taken/announced live.
3. A Pine Script strategy (TradingView) + MT5 logic spec (Anand runs MT5 servers).
4. A backtest with honest metrics, so Anand can decide if it is worth paper/live use.

## 2. Scope

- **Trader:** Booming Bulls / Anish Singh Thakur (@boomingbulls, 4.34M subs, Dubai-based,
  trades forex via Exness/Zuperior; UAE CMA Finfluencer Reg. No. 195 per his descriptions).
- **Instrument focus:** Gold (XAUUSD / COMEX gold futures for analysis — he posted
  "Why I Use COMEX Gold Futures for Analysis", 15 Dec 2026). Bitcoin/forex/Indian options
  appear too; log them, but gold is the primary target.
- **Window:** Live streams 20 Nov – 20 Dec 2026 (see streams.md). Near-daily "Live Trading"
  streams, typically 1.5–2.9 hours.
- **Known stated system (to verify, not assume):** VWAP + Stochastic RSI + Fibonacci daily
  pivots, 5m timeframe, triple confirmation (buy only above VWAP / sell only below, entry on
  pivot cross, Stoch RSI momentum confirmation, candle stop, ~1:1.5 RR). This is his older
  Indian-intraday system; whether it is what he trades live on gold now is **uncertain**.
  Recent signals to check: ICT "Power of Three (PO3)" short (14 Dec), liquidity-sweep
  masterclass content, COMEX analysis, scaling-in behaviour seen in clips (adding lots,
  moving stop-loss to reduce risk). Transcripts must confirm what is actually used live.
- **Out of scope:** Devansh (separate project later), Click and Candles (separate target),
  any live trading with real money, copying trades in real time.

## 3. Roles — who does what

| Role | Who | Responsibility |
|---|---|---|
| Sponsor / final reviewer | **Anand** | Gives task + expectations on WhatsApp; approves briefs and gates; final review of consolidated report. Never relays between tools. |
| Chief / orchestrator | **Muse** | Collects inputs, prepares briefs, reviews optimized prompts, verifies outputs, reports to Anand on WhatsApp. Runs in cloud; Anand's laptop can be off. |
| Rule extraction | **Claude Duet** (Opus) | Reads Hindi transcripts (long-context strength), extracts rules + trade logs with evidence citations, separates evidence from inference. |
| Coding + backtest | **Astra 6.3 / OpenAI Codex** | Pine Script + MT5 spec/code, backtest harness and runs in GitHub repo (cloud, laptop off). |

## 4. Delegation flow (applies to every delegated phase)

1. Anand sends task/expectations on WhatsApp.
2. Muse collects inputs and prepares the brief; Anand approves with one "yes".
3. **Optimized-prompt-first rule (Anand, 2026-12-20):** before starting any work, the
   delegate (Duet or Astra/Codex) must first create its **best optimized prompt** for the
   task and return it to Muse. No execution before this.
4. Muse reviews the optimized prompt (completeness, small details, constraints) and
   sends it back for fixes if needed. Only after Muse's approval does execution begin.
5. Delegate executes in the background based on the approved optimized prompt.
6. Muse verifies output against Anand's expectations and the small-details checklist.
7. Anand does final review of one consolidated report on WhatsApp.

Shared desk: GitHub repo for code/backtests, shared Drive folder for transcripts/reports
(one-time setup with Anand's login approval; not yet connected as of 2026-12-20).

## 5. Phases

### Phase 0 — Project setup (Muse) ✅ this document
- Inputs: Anand's instruction, prior research (item7-booming-bulls-devansh.md).
- Outputs: PROJECT.md, streams.md, brief-for-duet.md, brief-for-astra.md.
- Gate: Anand approves project plan + stream list scope on WhatsApp.

### Phase 1 — Collection (Muse)
- Pull exact stream list with video IDs (YouTube Data API / yt-dlp channel pull).
- Download captions where available; where missing, transcribe Hindi audio
  (see streams.md for method). Store transcripts + metadata in shared folder.
- Also collect: strategy explainer videos, "Psychology Behind My $X Gold & Bitcoin Trade"
  recaps, relevant Shorts (PO3, COMEX, stop-trading rules), PGX podcast statements.
- Output: transcript corpus with per-stream metadata (date, duration, instruments seen).
- Gate: Muse reports coverage (% streams with usable transcript) to Anand.

### Phase 2 — Rule extraction (Claude Duet, optimized-prompt-first)
- Input: transcript corpus + brief-for-duet.md.
- Step A: Duet returns optimized prompt → Muse reviews → approve/fix.
- Step B: Duet extracts: strategy rules doc (every rule evidence-cited, uncertain rules
  marked UNCERTAIN), trade log reconstruction, discrepancy list (stated vs observed).
- Gate: Anand spot-checks rules doc on WhatsApp before coding starts.

### Phase 3 — Coding (Astra 6.3 / Codex, optimized-prompt-first)
- Input: approved rules doc + brief-for-astra.md.
- Step A: Astra returns optimized prompt → Muse reviews → approve/fix.
- Step B: Pine Script strategy (all parameters as inputs) + MT5 EA logic spec/code.
- Gate: Muse checks code implements rules doc faithfully (no invented rules).

### Phase 4 — Backtest (Astra/Codex executes, Muse verifies)
- Data: XAUUSD 1m/5m, period beyond the stream month to avoid overfitting; realistic
  spread/costs; metrics: win rate, avg RR, profit factor, max drawdown, trade count.
- Sensitivity check on key parameters (indicator settings, RR, session window).
- Gate: Anand reviews results; decides paper-trade / drop / iterate.

### Phase 5 — Consolidation (Muse)
- One final report for Anand: strategy in plain language, evidence strength per rule,
  backtest summary, open questions, recommendation. Delivered on WhatsApp.

## 6. Small-details checklist (must be captured, not ignored)

For every rule/trade, extraction must try to pin down:
- [ ] Session timing (IST start/end of streams; London/NY/overlap; when he stops for the day)
- [ ] Instruments traded per stream (gold spot vs COMEX futures vs BTC vs forex pairs)
- [ ] Analysis chart vs execution chart (e.g. COMEX for analysis, XAUUSD for execution)
- [ ] Timeframes (HTF bias, entry timeframe, any 1m scalping)
- [ ] Indicators + exact settings (VWAP type/anchor, Stoch RSI lengths, pivot type,
      EMA lengths, liquidity/PO3 concepts if used)
- [ ] Market-structure rules (trend definition, range vs trend identification)
- [ ] Entry triggers (exact candle/level condition, confirmation count)
- [ ] Confirmation rules (triple confirmation — what are the three, in what order)
- [ ] Stop-loss placement (candle high/low, VWAP, fixed points, % of capital)
- [ ] Stop-loss management (trailing, breakeven move, reducing risk after scale-in)
- [ ] Targets (fixed RR, pivot levels, % move, partial booking)
- [ ] Position sizing (lot size vs capital, risk per trade in $/%)
- [ ] Scaling in/out (adding lots — when, how many, max total risk)
- [ ] Max trades per day / daily loss limit / stop-trading rule
- [ ] News/event handling (CPI, Fed/FOMC, gold crash behaviour — trade or avoid)
- [ ] No-trade conditions (ranging market, spread widening, late session)
- [ ] Revenge-trading / psychology rules he states (he posts on this often)
- [ ] Journaling / recap format he uses ("Psychology Behind My $X Trade" videos)
- [ ] Broker/platform specifics that affect execution (Exness/Zuperior spreads, leverage)
- [ ] Discrepancies between stated rules and observed live trades

## 7. Risks & uncertainties

- Generic "Live Trading" titles: instrument/session per stream unknown from metadata;
  transcripts are the only source. Some streams may be Indian-market sessions.
- Hindi commentary + possible auto-caption errors: numbers/levels may be mis-transcribed;
  cross-check against on-screen values where possible, mark doubtful figures.
- Stated system (VWAP/Stoch RSI/pivots) may differ from current live gold method
  (PO3/liquidity/COMEX signals). Do not force-fit old rules.
- Survivorship/marketing bias: recap videos highlight big wins; trade log must include
  losses and no-trade days seen live, not just recaps.
- Backtest overfitting to one trending gold month; test on other periods/regimes.
- Delegation channels (GitHub/Drive/Duet/Codex access) not yet connected — one-time
  setup needs Anand's login approval before Phase 2/3 can run hands-off.
- Legal/regulatory: educational research only; forex/CFD rules differ by country
  (his own disclaimer cites FEMA for India). No advice, no copy-trading.

## 8. Approval gates for Anand (WhatsApp)

1. Approve this project plan + stream scope (Phase 0 → 1).
2. Approve brief-for-duet.md before sending to Duet (Phase 1 → 2).
3. Spot-check extracted rules doc (Phase 2 → 3).
4. Approve brief-for-astra.md before sending to Astra/Codex (Phase 3 start).
5. Review backtest results; decide paper-trade / iterate / drop (Phase 4 → 5).

Muse reviews every optimized prompt internally; Anand only sees gates above, not
day-to-day delegate traffic.

## 9. Definition of done

- Rules document complete against §6 checklist, each rule evidence-cited or marked
  UNCERTAIN with open questions listed.
- Trade log for the stream month reconstructed as far as transcripts allow.
- Pine Script + MT5 spec implementing the approved rules, parameters exposed as inputs.
- Backtest report with costs, out-of-sample period, and sensitivity checks.
- Final consolidated report delivered to Anand on WhatsApp; Anand's decision recorded.
