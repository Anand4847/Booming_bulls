# Delegation Brief v2 — Astra 6.3 / OpenAI Codex: Phase 3 Coding + Phase 4 Backtest

Project: Booming Bulls reverse-engineering (PROJECT.md). Prepared by Muse
(chief/orchestrator) for Anand, 2026-12-20, after Anand approved Phase 2 at
Gate 3. Supersedes brief-for-astra.md (v1, written before extraction).
**Do not start until Muse sends this brief with the inputs below and Anand
has answered the decisions in §10.**

Research/education only. No financial advice, no profit claims, no live
trading. Backtest results are hypothetical and must say so.

## 1. ⚠️ Optimized-prompt-first rule (mandatory, Anand 2026-12-20)

Before writing any code, you must first:
1. Read this brief and all Phase 2 inputs (§3).
2. Create your **best optimized prompt** for this task — the exact prompt you
   would give a top quant developer to implement and backtest this strategy
   faithfully, including: architecture (Pine + MT5 + backtest harness),
   how each rules.md section maps to code, parameter handling for every
   unknown (§6), data/cost assumptions, the COMEX-vs-XAUUSD approach (§7),
   metrics, anti-overfitting measures, sensitivity plan, and how you will
   validate against the 52-trade log.
3. Return that optimized prompt to Muse for review. **Do not start coding.**
4. Only after Muse approves (or you revise per Muse's feedback) do you
   execute, based on the approved optimized prompt.
5. Save the approved prompt in the repo as `optimized-prompt-astra.md`
   (verbatim + changelog of Muse's additions, same format Duet used).

Muse reviews the prompt against this brief and the §11 checklist. Anand sees
only the gates in §9, not delegate traffic.

## 2. What Phase 2 found (the strategy you are coding)

Verdict (rules.md §0, verified by Muse): a **liquidity-sweep, SMC-style
price-action method confirmed by order flow** — COMEX gold chart, heat map,
volume, delta — entered on the 1-minute after a sweep/trap at a marked level,
stop at the trigger candle or sweep wick. It is **not** the old
VWAP + Stochastic RSI + Fibonacci-pivot system (Stoch RSI / pivots / PO3:
zero mentions in 19 unique streams; VWAP drives a decision in only 3/19;
Fibonacci never drives a live gold entry). Do not code the old system.

Operative gold sequence (rules.md §0 inference from §5–§7):
1. Bias + location: day high/low, range edge, round number on COMEX,
   heat-map liquidity, order block / FVG zone.
2. Wait for sweep/trap at that location (wick beyond level, close back
   inside; or a failed pattern break that "invites" traders).
3. Check "data": volume, delta/footprint, heat-map liquidity.
4. Trigger on 1-minute (break of sweep/rejection candle), small SL beyond wick.

Corpus: 20 transcript files = 19 unique streams, 25 Nov – 18 Dec 2026
(14 Dec pair is one stream uploaded twice; 11 Dec is one session in two
parts). Trade log: 52 live setups (gold 31, BTC 12, Nasdaq 8, 1 unclear;
40 shorts) + 2 demo orders. Note rules.md §8–12 counts use a 47-trade base
(re-entries merged) — disclosed in-file; trade-log.md is the reconciled log.

## 3. Inputs (exact locations)

Shared desk (already set up):
- **Google Drive folder "Booming Bulls Project"**
  (https://drive.google.com/drive/folders/1dSDP19xNFe6VKXpePkUre0DJaUPIyBRa):
  PROJECT.md, streams-authoritative.md, phase1-report.md, brief-for-duet.md,
  brief-for-astra.md, `transcripts/` (20 cleaned Hindi transcripts), and the
  five Phase 2 outputs: `rules.md`, `trade-log.md`, `discrepancies.md`,
  `open-questions.md` (40 questions), `optimized-prompt-duet.md`.
- **GitHub repo `Anand4847/Booming_bulls`** (private, branch `main`):
  README.md, PROJECT.md, streams-authoritative.md, phase1-report.md,
  brief-for-duet.md, brief-for-astra.md. Transcripts are NOT in GitHub
  (Drive only). This brief (v2), phase2-verification.md, and the Phase 2
  outputs will be pushed by Muse before handoff — confirm they are present
  in your optimized-prompt reply; if anything is missing, ask, do not guess.

Read order: this brief → rules.md §0 + summary → discrepancies.md →
open-questions.md (esp. §A blockers Q1–Q4, §3 COMEX Q8–Q10, §5 settings
Q12+) → trade-log.md → rules.md §1–§20 in full → PROJECT.md §6 checklist.

Evidence standards inherited from Phase 2: CONFIRMED = stated explicitly or
applied in 3+ streams; UNCERTAIN = everything else. Hindi quotes are the
evidence; some English quotes are translations. Numbers marked SUSPECT are
unreliable — never calibrate to them. Profit/P&L figures are his on-stream
claims, never evidence; do not total them.

## 4. Core coding decision: STATED rules, not observed rule-breaking

Code the **stated** rules. Where discrepancies.md §3 shows he breaks his own
rules live (manual cuts despite "never cut by hand", "last trade" followed
by another trade ~half the time, trading on event days despite no-event
rule, RR drift 1:1.5–1:5, sizing), implement the stated version as the
default and, where feasible, expose the observed variant as a clearly
labelled switch (default OFF) so sensitivity can compare them. Never silently
code observed behaviour as the strategy. (Anand to confirm at §10; Muse
recommendation is stated-rules, already put to Anand at Gate 3.)

## 5. Deliverables

### 5.1 Pine Script strategy (TradingView, current Pine version)
- Implements rules.md gold sequence (§2 above) with every parameter exposed
  as an input (§6). UNCERTAIN rules = switchable inputs with documented
  default, never hard-coded as fact.
- No repainting; entries/exits on confirmed candle close unless a CONFIRMED
  rule says otherwise (note discrepancies §3.7 early-entry cases).
- Session filter in IST with explicit exchange-time conversion; alerts for
  entry/exit; strategy properties with realistic commission/slippage.
- Header comment mapping each code block to rules.md section/rule IDs.

### 5.2 MT5 spec + EA (MQL5) for XAUUSD
- Same logic as Pine; inputs mirroring Pine; magic number, max-spread
  filter, session filter, daily loss / max-trades / max-SL-per-day limits
  (stated versions), scale-in logic only if CONFIRMED in rules.md §14.
- Fixed fractional risk sizing (§8) — not his stated lot sizes.
- README with install/test instructions for Anand's MT5 servers
  (he runs two MT5 servers on AWS). **Paper/demo only; no live enablement.**

### 5.3 Backtest report (Phase 4)
- Data: named source, timezone and session handling stated. In-sample =
  stream month (25 Nov – 18 Dec 2026) reported separately from at least two
  out-of-sample periods/regimes. 1m data preferred (entry timeframe);
  state bar-construction and any gaps.
- Costs: spread + commission + slippage assumptions explicit and realistic
  for XAUUSD CFD (and COMEX if that route is chosen, §7).
- Metrics per period: trades, win rate, avg win/loss, avg RR, profit
  factor, net return, max drawdown, expectancy/trade; equity curve chart.
- **Sensitivity analysis mandatory** (§6): vary each unknown parameter over
  a stated range, report stability, flag fragile/overfit settings. A single
  "best" parameter set without sensitivity is a failed deliverable.
- **Validation vs the 52-trade log:** for the stream month, table of his
  actual setups vs coded signals — taken / missed / extra, with reason per
  divergence (discretionary bias, order-flow data unavailable, timestamp
  error, rule-breaking). Do not force-fit code to reproduce his trades.
- Honest limitations section: discretionary bias/order-flow confirmation
  cannot be fully coded (§6); results are an approximation of the stated
  method, not a replica of his trading.

### 5.4 Assumptions & gaps log
Every ambiguity, the choice made, alternatives, and which open-questions.md
item it relates to — so Muse/Anand can override. Plus a separate
"possible improvements" section, clearly labelled NOT part of the strategy.
Do not add indicators/filters/improvements to the strategy itself.

## 6. Unknowns → parameters + sensitivity (never invent settings)

Phase 2 found **no numeric indicator setting stated anywhere**. Therefore:
- VWAP (anchor/type/source/bands — Q12), heat-map liquidity thresholds,
  delta/footprint thresholds, EMA lengths, sweep definition (wick depth,
  close-back-inside tolerance), OB/FVG definitions (his own looser versions,
  rules.md §7), RR target, session window, max trades/SLs per day: all are
  **parameters with stated defaults + sensitivity ranges**, each default
  justified from rules.md evidence or flagged as a guess.
- Order-flow confirmation (heat map/delta) has no equivalent in standard
  Pine/MT5 retail data. Propose in your optimized prompt how to handle it:
  e.g. volume-based proxy, optional filter default OFF, or omit with
  explicit waiver — Muse approves the approach before coding. Do not fake
  order-flow data.
- Daily bias formation is discretionary/narrated (open-questions §6).
  Propose a mechanical proxy (e.g. day-range location, HTF structure) as a
  parameterised approximation and label it as such everywhere.
- BTC and Nasdaq: gold is primary. Code gold first; BTC (sell-only stated
  rule, discrepancies §3.5) and NQ modules only if Anand approves scope
  (§10) — otherwise log as out of scope with reason.

## 7. ⚠️ COMEX vs XAUUSD — decision required before coding

Analysis levels are COMEX GC futures; execution is broker XAUUSD CFD
(Exness / "Zuperior"). Basis/offset, contract month and roll are never
stated (open-questions Q8; NQ equivalent Q10). Options to present in your
optimized prompt, with pros/cons and data availability:
(a) backtest on COMEX GC data end-to-end;
(b) signals on GC, execution on XAUUSD spot with measured basis adjustment;
(c) spot XAUUSD only, levels recomputed on spot (diverges from his charts).
Muse/Anand decide (§10) — do not pick silently. Whichever route: state
contract/roll handling, and never mix GC levels with spot fills unadjusted.
Note also Q9: 25 Nov gold scale (34xx vs 37xx two days later) may be a
caption/feed artefact — flag 25 Nov test cases accordingly.

## 8. Risk & sizing

- **Fixed fractional risk** per trade (parameter, e.g. 0.25–1% range for
  sensitivity). His shown lots understate hidden-account exposure and $/₹
  figures conflict (SUSPECT) — unusable for sizing (rules.md §13 warning).
- Daily loss limit / max SLs per day / stop-trading: stated versions from
  rules.md §15 as parameters. News/event filter: stated no-event rule
  (§16) as a switchable filter; note he traded most event days.
- No martingale/grid unless CONFIRMED in rules.md (it is not — verify and
  state so). Scale-in only per §14 evidence, capped total risk.

## 9. Workflow, repo discipline, approval gates

- Work in GitHub repo `Anand4847/Booming_bulls` via branches/PRs (Codex
  cloud; Anand's laptop off). Suggested layout (propose yours in optimized
  prompt): `pine/`, `mt5/`, `backtest/` (harness + data-fetch scripts +
  results), `docs/` (assumptions log, backtest report),
  `optimized-prompt-astra.md` at root.
- Reproducibility: commit code, data-fetch scripts, pinned parameters and
  result tables; Muse must be able to re-run and get the same numbers.
  No large raw data dumps in git — script + source + checksum instead.
- Cross-review: Duet may be asked to check code-vs-rules fidelity; expect
  Muse verification against §11 checklist and spot-checks of backtest math.
- Gates: (1) optimized prompt → Muse review/approve; (2) code complete →
  Muse checks code vs rules.md (no invented rules); (3) backtest →
  Muse verifies numbers; (4) Anand reviews consolidated report in chat
  and decides paper-trade / iterate / drop. No live trading without
  Anand's explicit separate approval. (Channel note: Anand directed
  2026-12-20 that conversation/updates stay in the main chat for now,
  not WhatsApp — Muse handles delivery; you just report to Muse.)

## 10. Decisions Anand must make before Astra starts

Muse to put these to Anand; Astra does not start (beyond reading inputs)
until answered:
1. **COMEX vs XAUUSD backtest route** (§7 a/b/c) — Muse recommendation
   to follow Astra's optimized-prompt analysis, defaulting to (b) if GC
   data is obtainable, else (c) with divergence flagged.
2. **Stated vs observed rules** (§4) — recommendation: stated, observed as
   OFF-by-default switches.
3. **Instrument scope:** gold only first, or gold + BTC + Nasdaq modules?
   Recommendation: gold first (31/52 trades), others as Phase 3b.
4. **Raw VTT timestamps:** Muse uploads raw caption files to Drive before
   coding so trade times align to bars (currently ±few minutes estimates,
   Q1). No Anand action; confirm go-ahead.
5. **Backtest data source / cost:** any paid data (GC 1m, tick) needs
   Anand's explicit approval before purchase; free sources first.
6. **Risk parameter for headline backtest** (fixed fractional %, §8) —
   recommendation: 0.5% headline + sensitivity 0.25/0.5/1%.

## 11. Small-details checklist (PROJECT.md §6 — every item represented or waived with reason)

Session timing IST / NY-open handling (§1) · instruments (§2) · analysis vs
execution chart COMEX→broker (§3, §7 above) · timeframes HTF bias + 1m
entry (§4) · indicators + settings as parameters (§5, §6 above) · market
structure/trend (§6) · liquidity/sweep/OB/FVG his definitions (§7) · entry
triggers (§8) · confirmation order (§9) · SL placement at trigger candle /
sweep wick (§10) · SL management trailing/breakeven stated version (§11) ·
targets/RR/partials (§12) · sizing fixed fractional (§13, §8 above) ·
scaling in/out (§14) · max trades / daily loss / stop rule (§15) · news
handling (§16) · no-trade conditions (§17) · psychology rules that are
codeable vs not (§18) · journaling format for backtest trade export (§19) ·
broker/platform spread/leverage assumptions (§20) · discrepancies
stated-vs-observed handled per §4.

## 12. Constraints recap

Faithful implementation only; UNCERTAIN = switchable; SUSPECT numbers never
calibrated to; no profit claims; hypothetical-results disclaimer; no live
trading; ask Muse when inputs are missing or contradictory instead of
guessing; report progress/blockers to Muse, never to Anand directly.
