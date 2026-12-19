# Phase 1 Report — Booming Bulls Collection

Date: 2026-12-20. Scope: ALL instruments (Anand Gate 1). Method: yt-dlp (installed to ~/workspace/tools/yt-dlp-pkg), metadata + subtitle files only, no video/audio downloads.

## Coverage
- Streams in window 20 Nov–20 Dec 2026: **20** (25 Nov–18 Dec; none dated 19–20 Dec at pull time; previous stream 17 Nov, so window start has no missing in-window streams before 25 Nov in channel list).
- Total duration: **39.02 hours**.
- Transcripts obtained: **20/20 (100%)** — Hindi auto-captions (hi-orig) for every stream, cleaned to transcripts/*.txt, raw VTT in transcripts/raw/. Total 288,005 words.
- Missing transcripts: none. Whisper transcription not needed for this corpus.
- English auto-captions: partially obtained (8/20 en-orig VTT) before YouTube returned HTTP 429 on the 'en' track; stopped per rate-limit rule. Hindi originals are complete, which is the primary source for Duet anyway.

## Instrument / session clues (evidence: keyword counts in Hindi transcripts)
| Date | गोल्ड (gold) mentions | बिटकॉइन/BTC mentions | liquidity mentions | stop-loss mentions |
|---|---|---|---|---|
| 2026-11-25 | 103 | 92 | 19 | 34 |
| 2026-11-26 | 70 | 34 | 2 | 27 |
| 2026-11-27 | 89 | 96 | 12 | 21 |
| 2026-11-29 | 41 | 74 | 35 | 37 |
| 2026-11-30 | 58 | 92 | 17 | 27 |
| 2026-12-01 | 13 | 17 | 3 | 8 |
| 2026-12-02 | 90 | 125 | 22 | 36 |
| 2026-12-04 | 31 | 14 | 23 | 23 |
| 2026-12-06 | 19 | 73 | 19 | 6 |
| 2026-12-08 | 26 | 31 | 13 | 35 |
| 2026-12-09 | 78 | 100 | 17 | 18 |
| 2026-12-10 | 56 | 44 | 6 | 10 |
| 2026-12-11 | 24 | 46 | 15 | 25 |
| 2026-12-11 | 12 | 13 | 0 | 5 |
| 2026-12-13 | 29 | 49 | 17 | 45 |
| 2026-12-14 | 32 | 44 | 5 | 13 |
| 2026-12-14 | 33 | 45 | 5 | 14 |
| 2026-12-16 | 83 | 34 | 16 | 15 |
| 2026-12-17 | 169 | 80 | 16 | 64 |
| 2026-12-18 | 134 | 69 | 14 | 8 |

- Evidence: gold is mentioned in every stream (9–148 mentions); BTC also frequent. This supports Anand's observation (gold primary, BTC secondary) but per-trade instrument attribution still needs Phase 2 reading — keyword counts alone do not prove which instrument each trade was on (inference limit).
- 'liquidity' (English term in Hindi speech) appears in 19/20 streams; VWAP only in 2 streams (10 & 18 Dec, 7 and 4 mentions); Stochastic RSI / Fibonacci pivots: 0 mentions under those English terms. Evidence suggests current live method leans ICT/liquidity-style rather than the old VWAP+StochRSI+pivots system — Phase 2 must verify, not assume.
- Two streams on 11 Dec (2:06:38 + 0:31:38) and two near-identical-duration streams on 14 Dec (2:03:52 / 2:03:51, different video IDs, different caption hashes, similar keyword counts) — possible duplicate/re-upload or split session; Phase 2 should diff content before double-counting trades.
- 29 Nov 'Market Analysis & Trade Logic' (3:04:01) included as rule source.

## Quality spot-check
- Sampled 18 Dec transcript opening: coherent Hindi, speaker turns readable, some auto-caption errors (names/English terms garbled, e.g. intro-song discussion). Numbers/levels will need cross-checking in Phase 2; mark doubtful figures.
- Rolling-caption duplication removed in cleaning; timestamps retained only in raw VTT (cleaned txt is sequential text). Duet should cite stream date + approximate position; exact timestamps available from raw VTT if needed.

## Blockers
- YouTube HTTP 429 on English caption track — stopped; Hindi corpus complete so not blocking Phase 2. Do not hammer; retry English later only if needed, slowly.
- Recap/Shorts videos (non-stream uploads) not collected in this pass — channel videos tab pull still pending; can add after rate-limit cooldown.
- Delegation channels (Drive/GitHub/Duet) still not connected — Phase 2 handoff needs Anand login approval (unchanged from PROJECT.md).

## Readiness for Phase 2
**Ready.** Complete Hindi transcript corpus (20 streams, 39.02h) + authoritative list + brief-for-duet.md exist. Next: Anand approves brief-for-duet.md (Gate 2), Duet returns optimized prompt, Muse reviews, then extraction.
