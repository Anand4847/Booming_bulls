# Delegation Brief — Astra 6.3 / OpenAI Codex: Code + Backtest

Project: Booming Bulls reverse-engineering (see PROJECT.md). Phases 3–4 of 5.
Prepared by Muse (chief/orchestrator) for Anand. Do not start until the Phase 2
rules document is approved by Anand and Muse sends it with this brief.

## ⚠️ Optimized-prompt-first rule (mandatory)

Before writing any code, you must first:
1. Read this brief and the approved rules document.
2. Create your **best optimized prompt** for this task — the exact prompt you would
   give a top quant developer to implement and backtest this strategy faithfully,
   including architecture, parameter handling, data/cost assumptions, metrics,
   anti-overfitting measures, and how you will handle UNCERTAIN rules.
3. Return that optimized prompt to Muse for review. **Do not start coding.**
4. Only after Muse approves (or you revise per Muse's feedback) do you execute,
   working based on the approved optimized prompt.

## Objective

Implement the extracted Booming Bulls gold strategy exactly as documented, as
(a) a TradingView Pine Script strategy and (b) an MT5 logic spec/EA (Anand runs
MT5 servers), then backtest honestly and report metrics Anand can trust.

## Inputs Muse will provide

- Approved `rules.md` + `trade-log.md` from Phase 2 (Claude Duet extraction,
  Anand spot-checked). Rules marked UNCERTAIN must become switchable inputs with
  the documented default — never silently hard-coded as fact.
- PROJECT.md §6 small-details checklist (session timing, sizing, scaling, news
  handling, no-trade conditions — all must be represented or explicitly waived
  with reason).
- GitHub repo for code, data scripts, and backtest results (cloud execution;
  Anand's laptop stays off).

## Deliverables

1. **Pine Script strategy** (TradingView, current Pine version):
   - Every parameter from the rules doc exposed as an input (indicator lengths,
     session window IST→exchange time handling, RR, stop type, sizing, scale-in
     rules, news/no-trade filters where implementable).
   - No repainting; entries/exits on confirmed candle close unless rules say otherwise.
   - Alerts for entry/exit; strategy properties set with realistic commission/slippage.
2. **MT5 spec + EA code** (MQL5) implementing the same logic for XAUUSD:
   - Inputs mirroring Pine; magic number, max spread filter, session filter,
     daily loss/trade-count limits, scale-in logic if in rules.
   - README with install/test instructions for Anand's MT5 servers.
3. **Backtest report:**
   - Data: XAUUSD 1m/5m from a named source; in-sample = stream month
     (20 Nov–20 Dec 2026) reported separately from out-of-sample periods
     (at least two other periods/regimes). State timezone and session handling.
   - Costs: realistic spread + commission + slippage assumptions, stated explicitly.
   - Metrics per period: trades, win rate, avg win/loss, avg RR, profit factor,
     net return, max drawdown, expectancy per trade. Equity curve chart.
   - Sensitivity: vary key parameters (indicator settings, RR target, session
     window) and report stability — flag fragile/overfit settings.
   - Comparison: backtest trades vs Phase 2 live trade log for the stream month —
     where the coded rules would/would not have taken his actual trades, and why.
4. **Assumptions & gaps log:** every place the rules doc was ambiguous and what
   you chose, so Muse/Anand can override.

## Constraints

- Implement the documented rules faithfully. Do not add indicators, filters, or
  "improvements" that are not in the rules doc; suggestions go in a separate
  "possible improvements" section, clearly labelled as not part of the strategy.
- No profit claims or marketing language. Educational research only; backtest
  results are hypothetical and must say so.
- Reproducibility: commit code, data-fetch scripts, and result tables to the repo;
  Muse must be able to re-run and get the same numbers.
- Save your approved optimized prompt in the repo as `optimized-prompt-astra.md`.

## Review flow

Optimized prompt → Muse review → code → Muse checks code vs rules doc →
backtest → Muse verifies numbers → Anand reviews final report on WhatsApp and
decides paper-trade / iterate / drop. No live trading without Anand's explicit
separate approval.
