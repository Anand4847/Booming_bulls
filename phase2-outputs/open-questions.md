# open-questions.md — Booming Bulls Phase 2

**Summary (3 lines)**
1. 40 questions the transcripts cannot settle, grouped by checklist area, each with where the answer can come from and why it matters for Phase 3 coding.
2. The blockers for coding are: real timestamps (raw VTT not in Drive), how COMEX levels map to broker execution prices, exact VWAP/heat-map/delta settings and thresholds, and how he forms the daily bias.
3. Sizing questions (lot size vs risk, the "4 quadrants" of money management, his hidden Exness size) and journal format also remain open.

**Coverage.** 20 transcript files = 19 unique streams (14 Dec duplicate counted once; 11 Dec one session in two parts), 25 Nov – 18 Dec 2026, ~39 hours, all read line by line. Times are estimates (± a few minutes); citations are `DD Mon L#### ~h:mm:ss`.

Educational research only. Questions the 19 unique live-stream transcripts (25 Nov – 18 Dec 2026) cannot settle. Each is phrased so Anand or Muse can answer it from another source. **Times are estimates** (± a few minutes; cleaned captions have no real timestamps). Citation format `DD Mon L#### ~h:mm:ss`.

Source codes used in "Answer from": **VTT** = raw YouTube caption files with real timestamps (not in Drive); **VID** = video frames/screen at the cited moment; **COURSE** = his course / app material (Market Genius, boomingbulls.com masterclasses, "Trade Logic" series); **RECAP** = his weekend recap / P&L videos; **BROKER** = broker statements or Trade Pulse exports; **PX** = COMEX GC futures vs spot XAUUSD (and CME NQ vs CFD) price history; **YT** = YouTube stream metadata (start time, publish date).

Each entry: question → answer from → why it matters for coding (Phase 3) → evidence that raised it.

---

## A. Corpus / data (blocks everything else)

**Q1. What are the real timestamps for every cited line?**
- Answer from: VTT for all 20 video IDs (download raw .vtt or YouTube timed-text); YT for start times.
- Phase 3: trade times, session filters and bar alignment need real clock times, not ±minutes interpolation.
- Raised by: every citation (corpus note in brief); e.g. trade entries 25 Nov L1287–1294 ~1:01:29, 29 Nov L2221 ~2:06:22.

**Q2. Is the 17 Dec file really Thursday 17 Dec, and the 16 Dec file Wednesday 16 Dec?**
- Answer from: YT stream start date/time for jtmSCmv7nyU and VYvai6Zbxlw.
- Phase 3: trade-log dates must match the price bars used to replay them.
- Raised by: "Wednesday today… great session tomorrow" 17 Dec L2659–2666 ~2:31:18; "Friday" 17 Dec L1660 ~1:32:46; "see you Wednesday" 14 Dec L1709–1711 ~2:03:41.

**Q3. Do his weekend recap / P&L videos describe the same trades the same way as the live streams?**
- Answer from: RECAP (e.g. "November P&L video on Friday" 1 Dec L0471–0475 ~0:24:11; weekend trade-logic stream 6 Dec L0055–0058 ~0:01:39).
- Phase 3: if recaps restate entries/RR differently, decide which source the backtest follows.
- Raised by: live "1:10" vs recap "1:5.5 or 1:6" 1 Dec L0980–0983 ~0:50:37, 1 Dec L1249–1251 ~1:04:52; mixed live and Telegram trades in the 6 Dec recap 6 Dec L0818–0831 ~0:33:32.

**Q4. Which gold, BTC and NQ prices did he actually trade at (fills)?**
- Answer from: BROKER statements (Exness, the "Superior/Zuperior" account) or VID of the order ticket.
- Phase 3: entry/SL/TP prices are almost never spoken; without fills, rules cannot be calibrated.
- Raised by: "entry price never stated" across trade tables (sec3); e.g. 9 Dec L1661 ~2:00:17, 14 Dec L0681–0683 ~0:51:48.

---

## 1. Session timing (IST)

**Q5. What IST time does each stream start and end, and when does he place his first trade?**
- Answer from: YT start times + VTT.
- Phase 3: session window filter (pre-NY vs NY) for gold/NQ.
- Raised by: start inferred from clock talk only — "6:23" Dubai 25 Nov L0650 ~0:31:07; "India 9:30" 26 Nov L1616 ~1:14:38; "today's trades start 5 PM" (time zone unstated) 30 Nov L1972 ~1:49:14; garbled window "5 1:30 … 10 maximum" 9 Dec L0677 ~0:50:22.

**Q6. Is "pre-NY only" a rule or a one-day remark, given "NY session gives the good gold move"?**
- Answer from: COURSE; more streams.
- Phase 3: decides whether to block entries after US open.
- Raised by: 1 Dec L0456–0459 ~0:23:26 vs 29 Nov L3221–3222 ~3:03:03; NQ "before US open" 17 Dec L2104–2108 ~1:58:00 vs NQ at open 16 Dec L1497–1519 ~1:33:28.

## 2. Instruments

**Q7. Which instruments have their own written rule sets, and what do they say (NQ, gold, BTC)?**
- Answer from: COURSE / his written rule sheets (he says they exist).
- Phase 3: per-instrument parameter sets.
- Raised by: "separate written rule sets… BTC sell-only" 17 Dec L2109–2113 ~1:58:20.

## 3. Analysis chart vs execution chart (COMEX vs spot)

**Q8. How does a COMEX GC level map to the Exness / Superior XAUUSD order price (offset, contract month, roll)?**
- Answer from: PX (GC front month vs broker XAUUSD at the cited minutes); VID of both charts.
- Phase 3: signals computed on GC must be translated to spot; an unknown offset breaks every level.
- Raised by: "always look at COMEX only" 8 Dec L1137–1142 ~1:13:32; COMEX contract "GCG7" 25 Nov L1138 ~0:54:39; "3700 round number visible on COMEX, not on broker" 2 Dec L2504–2511 ~2:21:35; "this chart is not COMEX" 9 Dec L1798–1801 ~2:09:54; no offset ever stated.

**Q9. Is the 25 Nov gold scale (34xx) real, or a caption/feed artefact, given 37xx two days later?**
- Answer from: PX for 25–27 Nov.
- Phase 3: decides whether 25 Nov levels are usable test cases.
- Raised by: "3490" 25 Nov L0279 ~0:13:03, "3430 liquidity" 25 Nov L1064 ~0:51:04 vs "3700 round number" 27 Nov L0038 ~0:01:24, "3687" 27 Nov L0288 ~0:13:30; recap "3468" 27 Nov L0404 ~0:19:04.

**Q10. For NQ, does he analyse CME NQ futures and execute "US Tech" CFD; what is the mapping?**
- Answer from: PX (CME NQ vs Exness USTEC); VID.
- Phase 3: same mapping problem as gold for the NQ module.
- Raised by: "these numbers are CME Group, not any CFD broker" 17 Dec L0882–0883 ~0:49:45; US TEC CFD 16 Dec L0367–0370 ~0:22:36.

## 4. Timeframes

**Q11. What exact timeframe defines the daily bias, and is the 15-min used for structure on gold every day?**
- Answer from: COURSE; VID.
- Phase 3: multi-timeframe filter design.
- Raised by: "daily is the dearest timeframe" 29 Nov L0284–0288 ~0:16:22; "I look at the daily to set bias" 16 Dec L0202 ~0:12:21; 15-min structure for buys 13 Dec L0233–0235 ~0:11:32.

## 5. Indicators + exact settings

**Q12. What are his exact VWAP settings — session vs anchored, anchor point, source, band multipliers, chart (GC or spot)?**
- Answer from: VID at the cited moments; COURSE (any VWAP lesson).
- Phase 3: VWAP is used as a trigger on 10 Dec and a target on 18 Dec; cannot be coded without settings.
- Raised by: only "bands on, main line blue" 26 Nov L1003 ~0:46:26; "why does it always open with odd settings, make it default" 30 Nov L0873–0876 ~0:48:50; "27475 is exactly the VWAP" 18 Dec L0087–0093 ~0:05:01; sell below VWAP 10 Dec L1455–1456 ~1:41:22.

**Q13. Is VWAP part of his normal method or only a holiday / low-volume substitute?**
- Answer from: COURSE; RECAP.
- Phase 3: decides whether VWAP is a core module or an optional filter.
- Raised by: "today we trade only VWAP levels" because the heat map lacks volume 26 Nov L1611 ~1:14:22; VWAP absent from 14 of 19 broadcasts.

**Q14. Which Fibonacci levels make up his "golden zone" (0.5–0.618? 0.618–0.786?), and is it ever used for gold entries?**
- Answer from: VID 29 Nov L1597 ~1:31:39; COURSE.
- Phase 3: optional retracement filter; currently UNCERTAIN.
- Raised by: 29 Nov L1597–1600 ~1:31:39; 6 Dec L0774–0781 ~0:31:49; "body to body" 13 Dec L0460 ~0:23:13.

**Q15. What is the CVD/delta oscillator he shows, and its settings?**
- Answer from: VID 16 Dec L0799–0804 ~0:49:00.
- Phase 3: possible delta-exhaustion filter.
- Raised by: "CVD… delta oversold/overbought" 16 Dec L0800 ~0:49:04.

**Q16. What are the "white line", "blue line", "green line" he trails or sets SL against?**
- Answer from: VID at each moment.
- Phase 3: trailing-stop reference must be a defined series (drawn level, VWAP band, FRVP POC?).
- Raised by: "blue line" 27 Nov L2379 ~1:54:28; "green/white line" on 1-min 30 Nov L0766–0775 ~0:43:13; "white line" 9 Dec L1633–1634 ~1:58:22, 16 Dec L0937–0951 ~0:57:51, 17 Dec L1923–1942 ~1:47:49.

## 6. Market structure / trend

**Q17. How exactly is the daily bias defined (prior-day sweep, HH/HL on daily, close vs open)?**
- Answer from: COURSE; VID of his daily-chart markup.
- Phase 3: bias is the first gate of every rule; it is named but never defined.
- Raised by: "today's daily bias is sell" 27 Nov L0309 ~0:14:28; "should have kept the daily sell bias" 14 Dec L1524–1528 ~1:50:36; conditional bias 11 Dec pt1 L0396–0407 ~0:23:52.

**Q18. Does a low/high-break entry count as a "breakout" (which he says he rarely trades) or as a trigger after a sweep?**
- Answer from: COURSE.
- Phase 3: classifies entries; affects whether a breakout filter blocks them.
- Raised by: "breakouts only 1–2 of 10" 30 Nov L0231–0233 ~0:12:46 vs low-break entries 30 Nov L1115–1118 ~1:02:04; "breakdown" entry 4 Dec L1603 ~1:39:28.

## 7. Liquidity / sweep / OB / FVG

**Q19. Which heat-map tool, data feed and symbol does he use live, and what size/colour counts as "strong" liquidity?**
- Answer from: VID; COURSE ("how to use liquidity in trading" class 13 Dec L0740–0741 ~0:37:42).
- Phase 3: heat-map liquidity sets targets and SLs; needs a reproducible proxy (e.g. resting-order size threshold) or must be replaced.
- Raised by: Bookmap "best for heat map" 26 Nov L0042 ~0:01:36; Bookmap + Rithmic feed 9 Dec L0505 ~0:37:50; DeepCharts / ATAS / Bookmap equivalent 13 Dec L1779–1788 ~1:29:40; "red liquidity most dangerous… 251 contracts" 29 Nov L2203–2209 ~2:05:28; "zoom out not too much" 14 Dec L0390–0399 ~0:29:07.

**Q20. What is a valid "sweep" vs a "touch": close back inside required, on which timeframe, by how much?**
- Answer from: COURSE; VID.
- Phase 3: the sweep is the core event detector.
- Raised by: sweep vs touch 13 Dec L1250–1252 ~1:03:16; 15-min sweep invalid until close 29 Nov L1889–1896 ~1:48:02.

## 8. Entry triggers

**Q21. What is his "entry model" step by step, and what are the "4-5 things" he checks?**
- Answer from: COURSE; VID.
- Phase 3: defines the entry function.
- Raised by: "entry model" named but not defined 25 Nov L0911 ~0:43:19, 25 Nov L0929 ~0:44:12; "4-5 things every time" 25 Nov L0572 ~0:27:37; "my ingredients" 26 Nov L0775 ~0:35:39.

**Q22. What defines a 4-star vs 5-star setup?**
- Answer from: COURSE.
- Phase 3: setup grading drives size ("only 4-star") and skip decisions.
- Raised by: 11 Dec pt2 L0298–0302 ~0:19:41; "won't add, only 4-star" 17 Dec L1068–1072 ~0:59:30; "4 star / 5 star" on 18 Dec (evidence file §6).

## 9. Confirmation

**Q23. What volume / delta numbers count as "good numbers" (thresholds), and from which tool?**
- Answer from: VID of the footprint/delta panel; COURSE.
- Phase 3: volume/delta is his veto filter; thresholds needed to code it.
- Raised by: "at least 333 contracts… 100 at least" 10 Dec L0760 ~0:52:11; skipped top on delta 110 / −13 / 61 10 Dec L0771–0774 ~0:53:04; "delta 342" 10 Dec L1612 ~1:52:38; "signal = power, volume, delta" 18 Dec L0624–0629 ~0:38:30; "numbers / data" never defined 2 Dec L1253 ~1:12:01, 2 Dec L1581–1583 ~1:30:11.

## 10. Stop-loss placement

**Q24. Is there a fixed SL buffer beyond the wick (e.g. "+$1" or "+spread"), and does it differ by broker?**
- Answer from: COURSE; BROKER spread data.
- Phase 3: SL price formula.
- Raised by: "always keep $1 extra space" (partly garbled) 11 Dec pt2 L0396–0397 ~0:26:28; "$11 spread, give $11 space" 13 Dec L2583–2591 ~2:09:24; "spread 2.2" 17 Dec L1427 ~1:19:55 vs "22–20 cents" 17 Dec L2138–2139 ~2:00:03; "Exness only with $1–1.5 SL" 17 Dec L2202–2211 ~2:03:53.

## 11. Stop-loss management

**Q25. What is his actual BE / trailing rule (trigger distance, reference line), given he states both "never trail" and "my nature is trailing"?**
- Answer from: COURSE; RECAP; BROKER order history (SL modification times).
- Phase 3: exit logic is the biggest driver of results; must pick one rule or model both.
- Raised by: 17 Dec L1203 ~1:07:05 vs 17 Dec L2455–2456 ~2:19:12; "at 50% of target reduce the SL" 29 Nov L1455–1457 ~1:22:55; BE at ~50% / before US open 27 Nov L0808 ~0:38:27, 27 Nov L2150 ~1:43:37.

## 12. Targets / RR / partials

**Q26. What is his real minimum RR for taking a trade (1:2, 1:3, 1:4)?**
- Answer from: COURSE; BROKER (average R).
- Phase 3: RR filter value.
- Raised by: 25 Nov L0054 ~0:02:17; 13 Dec L1050–1052 ~0:53:21; 1 Dec L0964–0970 ~0:49:55; 9 Dec L0838 ~1:01:56.

**Q27. What defines TP1 / TP2 / TP3 when he names them?**
- Answer from: VID 11 Dec pt2 L1638 ~1:53:23.
- Phase 3: target ladder if partials are modelled.
- Raised by: 11 Dec pt2 L1638–1639 ~1:53:23; heat-map liquidity as target 8 Dec L1745 ~1:51:18.

## 13. Position sizing

**Q28. How do lots map to $ risk on each account (contract size per lot for gold, BTC, NQ; account currency)?**
- Answer from: BROKER contract specs; Market Genius lot calculator 25 Nov L0474–0476 ~0:22:51.
- Phase 3: risk-based sizing needs lot value per $1 move.
- Raised by: "I don't believe in lot size" 1 Dec L1111–1125 ~0:57:34; "30-30 lots with a 10-point SL = 30–60 thousand" 2 Dec L0427–0443 ~0:23:39; 40 lots NQ / 20 lots gold vs $5,000 / $3,000–6,000 risk 18 Dec L0162 ~0:09:27, 18 Dec L1249 ~1:18:14, 18 Dec L1273–1274 ~1:19:46.

**Q29. What is his per-trade risk rule — fixed $ budget, % of account, or "account balance = max risk"?**
- Answer from: COURSE; BROKER.
- Phase 3: sizing function.
- Raised by: "$20,000 in account is my risk" 16 Dec L1010 ~1:02:36; "planned $3,000" 13 Dec L0972 ~0:49:25; "risk only a fraction (1/th?) of today's profit" 30 Nov L1420–1421 ~1:18:26; "risked 10 of 70k" 30 Nov L1408 ~1:17:51.

**Q30. What size does he run on the hidden (larger) account vs the shown account, and is the hidden entry earlier?**
- Answer from: BROKER (both accounts).
- Phase 3: the shown trigger may not be his real trigger; determines which entry to replicate.
- Raised by: 25 Nov L2028–2036 ~1:38:33; 2 Dec L1778–1787 ~1:40:55.

## 14. Scaling in/out

**Q31. When and how many lots does he add (trigger, max adds), given he often plans adds that don't fill?**
- Answer from: COURSE; BROKER fills.
- Phase 3: pyramiding module.
- Raised by: add on FVG tap 11 Dec pt2 L1386–1389 ~1:35:10; add only after pin rejection 29 Nov L1282–1284 ~1:12:49; regrets not adding 18 Dec L0134 ~0:07:39, 18 Dec L0142–0147 ~0:08:09.

## 15. Max trades / daily loss limit

**Q32. Is the daily stop 1, 2 or 3 SLs; per day or per asset; and does a BE count?**
- Answer from: COURSE.
- Phase 3: daily circuit breaker.
- Raised by: 2 25 Nov L0324 ~0:15:15 vs 3 25 Nov L2684–2699 ~2:10:10; "BE counts" 26 Nov L1717 ~1:19:04 vs "BE no loss" 4 Dec L1458–1460 ~1:30:28; "two SLs in both assets" (per asset?) 18 Dec L0102–0110 ~0:05:59; 1-SL day 9 Dec L1642–1643 ~1:58:55.

**Q33. What is the numeric daily loss limit / kill-switch threshold?**
- Answer from: COURSE; broker kill-switch settings.
- Phase 3: $-based daily stop.
- Raised by: "limit left → recover; limit used → switch off" 27 Nov L0638 ~0:29:50; kill switch 25 Nov L2643 ~2:08:12, 2 Dec L2782–2786 ~2:37:28.

## 16. News / event handling

**Q34. Which events count (red only? orange?), and how long before/after a release is trading blocked?**
- Answer from: boomingbulls.com calendar he uses; COURSE.
- Phase 3: event filter window.
- Raised by: "orange, not red — don't care" 4 Dec L0988–0992 ~1:00:02; "no trading on event days at all" 9 Dec L1803–1806 ~2:10:19; traded ~10 min after NFP 4 Dec L0222–0224 ~0:12:29; event 15 min away 16 Dec L0231 ~0:14:06.

## 17. No-trade conditions

**Q35. Are "no BTC on weekends", "no centre-of-range trades" and "no trade when liquidity is equal on both sides" hard rules?**
- Answer from: COURSE.
- Phase 3: no-trade filters.
- Raised by: weekends 29 Nov L0147–0148 ~0:08:06, 13 Dec L0024–0027 ~0:00:58 vs Sunday trades; centre of range 26 Nov L0219–0223 ~0:10:08; heat map useless when equal 29 Nov L3027–3032 ~2:52:09.

## 18. Psychology

**Q36. What are the "three stages of a trader" and the "three psychological mantras" he refers to?**
- Answer from: COURSE.
- Phase 3: low; only if mapped to a rule (e.g. stop after emotional loss).
- Raised by: three stages 11 Dec pt2 L0873–0881 ~0:59:21; entry/hold/close the day 14 Dec L0578–0582 ~0:44:03; mantras promised 26 Nov L1146 ~0:52:57.

**Q37. What are the "four quadrants" of money management?**
- Answer from: COURSE (Trade Logic / money-management lesson).
- Phase 3: may define risk-reduction rules after wins/losses.
- Raised by: 14 Dec L0700–0711 ~0:53:16 (only Q1 entry and Q2 hold/accept SL hinted).

## 19. Journaling / recap format

**Q38. What is his journal format (fields, per trade or per day, written or ChatGPT voice)?**
- Answer from: COURSE; the promised journal video 30 Nov L1718 ~1:35:44.
- Phase 3: defines the trade-log schema for Astra.
- Raised by: flight journal never shown 25 Nov L1079 ~0:51:47, 25 Nov L2478 ~1:59:59; "write journal every day… ChatGPT voice" 8 Dec L0299 ~0:19:04; journal after midnight 17 Dec L2664–2665 ~2:31:32; recap format (TF → level → trigger → RR) 6 Dec L0964–0982 ~0:39:55, 1 Dec L1157–1256 ~1:00:02.

## 20. Broker / platform

**Q39. Are "Superior", "Zuperior", "Zupiter", "X plus" and "XTS" one broker or several accounts?**
- Answer from: BROKER; VID of the terminal header.
- Phase 3: account-level spreads and sizes.
- Raised by: 25 Nov L1652 ~1:19:29, 25 Nov L1837 ~1:29:11; "X प्लस" 29 Nov L2190 ~2:04:46; "XTS" loss on 17 Dec (evidence file §6); ज़ुपिरिया 13 Dec L1684 ~1:24:59.

**Q40. Which account / period / currency do the on-screen stats refer to (51% WR, PF 2.87; 39% WR, PF 1.4)?**
- Answer from: BROKER Trade Pulse export.
- Phase 3: only as a sanity benchmark, never as a target (these are his claims).
- Raised by: 13 Dec L1673–1683 ~1:24:22; 30 Nov L2025–2028 ~1:51:53.

---

## Citation spot-check (opened in annotated transcripts)
1. 14 Dec L1709–1711 — "सी यू लेटर वेडनसडे" — OK.
2. 8 Dec L1137–1142 — "कॉमिक्स का चार्ट ही सब कुछ है… हमेशा कॉमिक्स ही देखना है" — OK.
3. 30 Nov L0873–0876 — "वीवप… बेकार टाइप का क्यों खुलता… डिफॉल्ट करो" — OK.
4. 10 Dec L1455–1456 — "सेल मार देना VWAP के नीचे" — OK.
5. 18 Dec L0160–0162 — "स्टॉप लॉस लगाना भूल… 5000 का" — OK.
6. 17 Dec L2138–2139 — "22 20 सेंट देना है" — OK.
