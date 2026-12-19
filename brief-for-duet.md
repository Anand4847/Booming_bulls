# Delegation Brief — Claude Duet: Booming Bulls Rule Extraction

Project: Booming Bulls reverse-engineering (see PROJECT.md). Phase 2 of 5.
Prepared by Muse (chief/orchestrator) for Anand. Do not start until Anand approves
this brief on WhatsApp and Muse sends the transcript corpus.

## ⚠️ Optimized-prompt-first rule (mandatory)

Before doing any extraction work, you must first:
1. Read this brief and the corpus index.
2. Create your **best optimized prompt** for this task — the exact prompt you would
   give a top analyst to extract this trader's strategy rules from these transcripts,
   including method, evidence standards, output structure, and how you will handle
   Hindi terminology, numbers/levels, and uncertainty.
3. Return that optimized prompt to Muse for review. **Do not start extraction.**
4. Only after Muse approves (or you revise per Muse's feedback) do you execute,
   working based on the approved optimized prompt.

## Objective

From the last one month (20 Nov – 20 Dec 2026) of Booming Bulls / Anish Singh Thakur
(@boomingbulls) live-stream transcripts — mainly gold trading — extract his actual,
repeatable strategy rules and reconstruct his live trade log, with evidence for
every claim.

## Inputs Muse will provide

- Transcript corpus: one timestamped text file per stream + `index.csv`
  (date, video ID, duration, transcript source/quality). Hindi, possibly auto-caption
  or Whisper output — expect errors in numbers and English trading terms.
- streams.md (stream list, known titles/dates).
- Known stated system to verify, **not** assume: VWAP + Stochastic RSI + Fibonacci
  daily pivots, 5m, triple confirmation, candle stop, ~1:1.5 RR (his older Indian
  intraday system). Recent signals that may indicate a different live method:
  COMEX gold futures for analysis, ICT Power of Three (PO3), liquidity sweeps,
  scaling into positions and moving stop-loss to reduce risk.

## Deliverables

1. **Strategy rules document** covering every item in PROJECT.md §6 small-details
   checklist: session timing (IST), instruments, analysis vs execution chart,
   timeframes, indicators + exact settings, market-structure/trend rules, entry
   triggers, confirmation rules, stop-loss placement and management, targets/RR,
   position sizing, scaling in/out, max trades/day, daily loss limit, news/event
   handling, no-trade conditions, psychology rules, journaling format.
   - Every rule must cite evidence: stream date + timestamp + short quote/paraphrase.
   - Rules inferred rather than stated must be marked **UNCERTAIN** with reasoning
     and what evidence would confirm/refute them.
   - Explicitly answer: is the live gold method the VWAP/Stoch RSI/pivot system,
     an ICT/liquidity method, a hybrid, or discretionary? With evidence.
2. **Trade log reconstruction:** every trade taken/announced live — date/time IST,
   instrument, direction, entry, stop-loss, target, size if stated, scale-ins,
   exit/outcome if shown. Mark missing fields as unknown; do not fill gaps.
3. **Discrepancy list:** where observed trades contradict stated rules; where recap
   videos' claims differ from live-stream evidence.
4. **Open questions list:** anything the transcripts cannot settle, phrased so Anand
   or Muse can answer from other sources.

## Constraints

- Educational research only. No financial advice, no profit/accuracy claims, no
  marketing numbers. Recap profit figures ($1,20,000+ etc.) are claims, not evidence.
- Never invent rules, settings, prices, or trades to fill gaps. Unknown = unknown.
- Separate evidence from inference throughout. Quote sparingly (short excerpts).
- Hindi trading slang: translate and keep original term in brackets on first use.
- Numbers from auto-captions/Whisper are suspect: flag any level/size that looks
  mis-transcribed instead of silently "fixing" it.
- Output as Markdown files in the shared folder: `rules.md`, `trade-log.md`,
  `discrepancies.md`, `open-questions.md`, plus your approved optimized prompt
  saved as `optimized-prompt-duet.md`.

## Review flow

Optimized prompt → Muse review → extraction → Muse verification against §6
checklist → Anand spot-check on WhatsApp → only then does coding (Astra) begin.
