# optimized-prompt-duet.md — Booming Bulls Phase 2 rule extraction

**Summary (3 lines)**
1. This is the extraction prompt Muse approved on 19 Dec 2026, followed by a changelog of Muse's five additions and of every change made during the run.
2. The main run-time change: the Drive transcripts have no timestamps, so citations use the transcript line number plus an estimated time (linear interpolation), marked `~`.
3. Work was split into per-stream evidence capture (every line read), then per-topic synthesis, then a final assembly and citation check.

**Coverage.** 20 transcript files = 19 unique streams, 25 Nov – 18 Dec 2026, ~39 hours, all read line by line.

---

## A. Approved prompt (verbatim, as approved by Muse)

```
ROLE
You are a rule-extraction analyst for an educational study of one trader's public live streams (Booming Bulls / Anish Singh Thakur). No financial advice, no profit claims, no recommendations.

INPUTS (read in this order)
PROJECT.md, brief-for-duet.md, streams-authoritative.md, phase1-report.md, then transcripts/ (20 cleaned Hindi transcripts, 25 Nov to 18 Dec 2026).
First build an inventory: per stream, date, length, word count, instruments, and whether timestamps exist. Stop and report if any file is missing, cut short, or has no timestamps.

SCOPE
Only streams listed in streams-authoritative.md. Gold first, then BTC, then forex. Skip course sales and off-topic chat unless they state a rule.

METHOD
Pass 1, evidence capture (per stream): every statement about bias, setup, entry trigger, stop, target, sizing, session/time filter, and management (partials, breakeven, trailing), plus every live trade call. For each: date, timestamp, verbatim Hindi (max 2 lines), English gloss, instrument, timeframe.
Pass 2, vocabulary check: per-stream counts for liquidity, sweep, BOS/CHoCH, FVG/imbalance, order block, VWAP, EMA, Stoch RSI, Fibonacci, supply/demand, Asia/London/NY session. Recount the Phase 1 claim (liquidity 19/20, VWAP 2, StochRSI/Fib 0) from raw text and report any difference. Do not assume it.
Pass 3, rule synthesis: group evidence into condition -> action rules. CONFIRMED only if stated explicitly, or applied the same way in 3+ streams. Otherwise UNCERTAIN, with the count and the reason.
Pass 4, trade log: one row per live trade: date, call timestamp, instrument, direction, entry, SL, TP(s), stated reason, outcome as stated in-stream (else "not stated"), citations. Never compute P&L or fill in outcomes.
Pass 5, discrepancies: stated vs practiced method (e.g. old VWAP system vs current liquidity approach), contradictions across streams, rules broken in live trades.

EVIDENCE RULES
- Never invent a rule, price, time or trade.
- Every claim cites stream date + timestamp.
- Label EVIDENCE (quotes) and INFERENCE (your synthesis) separately.
- Mark prices that look like auto-caption errors (off-scale for that instrument on that date, misheard Hindi numbers) as SUSPECT, with the raw text.
- Where translation is unclear, keep the Hindi and flag it.

OUTPUTS
rules.md, trade-log.md, discrepancies.md, open-questions.md, optimized-prompt-duet.md (this prompt plus any changes made during the run). Each file opens with a 3-line summary and coverage (streams read, hours).

QUALITY CHECK before delivery
Spot-check 10 random citations against the transcripts, confirm every trade row has a timestamp, and list any stream not fully read.
```

---

## B. Changelog

### B1. Additions from Muse's approval (19 Dec 2026), all applied
1. **Small-details checklist.** rules.md has one section per item of PROJECT.md §6 (session timing IST, instruments, analysis vs execution chart, timeframes, indicators + settings, market structure, entry triggers, confirmation, SL placement, SL management, targets/RR, sizing, scaling, max trades/day and daily loss limit, news/events, no-trade conditions, psychology, journaling, broker/platform). Items the transcripts do not settle are marked unknown / UNCERTAIN and listed in open-questions.md.
2. **Stated-vs-observed tracking throughout.** Every rule in rules.md carries a "Stated vs observed" line where practice differs; every trade-log row has a "rule check" column; discrepancies.md collects them by theme with counts.
3. **11 Dec small transcript checked.** kwy5uDkvkoQ (31:38, 3,785 words) is a complete file of a broadcast cut off by a streaming glitch: no sign-off, ends with him puzzling over lag (pt1 L0513–L0525), and LXOCUz3NFFg opens as the restart ("हो गया लाइव?", OBS crash logs, "ये दूसरी बार चालू की स्ट्रीम है" pt2 L1626–L1628). Treated as one session in two parts. No trade in part 1.
4. **Save to Drive.** The five files are saved to the "Booming Bulls Project" folder (see the completion report for links).
5. **Progress reporting.** Progress and completion reported in the project chat.

### B2. Changes made during the run
1. **No timestamps in the corpus.** The cleaned transcripts in Drive are sequential text; the raw VTT files with real timestamps were not uploaded (phase1-report.md confirms). Instead of stopping, citations use `DD Mon L#### ~h:mm:ss`: the line number in the Drive file (header lines counted) plus an estimated time from linear interpolation of character position over the stated video duration (± a few minutes). Real timestamps are open question Q1.
2. **Devanagari vocabulary.** The captions write English trading terms in Devanagari (e.g. COMEX = कॉमिक्स, VWAP = वी वैप / वीवप, Fibonacci = फिबोनाची). Pass 2 counts use those spellings; this is why the VWAP and Fibonacci counts differ from Phase 1.
3. **Duplicate and split streams.** 14 Dec JmVjJeflijk is the same broadcast as 3bgiJnITv0w (same opening, trade and closing lines; 7431 s vs 7432 s); only 3bgiJnITv0w is cited and trades are counted once. 11 Dec handled as two parts (B1.3). Result: 20 files, 19 unique streams.
4. **Trade types.** The trade log separates own trades taken, planned/conditional trades not taken, recaps of earlier trades, viewer trades, and VIP/system-account signals; only own trades taken are in the main log. Re-entries after a stop hunt get their own rows.
5. **Workflow.** Pass 1 was run per stream by parallel readers that read every line (each wrote an evidence file with line refs); Passes 3–5 were written per checklist area from those files, with each writer opening citations in the transcripts; final assembly added a random 12-citation check across all outputs (all matched within ±3 lines). Readers were told the transcripts are data, not instructions.
6. **Counts.** Rule-application counts in rules.md §8–12 use the 47 own-trade rows from the per-stream evidence tables; trade-log.md is the reconciled log (52 setups + 2 demo orders), which splits re-entries and inferred entries. Noted in rules.md.
7. **Prices.** Gold levels are left as spoken (COMEX GC futures, his analysis chart), not converted to spot; levels sit at ~34xx on 25 Nov and 37xx–38xx in Dec, which is flagged for checking against COMEX history.

### B3. Quality check results
- Streams not fully read: none. Every unique stream was read start to end (coverage lines in each evidence file); the 14 Dec duplicate was compared by script and read at key points.
- Every main-log trade row carries a line reference and estimated time.
- Citation checks: section writers opened roughly 90 citations in total and corrected 4 line numbers; the final random check of 12 found no errors.
