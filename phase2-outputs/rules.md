# rules.md — Booming Bulls / Anish Singh Thakur: live-stream strategy rules (Phase 2)

**Summary (3 lines)**
1. His live method in these streams is a liquidity-sweep, SMC-style price-action method confirmed by order flow (COMEX gold chart, heat map, volume, delta), entered on the 1-min after a sweep/trap at a marked level, stop at the trigger candle or sweep wick. It is not the old VWAP + Stochastic RSI + Fibonacci-pivot system.
2. Many stated risk rules are explicit (hard stop on platform, 2–3 SLs a day, no event trading, never cut by hand, never buy BTC), and many are broken live; every rule below carries its own "Stated vs observed" line.
3. No indicator setting is ever stated with numbers; COMEX-to-broker price mapping, heat-map/delta thresholds and real timestamps are open (see open-questions.md).

**Coverage.** 20 transcript files = 19 unique streams (14 Dec JmVjJeflijk is a duplicate of 3bgiJnITv0w; 11 Dec is one session in two parts, pt1 kwy5uDkvkoQ cut off by a stream glitch, pt2 LXOCUz3NFFg the restart), 25 Nov – 18 Dec 2026, ~39 hours, ~288K words. Every line of every unique stream was read; the duplicate was compared by script and at key points.

**Read this first**
- Educational research only. Not financial advice. Profit, win-rate and P&L figures quoted anywhere are his on-stream claims, never evidence; nothing is totalled.
- **Times are estimates.** The cleaned captions in Drive have no timestamps (raw VTT was not uploaded). Each `~h:mm:ss` is a linear interpolation of the line's character position over the video length (± a few minutes). Citation format: `DD Mon L#### ~h:mm:ss`, where L#### is the line number in the Drive transcript file (header lines included).
- **Status:** CONFIRMED = stated explicitly as a rule at least once, or applied the same way in 3+ streams. UNCERTAIN = everything else, with reason and what would settle it. "Inference:" lines are synthesis, not evidence.
- Gold prices are spoken COMEX GC levels (~34xx late Nov, 37xx–38xx in Dec); not converted to spot. Weekend streams (29 Nov, 6 Dec, 13 Dec) had gold closed, so live trades there are BTC.
- Vocabulary recount from raw text, Devanagari spellings included (files with ≥1 hit / 20): liquidity 19 (as a concept), sweep 20, order block 19, fair value gap 18, VWAP 5 (used for a trade decision in 3: 26 Nov, 10 Dec, 18 Dec), EMA 8, Fibonacci 6, Stochastic RSI 0, pivot 0, PO3 0, ICT 2, COMEX 14. Full table: discrepancies.md §2.
- Trade counts: items 8–12 score rule use against the 47 own-trade rows in the per-stream evidence tables; trade-log.md is the reconciled log (52 live setups + 2 demo orders, re-entries and inferred entries split into their own rows). Small differences in counts between sections come from that.
- **Broker name:** the captions spell his main broker Superior / Zuperior / Zupiter / Jupiter / ज़ुपीरियर. All of these mean one broker, written here as **Zuperior**. 14 Dec L0283–L0290 gives the name as "ज़ुपीरियर लाइक सुपीरियर" (Zuperior, like Superior).
- **Hindi terms used in this file:** स्वीप (sweep), लपेटना ("wrap up" = sweep a level), हंट/हंटिंग (stop hunt), इनविटेशन ("invitation" = bait move that pulls traders in), लॉलीपॉप/वेलकम कैंडल ("lollipop/welcome candle" = bait candle), निपटाया ("finished off" = stopped out), फ्यूल/पेट्रोल ("fuel/petrol" = liquidity), कचरा ("junk" = chart clutter), नंबर्स ("numbers" = order-flow figures: volume, delta, contracts).
- **Units warning (applies to all of items 13–15):** "lot" is a broker CFD lot whose contract size is never stated; heat-map "lots" are COMEX lots (8 Dec, sec1). Dollar risk/loss figures switch between $, ₹ and bare "thousand" and often conflict inside one trade → kept raw, marked SUSPECT where they conflict.
- Items 8–12 trade base: **Live-trade base used for counts (from sec3, OWN-TAKEN rows only): 47 trades** in 17 streams (6 Dec and 11 Dec pt1 had none). IDs follow sec3 row labels, e.g. `25Nov-T1`, `26Nov-#2`. Excluded: 2 Dec T0 (taken before the stream, instrument/outcome unclear), 10 Dec #1 (CPI order never filled), 13 Dec D1/D2 (risk-calculator demos), recaps, plans, viewer trades. Re-entries he calls "the same trade" are counted once (9Dec-#5, 16Dec-#3a/3b, 18Dec-#1/1b), except 17Dec-#5 and 18Dec-#2 which sec3 lists as separate entries.
  - By instrument: gold 30, BTC 10, NQ 7. By direction: short 37, long 10 (1Dec-#1, #2; 2Dec-T1 BTC, T2; 8Dec-#2; 11Dec-#1, #2; 16Dec-#1 NQ, #2, #3a NQ).
  - Counts below are "at least" counts: sec3 often says "not stated", so a rule is only scored where the trade row describes the relevant step.
- Small-details checklist (PROJECT.md §6) mapping: session timing §1, instruments §2, analysis vs execution chart §3, timeframes §4, indicators + settings §5, market structure §6, liquidity concepts §7, entry triggers §8, confirmation §9, SL placement §10, SL management §11, targets/RR §12, sizing §13, scaling §14, max trades / daily loss §15, news §16, no-trade §17, psychology §18, journaling §19, broker/platform §20, discrepancies inline in every section and in discrepancies.md.


---

## 0. Which method is it? (verdict)

**Verdict: a HYBRID that is mostly a liquidity/SMC-style price-action method plus order-flow confirmation, executed with a lot of discretion. It is NOT the old VWAP + Stochastic RSI + Fibonacci daily-pivot system. It is also NOT textbook ICT: he uses SMC words (sweep, order block, FVG, breaker) with his own, looser definitions, and he backs them with order-book and volume data that ICT does not use.**

Operative gold sequence, as he states it and as most of his gold trades are explained (Inference, built from §5–§7 rules below):
1. Bias + location: where is price in the current day / range (day high, day low, range edge, round number on COMEX, heat-map liquidity, order block / FVG zone)?
2. Wait for a sweep or trap at that location (wick beyond the level, close back inside; or a pattern break that "invites" traders and fails).
3. Check "data": volume, delta/footprint numbers, heat-map liquidity.
4. Trigger on 1-minute (break of the sweep / rejection candle's low or high), small SL beyond the wick.

### Evidence for and against each option

| Option | Evidence FOR | Evidence AGAINST |
|---|---|---|
| **A. Old VWAP + Stoch RSI + Fibonacci daily pivots** | VWAP is used in 3 of 19 streams: 26 Nov (defines a "VWAP trap" and both gold trades cite VWAP, 26 Nov L0521 ~0:23:47, L1674 ~1:17:10), 10 Dec (VWAP trap at an order block = trade logic, 10 Dec L1568 ~1:49:27; sell below VWAP, L1455 ~1:41:22), 18 Dec (Nasdaq target only, 18 Dec L0087 ~0:05:01). Fibonacci "golden zone" appears in 6 files (9 hits). | Stochastic RSI: 0 hits in all 20 files. "Pivot": 0. VWAP absent in 16 of 19 streams; on 26 Nov he says VWAP-only is a substitute because volume is low that day and his usual tool is the heat map ("आज अपन सिर्फ वी वैप लेवल्स पे ट्रेड कर रहे हैं", 26 Nov L1611–1615 ~1:14:22). On 18 Dec all VWAP hits are on Nasdaq, never gold. Fibonacci is never used in a live gold trade: 29 Nov golden zone is a Nifty recap (29 Nov L1597 ~1:31:39), 6 Dec is a BTC/NQ target range (6 Dec L0774–0781 ~0:31:49), 11 Dec pt2 he calls the golden ratio hindsight ("काम करने के बाद ही पता चलता है", L1130 ~1:17:50). No stream describes a VWAP + Stoch RSI + Fib-pivot system. |
| **B. ICT / liquidity method** | Liquidity as a concept in 19/20 files; sweep 20/20; order block 19/20; FVG 18/20. He names the liquidity sweep his best/only strategy in 6 streams: 25 Nov L0657 ~0:31:27, 4 Dec L0424 ~0:24:58, 9 Dec L0578 ~0:43:30 ("एक स्ट्रेटजी सिर्फ एक लिक्विडिटी स्वीप"), 13 Dec L0883 ~0:44:51, 13 Dec L1067 ~0:54:04 ("दुनिया का सबसे बढ़िया स्ट्रेटजी"), 13 Dec L1563 ~1:18:42. Explicit gold system: "फेयर वैल्यू गैप या ऑर्डर ब्लॉक उसपे लिक्विडिटी स्वीप" (13 Dec L0660–0663 ~0:33:29). Breaker blocks (29 Nov L0645, 16 Dec L1243), FVG 50% entry (9 Dec L0106 ~0:07:07), US-open sweep model (13 Dec L0848 ~0:43:02) are ICT-adjacent. | "ICT" occurs in only 2 files (3 hits), and neither is method: a joke after viewers call his trade "CRT" ("आईसीटी वाले हैप्पी रहो", 11 Dec pt2 L1655 ~1:54:33) and a plug for an "ICT master class" on his channel (13 Dec L0744 ~0:37:55). PO3 / power of three: 0. CHoCH: 0. He dismisses an ICT-style "inducement sweep" question as "चैट जीपीटी क्वेश्चन" (16 Dec L1217–1222 ~1:15:53) and asks "मेडिकेशन ब्लॉक क्या होता है?" when a viewer says mitigation block (10 Dec L0317 ~0:20:28). His OB definition is his own (small/doji candle + momentum move, with an FVG beside it: 29 Nov L0334 ~0:19:24; 8 Dec L0580 ~0:38:04). "Liquidity" for him is often order-book resting orders on a heat map (11 Dec pt2 L0316 ~0:21:05), not only stops above swing highs. |
| **C. Hybrid (liquidity/SMC + order flow + price action, with occasional VWAP/FRVP)** | His own self-description: "प्राइस एक्शन एसएमसी ऑर्डर फ्लो सब कुछ कंबाइन करके चलता हूं ... लोकेशन स्पेसिफिक ट्रेडिंग" (9 Dec L0352–0354 ~0:25:56); "एसएमसी, प्राइस एक्शन, ऑर्डर फ्लो मिक्स करो" (13 Dec L0359 ~0:17:53); "SMC works, I don't use all of it" (29 Nov L0428 ~0:25:11). Confluence list: price action, levels, volumes, heat map, delta (10 Dec L0738 ~0:50:36). "Without data, price action alone is not right" (25 Nov L0905 ~0:43:03). VWAP stacked with OB on 26 Nov and 10 Dec; FRVP/volume profile on 30 Nov, 6 Dec, 9 Dec, 13 Dec, 14 Dec. | None strong. The VWAP and FRVP parts are occasional, not core (he says FRVP is a beginner strategy he has stopped using, 11 Dec pt2 L1041–1046 ~1:11:15). |
| **D. Discretionary** | "मैं तो हमेशा मार्केट देख के ट्रेड करूंगा" (1 Dec L0558 ~0:28:51); "today is not a day to pre-set a bias" (11 Dec pt2 L0957 ~1:05:14); many tools, "हर सॉफ्टवेयर ... कुछ ना कुछ नंबर, डेटा, लेवल देता" (16 Dec L0782 ~0:47:49); skips a valid setup because "साइकोलॉजी अग्री नहीं कर रही" (2 Dec L2116 ~2:00:20); a 17 Dec gold trade taken "for you/likes" after an NQ win (sec3, 17 Dec trade 6, L2183–2186); big-account entries made earlier than the shown trigger on "advance level" order-flow data (25 Nov L2028–2036 ~1:38:33); no fixed volume/delta threshold ("गोल्ड इज अ डिफरेंट काइंड ऑफ स्टोरी", 13 Dec L2053–2061 ~1:43:32). | The entry location and trigger are repeatable and stated many times (sweep at a level, close back inside, 1-min candle break, SL beyond wick). Discretion is in filtering, sizing and confirmation, not in the core setup. |

**Trade-level tally (Inference; my count from the "stated reason" column of the live-trade table, sec3):** about 35 own gold trades across the 15 gold days. About 21 of them cite a sweep, liquidity, trap, order block or FVG as the reason. 3 cite VWAP (26 Nov ×2, 10 Dec ×1), and 2 of those 3 also cite an OB or sweep. 0 cite Fibonacci, Stoch RSI, pivots or an EMA. The rest are explained by breakdown/rejection candles or order-flow numbers. Counts are approximate because several reasons are vague ("good setup", "level था").

**Stated vs observed:** stated "only liquidity sweep" (9 Dec L0592 ~0:44:37) vs observed breakdown entries without a sweep (e.g. 4 Dec T3 "परफेक्ट ट्रेड नहीं है, बट ब्रेकडाउन हो गया है", L1602–1603; 13 Dec BTC trade #1 taken before the 48k sweep, L1221–1227).

**Confidence:** high that it is not the old VWAP/StochRSI/Fib-pivot system (direct zero counts plus his own statements). Medium on "hybrid, liquidity-led": the order-flow part (heat map, delta) is often off-screen or only narrated, so how much it decides entries cannot be checked from captions.
**What would change this verdict:** a stream that shows Stoch RSI or daily pivots on his gold chart; or a run of gold trades justified by VWAP alone.

---

---

## 1. Session timing (IST)

**One-line answer:** He streams on weekdays at about **17:00–20:15 IST start / 18:00–21:45 IST end**, built around the US cash open at 20:00 IST. He *says* the NY open is where good trades come. Yet 6 of 15 weekday sessions ended **before** the open, and roughly two-thirds of his weekday trades (≈27 of ≈42) were entered before 20:00 IST. He stops on energy, overtrading, a 2-SL day, or an outside commitment, not on a fixed clock time. (All clock times are inference.)

### Per-stream timing table (all IST times are inference from clock remarks; ± ~10 min)

| Date | Est. IST start–end (inference) | When / why he stopped | US-open (20:00 IST) relation |
|---|---|---|---|
| 25 Nov | ≈19:22–21:35 (Dubai "6:23" at ~0:31, L0650) | Shut down his PC after trade 4, with trade 4 still open: "अब मैं करूंगा शटडाउन" (now I'll shut down), L2716 ~2:11:45 | Spanned the open (opened ~0:37 in). All 4 own trades were after the open |
| 26 Nov | ≈20:15–21:35 ("9:30 in India" at ~1:14, L1616) | Two SLs, so day closed: L1717 ~1:19:04 | US holiday (Thanksgiving), no cash open. He expected gold to close early at ~01:00 IST (L0022) |
| 27 Nov | ≈18:00–20:07 (4 clues; "बज गया है 6:30" (it's struck 6:30) = open at ~1:54, L2382) | "That's it for the day… week" after the BTC TP (L2481 ~1:59:09), then one more gold trade, then "no more trading" (L2612 ~2:05) | Spanned. Gold T1 and BTC T2 were taken pre-open at low size. Gold T3 came ~3 min after the open |
| 29 Nov (Sun) | ≈22:00–01:05 ("11:00/12:30/1:00 in India", L0938/L2656/L3155) | "No overtrading, close while in profit, it's late", L3219–3223 ~3:02:55 | Weekend, no open. BTC only |
| 30 Nov | ≈17:50–19:45 ("1.5 h to US open" at ~0:44, L0796; "half hour" at ~1:32, L1660) | Made profit before the open; carrying on "would be overtrading", L2079 ~1:54:46; "learn to close the day", L2098 | **Ended before the open** |
| 1 Dec | ≈16:55–18:00 ("4 pm Dubai" at ~0:35, L0684) | "Done for the day" before NY (L0684 ~0:35:43); "no more trades, take a 2-hour break" (L1063 ~0:54:55). Short stream; he had to go out | **Ended before the open** (~2 h before) |
| 2 Dec | ≈17:45–20:36 ("9 min to open" at ~2:05, L2210) | "Very little energy left… safe to close the day" after T4, L2947–2951 ~2:46:41 | Spanned. T1–T3 pre-open, T4 post-open (~20:15) |
| 4 Dec | ≈18:58–20:40 (NFP ~2 min in; "10 min to open" at ~0:53, L0888) | "Event days stay useless", L1630 ~1:40:56 | Spanned. T1 came after the 19:00 NFP, before the open. T2 and T3 came after the open |
| 6 Dec (Sun) | Unknown, not stated (~50 min) | Closed both broker accounts and his laptop (L1217 ~0:50:12), then left for a Zoom class | Weekend, no trades |
| 8 Dec | ≈19:22–21:46 ("open in 5 min" at ~0:32, L0502) | ~2 h in, "last trade" (L1923 ~2:02:29). After 2 SLs + 1 BE he pressed the kill switch and turned the PC off (L1855 ~1:58:27, L1672) | Spanned. All 3 trades post-open |
| 9 Dec | ≈18:12–20:23 (open at ~1:47, L1440) | "Only one SL today… no energy after 2 hours" (L1680 ~2:01:40); "let's close the day" (L1794 ~2:09:39) | Spanned. 1 trade, just after the open. Did not wait for the 00:00 IST FOMC |
| 10 Dec | ≈17:30–19:47 (CPI "5:30 Dubai = 19:00 IST", L0096) | Started early to get to the office (L0151); "don't want more trades… see you at office" (L1880 ~2:11:52) | **Ended before the open.** Both trades came after the 19:00 CPI |
| 11 Dec pt1+pt2 | pt1 ≈16:35–17:07 (weak inference); pt2 ≈17:12–19:19 ("6:00 in India" at ~0:48, pt2 L0716) | pt1: stream glitch. pt2: natural sign-off after T2 went to BE (~2:06) | **Ended before the open** ("US open still far off", pt2 L0987 ~1:07:28) |
| 13 Dec (Sun) | ≈22:37–01:01 ("9:15 Dubai" at ~0:08, L0171) | Self-set cut-off "12:00, if entry by 12 fine, else tomorrow" (L1435 ~1:12:25); "no new entry, night is low-volume hours" (L2620 ~2:11:05) | Weekend. BTC only |
| 14 Dec | ≈18:21–20:25 ("exactly one hour to open" at ~0:37, L0495; "खुल गया" (it has opened) at ~1:38, L1347) | No setup after the open: "the market gives 1–3 good trades a day, not 10"; see you Wednesday (L1703–1708 ~2:03:12) | Spanned. Its single trade was pre-open (~19:12, SL) |
| 16 Dec | ≈18:27–20:13 ("41 seconds to open" at ~1:33, L1497) | "Closing the day… it would be overtrading", L1712 ~1:45:51 | Spanned. NQ #1 and gold pre-open; NQ #3 at/after the open |
| 17 Dec | ≈17:15–19:51 ("one hour to open" at ~1:45, L1881) | "Even in profit, don't overtrade" (L2747 ~2:36:22); gym, then office | **Ended before the open.** All 6 trades pre-open |
| 18 Dec | ≈17:58–19:25 ("5:55" local at ~1:26, L1380; "1 h 15 min to open" at ~0:47, L0755) | Clock: "it's 5:55, let's close the live" (L1380 ~1:26:48) | **Ended before the open.** His NQ "short at US open" plan (L0229) was never acted on |

Counts (inference): weekday sessions 15. **8 spanned the open, 6 ended before it**, 1 was a US holiday. Own trades on weekdays: ≈27 entered before 20:00 IST and ≈13 after it, plus 2 on the holiday. These counts rest on interpolated times.

### Rules

**R1.1 [CONFIRMED]** Weekday live sessions are planned around the US cash open, 20:00 IST (09:30 ET).
→ He schedules the stream for the hours before and around the open and counts down to it.
Evidence: "मैं यूएस मार्केट का टाइम देख के ही मैं आना चाहा" (I chose to come by US market time), 25 Nov L0939 ~0:44:39. "6:30 बजे खुलेगा मतलब 8:00 बजे इंडिया टाइम" (opens at 6:30 [Dubai], i.e. 8:00 India time), 2 Dec L1792 ~1:41:49. Countdowns in 11 of 15 weekday streams (e.g. 9 Dec L1440 ~1:45:30 "3 min for US opening"; 16 Dec L1497 ~1:33:28 "41 seconds").
Inference: the start time floats, at 16:55–20:15 IST.

**R1.2 [CONFIRMED (stated)]** Before the US open → expect poor follow-through. Either wait, or trade with low quantity and budget 2–3 SLs.
Evidence: "यूएस मार्केट खुलने के पहले मार्केट आसानी से टारगेट नहीं देता" (before the US open the market doesn't give targets easily), 27 Nov L0536 ~0:24:59. "जल्दी ही आ गए हैं… कम क्वांटिटी में ट्रेड… दो-तीन एसएल का प्लान" (we came early, so trade low quantity and plan for 2–3 SLs), 27 Nov L0119 ~0:05:19. "यूजुअली यूएस मार्केट खुलने के बाद अच्छे ट्रेड्स मिलते हैं" (usually good trades come after the US open), 27 Nov L0542. "Leave gold at least until the US open", 17 Dec L1579 ~1:28:04.
Stated vs observed: to late viewers he said "यूएस मार्केट खुलने तक एक भी एंट्री तुमको नहीं करनी है" (you must not take a single entry until the US open), 27 Nov L1740–1742 ~1:23:57. He himself had already entered gold and BTC pre-open that day (27 Nov trades 1–2, ~0:10 and ~0:20). Across the corpus, ≈27 of ≈42 weekday own trades were pre-open (table above). 17 Dec had 6 trades, all pre-open.
Inference: the working rule looks like "pre-open is allowed at reduced size", not "no pre-open trades".

**R1.3 [CONFIRMED (stated), observed shifting]** Says the NY session is his best window → prefers trading at or after the open.
Evidence: "न्यूयॉर्क सेशन मेरे लिए बेस्ट है… वॉल्यूम ज़्यादा… डेटा" (the New York session is best for me… more volume… data), 11 Dec pt2 L1295–1304 ~1:28:48. "यूएस मार्केट खुलने पे ही ट्रेड करेंगे" (we'll trade only at the US open), 2 Dec L1830 ~1:43:54. In NY he accepts lower-quality levels; at night he doesn't (13 Dec L1156–1158, L2558–2562).
Stated vs observed: 6 sessions ended before the open (30 Nov, 1 Dec, 10 Dec, 11 Dec, 17 Dec, 18 Dec). Four of those six came after he called NY his best window on 11 Dec. On 17 Dec L2104–2106 ~1:58:00 he reverses it for Nasdaq: "trade NQ before the US open; after the open NQ is very hard". On 1 Dec L0456–0462 ~0:23:26 he took a long "based on timing… in the NY session I probably wouldn't have".
Inference: the stated preference is NY. In practice he trades the London-to-pre-NY window at least as often.

**R1.4 [CONFIRMED (stated)]** In the minutes around the open → wait for the opening change before committing. A break of a level 5–10 min before the open is read as a liquidity grab that reverses.
Evidence: "यूएस मार्केट खुलता है… डेटा बदल जाए, वॉल्यूम्स चेंज… लेवल्स चेंज" (when the US market opens, data, volumes and levels can change), 2 Dec L2345–2356 ~2:13:06. "Especially when the market is about to open, wait a bit", 16 Dec L1492 ~1:33:10. "वो वॉल्यूम आने के पहले मार्केट वो एक अपोजिट मूव करता है" (before that volume arrives, the market makes an opposite move), 14 Dec L0907–0925 ~1:08:10. "A high break 5–10 min before the open = sell", 14 Dec L1039–1049 ~1:17:45.
Stated vs observed: 27 Nov L1740 says "a trade can form 5 min before the open"; 25 Nov L0645 ~0:30:55 says "if you wait for the open you miss it; plan before it". These fit together if read as: *plan* before the open, *act* on the opening reaction.
Inference: this pre-open rule overlaps with entry triggers (items 6–7).

**R1.5 [CONFIRMED]** At about 2 h of live time, or when energy is low → stop for the day.
Evidence: "एनर्जी बहुत कम बची है… इट्स सेफ टु क्लोज द डे" (very little energy left… it's safe to close the day), 2 Dec L2947–2951 ~2:46:41. "Only one SL today because no energy left… two hours", 9 Dec L1680 ~2:01:40. "2 घंटा हो गया लाइव को… यह लास्ट ट्रेड" (it's been 2 hours live… this is the last trade), 8 Dec L1923 ~2:02:29.
Stated vs observed: the 29 Nov weekend stream ran ~3 h 04 m, with trading to ~3:01.
Inference: weekday streams last 1:06–2:51, with a median of about 2:07.

**R1.6 [CONFIRMED]** After a profitable session, or once the planned trades are done → close the day rather than overtrade, even with time left.
Evidence: "यूएस सेशन खुलने के पहले… ओवर ट्रेड हो जाएगा" (before the US session opens… it would become overtrading), 30 Nov L2079 ~1:54:46. "No overtrading, close while in profit", 29 Nov L3219. "अब करने का मतलब नहीं है, ओवर ट्रेडिंग हो जाएगी" (no point doing more now, it would be overtrading), 16 Dec L1712. "Even in profit, don't overtrade", 17 Dec L2747. "दिन बंद करना सीखो" (learn to close the day), 30 Nov L2098.
Stated vs observed: 27 Nov: "that's it for the day" (L2481) was followed by one more gold trade (~2:03), which he called FOMO (27 Nov sec3 T3, L2616). 25 Nov: T4 came after he called T3 the last trade. 8 Dec: trade 3 was "last trade of the day" after two earlier trades.
Inference: daily trade and loss limits belong to items 12–13.

**R1.7 [CONFIRMED]** When the live ends → turn the PC off or press the kill switch; no solo trading afterwards.
Evidence: "जैसे लाइव बंद किया… सीधे मेरा पीसी बंद करना है। मेरे को अकेले भी ट्रेड नहीं करना" (the moment I end the live, I shut my PC straight off; I won't trade alone either), 8 Dec L1672 ~1:46:46. "Kill switch in Zuperior and PC off", 8 Dec L1855. Closes accounts and laptop, 6 Dec L1217–1224. Shuts down, 25 Nov L2716. "Bad mood → shut the computer", 10 Dec L1917.
Stated vs observed: 13 Dec L0789–0797 ~0:40:04: "I rarely trade… mostly only live… maybe two other days, half an hour to an hour". 16 Dec L1640: he will trade NQ "alone". So off-stream trading exists, by his own words.

**R1.8 [CONFIRMED (stated)]** Weekends and late night (low volume) → BTC only, smaller ambitions, and no new entries late.
Evidence: "A regular professional trader shouldn't… but Sunday night has momentum", 29 Nov L0143–0160 ~0:07:51. "फालतू रिस्क नहीं लेंगे वीकेंड को" (no needless risk at the weekend), 6 Dec L630–632 ~0:25:52. "न्यू एंट्री… नो न्यू एंट्री रात का समय लो वॉल्यूम आवर्स है" (no new entry; night is low-volume hours), 13 Dec L2620–2622 ~2:11:05. "Can't expect a big move late Sunday night", 13 Dec L2220.
Stated vs observed: 9 Dec L0677 ~0:50:22 sets a window of roughly 17:30–22:00 IST with no new entry after it (the numbers are garbled, so this is SUSPECT). Yet both Sunday streams opened BTC trades at about 22:40–01:00 IST (29 Nov trades 3/5/6; 13 Dec trades 1–2).

**R1.9 [UNCERTAIN, 2 statements + 1 observed gap]** On a high-impact US news day → don't trade before the event. He may skip the stream entirely.
Evidence: "इवेंट के बाद ही ट्रेड देखते हैं" (we'll look for trades only after the event), 4 Dec L0017 ~0:00:37. "Tuesday event 7 PM IST… won't go live that day; before events very bad days", 13 Dec L0278–0286 ~0:13:55. Indeed there is no 15 Dec (Tuesday) stream, and 14 Dec L1703 says "see you Wednesday".
Stated vs observed: 16 Dec L0356–0357 ~0:21:56 says "whatever I trade, I'll trade at that time [after the event]". At L0408–0409 ~0:24:48 he says he has "उठाया" (lifted, i.e. taken) "an event-type trade… extra trade" on NQ, about 7 min before the 19:00 IST release. On 9 Dec he traded before the midnight FOMC and did not wait for it.
Status reason: it is applied differently by event type. Detailed news rules belong to item 16.

**R1.10 [CONFIRMED (stated)]** Charts stay set to the India time zone wherever he is.
Evidence: "मैं हमेशा टाइम ज़ोन इंडिया रखता हूं… इंडिया ही का ही मेरे को सेट कर लिया है" (I always keep the India time zone… I've set myself to India time), 1 Dec L0177–0185 ~0:09:02. A Sessions (LuxAlgo) indicator shows "NY open 6:30 India" (18:30 IST, i.e. the futures/NY session, not the cash open), 8 Dec L0513 ~0:33:34.

**R1.11 [UNCERTAIN, conflicting statements]** Fixed-time discipline versus "trade when the opportunity comes".
Evidence: "ट्रेडिंग को प्रोफेशन की तरह लो… फिक्स टाइम पे" (treat trading as a profession… at a fixed time), 25 Nov L1450 ~1:09:25. Against that: "trading is not a 5-to-6 job… trade when the opportunity comes", 11 Dec pt1 L0131–0139 ~0:07:30. He came live early "because gold was moving", 10 Dec L0045 and 11 Dec pt1 L0051.
Inference: a fixed *window* (about 17:00–21:00 IST) with a start time that floats with price and his schedule.

---

---

## 2. Instruments

**One-line answer:** Gold was traded live in **every one of the 15 weekday sessions** (≈30 own trades). BTC was traded in 6 sessions (≈10 trades, 9 of them short; it is the weekend instrument). Nasdaq (NQ / "US Tech" CFD) was traded live only from **16 Dec** (3 sessions, ≈8 trades). Crude, FX pairs, silver, ETH and single stocks were never traded live.

### Per-stream instruments: traded live vs only analysed

| Date | Traded live (own trades, from sec3) | Only analysed / planned / mentioned |
|---|---|---|
| 25 Nov | Gold ×2 (short), BTC ×2 (short) | NQ (short plan, not filled); USDJPY mention |
| 26 Nov | Gold ×2 (sell) | BTC (plan, not taken); NQ avoided ("एन क्यू तो नहीं ही करना चाहिए" (we definitely shouldn't do NQ), L0176) |
| 27 Nov | Gold ×2 (sell), BTC ×1 (sell) | NQ as a lead for BTC; oil/FX/silver only in talk |
| 29 Nov (Sun) | BTC ×3 (short) | Gold and NQ (Monday plans); ETH dismissed; crude and Nifty recaps (team/system trades) |
| 30 Nov | Gold ×2 (sell), BTC ×1 (sell); 1 more unclear (gold/BTC long?) | NQ plan; US oil avoided |
| 1 Dec | Gold ×2 (long) | BTC, NQ watched; Nifty "no trade today" |
| 2 Dec | BTC ×1 (**long**, + 1 pre-stream, likely long), Gold ×3 (1 long, 2 short) | NQ short plan ("impractical"); oil = VIP-group trade, not his |
| 4 Dec | Gold ×3 (short) | BTC watched; NQ glanced at |
| 6 Dec (Sun) | none | BTC, gold, NQ, crude (recap), ETH |
| 8 Dec | Gold ×3 (2 sell, 1 buy) | BTC (sells missed); NQ watched |
| 9 Dec | Gold ×1 (sell) | BTC, NQ (three plans ready); Tesla/Nvidia "not traded" |
| 10 Dec | Gold ×2 (sell) | BTC sell ideas not taken; NQ as confirmation; crude no |
| 11 Dec pt1+pt2 | Gold ×2 (long, pt2) | BTC sell cancelled; NQ pre-open forward test (paper); crude, FX discussed |
| 13 Dec (Sun) | BTC ×2 (short) (+2 risk-calculator demos) | Gold, NQ, crude (swing-long idea) |
| 14 Dec | Gold ×1 (short) | BTC, NQ plans not reached |
| 16 Dec | **NQ "US TEC"** ×3 entries (buy; #3 a re-entry), Gold ×1 (buy) | BTC plan; NYMEX crude chart shown |
| 17 Dec | NQ ×3 (sell), Gold ×3 (sell) | BTC (sell plan, not triggered) |
| 18 Dec | NQ ×2 (short; +1 mirror on a 2nd account), Gold ×1 (short) | BTC plan; ETH mention; crude "0/10 intraday" |

### Rules

**R2.1 [CONFIRMED]** Core universe = gold, BTC, Nasdaq (NQ) → trade only these three, each with its own rule set.
Evidence: "ये तीन एसेट में ट्रेड करता हूं, चौथा मैं करता ही नहीं हूं ना ऑयल, ना सिल्वर, ना पेयर्स" (I trade these three assets; a fourth I don't do at all, not oil, not silver, not pairs), 17 Dec L2479 ~2:20:38. "तीनों के अलग सेट ऑफ रूल्स" (separate rule sets for all three), 17 Dec L2109 ~1:58:20. "Gold, US Tech, BTC all 10/10 depending on location", 18 Dec L0922–0933 ~0:57:46.
Stated vs observed: 26 Nov L0207–0209 ~0:09:30: "और कोई एसेट में ट्रेड नहीं करना चाहिए क्योंकि गोल्ड… हाई वॉल्यूम" (you shouldn't trade any other asset, because gold is very high-volume). That is gold-only, contradicted by BTC/NQ trades in 9 sessions.

**R2.2 [CONFIRMED]** Gold is the primary, default instrument → it is analysed first and traded in every weekday session.
Evidence: gold trades in all 15 weekday sessions (table). "मेरा बेस्ट सिंबल… गोल्ड है" (my best symbol… is gold), from his analytics, 29 Nov L1718–1720 ~1:38:39. "सबसे बेस्ट एसेट है गोल्ड" (gold is the very best asset), 14 Dec L1271–1282 ~1:34:28. "Gold needs perfection; random gambling will strip you", 17 Dec L2471 ~2:20:09. "Gold only on perfect setups; NQ works even on imperfect ones", 17 Dec L0467 ~0:26:41.
Stated vs observed: "Don't marry gold; trade where the setup is", 27 Nov L0705 ~0:33:14, and "never think 'my favourite asset'", 18 Dec L0717–0727. Both sit alongside de-facto gold primacy.

**R2.3 [CONFIRMED (stated)]** BTC → short only ("bear for trading, bull for investing"). Sell at a top, on a sweep or on breakdown + pullback. Never buy the bottom. A buy, if ever, only on a breakout-retest.
Evidence: "हमेशा मैं बिटकॉइन में सेल ट्रेड लेता हूं" (I always take sell trades in BTC), 2 Dec L0376 ~0:20:58. "बीटीसी नेवर बाय, बीटीसी ओनली सेल… या तो स्वीप पे या तो ब्रेक डाउन मारा, पुल बैक लिया" (BTC never buy, BTC only sell… either on a sweep, or after a breakdown and pullback), 17 Dec L2461 ~2:19:34. "Never buy Bitcoin for trading", 14 Dec L1459–1481 ~1:46:25. "बिटकॉइन में बॉटम कभी बाय नहीं करूंगा" (I'll never buy the bottom in BTC), 13 Dec L2386–2394 ~1:59:51. "Never plan BTC buys", 10 Dec L0109 ~0:06:28.
Stated vs observed: broken once in 10 BTC trades. On 2 Dec T1 was a BTC **long**, and he says so in the same breath: "मैंने लॉन्ग ट्रेड लिया है क्योंकि डाटा कहता है" (I've taken a long trade because the data says so), 2 Dec L0376–0377. It hit its SL (2 Dec L755). The pre-stream T0 was likely long as well.

**R2.4 [CONFIRMED (stated)]** For crypto → BTC only. ETH "is the same as BTC".
Evidence: "क्रिप्टो मैं बीटीसी इसलिए करता हूं क्योंकि… लॉजिकल मूव" (in crypto I do BTC because… its moves are logical), 4 Dec L0741–0745 ~0:44:40. "Trade only BTC in crypto", 2 Dec L2425–2427. "ETH same", 29 Nov L3202 and 6 Dec L731. Softer: "ETH also fine, moves more than BTC", 18 Dec L0934–0939.

**R2.5 [CONFIRMED]** NQ is used as a correlation / confirmation instrument for BTC (and the US-open read).
Evidence: "एनक्यू… हेल्प करेगा अपन को बीटीसी ट्रेड करने के लिए… डबल कन्फर्मेशन" (NQ will help us trade BTC… double confirmation), 10 Dec L0571 ~0:38:26. "BTC and NQ are matching instruments", 6 Dec L782–784. Nasdaq opens, drops, BTC follows, 27 Nov L2289 and L2338. Nasdaq low-break used as the BTC trigger, 25 Nov T3 (L2339–2341).

**R2.6 [UNCERTAIN, 3 sessions; rule set still forming]** NQ as a live-traded instrument → since 16 Dec. Follows levels and round numbers, has long wicks, is a reversal asset. Don't buy NQ breakouts. Don't short US tech "this high".
Evidence: NQ traded 16, 17, 18 Dec only. "NQ… one of the best assets if caught at the right time", 16 Dec L0029. "NQ follows levels… reversal asset… will kick you out many times", 17 Dec L2475. "एनक्यू में मेरे को ब्रेकआउटस बाय नहीं करने" (in NQ I mustn't buy breakouts), 18 Dec L0065 ~0:03:37. "Don't short US tech this high", 14 Dec L1529. 11 Dec pt2 L0063–0073: a 5–10-day forward test of NQ before the open.
Stated vs observed: "NQ is not easy to trade live… I'll trade it alone", 16 Dec L1640. "ये आखिरी दिन है नैस्डैक का… गोल्ड, बीटीसी बेटर है" (this is the last day of Nasdaq… gold, BTC are better), conditional on no result, 16 Dec L1683–1686 ~1:44:04. Yet NQ was the *main* traded instrument on 17 and 18 Dec. 16 Dec NQ trades were all buys, while 14 Dec's "don't short US tech high" fits that.
What would confirm it: more post-18-Dec NQ sessions.

**R2.7 [CONFIRMED]** Crude oil → no intraday trading. It wicks and hunts small SLs. Swing only, on bigger timeframes.
Evidence: "क्रूड ऑयल मेरे बस का नहीं… विक मारता है… स्टॉप लॉस बहुत बड़े" (crude oil isn't for me… it wicks… SLs too big), 11 Dec pt1 L0113–0120 ~0:06:21. "Avoids US oil, SLs not small", 30 Nov L0922 ~0:51:24. "Swing long only, no intraday", 13 Dec L1653 ~1:23:19. "0/10 for intraday, good for swing", 18 Dec L0931. "No crude; 15m system strategy stopped due to spreads", 10 Dec L1613 ~1:52:40. Never traded live in the corpus. Crude recaps (29 Nov, 6 Dec) are team "system" trades.

**R2.8 [CONFIRMED]** No FX pairs, no silver → too little volatility and no centralized exchange data. He wants an exchange data source per instrument.
Evidence: "करेंसी पेयर ट्रेड नहीं करते… मूवमेंट कितना कम" (we don't trade currency pairs… how little they move), 27 Nov L1938 ~1:33:31. "करेंसी पेयर में मोमेंटम नहीं… कोई एक्सचेंज ही नहीं है… गोल्ड… कॉमिक्स… बिना डेटा देखे मैं ट्रेड नहीं करता" (currency pairs have no momentum… there's no exchange at all… gold has COMEX… I don't trade without seeing data), 11 Dec pt2 L0822–0839 ~0:55:35. 17 Dec L2479 (no oil, silver, pairs). No FX trade in the corpus.

**R2.9 [CONFIRMED (stated)]** One instrument at a time → don't manage two at once. BTC only as a second trade if gold is already in profit.
Evidence: "इफ वी आर फोकसिंग ऑन बीटीसी वी विल ओनली फोकस ऑन बीटीसी" (if we're focusing on BTC, we'll focus only on BTC), 4 Dec L0501–0517 ~0:29:53. "अगर प्रॉफिट बनता है तो दूसरा ट्रेड बीटीसी में… लॉस होता है तो दिन बंद" (if gold makes a profit, the second trade is in BTC… if it's a loss, close the day), 4 Dec L0529–0532 ~0:31:46. "Won't take Nasdaq while managing gold", 25 Nov L1572. "Tracking two made me miss BTC; stay on gold", 8 Dec L1402 ~1:29:45.
Stated vs observed: on 17 Dec NQ trade 3 (L0767–L2011) and gold trade 4 (L0962–L1448) were open at the same time. On 25 Nov, BTC T2/T3 were taken after gold T1 was booked (consistent), then gold T4 followed.

**R2.10 [UNCERTAIN, 1 statement]** Session-level split: BTC for sells, gold for buys.
Evidence: "सेल ट्रेड बिटकॉइन में… बाय ट्रेड गोल्ड" (sell trades in Bitcoin… buy trades in gold), 2 Dec L0766–0767 ~0:43:32, given as "today's conclusion". 11 Dec pt2 L0750–0756: "avoid BTC longs… gold is left for a buy".
Stated vs observed: gold trades were mostly *short* (≈20 of ≈30), so this is not a general rule.

---

---

## 3. Analysis chart vs execution chart

**One-line answer:** Gold levels, round numbers and liquidity are read on the **COMEX GC futures chart** with paid real-time data. Orders are placed on **CFD broker accounts (Exness, Zuperior)**, whose gold price differs from COMEX. **He never states how he converts a COMEX level into a broker order price.** BTC is read on Binance/Bybit BTCUSDT. NQ is read on CME NQ and executed as the "US Tech/US TEC" CFD.

### Rules

**R3.1 [CONFIRMED]** For gold analysis (levels, round numbers, gaps, heat-map liquidity) → use only the COMEX chart (GC), never a CFD/broker feed such as OANDA, Exness or Zuperior.
Evidence: "कॉमिक्स का चार्ट ज्यादा जरूरी है… मैं कॉमिक्स पे ही रहूंगा" (the COMEX chart matters more… I'll stay on COMEX), 29 Nov L0310–0316 ~0:17:57. "कॉमिक्स का चार्ट ही सब कुछ है… हमेशा कॉमिक्स ही देखना है" (the COMEX chart is everything… always look at COMEX only), 8 Dec L1137–1142 ~1:13:32. "Prefer COMEX over OANDA: OANDA is a CFD broker, COMEX is an exchange", 8 Dec L1130–1133. "COMEX is centralized; won't work as well on OANDA", 9 Dec L1362. Gold called "GC" in 9+ streams (26 Nov L1203, 30 Nov L0802, 9 Dec L0776, 10 Dec L0304, 14 Dec L1364, 16 Dec L0129). COMEX named in 14/20 files (vocab count).
Stated vs observed: 17 Dec L1021 ("ट्रेडिंग व्यू पे। गोल्ड का चार्ट", on TradingView, the gold chart) and 27 Nov L0261 show gold explained on a TradingView chart. The feed is not named, so it may still be GC.

**R3.2 [CONFIRMED (stated)]** Round numbers and sweeps → only valid as seen on COMEX. Broker feeds do not show the true round-number sweep. Pay for real-time COMEX data; the free feed is delayed.
Evidence: "सारे ब्रोकर भी देख लो एक्सनेस सुपीरियर में… नहीं दिखेगा राउंड नंबर वहां पे" (look at all the brokers, Exness, Zuperior… you won't see the round number there) and "कॉमिक्स का डाटा देखो तुमको डिले आता है… पैसे देने पड़ेंगे" (COMEX data reaches you delayed… you'll have to pay), 2 Dec L2499–2518 ~2:21:16. "Spend on yourself so you can see the COMEX chart… otherwise you'll never know the round numbers", 8 Dec L1142 ~1:13:55. "Chart source should at least be COMEX", 1 Dec L0048–0057. "Round number on the COMEX chart won't break easily", 10 Dec L1825. Viewer delay because they haven't paid for COMEX, 25 Nov L0882.

**R3.3 [CONFIRMED]** Execution → CFD broker accounts (Exness and Zuperior), often with the same trade on both. COMEX is "for analysis; execute wherever you like".
Evidence: "एग्जीक्यूट तुमको जहां करना है वहां करो… एग्जीक्यूशन इज़ अ डिफरेंट थिंग" (execute wherever you want… execution is a different thing), 13 Dec L1236–1242 ~1:02:34. The caption reads "MCX इज़ गुड फॉर एनालिसिस" (MCX is good for analysis); from context the subject is COMEX. Same trade on two accounts: 1 Dec L0679–0680 ("booked in Zuperior, trailing in Exness"), 30 Nov L1265, 13 Dec L2865–2875, 29 Nov L2189–2190. Exness account shown, 16 Dec L0928 and 9 Dec L1309.

**R3.4 [CONFIRMED (stated)]** The gold numbers he quotes are COMEX prices, so they differ from viewers' spot/CFD screens.
Evidence: "मैं गलत प्राइस पे ट्रेड करता हूं एक्चुअली में तो मैं कॉमिक्स के प्राइस में ट्रेड करता हूं" (I trade at the 'wrong' price; actually I trade at the COMEX price), 18 Dec L0791–0797 ~0:49:22. "Why is gold's price different on the map chart? Because it's the COMEX chart", 8 Dec L1757 ~1:52:00. A viewer says the gold rate differs "because it's the COMEX chart" and he says "OK", 14 Dec L1512–1516. "3800 is not the round number… it's not the COMEX chart", 9 Dec L1798 ~2:09:54 (UNCLEAR which chart that trade used).
Inference: the corpus's gold prices (34xx late Nov → 37xx–38xx Dec) are COMEX-scale. Do not convert them to spot.

**R3.5 [UNCERTAIN, never stated]** The COMEX-to-broker mapping (offset/basis, how SL and TP are placed in broker prices) → **unknown, not settled by transcripts**.
Evidence: no stream states an offset or a conversion method (checked per stream in topic03: 25 Nov, 26 Nov, 4 Dec, 6 Dec, 8 Dec notes). Indirect hints: he quotes SL/TP in dollars of movement ("$2 SL, $10 target", 26 Nov L1097; "$1 = 10 pips", 27 Nov L1113), and he enters on chart price action ("दबा देना", press [the button] = hit market). The "number on Zuperior is 47682" vs his chart (BTC), 13 Dec L2452. "I can mark the buy level on TradingView; numbers come perfect there" (NQ), 18 Dec L0187–0189.
Inference: he likely triggers on the COMEX/futures chart and sizes the SL/TP as a *distance* in $ on the broker. This is unverified. For coding (Astra), take this as an open question.

**R3.6 [CONFIRMED (stated)]** Heat-map and order-flow sizes are COMEX/CME exchange contracts, not broker lots.
Evidence: "105 लॉट… 114 लॉट अपने ब्रोकर वाले नहीं है… ये कॉमिक्स वाले हैं" (105 lots… 114 lots aren't our broker's lots… these are COMEX ones), 8 Dec L0176 ~0:11:08. "100 contracts of liquidity", 30 Nov L1084. "251 contracts", 29 Nov L2208. Heat map is paid CME data via Bookmap + Rithmic, 9 Dec L0466 and L0505–0525. GC liquidity heat map, 25 Nov L1338. Notional estimate "₹20 crore", 8 Dec L0182, is SUSPECT.

**R3.7 [CONFIRMED]** BTC → analyse on exchange spot BTCUSDT (Binance/Bybit) plus a heat map; execute the BTCUSD CFD on the broker.
Evidence: "बीटीसी यूएसडी बाइनेंस पे स्पॉट क्रिप्टो" (BTCUSD on Binance, spot crypto), 26 Nov L0178. "BTCUSDT… Bybit, below that Binance", 6 Dec L578–580. "BTCUSDT chart", 13 Dec L0095. Crypto heat map via CoinGlass ("probably delayed 10–15 min"), 9 Dec L0693. Executed on Zuperior/Exness, 27 Nov L0446 and 13 Dec L2865. TradingView round number used for a terminal SL, 29 Nov L1265–1269 (raw "6,000 का राउंड नंबर" = 60,000, a caption error).

**R3.8 [CONFIRMED (stated 17 Dec), with a conflicting earlier statement]** NQ → watch the CME Group NQ futures numbers, not the NDQ index; execute the "US Tech / US TEC" CFD.
Evidence: "मेक श्योर CME ग्रुप वाला देख रहे हो, एनक्यू देख रहे हो… एनडीक्यू नहीं" (make sure you're watching the CME Group one, NQ… not NDQ), 17 Dec L0464–0466 ~0:26:30. "These numbers are CME Group's, not a CFD broker's", 17 Dec L0882. "Search 'US Tech'… same as Exness", 16 Dec L0366. "Our US Tech trade", 17 Dec L0997.
Stated vs observed: 6 Dec L0748–0757 ~0:30:45: "नैस्डैक में मैं जब एनालिसिस करता हूं तो मैं ना इंडेक्स प्रेफर करता हूं… एन क्यू… नॉइज बहुत ज्यादा" (when I analyse Nasdaq I prefer the index… NQ… has far too much noise). That is analysis on the NDQ index, with NQ "fine for intraday". It is the opposite of 17 Dec. Also 18 Dec: NQ levels are marked on TradingView.

**R3.9 [UNCERTAIN, 2 statements]** TradingView → secondary only: drawing and explaining. Its delta/order-flow data is called wrong; the main order-flow and heat-map tools are separate (item 20).
Evidence: "TradingView premium… I take it, but you can work on the Zuperior/Exness terminal", 30 Nov L0061. "यही तो तकलीफ है ट्रेडिंग व्यू का। गलत डेटा दिखाता है… पेड होके भी" (that's the trouble with TradingView, it shows wrong data… even when paid), 11 Dec pt2 L0740–0744. TradingView continuous contract vs GCG7 roll, 25 Nov L1138–1141. Logic explained on TradingView, 10 Dec L1564.

---

---

## 4. Timeframes

**One-line answer:** **Daily** for context and bias. **5-min = "my timeframe"** for levels, structure and candle-close confirmation. **1-min for the entry**, purely to get the smallest SL. 15m and 1H appear for structure, sweeps and as a "beginner/relaxed" view. He claims he uses only 5m + 1m, but daily, 1H and 15m reads show up in at least 8 streams.

### Rules

**R4.1 [CONFIRMED]** Main working timeframe = 5-min → mark levels, read structure and patterns, judge the intraday trend on 5m.
Evidence: "मैं 5 मिनट में ही लौट आता हूं वापस मेरे टाइम फ्रेम पे" (I always come back to 5-min, my timeframe), 30 Nov L0836 ~0:47:06. "मेरे को 5 मिनट से मतलब है भाई ज्यादातर" (mostly I care about the 5-min, brother), 1 Dec L0291–0300 ~0:14:51. "अपने टाइम फ्रेम पे 5 मिनट पे" (on our timeframe, the 5-min), 14 Dec L0035–0039. "मैं पांच मिनट पे लेवल निकालता हूं" (I take out levels on the 5-min), 13 Dec L1171–1178 ~0:59:21. 5m levels then 1m execution, 6 Dec L972–974.

**R4.2 [CONFIRMED]** Entry timeframe = 1-min → drop to 1m only to get the smallest SL (and better RR). Analysis is done elsewhere.
Evidence: "1 मिनट इज़ फॉर स्टॉप लॉस मैनेजमेंट, हाउ आई कैन गेट द स्मालेस्ट स्टॉप लॉस… वन में आने का रीज़न एनालिसिस नहीं है" (1-min is for stop-loss management, how I can get the smallest SL… the reason to go to 1-min isn't analysis), 4 Dec L0813–0818 ~0:49:08. "रिस्क रिवॉर्ड कमाना है तो वन मिनट पे शिफ्ट होना पड़ेगा" (to earn risk-reward you have to shift to 1-min), 6 Dec L880–891 ~0:36:26. "1 मिनट पे प्लान करते हैं छोटा एसएल आएगा" (we plan on 1-min, a small SL will come), 29 Nov L0643. "Shift to 1-minute for a pinpoint entry", 8 Dec L1797. Observed 1m entries in at least 12 streams (e.g. 1 Dec L1198, 13 Dec L0612–0621, 16 Dec L0613, 17 Dec L1025, 18 Dec L0375).

**R4.3 [CONFIRMED (stated)]** Candle-close rule by timeframe → on 5m (and 15m), wait for the candle close before acting. On 1m, enter on the open candle at a pre-marked level, without waiting for the close.
Evidence: "5 मिनट टाइम फ्रेम पे कैंडल क्लोजिंग मैटर करती है। 1 मिनट में तुम लेवल मार्क करके ओपन पर घुस सकते हो" (on the 5-min the candle close matters; on 1-min you can mark the level and go in on the open), 27 Nov L1672 ~1:20:35. "1 मिनट में स्ट्रेट आपको ओपन कैंडल पे घुसना पड़ता है" (on 1-min you have to go straight in on the open candle), 27 Nov L1033 ~0:49:39. "कैंडल क्लोजिंग का वेट आप पांच मिनट पे… या 15 पे… वन मिनट पे नहीं" (you wait for the candle close on the 5-min… or the 15… not the 1-min), 6 Dec L880–891. "Must wait for the M5 close", 25 Nov L2197. "A 15m sweep isn't valid until the 15m candle closes", 29 Nov L1889–1896.
Stated vs observed: on BTC, 13 Dec L0933–0935 says "1 मिनट पे ट्रस्ट नहीं कर सकता… बिटकॉइन है… पांच पे ही वेट करूंगा" (can't trust the 1-min… it's Bitcoin… I'll wait on the 5 itself), and L0956–0963 requires *both* the 1m and the 5m candle to close bearish. On 26 Nov L1313 he wanted a 1m *close* below support. 25 Nov T2 (BTC): entered before the candle closed, called it a mistake, SL hit (sec3 25 Nov T2, L2059–2079).
Inference: for BTC the 5m close looks required; the 1m-open entry is mainly for gold and NQ. Confirmation detail belongs to item 7.

**R4.4 [CONFIRMED]** Daily timeframe → context, bias and key levels (previous-day high/low sweeps, round numbers), checked before intraday work.
Evidence: "सबसे जरूरी है डेली टाइम फ्रेम देखना… प्रॉपर दिन की कहानी" (most important is looking at the daily… it tells the day's proper story), 29 Nov L0284–0288 ~0:16:22. "एक बार डेली टाइम फ्रेम देख के… बायस" (one look at the daily, then the bias), 16 Dec L0202 ~0:12:21. Daily low sweep of Tuesday, so bullish, 2 Dec L92–106. "Important level on daily", 25 Nov L0153. "Daily bias sell", 27 Nov L0309. Daily for Nasdaq, 18 Dec L0289. Daily check on 3800, 10 Dec L0846.
Stated vs observed: 9 Dec L0616–0619 ~0:46:27: "आई लाइक 5 मिनट्स एंड 1 मिनट ओनली… अब सिर्फ यही यूज़ करता हूं" (I like 5 minutes and 1 minute only… now I use only these). Yet daily appears in at least 10 streams, and 15m/1H in at least 8.

**R4.5 [CONFIRMED (stated)]** If the daily bias and the lower-timeframe (15m) structure disagree → wait. Intraday, trade the present setup over the long-term view.
Evidence: "डेली टाइम फ्रेम पे बुलिश दिख रहा था… 15 मिनट… बेरिश… वी आर कंफ्यूज्ड… वी हैव टू वेट" (on the daily it looked bullish… on 15-min bearish… we're confused… we have to wait), 14 Dec L0054–0066 ~0:03:44. "Daily says bullish, present scenario bearish", 14 Dec L1026–1030. "Long-term view bullish, but intraday we trade whatever setup forms", 8 Dec L0188 ~0:11:51.

**R4.6 [UNCERTAIN, 4 streams, used inconsistently]** 15m and 1H → structure and liquidity reference: 15m body-close levels, 1H previous-candle high/low sweeps, the hourly close.
Evidence: "15 मिनट टाइम फ्रेम पे बॉडी के… क्लोजिंग बेसिस पे इट्स एन इंपॉर्टेंट लेवल" (on the 15-min, by body… on a closing basis, it's an important level), 16 Dec L0083 ~0:04:36. "प्रीवियस वन आवर का लो स्वीप हुआ है" (the previous one-hour low has been swept), 11 Dec pt2 L0770–0776 ~0:52:09; waits for the hourly close, L1119–1124. "15m structure, 1m entry" (gold recap), 29 Nov L1420–1459. "1H candle shows a long view", 14 Dec L0927. Hourly candle close read, 10 Dec L1644.
Stated vs observed: "15 मिनट बाद स्लो सिग्नल देगा" (15-min will give slow signals), and 15m is for slow swing traders, 9 Dec L0875 ~1:04:44. "Ignores the 15m candle", 11 Dec pt2 L0779–0782.
What would confirm it: a consistent statement of which HTF levels he marks each day.

**R4.7 [CONFIRMED (stated)]** Timeframe by experience level → beginners use 15m for levels (or 5m with a candle close), with fewer trades and fewer losses. Experienced traders use 5m levels with a 1m entry for a smaller SL (≈2× RR).
Evidence: "अगर एक्सपीरियंस तुमको नॉर्मल है तो फाइव मिनट… एक्सपीरियंस जब हो जाएगा… वन मिनट… एसएल और छोटा" (if your experience is normal, five-minute… once you have experience… one-minute… the SL gets smaller), 11 Dec pt2 L0657–0674 ~0:44:09. "अगर तुम बिगिनर हो तो 15 रखो, कम लॉस होगा बट कम ट्रेड मिलेगा" (if you're a beginner keep the 15, fewer losses but fewer trades), 13 Dec L1144–1178 ~0:57:53. "1-min can make new traders overtrade", 6 Dec L892–893.

**R4.8 [CONFIRMED]** Instrument-specific timeframes → crude on 15m/1H only (never 1m/5m). Indian intraday on 5m/1m (never 15m). BTC context uses weekly/daily, with sells taken on 5m/15m high sweeps.
Evidence: "क्रूड ऑइल… सिर्फ और सिर्फ बड़े टाइम फ्रेम में… 15 मिनट" (crude oil… only and only on bigger timeframes… 15-min), 29 Nov L1354–1358. Crude 15m breakout with a close, 6 Dec L1118–1121. "Oil only swing or 15-min", 30 Nov L0934. "Never go for 15 minute timeframe in Nifty", 29 Nov L1546–1555. "बिटकॉइन में सिर्फ हाई स्वीप पे सेल है। 5 मिनट के, 15 मिनट के" (in Bitcoin it's sell only on a high sweep, of the 5-min, the 15-min), 6 Dec L726–727. BTC weekly, 6 Dec L582 and L657.
Note: crude and Nifty were not traded live (recaps only). See R2.7.

**R4.9 [UNCERTAIN, 1 recap]** There is a separate "2-minute" strategy (gold, team/system).
Evidence: "2 मिनट टाइम फ्रेम पे गए… यह एक स्ट्रेटजी है। 2 मिनट पे बनाई है" (we went to the 2-min timeframe… this is a strategy, built on 2-min), 29 Nov L1960–1963 ~1:52:10, in a recap. It is never seen live.

---

---

## 5. Indicators and exact settings

**Answer:** no classic oscillator is part of his live gold method. His "data" is order flow: liquidity heat map (Bookmap on a Rithmic/CME feed), volume, delta/footprint numbers. FRVP/volume profile, VWAP, a Fibonacci golden zone and moving averages appear occasionally. **No numeric setting is stated for any tool** (no VWAP anchor or band multipliers, no profile row size, no Fib levels except a passing 78%, no delta threshold beyond rough "good numbers"). Settings for a coded replica are unknown: not settled by transcripts.

### Tool table

| Indicator / tool | Streams where used or mentioned | How he uses it | Settings stated | Status |
|---|---|---|---|---|
| Liquidity heat map (Bookmap; ATAS and Deepchart named as equivalents; CoinGlass for crypto) | Used: 25 Nov, 27 Nov (BTC), 29 Nov (BTC), 30 Nov, 2 Dec, 4 Dec, 6 Dec (BTC), 8 Dec, 9 Dec, 10 Dec, 11 Dec pt2, 13 Dec (BTC; gold old data), 14 Dec, 16 Dec (liquidity display, tool unnamed), 17 Dec, 18 Dec. Recommended only: 26 Nov. | Resting passive limit orders = "liquidity"; one-sided liquidity pulls price, equal on both sides = ignore; read before entry, not after; biggest cluster = TP; zoom out only a little first. | Feed: Bookmap + Rithmic (9 Dec L0505 ~0:37:50); lots shown are COMEX lots, not broker lots (8 Dec L0176). Colour: "red" = strongest (29 Nov L2203). Zoom/intensity settings: not stated. | Core. CONFIRMED |
| Volume (unnamed panel; TradingView volume criticised) | 25 Nov, 26 Nov, 29 Nov, 30 Nov, 1 Dec, 2 Dec, 4 Dec, 8 Dec, 9 Dec, 10 Dec, 11 Dec pt1, 11 Dec pt2, 13 Dec, 17 Dec, 18 Dec | Confirmation: entries need volume; buys always need volume; high volume at the top that fails = absorption/trap; deletes volume tools he finds useless (8 Dec L0394). | Not stated. TradingView candle colour vs seller volume called misleading (4 Dec L1438–1452 ~1:29:10). | Core. CONFIRMED |
| Delta / footprint / order-flow numbers (MotiveWave named; iceberg and hidden-lot readout) | 25 Nov, 29 Nov, 4 Dec, 8 Dec, 10 Dec, 11 Dec pt1, 11 Dec pt2, 13 Dec, 14 Dec, 18 Dec | Per-candle delta; "good numbers" needed before entry; red candle with green delta = buyers pushing; effort vs result. | No threshold rule. Rough figures: wants ~100 to 300+ contracts on the candle, skipped a top at 110 / −13 / 61 (10 Dec L0760–0771 ~0:52:11; SUSPECT/approximate caption numbers). | Core. CONFIRMED |
| CVD / delta oscillator | 16 Dec only | "Like RSI oversold, CVD shows delta oversold/overbought; it gave a buy signal here" (16 Dec L0799–0803 ~0:49:00). | Not stated | UNCERTAIN (1 stream) |
| Open interest; options/"option flow" data | 4 Dec (OI), 30 Nov, 2 Dec, 16 Dec (options) | Extra confirmation; no detail. | Not stated | UNCERTAIN |
| FRVP / volume profile (VAH, VAL, POC, LVN/HVN) | 30 Nov, 6 Dec, 9 Dec, 11 Dec pt2 (says stopped), 13 Dec, 14 Dec | Reversal at VAH/VAL ("beginner strategy"); low-volume nodes are crossed fast, high-volume nodes stop price. | Range drawn by hand "यहां से ... यहां तक" (6 Dec L0415); row size, value-area % not stated. | Situational. CONFIRMED as stated teaching; own use UNCERTAIN |
| VWAP with bands | 26 Nov (gold, BTC), 30 Nov (opened, not used), 10 Dec (gold), 18 Dec (Nasdaq only). 29 Nov: mention for stocks only. | VWAP trap (poke above, close back below) as sell trigger; VWAP + OB retest; sell below VWAP; Nasdaq TP and reversal level. Deleted on BTC when far from price. | Bands enabled; main line blue (26 Nov L1003–1006 ~0:46:26). Anchor/session, band multipliers: not stated. Complains it "opens with odd settings, make it default" (30 Nov L0873 ~0:48:50). | Occasional. CONFIRMED (stated) but used on 2 of 15 gold days |
| EMA / MA (20, 50, 200) | 29 Nov, 2 Dec, 6 Dec, 9 Dec, 13 Dec (Nifty recap), 14 Dec | Rejected for gold/BTC/forex; 20/50 EMA and 200/50 MA for Nifty/stocks; 200 MA "works on centralised exchanges, sometimes". | Lengths only: 20, 50, 200 (29 Nov L1603–1614 ~1:32:02; 9 Dec L1350; 14 Dec L0344–0356). Type for 200 (EMA vs SMA) inconsistent. | Not in gold method. CONFIRMED (rejected) |
| Fibonacci "golden zone" | 29 Nov (Nifty recap), 2 Dec (term only), 6 Dec (BTC/NQ target), 8 Dec (78% said laughing), 11 Dec pt2 (dismissed), 13 Dec (Nifty recap, body-to-body) | "Only the golden zone, nothing else" for Fib; healthy uptrend retraces to golden zone; target range. Never on a live gold trade. | Golden-zone levels not stated. "Exact 78%" mentioned once (8 Dec L2148 ~2:16:42). Body-to-body or wick both "work" (13 Dec L0459–0463). | Not in gold method. UNCERTAIN |
| Sessions (LuxAlgo) | 8 Dec | Shows NY open time ("6:30 इंडिया के हिसाब से" as read on screen). | Name only (8 Dec L0513–0520 ~0:33:34) | UNCERTAIN (1 stream) |
| ATR | 2 Dec, 13 Dec | 2 Dec: know ATR, daily range above normal (~3%, >$100) = trend day "done". 13 Dec: "I don't care about ATR". | Not stated | UNCERTAIN (contradictory) |
| RSI / Stochastic RSI | RSI only as analogy (16 Dec L0800) and a viewer's "RSI Prime" tip (9 Dec L1377). Stoch RSI: 0. | Not used. | — | Absent |
| Daily pivots | 0 hits | Not used. | — | Absent |
| Renko | 10 Dec | "Waste of time for scalpers" (10 Dec L0829 ~0:57:21). | — | Rejected |
| Pullback calculator tool | 29 Nov (Nifty recap) | Fib-like pullback zone as short confirmation (29 Nov L1575–1579 ~1:30:15). | Not stated | Nifty only; UNCERTAIN |

**R5.1 [CONFIRMED]** Before entering, check "data" (volume, delta, order-flow numbers, heat map) → price action alone is not enough; no data = no signal.
- Evidence: "बिना डेटा के सिर्फ प्राइस एक्शन के दम पे ट्रेड लेना सही नहीं रहता" (25 Nov L0905 ~0:43:03); "आई लुक फॉर वॉल्यूम्स, आई लुक फॉर हीट मैप। आई लुक फॉर डेल्टा" (10 Dec L0742 ~0:50:52); "full of volumes, delta, order-flow data ... needed for confirmation" (11 Dec pt1 L0190–0193 ~0:10:34); "सिग्नल नहीं मिला मतलब ... नो पावर, नो वॉल्यूम, नो डेल्टा" (18 Dec L0624–0629 ~0:38:30); buys need volume with price action "नहीं तो वो मूव फेक आउट" (9 Dec L0968 ~1:11:29).
- Stated vs observed: consistent skips: sweep but "कोई नंबर्स नहीं दिखे" → no trade (4 Dec L0164 ~0:09:00); skipped a top because delta was 110 / −13 / 61 (10 Dec L0771 ~0:53:04). Broken: 13 Dec BTC trade #1 fired by an accidental press (sec4, L0975–0978); 17 Dec gold trade 6 taken "for likes" (L2183–2186).
- Inference: the data step is a filter, but it is not reproducible from captions: numbers are narrated loosely and often off-screen.

**R5.2 [CONFIRMED]** Heat map: liquidity on one side only → expect price to be drawn to it; liquidity equal on both sides → ignore the heat map, use price action / levels.
- Evidence: one-sided strong liquidity "अट्रैक्ट करेगा" (30 Nov L1056–1060 ~0:58:49); "दोनों तरफ बराबर है ... हीट मैप कोई काम का नहीं" (29 Nov L3027–3032 ~2:52:09); "मार्केट जिस तरफ ज्यादा ऑर्डर्स होते हैं उस तरफ अट्रैक्ट होता है" (13 Dec L0195–0202 ~0:09:36); equal both sides "देयर इज नो कन्फर्मेशन" (16 Dec L0318 ~0:19:42).
- Stated vs observed: he gives the heat map ~60% reliability himself ("इसका भी विन रेट 60% ही है", 11 Dec pt2 L0490–0498 ~0:32:57; his claim). "Heat map confused me today" (14 Dec L0390–0399 ~0:29:07).

**R5.3 [CONFIRMED]** Read the heat map before the trade → after entry, manage the trade only (no new heat-map/level analysis).
- Evidence: "हीट मैप देखने का एक टाइम होता है ... ट्रेड लेने के पहले। अब ट्रेड ले लिया है, तो ना हीट मैप, ना कोई लेवल" (30 Nov L0689–0692 ~0:38:55). Stated once, explicitly.
- Stated vs observed: he does use liquidity during trades: SL placed where Bookmap liquidity sits (29 Nov L1243–1248 ~1:10:41); loosens a Nasdaq trail because "सपोर्ट लिक्विडिटी आ गई" (18 Dec L0168–0170 ~0:09:45).

**R5.4 [CONFIRMED]** Heat-map clusters double as targets → TP at the largest nearby liquidity.
- Evidence: target 3430 "पे लिक्विडिटी है" (25 Nov L1064 ~0:51:04); BTC TP placed at liquidity, "सही जगह टीपी लगाया" (27 Nov L2446 ~1:57:37); "3820 पे सबसे हाई लिक्विडिटी वही टारगेट" (8 Dec L1743 ~1:51:11); TP "where heat map shows big numbers" (10 Dec L1428 ~1:39:36).

**R5.5 [CONFIRMED]** Order-flow numbers must be "big" → small delta/volume on the signal candle = skip.
- Evidence: 10 Dec L0760 ~0:52:11 (wants ~100 to 300 contracts; SUSPECT approximate figures); 10 Dec L0771 ~0:53:04 (skipped at 110 / −13 / 61); "नंबर्स आर वेरी स्मॉल। थोड़े बड़े नंबर चाहिए" (18 Dec L0745–0753 ~0:46:22).
- Inference: no fixed threshold; he also says gold has no fixed volume rule (13 Dec L2053–2061 ~1:43:32). Any coded threshold would be invented: mark unknown.

**R5.6 [CONFIRMED]** EMAs/MAs are not used on gold/BTC/forex → at most for Indian stocks/indices; if anything, only the 200.
- Evidence: EMA "यहां नहीं लगता ... कोई खास काम नहीं करता" (29 Nov L1288–1290 ~1:13:06); EMA crossovers "दे डू नथिंग" (2 Dec L0868–0872 ~0:49:18); "ईएमए इज़ गुड 50 ईएमए गुड बट ओनली फॉर स्टॉक मार्केट" (9 Dec L1350 ~1:38:56); "गोल्ड वोल्ड में ईएमए मत देखो ... सिर्फ 200 ईएमए" (14 Dec L0344–0356 ~0:25:21).
- Stated vs observed: no EMA in any gold trade (consistent). He shows a 200 MA reacting on COMEX "sometimes works" (9 Dec L1366–1370 ~1:40:02) and looks for a weekly 200 EMA that is "not in my favourites" (6 Dec L0584–0595 ~0:24:01). Nifty recap short taken on a close below an EMA (13 Dec L0521–0523).

**R5.7 [CONFIRMED]** Volume profile logic: thin-volume area → price moves through fast; high-volume node → price stalls / reverses.
- Evidence: "जहां भी तुमको छोटे वॉल्यूम्स दिखते हैं वो एरिया सट से कट जाता है ... जहां बड़ा वॉल्यूम होता है वहां रुकता है" (6 Dec L0447–0451 ~0:17:53); LVN breakouts fast (9 Dec L1406 ~1:43:06; 11 Dec pt2 L0260–0263 ~0:17:09); after breakout "हाईएस्ट वॉल्यूम यहां पे है, यहां रुकेगा" (13 Dec L0245–0253 ~0:12:09); VAH/VAL are reversal spots (30 Nov L0450 ~0:25:22; 10 Dec L0841 ~0:58:14).
- Stated vs observed: "एफआरवीपी तो भाई बंद कर दिया ... बिगिनर स्ट्रेटजी" (11 Dec pt2 L1041–1046 ~1:11:15) vs volume profile used again 13 Dec (L0203–0216) and 14 Dec (L0118–0125). "We don't do this analysis every time" (6 Dec L0536–0542).
- Inference: a teaching/context tool, not an entry rule in his own gold trades (no live gold trade gives FRVP as its reason).

**R5.8 [CONFIRMED, situational]** VWAP trap → price goes above VWAP, cannot hold, candle closes back below → sell; a real break would hold, retest and run. With an order block at the same place, the setup is stronger.
- Evidence: definition "अगर मार्केट उसके ऊपर जा के सस्टेन नहीं कर पा रहा है ... अंदर क्लोजिंग देता है" (26 Nov L0521–0533 ~0:23:47); trade 1 = "वी वैप का ब्रेकडाउन ... रीटेस्ट ... ऑर्डर ब्लॉक का" (26 Nov L0844 ~0:38:57); trap needs "good volume" (26 Nov L1562 ~1:12:06); "VWAP के ऊपर जाके मार खा रहा था" at an OB (10 Dec L1568–1570 ~1:49:27); sell "if market goes below VWAP" (10 Dec L1455–1457 ~1:41:22).
- Stated vs observed: applied to gold on 2 of 15 gold days. On 26 Nov he frames VWAP as a low-volume-day substitute for the heat map (L1611–1615). He deletes VWAP on BTC as useless, then price returns to it and he notes it (26 Nov L1007, L1525).
- Settings: bands on, blue main line (26 Nov L1003); anchor/session/multipliers unknown — not settled by transcripts.

**R5.9 [UNCERTAIN]** Fibonacci: only the golden zone, used as a pullback/target zone on other instruments; not part of the gold method.
- Evidence: "गोल्डन ज़ोन पे ही काम कर रहा हूं मैं फिबोनाची में" (29 Nov L1597–1600 ~1:31:39, Nifty recap); BTC/NQ sell target "गोल्डन ज़ोन" (6 Dec L0774–0781 ~0:31:49); golden ratio "काम करने के बाद ही पता चलता है ... बैक टेस्ट करके आओ" (11 Dec pt2 L1128–1138 ~1:17:44); "no need for the Fib tool here" (29 Nov L2670 ~2:31:57).
- Why UNCERTAIN: stated once as personal practice, only for Nifty; never applied to live gold. Would be confirmed by a live gold trade with a Fib drawn; refuted by more dismissals like 11 Dec pt2.

**R5.10 [CONFIRMED]** Keep the chart clean → delete any tool that is not working right now; do not stack many indicators.
- Evidence: "वीवैप कोई काम का नहीं है ... जब कोई चीज काम की नहीं होती तुरंत हटाई करो" (26 Nov L1007 ~0:46:36); deletes volume tool "कचरा पसंद नहीं" (8 Dec L0394 ~0:25:45); "कचरा हमेशा आप साफ रखो" while removing levels (11 Dec pt2 L0454–0466 ~0:30:22); "FRVP के साथ 25 और चीजें लगाओगे, कभी पैसा नहीं बनेगा" (11 Dec pt2 L1041–1054); switches VWAP off when the idea is invalid (10 Dec L0591 ~0:39:53).

**R5.11 [CONFIRMED]** Order-flow platform purpose → see level-2 data (heat map and numbers); Bookmap, ATAS, Deepchart, MotiveWave are interchangeable for this.
- Evidence: "डीप चार्ट यूज़ करो या अटास यूज़ करो या बुक मैप ... पर्पस इज़ टू सी ... लेवल टू डेटा" (13 Dec L1779–1788 ~1:29:40); "मोटिव वेव है ऑर्डर फ्लो देखने के लिए" (4 Dec L1519 ~1:34:22); Bookmap + Rithmic feed (9 Dec L0505 ~0:37:50); Bookmap best for heat map (26 Nov L0042 ~0:01:36).

**R5.12 [UNCERTAIN]** ATR / daily range exhaustion → once the day's range is well above normal, the trend's move for the day is "done".
- Evidence: "एटीआर ... नॉलेज होना चाहिए", range >$100 / 3% "above normal" (2 Dec L1869–1897 ~1:46:03). Contradicted: "आई डोंट केयर अबाउट द एटीआर ... वेरिएबल्स रिमूव करो" (13 Dec L2129–2139 ~1:47:21).
- Why UNCERTAIN: 1 stream for, 1 against; no ATR length stated.

**R5.13 [UNCERTAIN]** CVD/delta oscillator oversold → supporting buy signal.
- Evidence: 16 Dec L0799–0803 ~0:49:00 only. Would be confirmed by another stream using it.

**Item 5 unknowns (not settled by transcripts):** VWAP anchor and bands; heat-map display settings; footprint/delta aggregation; FRVP row size and value-area %; which volume indicator he uses; Sessions indicator inputs; Fib level set.

---

---

## 6. Market structure and trend

**Answer:** trend = higher highs/higher lows vs lower highs/lower lows, read from swing points; no trendlines. Structure and location come first. He is mainly a reversal trader at extremes (day high/low, range edges); he joins a trend only on pullbacks, and takes breakouts rarely and only in an "N" shape (break, pullback, break).

**R6.1 [CONFIRMED]** Define trend only by swing structure (HH/HL = up, LH/LL = down) → no trendlines.
- Evidence: "ट्रेंड लाइन भाई सिर्फ हायर हाई हायर लो होता है ट्रेंड लाइन कुछ नहीं होता" (8 Dec L1999–2001 ~2:07:30); "हायर हाई, हायर लो, लोअर हाई, लोअर लो" (13 Dec L0328–0339 ~0:16:28); BTC bearish "लोअर हाई बना के, लोअर लो बना के" (18 Dec L0305–0309 ~0:18:21); "ये अपना हायर लो है ... ब्रीच नहीं होना चाहिए" (29 Nov L0353–0363 ~0:20:35).
- Stated vs observed: says "trend line के पास" for an ideal gold sell (27 Nov L0044 ~0:01:40). Denies a trendline strategy to viewers on 9 Dec (L0339–0347).

**R6.2 [CONFIRMED]** Read market structure (MS) and market location (ML) first → they matter more than candle shape or indicators; decision order is bias → location → setup.
- Evidence: "मार्केट का ... सबसे इंपॉर्टेंट पार्ट ... मार्केट स्ट्रक्चर ... एमएल, मार्केट लोकेशन" (11 Dec pt2 L0094–0104 ~0:05:19); "सबसे इंपॉर्टेंट मार्केट में स्ट्रक्चर होता है" (9 Dec L1317 ~1:36:41); "स्ट्रक्चर और लेवल ज्यादा मैटर करता है" (29 Nov L1383 ~1:18:28); "सबसे पहले तो अपनी बायस क्लियर ... बेस्ट प्रोबेबिलिटी लोकेशन" (18 Dec L0541–0556 ~0:33:22).

**R6.3 [CONFIRMED]** Location: sell at the top (day high, range top), buy at the bottom → never buy the top or sell the bottom; the middle of a range is the worst zone (no trade or low quality). In gold, always locate price within the current day's range first.
- Evidence: "टॉप ... बॉटम ... सेंटर। सबसे बेकार ट्रेडिंग जोन" (26 Nov L0219 ~0:10:08); "या तो बाइंग ज़ोन पे आजा ... या तो सेलिंग ज़ोन पे ... बीच में कोई ट्रेड नहीं" (9 Dec L0308 ~0:22:41); "टॉप पे तो बाय नहीं करने वाले चाहे कुछ भी हो जाए" (30 Nov L0227 ~0:12:30); "नीचे सेल नहीं करना है बॉटम पे। ... बाय लो सेल हाई" (17 Dec L2154 ~2:01:00); "करंट डे पे मार्केट कहां पे है देखते हैं हमेशा" (16 Dec L0063 ~0:03:30); no entry inside a $13 range without confirmation (10 Dec L0558 ~0:37:30).
- Stated vs observed: 26 Nov trade 1 was mid-range and he calls it low quality afterwards (L0396, L1544); 30 Nov trade 2 was a sell near the day low ("selling at day low so small target", sec3); 2 Dec T3/T4 were counter-trend gold shorts on the same day he said "सेल ट्रेड पकड़ोगे उड़ा देगा" (sec4, L0404–0415).

**R6.4 [CONFIRMED]** Default style is reversal (he claims 70–80% of trades) → breakout trades are rare (he claims 1–2 of 10). In NQ: "never buy breakouts, only reversals".
- Evidence: "70 टू 80% टाइम रिवर्सल ट्रेडिंग प्रेफर करता हूं" (4 Dec L0853 ~0:51:31); "ब्रेकआउट ट्रेड्स करता नहीं हूं मैं। बहुत ही कम" (4 Dec L1472 ~1:31:11); "ब्रेकआउट्स वेरी रेयरली, 10 में से एक या दो बार" (30 Nov L0231 ~0:12:46); NQ "सबसे इंपॉर्टेंट रूल ... ब्रेकआउटस बाय नहीं करने" (18 Dec L0065 ~0:03:37); on holiday/event days "reversal only, no breakouts" (26 Nov L0536 ~0:24:34; 9 Dec L0232 ~0:17:04).
- Stated vs observed: breakdown entries observed: 4 Dec T3 (L1602–1603), 27 Nov gold 1 and 3 ("breakdown on 5-min close", sec3), 30 Nov both trades on a low break (sec4, L1115–1118, L1385–1386), 11 Dec pt2 trade 2 long on a breakout above the round number/retest level (sec3, L1339–1392). His low-break entries after a sweep may be his "trigger", not a range breakout: UNCLEAR.

**R6.5 [CONFIRMED]** A breakout is only tradable as an "N" shape (buy side) or inverted "N" (sell side): break → pullback/retest → continuation. A direct break of support/resistance is not traded.
- Evidence: "मार्केट आया एक पुलबैक लेके तोड़ने की कोशिश ... एन एन शेप पैटर्न" (9 Dec L0225 ~0:16:24); "ब्रेकआउट लेना है तो पुलबक के बाद लेता हूं और एन शेप बनने के बाद" (9 Dec L0357 ~0:26:19); "मार्केट डायरेक्टली ना तोड़े ... बाय के साइड में ऐसा एन बनता है, सेल के साइड में उल्टा एन" (13 Dec L1947–1956 ~1:38:09); "ब्रेकआउट पुलबक ब्रेकआउट ... ब्रेकआउट कंसोलिडेशन ब्रेकआउट" (2 Dec L0742–0745 ~0:42:16); trend change = "ब्रेकआउट करेगा, पुल बैक लेगा, ब्रेकआउट करेगा" (13 Dec L0186 ~0:09:07); N-shape close above flips him to buy (14 Dec L0365 ~0:27:03).

**R6.6 [CONFIRMED]** Buys need extra patience → never buy the first leg, a straight vertical run or the first pullback; buy a pullback that forms a double bottom, a higher low or a second sweep. Gold specifically is a "pullback asset": buy pullbacks, not breakouts.
- Evidence: "कभी भी पहले मैं बाय नहीं करता। मैं हमेशा पुलबैक पे बाय करता हूं ... नेवर गो बाय ऑन फर्स्ट शॉट" (2 Dec L0774–0791 ~0:43:57); "स्ट्रेट ब्रेकआउट पे नहीं खरीदते" (10 Dec L0374 ~0:24:17); "पहला विंग हमेशा छोड़ना अगर बाय करना है" (14 Dec L1497 ~1:48:56); "डोंट बाय इन द फर्स्ट पुल बैक वेट फॉर द सेकंड वन" (18 Dec L1141–1150 ~1:11:31); "मार्केट में डबल बॉटम बनना चाहिए कभी भी बाइंग करने के लिए" (16 Dec L0627 ~0:38:06); "गोल्ड इस अ पुलबैक एसेट ... रेयरली ब्रेकडाउन ब्रेकआउटस" (25 Nov L0553 ~0:26:33); "गोल्ड तुमको निकालेगा फिर ऊपर जाएगा" (29 Nov L0771–0776 ~0:44:35); buying the first sign "works less" than selling the first sign (1 Dec L0301–0305 ~0:15:27).
- Stated vs observed: 1 Dec longs were taken on the pullback after a breakout (consistent). 16 Dec gold buy came off a 1-min double bottom (consistent, sec3). 11 Dec pt2 trade 2 was a breakout long (partial break of the rule; he cites an FVG retest chance).

**R6.7 [CONFIRMED, with internal conflict]** Sells are a "one-chance" trade → sell the first sign; the market rarely gives a double top on the sell side.
- Evidence: "सेल ट्रेड में ... एक ही मौका होता है। डबल टॉप नहीं बनाता मार्केट। रेयरली डबल टॉप" (2 Dec L1483–1487 ~1:24:53); "सेल में पहले में सेल मार दो ... काम कर जाता है" (1 Dec L0301 ~0:15:27); "सेल ट्रेड करना फिर भी बहुत आसान होता है" (16 Dec L0698 ~0:42:32).
- Stated vs observed (conflicts in his own words): "don't short the top; short the pullback after the crash" (2 Dec L1503–1505 ~1:25:59), and double tops are read as an "invitation" to sellers before a squeeze (9 Dec L0766; 11 Dec pt2 L0332). Live: 17 Dec gold short on a double top at the day high (L1163).

**R6.8 [CONFIRMED, stated; often broken]** Trends persist and reversals are low-odds → stay with the trend; but small counter-trend sells at an overstretched extreme are allowed for a quick move.
- Evidence (with trend): "मार्केट में रिवर्सल ऐसे रैंडम नहीं आते आप ट्रेंड को फॉलो करो" (25 Nov L1871 ~1:30:53); "ट्रेंड हमेशा ट्रेंड में रहता है ... 10:1 चांस" (2 Dec L0382 ~0:21:21); "हमको हमेशा ट्रेंड के साथ रहना चाहिए" (25 Nov L0296–0303 ~0:13:52).
- Evidence (counter-trend allowed): "सेल भी कर सकते हैं बुलिश डे पे भी ... थोड़ा सा मूव" (4 Dec L0359–0369 ~0:21:09); "हम लोग कोई स्विंग ट्रेडर नहीं है कि ... ट्रेंड के तरफ ही लेंगे" (16 Dec L0858 ~0:52:57); "मार्केट बुलिश है फॉर श्योर। बट ... सेल ट्रेड मिल सकता है" (11 Dec pt1 L0143–0147 ~0:08:13).
- Stated vs observed: counter-trend gold shorts on 2 Dec (T3, T4) the same day he called shorting "एकदम अगेंस्ट ... ट्रेंड के" (2 Dec L1594, sec4). Inference: the real rule is location over trend: extremes are faded even against trend, size kept small.

**R6.9 [CONFIRMED]** Invalidation by structure → for a buy, losing the higher low ends the bullish story; for a sell, a break of the relevant high is a "structure shift" → cancel.
- Evidence: "अगर मार्केट इसके नीचे जाता है तो हायर हाई हायर लो वाली कहानी खत्म" (29 Nov L0353–0363 ~0:20:35); "अगर ये हाई टूटेगा तो स्ट्रक्चर शिफ्ट है ... सेल नहीं लेंगे" (11 Dec pt2 L1267–1293 ~1:26:54); buy plan invalid because consolidation broke the high (4 Dec L0254–0261 ~0:14:29); "अगर ये हायर हायर हाई बना दिया दिन बंद है मेरा" (17 Dec L1600 ~1:29:21); BTC bearish until the ~50,000 high breaks (13 Dec L0145–0152 ~0:07:05).

**R6.10 [CONFIRMED]** Range / sideways day → mark top and bottom; sell the top, buy the bottom, buy on a sweep of the bottom; keep doing this until HH/HL (or LH/LL) forms.
- Evidence: "पूरे दिन के रेंज में है ... ऊपर सेल नीचे बाय। स्वीप पे बाय" (26 Nov L0194 ~0:08:59); "साइडवेज मार्केट का थ्योरी बहुत सिंपल है। हाई पे सेल, लो पे बाय जब तक ट्रेंड हायर हाई, हायर लो ना बना ले" (17 Dec L1339 ~1:14:44); "बाय लो सेल हाई ... स्पेशली ... लो मूवमेंट डे" (9 Dec L1317 ~1:36:41); range body-to-body, wicks outside but closes inside = mean reversion (30 Nov L0811 ~0:45:36).

**R6.11 [CONFIRMED]** Exhaustion warnings → a steep-angle rally usually fakes out; a slow stair-step grind near highs or a breakout that does not "explode" is weak; 3 up days in a row or an above-normal daily range means a pullback is due.
- Evidence: steep angle "वो यूजुअली ना वो फेक आउट ही देता है" (11 Dec pt2 L0106–0118 ~0:06:14); slow grind / inverted cup "सबसे बेकार" (29 Nov L2051–2055 ~1:57:30); "अगर इसको फटना होता तो फट जाता" (8 Dec L0481 ~0:31:31); "तीन दिन लगातार ऊपर ... पुलबक ड्यू है" (2 Dec L2141 ~2:01:44); after such a breakout "एग्जॉस्ट होता है" (4 Dec L0760–0766 ~0:45:47); "ऊपर फटने में बहुत नखरे ... नीचे ... स्ट्रेट गिरते हैं" (16 Dec L1673 ~1:43:31).

**R6.12 [CONFIRMED]** Level marking → mark zones body-to-body; key levels are turning points touched 3–4 times, retest levels (support turned resistance), and places where price repeatedly fails to close beyond; weight the most recent turning point most.
- Evidence: "बॉडी से मार्क किया ... विक जॉइंट हो गई" (8 Dec L0111 ~0:06:47); "टर्निंग पॉइंट ... कहां से तीन चार बार मुड़ गया" (6 Dec L0862–0869 ~0:35:35); wick support → breakout → retest "सबसे इंपॉर्टेंट लेवल" (6 Dec L0851–0861 ~0:35:02); "सपोर्ट था। अभी रेजिस्टेंस बना" (30 Nov L0267 ~0:14:52); "इसके ऊपर मार्केट क्लोज नहीं दे रहा" (25 Nov L0159 ~0:07:16); two failed closes = orders sitting there (9 Dec L0746 ~0:55:08); "हमेशा रीसेंट प्राइस एक्शन को ज्यादा रिस्पेक्ट दिया करो" (16 Dec L1137 ~1:10:43).

**R6.13 [CONFIRMED, stated once]** Timeframe conflict in structure (e.g. 15m shifted, daily bullish) → wait.
- Evidence: "15 मिनट टाइम फ्रेम पे ... स्ट्रक्चर शिफ्ट ... डेली टाइम फ्रेम पे बुलिश ... जब वी आर कंफ्यूज्ड तो वी हैव टू वेट" (14 Dec L0054–0066 ~0:03:50).
- Context (Inference from sec1 timeframes): structure is read on 5m in most gold streams, bias on daily, entries on 1m; see the timeframe rules elsewhere in rules.md.
- Stated vs observed: "can't change view quickly, still sell" (1 Dec L0033–0037) vs two longs that day after the 5m/15m breakout (sec4). 14 Dec he admits he should have kept the sell bias (L1524–1528).

**R6.14 [UNCERTAIN]** Classical patterns (double top/bottom, H&S, triple top) as standalone signals.
- Evidence for using them: double bottom + retest = buy (10 Dec L0371 ~0:24:01); NQ triple top "वन ऑफ द बेस्ट क्वालिटी ट्रेड्स" (17 Dec L0600 ~0:34:23). Against: "पैटर्न से ट्रेडिंग सक्सेसफुल तो है नहीं" (18 Dec L0497–0506 ~0:30:38); textbook 1m triple top/H&S not taken (9 Dec L0988 ~1:13:05); patterns failed (4 Dec L1621); he mostly reads patterns as traps (R7.13).
- Why UNCERTAIN: mixed statements. Inference: a double bottom / higher low is a buy requirement (R6.6); other patterns matter mainly as liquidity bait.

---

---

## 7. Liquidity, sweeps, order blocks, fair value gaps, traps

**Answer:** this is the core of his live method. His definitions are his own and looser than SMC/ICT textbooks. "Liquidity" has two meanings for him: resting limit orders on the heat map, and the stops of trapped traders. The recurring setup: price reaches a level, sweeps it (wick beyond, close back inside), order flow confirms, he trades the opposite way. OBs and FVGs are mainly zones, SL anchors, add points and trade-health checks.

### His own definitions

| Term | His definition / use (own words where possible) | Citations |
|---|---|---|
| **Liquidity (a): resting orders** | Many orders resting at a price, seen on the heat map; "people expect price to go there"; passive limit orders; he does not know if they are buys or sells; builds up at important levels; big size = institutions "who know something"; acts like a magnet. | "ऊपर की तरफ बहुत सारे ऑर्डर्स लगे हुए हैं, यानी कि पीपल आर एक्सपेक्टिंग कि मार्केट वहां आएगा" (11 Dec pt2 L0316–0319 ~0:21:05); "ये है पैसिव ऑर्डर्स। लिमिट ऑर्डर" (8 Dec L0170 ~0:10:42); "क्या पता वो सेल ऑर्डर्स है कि बाय ऑर्डर्स ... वो बस लिक्विडिटी है" (6 Dec L0619–0623 ~0:25:26); "ये लिक्विडिटी बढ़ती है हमेशा ... इंपॉर्टेंट लेवल्स पे" (6 Dec L0668–0674); institutions "को कोई नॉलेज होगी" (13 Dec L0136–0139); "मैगनेट की तरह जाएगा मार्केट" (9 Dec L0075 ~0:05:00) |
| **Liquidity (b): trapped traders' stops / fuel** | Stops of traders who sold a breakdown or bought a support; a support is a liquidity pool, not an entry; market uses it as "fuel/petrol"; trapped shorts' exits are buy orders a big seller sells into. | "जितने लोगों ने सेल मारा था ... पेन में ... इनका एग्जिट ... बाय ऑर्डर्स ... कोई बल्क सेल ऑर्डर मारा बड़ा बंदा क्रैश" (4 Dec L1257–1268 ~1:17:42); "सब बाय करके बैठे हो तो सबका स्टॉप लॉस होगा यहां पे ... मार्केट उसको पहले हंट करेगा" (10 Dec L0995 ~1:09:00); "3677 से 3666 ... तगड़ी लिक्विडिटी ... क्योंकि ये एक सपोर्ट है" (17 Dec L0123 ~0:06:53); "लिक्विडिटी को मार्केट एज अ फ्यूल की तरह इस्तेमाल करता है" (17 Dec L0159 ~0:09:12) |
| **Sweep (स्वीप; also लपेटना)** | Price goes beyond a marked level/high and closes back inside; i.e. it hunts the stops above a high. A good sweep candle wicks past the last candle's low and leaves fast. A touch is not a sweep. A body close beyond the level is a break, not a sweep. | "लेवल मार्क करो। मार्केट उसके ऊपर जाए और अंदर क्लोजिंग दे दे" (9 Dec L0578–0581 ~0:43:30); "स्वीप का मतलब ... मार्केट ने हाई बनाया। फिर उसके ऊपर क्या स्टॉप लॉस हंट किए" (29 Nov L0117–0124 ~0:06:23); "लास्ट स्वीप कैंडल का लो स्वीप करके विक से निकलती है और काफी जल्दी मूव करती है तो वो अच्छा स्वीप" (2 Dec L0997–1006 ~0:56:39); "स्वीप नहीं किया ... सिर्फ टच किया है" (13 Dec L1250–1254 ~1:03:16); "क्लोजिंग दे देगा बॉडी के साथ तो सेल नहीं मारेंगे" (14 Dec L0669–0673 ~0:50:56); "आवरली कैंडल क्लोज होती है तो लिक्विडिटी लपेटती है" (11 Dec pt2 L1172 ~1:20:44) |
| **Order block (OB)** | A small/doji candle followed by a momentum move; he adds that there should be an FVG next to it; prefers the "last" opposite candle whose gap is still unfilled. Used as sell/buy zone, profit-booking zone, TP, SL anchor and "break-even" anchor. OBs are "best", better than FVGs. | "छोटी कैंडल डोजी कैंडल उसके बाद मोमेंटम मूव। दिस इज ... सेलिंग ज़ोन और प्रॉफिट बुकिंग ज़ोन" (29 Nov L0334–0337 ~0:19:24); "डोजी टाइप से छोटी कैंडल और बीच में फेयर वैल्यू गैप होना चाहिए" (8 Dec L0580–0583 ~0:38:04); "ये आखिरी रेड कैंडल है ... जिसमें गैप बचा है तो ये एक बेटर प्रोबेबिलिटी" (13 Dec L0035–0041 ~0:01:32); "ऑर्डर ब्लॉक बेस्ट होते हैं" (18 Dec L0346–0354 ~0:21:00); BE "ऑर्डर ब्लॉक के पास में रखते हैं। थोड़ा नीचे" (2 Dec L1099–1104 ~1:02:57) |
| **Breaker block** | An OB that breaks and flips; trade its retest. | "ये ऑर्डर ब्लॉक अगर ब्रेकर ब्लॉक में कन्वर्ट होता है तो ... टेक अ ट्रेड" (29 Nov L0645–0652 ~0:37:26); "ये ब्रेकर ब्लॉक बन गया है, देखते हैं इसका रिटेस्ट होता है क्या?" (16 Dec L0880 ~0:54:12); "रिटेस्ट पे ब्रेकर ब्लॉक पे ट्रेड ले लें" (16 Dec L1243 ~1:17:46); broken OB "रीटेस्ट के काम आता है" (9 Dec L0939 ~1:09:35). (26 Nov L0511 "नो ऑर्डर ब्लॉक ब्रेकर ब्लॉक" is a fragment, likely read from chat: not counted.) |
| **Fair value gap (FVG) / imbalance / gap** | The gap a fast move leaves (between the OB candle and the next candle); "imbalance" should be touched and left. Uses: add and tighten SL on the tap; exit if the gap breaks; TP or trail reference; 50% of the gap as an entry level; unfilled gaps better than filled. Stance: FVGs alone "not good", but respect one that is being respected. | "इसने गैप बना दिया है। इमबैलेंस ... टैप करने (आए तो) क्वांटिटी बढ़ाएंगे स्टॉप लॉस छोटा करेंगे" (2 Dec L1664–1669 ~1:34:51); "ये गैप ही टूटा तो मेरे को ट्रेड छोड़ देना चाहिए" (2 Dec L1682 ~1:35:51); "ये ऑर्डर ब्लॉक कैंडल है सो ... फेयर वैल्यू गैप इन दोनों के बीच में गैप" (13 Dec L0637–0643 ~0:32:16); "इम्बैलेंस ही मतलब टच किया और जाना चाहिए" (14 Dec L0744–0754 ~0:56:34); "इस फेयर गैप का 50% ... बाइंग का उठा सकते हैं प्लान" (9 Dec L0106–0108 ~0:07:07); "फेयर वैल्यू गैप अच्छे हैं क्या ...? मैंने बोला नहीं ... जब फेयर वैल्यू गैप की रिस्पेक्ट हो रही है ... रिस्पेक्ट कर सकते हैं" (18 Dec L0346–0354) |
| **Trap / इनविटेशन ("invitation") / लॉलीपॉप कैंडल** | A level breached and reclaimed (a wick) is a trap and makes the level stronger; a trap is confirmed by a close back through the level. An "invitation" is a pattern break (double-top neckline, breakdown) that pulls traders in, takes their stops, then reverses. A "lollipop/welcome" candle is a bait candle for people who cannot read volume. VWAP trap = same idea at VWAP. | "कोई लेवल ब्रीच हो के वापस ऊपर आ गया ... विक बनी ... अच्छी लिक्विडिटी ज़ोन है" (29 Nov L1428–1442 ~1:21:16); "अगर ये ट्रैप होगा तो इसके नीचे क्लोजिंग देगा" (11 Dec pt2 L0235–0242 ~0:15:30); "डबल टॉप बनाओ ... नेकलाइन ब्रेकआउट करो, सेलर को इनवाइट करो, उनका स्टॉप लॉस ले लो" (11 Dec pt2 L0332–0336 ~0:22:14); "यह बायरर्स को इनविटेशन है" (27 Nov L2354 ~1:53:13); "वेलकम कैंडल है लॉलीपॉप कैंडल" (25 Nov L1058 ~0:50:46); "एक कैंडल तो ट्रैप चाहिए" (2 Dec L1586 ~1:30:29); "बयरर्स ट्रैप हो रहे हैं सर वी डोंट नो" (won't assume a trap, 8 Dec L1190 ~1:16:52) |
| **Round numbers** | Prices like 3700, 3750, 3800 (gold), 46,000/47,500/48,000/60,000 (BTC), 25,000/27,000 (NQ) hold heavy liquidity because institutions' systems place orders there; must be read on the COMEX chart (broker CFD charts do not show them). He also calls 3740 a round number, so the granularity (00/50/10) is unclear. | "500 का राउंड नंबर भयानक लिक्विडिटी है" (9 Dec L0060 ~0:03:51); "वो फीड है सिस्टम को कि ... पुट दिस मच ऑर्डर्स एट दिस नंबर" (9 Dec L0738 ~0:54:29); "बहुत तगड़ी लिक्विडिटी है 3700 पे ... सबसे खतरनाक पॉइंट" (1 Dec L0048–0058 ~0:02:10); "सारे ब्रोकर भी देख लो ... नहीं दिखेगा राउंड नंबर वहां पे" (2 Dec L2499–2518 ~2:21:16); "कॉमिक्स का चार्ट ही सब कुछ है ... नहीं तो ... राउंड नंबर कभी नहीं पता चलेंगे" (8 Dec L1137–1146 ~1:13:32); "राउंड नंबर है 3740 ... 3750 एक राउंड नंबर है। प्लस लिक्विडिटी हीट मैप" (4 Dec L0376–0381 ~0:22:07) |
| **Supply zone / POI** | Supply zone = where the market fell from before (e.g. Saturday's high). Point of interest = above a high, or a pin bar with extreme buyer volume that then fails (absorption). Mentioned rarely. | "इसको सप्लाई ज़ोन बोलेंगे ... क्योंकि मार्केट यहां से गिरा है" (29 Nov L0710–0713 ~0:41:07); "पॉइंट ऑफ इंटरेस्ट ... किसी हाई के ऊपर होता है ... पिन बार ... एक्सट्रीम हाई बायर वॉल्यूम ... खराब हो जाए ये अब्सॉर्प्शन" (8 Dec L1546 ~1:39:14) |
| **Absorption** | High effort (volume/delta) with no result: price does not move, the other side absorbs. | "कोशिश की सेलर ने, एफर्ट लगाया सेलर ने बट रिजल्ट आया बायर को" (11 Dec pt2 L0745–0749 ~0:50:28); "हाई वॉल्यूम होके भी ... अंदर घुस सकता है उसको एब्जॉर्प्शन" (13 Dec L2053 ~1:43:32); "अब्सॉर्ब कर लिया मार्केट ने सारे सेलर्स को" (2 Dec L0210–0219 ~0:11:32) |

**ICT/SMC naming (evidence for §0):** "एसएमसी रियल में काम करता है ... सारा कांसेप्ट तो मैं नहीं यूज़ करता" (29 Nov L0428–0430 ~0:25:11). ICT appears only as a joke and a course plug (11 Dec pt2 L1655; 13 Dec L0744). He does not know "mitigation block" (10 Dec L0317) and rejects an "inducement" question (16 Dec L1217–1222). "Inverted FVG" is named once and dropped (17 Dec L0807 ~0:45:47). CRT is "a good strategy ... used in the team" (9 Dec L0659 ~0:49:11), and he jokes about it when viewers apply the label to his trade (11 Dec pt2 L1651–1655).

### Rules

**R7.1 [CONFIRMED]** Core setup → let the market sweep a level, then trade the opposite direction; it is his stated best / only strategy.
- Evidence: "मार्केट को हमेशा किसी लेवल का स्वीप करने दो और उसका उल्टा में ही ट्रेड लो। वो हमेशा लिक्विडिटी कलेक्ट करता है" (13 Dec L0883–0886 ~0:44:51); "एक स्ट्रेटजी सिर्फ एक लिक्विडिटी स्वीप" (9 Dec L0578 ~0:43:30); "बेस्ट स्ट्रेटजी ... इट इस लिक्विडिटी स्वीप" (25 Nov L0657 ~0:31:27); "माय फेवरेट ट्रेडिंग स्ट्रेटजी स्वीप" (4 Dec L0424 ~0:24:58); if starting over "सिर्फ लिक्विडिटी स्वीप स्ट्रेटजी पकडूंगा" (13 Dec L1563–1569 ~1:18:42).
- Stated vs observed: about 21 of ~35 gold trades cite a sweep/liquidity/trap/OB/FVG (sec3 tally, §0). Exceptions are breakdown entries (4 Dec T3; 27 Nov gold 1 and 3).

**R7.2 [CONFIRMED]** No sweep → no trade; a move that leaves without sweeping is skipped, not chased.
- Evidence: "बाय का प्लान था बट बिना स्वीप के निकल गया" (9 Dec L0780 ~0:57:46); "बिना स्वीप किए तो फिर अवॉइड करेंगे" (14 Dec L0859–0863 ~1:04:41); "उसको स्वीप मारने देते हैं। उसके बाद ही ट्रेड उठाएंगे" (16 Dec L0188 ~0:11:23); "स्वीक मिलेगा तो ही सेल करेंगे" (13 Dec L1531 ~1:17:10); "मैं तो खुद बाय करने वाला हूं अगर लो स्वीप हो गया" (30 Nov L0404 ~0:23:00); NQ at US open: falls directly → skip (13 Dec L0848–0855 ~0:43:02).
- Stated vs observed: broken on 13 Dec BTC trade #1 (taken before the 48k sweep; "लेट हो गए", L1221–1227) and on breakdown entries (R6.4).

**R7.3 [CONFIRMED]** A valid sweep needs a close back inside (5m close back inside is "one of the best trades") → a body close beyond the level is a break (no fade); a mere touch is not a sweep.
- Evidence: 9 Dec L0578–0581 ~0:43:30; 14 Dec L0669–0673 ~0:50:56; 13 Dec L1250–1254 ~1:03:16; "मार्केट ऊपर जाके क्लोजिंग अंदर दिया है ... वन ऑफ द बेस्ट ट्रेड्स" (17 Dec L1030 ~0:57:31); trap = close above then back below PDH/PDL (13 Dec L0547–0551, Nifty recap).
- Stated vs observed: 6 Dec entry on the same 1-min candle that reversed a false neckline break, before its close (L1013–1021); 18 Dec "after a sweep we short immediately" (R7.5). Inference: on 1m he often enters on the open candle once the wick is back inside, while the close rule applies on 5m.

**R7.4 [CONFIRMED, stated]** Sweep count asymmetry → for buys wait for two sweeps; for sells enter on the first sweep.
- Evidence: "बाय साइड करता हूं तो कोशिश करता हूं स्वीप दो बार मिले। सेल साइड में फर्स्ट टाइम में स्वीप एंटर करता हूं" (9 Dec L0361–0363 ~0:26:39).
- Stated vs observed: his 9 Dec gold sell came after the second sweep of a high (L1770 ~2:07:56, sec4); 25 Nov T4 "दो बार स्वीप हो गया" (L2603); 8 Dec "एक स्वीप और वेट करते हैं और शॉर्ट" (L0053 ~0:02:57). So in practice sells also often wait for a second sweep.

**R7.5 [CONFIRMED]** After the sweep → do not wait for a retest; enter on the next trigger (1-min break of the sweep/rejection candle's low for a sell, high for a buy) with SL beyond the wick.
- Evidence: "लिक्विडिटी स्वीप के बाद कोई रीटेस्ट का वेट नहीं करते, तुरंत शॉर्ट मारते हैं" (18 Dec L0686–0690 ~0:42:24); "माय एंट्री विल बी एक स्वीप ऊपर की तरफ और एक कैंडल" (4 Dec L1040–1042 ~1:03:25); "नंबर्स आर रेडी, मार्केट ब्रेक्स द लो वी आर गोइंग टू एंटर" (17 Dec L0817 ~0:46:16); zone → 1-minute → "जहां लो टूटा किसी कैंडल का तुरंत सेल" (13 Dec L0874–0877 ~0:44:22).
- (Trigger and SL details belong to the entry/SL sections of rules.md.)

**R7.6 [CONFIRMED]** A sweep must be confirmed by volume / order flow → sweep without selling (or buying) volume = no trade.
- Evidence: "स्वीप तो किया भाई सेल के लिए लेकिन कोई नंबर्स नहीं दिखे ... वॉल्यूम्स नहीं आए" (4 Dec L0164–0166 ~0:09:00); VWAP trap "विद गुड वॉल्यूम" (26 Nov L1562 ~1:12:06); 1H low sweep, then long "कुछ अच्छे वॉल्यूम के साथ" (11 Dec pt2 L1119–1124 ~1:17:06); "ट्रैप ... लिक्विडिटी स्वीप है एक तरीके का बट कन्फर्मेशंस आर इंपॉर्टेंट" (14 Dec L0613–0621 ~0:46:39).

**R7.7 [CONFIRMED]** If a bigger liquidity pool or a round number is still untouched nearby → skip the clean small sweep and wait for the bigger one.
- Evidence: "प्रॉपर ... रिजेक्शन स्वीप बट ... बहुत ही इंपॉर्टेंट लिक्विडिटी एरिया अभी भी पेंडिंग है" (9 Dec L0788 ~0:58:23); "राउंड नंबर को नहीं छोड़ेगा। तो ये राउंड नंबर टच करने दो" (2 Dec L1529–1535 ~1:27:20); "लिक्विडिटी वहां पे ... 47490 और 47600 पे तो क्यों होशियारी देना" (6 Dec L1081–1094 ~0:44:36); "जब तक वो नंबर टैप नहीं होगा ट्रेड नहीं करेंगे" (9 Dec L0766 ~0:56:42).

**R7.8 [CONFIRMED]** Price travels from absorbed liquidity to the next pool → once liquidity on one side is absorbed, expect price to reach the liquidity on the other side and look to fade there on a reaction.
- Evidence: "मार्केट ने नीचे वाली एब्जॉर्ब कर ली है इसका मतलब मार्केट ऊपर जाएगा ... अगर यहां पे सेलिंग रिएक्शन मिला बहुत तगड़ा सेल" (6 Dec L0347–0356 ~0:13:56); "मार्केट अपोजिट साइड लिक्विडिटी कलेक्ट करता है एंड देन रियल साइड ब्रेकआउट" (16 Dec L0242 ~0:14:42); 47,500 round number + huge orders → sell only after a selling reaction (wick) (6 Dec L0174–0207 ~0:06:20).

**R7.9 [CONFIRMED]** Order block as entry zone → enter on a rejection/close at the OB; SL beyond the OB; the favourite version is an OB whose candle was already swept.
- Evidence: "ओबी से रिजेक्शन आया क्लोजिंग दिया तो सेल कर सकते हैं" (29 Nov L0489–0491 ~0:28:56); "सिर्फ यह ऑर्डर ब्लॉक ... बचा लिया तो ठीक है। नहीं तो अपने एसएल इसके नीचे" (2 Dec L0362–0365 ~0:20:14); "लो था स्वीप किया ऑर्डर ब्लॉक के साथ हमने एंट्री करी" (2 Dec L0670–0672 ~0:38:05); short "इस ऑर्डर ब्लॉक के आसपास ... डायरेक्टली टूट गया तो छोड़ देते हैं" (10 Dec L0136 ~0:08:33); favourite "इस ऑर्डर ब्लॉक कैंडल का स्वीप हुआ था" (9 Dec L0928–0930 ~1:08:48); trade not safe until the opposing OB candle breaks (8 Dec L2093 ~2:13:12).
- Stated vs observed: 1 Dec trade 1 used a bullish OB that he admits he noticed only afterwards (L1203–1209). 18 Dec: "OBs are best" but no OB was marked or traded on screen (sec4).

**R7.10 [CONFIRMED]** Gold system as he states it → an FVG or OB, with a liquidity sweep into it; for a clean trade, enter beyond a gap that has an OB.
- Evidence: "गोल्ड 10th दिसंबर फेयर वैल्यू गैप सिस्टम सेम रहता है फेयर वैल्यू गैप या ऑर्डर ब्लॉक उसपे लिक्विडिटी स्वीप" (13 Dec L0660–0663 ~0:33:29); "जैसे कोई गैप है विद ऑर्डर ब्लॉक इसके नीचे एंट्री बना पाएंगे" (13 Dec L0622–0624 ~0:31:30); OB + FVG + retest level "मार्केट इज सपोज टू टेक ... रेजिस्टेंस फ्रॉम दिस एरिया" (14 Dec L0552–0562 ~0:41:56); OB retest with FVG left behind = sell option (26 Nov L0779 ~0:35:51); 10 Dec trade 3: sweep + unfilled gap at the OB's lower part (L1677–1686).

**R7.11 [CONFIRMED]** FVG as trade-health check and add point → if price taps the FVG and holds, add size and tighten SL; if the FVG breaks, exit or treat probability as low. FVG also used as a trailing / break-even reference.
- Evidence: 2 Dec L1664–1669 ~1:34:51 (add + tighten); 2 Dec L1682 ~1:35:51 (gap breaks → leave trade); "ये एक फेयर वैल्यू गैप है। ये टूटा तो ट्रेड ख़त्म है ... स्टॉप लॉस फिर फेयर वैल्यू गैप का नीचे" (11 Dec pt2 L1372–1379 ~1:34:10); 14 Dec L0744–0754 ~0:56:34; BE because "फेयर वैल्यू गैप परफेक्ट यहां पे है" (27 Nov L0808 ~0:38:27); trailing SL "फेयर वैल्यू गैप के ऊपर रखा है" (10 Dec L1576 ~1:50:02).
- Stated vs observed: planned adds at the FVG often not executed: 11 Dec pt2 (add not filled, then "emotionally shaken", L1400, L1505); 14 Dec (FVG broke, no add; regrets not adding, sec4); 2 Dec T2/T3 adds not executed (sec4).

**R7.12 [UNCERTAIN]** FVG midpoint (50%) as entry level.
- Evidence: 9 Dec L0106–0108 ~0:07:07 only. Would need more streams to confirm.

**R7.13 [CONFIRMED]** Trap / invitation → when a pattern break (double-top neckline, support breakdown, bullish reversal candle at the open) pulls traders in and then reverses, enter the other way; needs at least one trap candle.
- Evidence: live 1 Dec trade 2: "नेक लाइन तोड़ा, सबको बोला आ जाओ सेलर और निपटा दिया। दिस इज़ द रीज़न" (1 Dec L1229–1239 ~1:03:48); 6 Dec recap: double top inside OB support = "इनविटेशन है सेलर का", entered on the same 1-min candle (6 Dec L1004–1021 ~0:41:27); 11 Dec pt2 L0332–0336 ~0:22:14; "डबल टॉप बना दिया। इट इज़ इनविटेशन फॉर सेलर्स" (9 Dec L0766 ~0:56:42); "बायरर्स को इनविटेशन" at open, stays short (27 Nov L2354–2371 ~1:53:13); "एक कैंडल तो ट्रैप चाहिए" (2 Dec L1586); heavy volume in a downtrend "एक ट्रैप है बायर्स के लिए" (25 Nov L0831 ~0:39:17).
- Stated vs observed: "won't assume a trap" (8 Dec L1190) vs frequent trap narration in hindsight. Inference: "trap" is often his post-hoc label for a sweep that reversed.

**R7.14 [CONFIRMED]** Round numbers on COMEX are liquidity → expect a touch/sweep before reversal; do not short before a nearby round number is touched; book profit at a round number instead of "being clever".
- Evidence: 2 Dec L1529–1535 ~1:27:20 (let it touch); 2 Dec L2499–2518 ~2:21:16 (COMEX only); "राउंड नंबर्स बहुत प्रेफर करता हूं" (9 Dec L0364 ~0:26:59); "राउंड नंबर पे बैठ के क्यों होशियारी देना" (1 Dec L1035–1041 ~0:53:22); round number + buyer volume → buy (11 Dec pt2 L1766–1774 ~2:02:41); 3796 sweep below 3800 (8 Dec L0912 ~0:59:03).
- Stated vs observed: on 9 Dec he says the on-screen chart at the end "is not COMEX", so 3800 was not the round number there (sec1, L1798–1802): evidence the levels shift between COMEX and the execution chart.

**R7.15 [CONFIRMED]** Where to look for the sweep → gold: near the day's high, when price tries to make the high again ("at the day high the market always sweeps and falls"); BTC: sells only, on a high sweep (5m/15m).
- Evidence: "गोल्ड में वेट करो कि गोल्ड ना दिन के हाई के आसपास मिले ... दुबारा से हाई बनाने की कोशिश कर रहा हो और लिक्विडिटी स्वीप" (13 Dec L1067–1075 ~0:54:04); "दिन का हाई पे मार्केट हमेशा स्वीप करके गिर जाता है" (11 Dec pt2 L1617–1620 ~1:51:58); live 17 Dec gold short "डबल टॉप हो गया भाई स्वीप पे। दिन के हाई पे" (17 Dec L1163 ~1:04:46); BTC "सिर्फ हाई स्वीप पे सेल है। 5 मिनट के, 15 मिनट के" (6 Dec L0726–0727 ~0:30:00); "बिटकॉइन में सेल ट्रेड्स ... वो भी हाई स्वीप पे" (30 Nov L1885 ~1:44:56); "हमेशा हाई स्वीप पे मारो शॉर्ट" (13 Dec L1037 ~0:52:45).
- Stated vs observed: gold longs after low sweeps also occur (2 Dec T2 "स्वीपिंग द लोज़", L0997; 8 Dec trade 2 swept both lows at the neckline, L1645). Inference: the day high is his preferred spot, not the only one.

**R7.16 [CONFIRMED]** Expect a stop hunt before the real move (especially before the US open or a news event) → don't take the obvious early entry; if stopped out by a hunting candle that then fails, re-enter with a small SL.
- Evidence: "यूजुअली ना मार्केट इतना ईज़ली देता नहीं है मूव ... थोड़ा सा हंट करता है" (27 Nov L0278 ~0:13:02); pre-US-open "लिक्विडिटी कलेक्ट करके नीचे जाएगा ... वॉल्यूम आने के पहले ... अपोजिट मूव" (14 Dec L0907–0924 ~1:08:16); "अगर ये एसएल हंटिंग कैंडल था तो दोबारा एंट्री ... विद अ वेरी स्मॉल स्टॉप लॉस" (14 Dec L0813–0826 ~1:01:28); NQ "गिरने के पहले चार बार निकालना" (17 Dec L0873 ~0:49:18); market shakes out fast trailers and over-leveraged traders (17 Dec L1332 ~1:14:16); "गोल्ड सेल वाज़ नॉट एन गुड आईडिया ... इट हंट्स वीक स्टॉप लॉसेस" (18 Dec L0968 ~1:00:54).
- Stated vs observed: 16 Dec NQ re-entry after an SL hunt ("सेम ट्रेड", sec3 trade 3b) is consistent; on 14 Dec the planned re-short was not executed (L0979–0983).

**R7.17 [UNCERTAIN — his claims, not evidence]** Reliability figures: wick sweep of a level works "70–80%" (10 Dec L0951 ~1:05:41); heat map "60%" (11 Dec pt2 L0490–0498); "in 5 days maybe 3 occurrences, 2 TP 1 SL" (13 Dec L0874–0888). Not verifiable from transcripts; do not use as performance data.

---

---

## 8. Entry triggers

**One line:** He enters when price reaches a pre-marked level, shows a reaction, and then the **trigger candle's extreme breaks** (sell = break of the low of the green/rejection candle; buy = break of the red candle's high); on 5m/15m he waits for the candle **close**, on 1m he will enter on the open candle.

Observed trigger mix across 47 taken trades (from sec3 descriptions):
- A. Break of trigger-candle/level extreme: **23** — 25Nov-T1, T3; 26Nov-#2; 27Nov-#2; 29Nov-#5; 30Nov-#2, #3; 1Dec-#1; 2Dec-T1; 4Dec-T2; 8Dec-#1, #2; 9Dec-#5; 10Dec-#2, #3; 11Dec-#2; 13Dec-#2; 14Dec-#1; 16Dec-#2, #3a; 17Dec-#2, #3, #5.
- B. Candle close beyond a level: **7** — 26Nov-#1, 27Nov-#1, 2Dec-T4, 4Dec-T1, 4Dec-T3, 13Dec-#1, 17Dec-#4.
- C. Candle colour/shape at the level, no break described: **4** — 29Nov-#3 (failed green candle), 1Dec-#2 (bullish candle with volume), 2Dec-T2 (low-sweep candle), 18Dec-#1 (first red candle after pullback).
- D. Entry on a pullback/retest after the break: **4** — 25Nov-T4, 30Nov-#1, 17Dec-#6, 18Dec-#3.
- E. Trigger not described: **9** — 25Nov-T2, 27Nov-#3, 29Nov-#6, 2Dec-T3, 8Dec-#3, 11Dec-#1, 16Dec-#1, 17Dec-#1, 18Dec-#2.

**R8.1 [CONFIRMED] (sells)** Price at the planned level + a green/rejection candle forms → sell only when that candle's **low breaks** ("लो टूटेगा तो ही" = only if the low breaks); no low break → no trade, wait for a new candle.
- Evidence: 25 Nov L1274 ~1:00:50 "इस कैंडल का लो तोड़ता है तो ओके वी कैन एंटर"; 4 Dec L0688–0694 ~0:41:34 red candle → sell, green candle → wait for its low to break; 9 Dec L1553 ~1:53:09 "लो टूटेगा तो ही"; 11 Dec pt2 L0203–0213 ~0:13:17 "लो तोड़ेगा तो ही करना अर्ली एंट्री नहीं दबाना"; 29 Nov L1748–1758 ~1:40:26 low did not break → "ट्रेड गॉन".
- Stated vs observed: applied in ~19 of 37 short trades (group A shorts). Not applied in group-C/D/E shorts; 25Nov-T2 he entered before the candle closed and called it a mistake (25 Nov L2117).
- Inference: this "break of the signal candle" is his core execution trigger for gold and BTC; the candle that must break is usually the last counter-move candle (green for sells).

**R8.2 [CONFIRMED] (buys)** At a support/level → buy when the **red candle's high breaks**, ideally with a green candle closing above it; enter intrabar only if the green candle is strong.
- Evidence: 1 Dec L0384–0390 ~0:19:36 "रेड कैंडल का हाई टूटना चाहिए और वहां पे क्लोज देना चाहिए"; 2 Dec L127–136 ~0:07:00 (BTC) "we need a break of this red candle… high break"; 2 Dec L2335–2340 ~2:12:21 (viewer rule) red-candle-high break + green close, or open-candle entry if the green is strong; 11 Dec pt2 L0898–0908 ~1:01:15 "हाई टूटेगा तो एंटर करेंगे".
- Stated vs observed: high-break entries in 6 of 10 longs (1Dec-#1, 2Dec-T1, 8Dec-#2, 11Dec-#2, 16Dec-#2, 16Dec-#3a); 1Dec-#2 and 2Dec-T2 entered on a candle without a stated break; 11Dec-#1 and 16Dec-#1 trigger not stated (11 Dec L0568: "high break will raise the chance" said *after* entry).

**R8.3 [CONFIRMED] Candle-close requirement depends on timeframe:** on 5m/15m wait for the close; on 1m do not wait — enter on the open (forming) candle once the move starts.
- Evidence: 6 Dec L0880–0882 ~0:36:26 "कैंडल क्लोजिंग का वेट आप पांच मिनट पे करते हो या 15 पे करते हो, वन मिनट पे नहीं करते"; 29 Nov L1446–1449 ~1:22:21 "1 मिनट है… कैंडल क्लोज का वेट करोगे? नहीं"; 26 Nov L0583 ~0:26:55 no sell without close "today"; 27 Nov L0214 ~0:09:55 "क्लोजिंग का वेट करना पड़ेगा".
- Stated vs observed: contradicted inside one stream — 13 Dec L0951–0958 ~0:48:18 "खुले में नहीं कर सकते ट्रेड" (can't trade an open candle; need 1m and 5m bearish closes) vs 13Dec-#2 entered on the open 1m candle (13 Dec L2336–2352 ~1:57:36). Open-candle entries observed: 25Nov-T1 (~22 s before close, L1290), 25Nov-T2 (admitted mistake), 13Dec-#2, 14Dec-#1 (L0675 "दबा देना ओपन कैंडल पे"), 16Dec-#2 (L0703 touch in open candle). Close-confirmed: 25Nov-T3 (M5 close), 26Nov-#1, 27Nov-#1, 2Dec-T4, 4Dec-T1, T3, 8Dec-#2, 13Dec-#1, 17Dec-#4.
- Inference: the real rule looks like "close on the TF the level was drawn on (5m/15m), open-candle trigger on 1m"; his own statements are not consistent.

**R8.4 [CONFIRMED] (sells) No direct breakdown entries — sell the pullback/retest.** If the move went without him, wait to sell the pullback.
- Evidence: 25 Nov L0061 ~0:02:36 "डायरेक्ट ब्रेकडाउन पे मन नहीं कर रहा"; 25 Nov L0783 ~0:37:13 "सेल तो यहां पे पुल बैक पे ही करना चाहिए"; 8 Dec L0594 ~0:39:01 missed → "पुलबक पे सेल मार देंगे"; 18 Dec L0094–0095 ~0:05:30 "जहां पुल बैक मिला… घुसना है"; 2 Dec L916–918 ~0:52:15 breakout entries make him little money.
- Stated vs observed: broken in 3 shorts self-described as breakdown entries — 27Nov-#1 (sell the breakdown on close, L0204), 27Nov-#3 (breakdown, "no room for SL… rushed", L2603–2608), 4Dec-T3 ("not perfect, but breakdown happened", L1602).

**R8.5 [CONFIRMED] Best entry = sweep first, then the trigger** ("स्वीप" = sweep of a high/low); entry is "one sweep plus one candle".
- Evidence: 4 Dec L1040–1042 ~1:03:25 "माय एंट्री विल बी एक स्वीप ऊपर की तरफ और एक कैंडल"; 29 Nov L0161–0166 ~0:08:59 best after a sweep, otherwise short below the level; 29 Nov L0269–0272 ~0:15:26 high swept → short immediately; 16 Dec L1514 ~1:34:20 NQ plan because the sweep line was taken.
- Stated vs observed: a sweep is named in the setup of at least 12 taken trades (25Nov-T4, 1Dec-#1, 2Dec-T1, T2, 4Dec-T1, T2, 9Dec-#5, 10Dec-#3, 13Dec-#2 (trapped buyers), 16Dec-#3a, 17Dec-#3, 17Dec-#4); not named in the rest (often not stated).

**R8.6 [CONFIRMED] Re-entry trigger** after a stop or missed move: a fresh failed candle / solid red candle (5m) with a new or same SL, and only once.
- Evidence: 27 Nov L1663 ~1:20:11 solid red 5m candle → re-enter "with a new SL or keep same SL"; 26 Nov L1237 ~0:57:28 "री एंट्री अगर ये ब्रेक करता है नीचे"; 8 Dec L0956 ~1:01:45 re-entry needs a strong red candle; 9 Dec L1723–1725 ~2:04:42 "मैं एक बार एंटर करूंगा… वाइट लाइन के नीचे". See R11.6 for counts.

**R8.7 [UNCERTAIN] Instrument-specific triggers**
- BTC long: only with breakout + retest + pullback + pin bar (1 Dec L0307–0313 ~0:15:49). Observed once (2Dec-T1: consolidation breakout, sweep + OB; pin bar not mentioned; SL hit). One stream → UNCERTAIN.
- BTC short: 1m break of a marked low (27 Nov L0468 ~0:21:46) or 5m red candle + break of green candle's low (11 Dec pt2 L1240–1255 ~1:25:06). Observed 27Nov-#2, 29Nov-#5, 30Nov-#3 (5m candle).
- NQ: at US open, liquidity grab above + rejection for shorts (14 Dec plan, sec3 14Dec-#4) or breakout above high + morning-star-type pattern for longs (16 Dec L1503 ~1:33:47); first red candle after pullback (18 Dec L0097–0100 ~0:05:43). 7 NQ trades only, all 16–18 Dec; needs more streams.
- Crude (not traded live): no candle-pattern trades, levels and structure only (29 Nov L1394–1397 ~1:19:10), but 13 Dec L1636 wants a doji/lower-wick candle on the daily OB — conflicting.

---

---

## 9. Confirmation rules

**One line:** **No "triple confirmation" exists in these streams.** A raw search for ट्रिपल/triple finds only "triple top/bottom" chart patterns (26 Nov L1240, 9 Dec L0988, 10 Dec L1833, 17 Dec L0601–0606). He uses a loose, uncounted stack, in this order: **(1) price at a pre-marked level (liquidity / round number / OB / FVG), often after a sweep → (2) a reaction at the level (wick, rejection, failed candle) → (3) the trigger (candle-extreme break or close, R8.1–8.3) → (4) order-flow "numbers" (volume, delta, heat map) as a veto and size modifier.**

"Confirmation" words appear in 18 of 19 streams; "double confirmation" in only 3, each with a different meaning:
- 6 Dec L1123 ~0:46:28 — close + wait for the next open, "extra precaution" when giving a trade to the public (his own recap: still hit SL, L1134–1138).
- 16 Dec L0691 ~0:42:04 — buyers tried twice = a W / double bottom.
- 17 Dec L0640 ~0:36:41 — cross-asset: a BTC trigger confirms the NQ trade.
Number of checks stated varies: "4–5 things every trade" (25 Nov L0572–0573 ~0:27:37), "3–4 things" for a counter-trend long (25 Nov L0990 ~0:47:21), "2–3 things mixed" (10 Dec L0505 ~0:33:43). Named components: price action, levels, volumes, heat map, delta (10 Dec L0738 ~0:50:36), plus "numbers must be good" (10 Dec L0775 ~0:53:22). The full list is never given ("ingredients", 26 Nov L0775 ~0:35:39).

**R9.1 [CONFIRMED] No trade on a level alone; wait for confirmation even if the trade is missed.**
- Evidence: 8 Dec L0624 ~0:41:00 "लेवल तो अच्छा है बट कंफर्मेशंस नहीं है"; 8 Dec L0588 ~0:38:38 "भले मिस हो जाए ट्रेड"; 13 Dec L0821–0825 ~0:41:36 "कभी भी एक कन्फर्मेशन के बाद ही तुमको ट्रेड लेना चाहिए"; 11 Dec pt2 L0352–0354 ~0:23:33; 16 Dec L1365 ~1:25:36 skips many trades because confirmation doesn't line up.
- Stated vs observed: at least 5 of 47 taken trades are self-described as early/unconfirmed — 25Nov-T2 (before close, "गलत ट्रेड"), 27Nov-#3 (FOMO, rushed), 4Dec-T3 ("not a perfect trade"), 11Dec-#1 ("not my favourite setup… had to take it", L0588), 13Dec-#1 (order fired by an accidental button press). 18 Dec L0843–0848: he says many viewers shorted "without confirmation" copying him.

**R9.2 [CONFIRMED] A reaction at the level is required** (wick, rejection, a candle that "fails" — फेल = fails to continue); a continued push through the level cancels the idea.
- Evidence: 25 Nov L0308 ~0:14:29 "वेट करना पड़ेगा कि मार्केट कुछ रिएक्शन दे"; 2 Dec L2722–2725 ~2:34:02 green-green-green reaction is useless for a short; 9 Dec L1562 ~1:53:41 "रिजेक्शन मिलना जरूरी है"; 17 Dec L1030 ~0:57:31 above-then-close-back-inside = "one of the best trades"; 18 Dec L0355–0358 two rejections at the FVG → can sell.
- Stated vs observed: a reaction/sweep/failed candle is named in the setup of ~15 of 47 trades (25Nov-T4, 29Nov-#3, 1Dec-#1, 2Dec-T2, 4Dec-T1, T2, 8Dec-#1, 9Dec-#5, 10Dec-#2, #3, 13Dec-#2, 14Dec-#1, 16Dec-#3a, 17Dec-#3, #4); not described for the rest.

**R9.3 [CONFIRMED] Order-flow "numbers" (volume, delta, heat map, OI) must support the direction; weak numbers = skip or keep size small; adds only on strong volume.**
- Evidence: 26 Nov L0547 ~0:25:07 trade only when volume comes ("big players trading"); 4 Dec L0164–0166 ~0:09:00 a sweep without selling volume is not confirmed; 8 Dec L0065 ~0:03:45 "नंबर्स बेकार हैं मतलब वॉल्यूम्स आर नॉट गुड फॉर सेलर्स"; 8 Dec L0966 ~1:02:25 add only on solid sell volume ("half confirmed"); 18 Dec L0624–0629 ~0:38:30 no signal = no power, no volume, no delta.
- Stated vs observed: skips for weak numbers — 27 Nov L1234 (BTC double bottom ignored), 4Dec-P1 (poor sell volume, L0795–0800), 9Dec-#4 (volume too low), 26 Nov L1601. Volume/order flow named as a reason in only ~5 taken trades (25Nov-T1, 30Nov-#2, 1Dec-#2, 11Dec-#2 delta flip, 13Dec-#2 trapped buyers).
- Inference: what "numbers" means is not fully settled — he links it to volume/delta, but the data source is never shown. UNCERTAIN detail; logged as an open question.

**R9.4 [CONFIRMED] (buys) A double bottom / W is required before buying** ("W = buyers tried twice"); never buy at a mere support.
- Evidence: 1 Dec L0284–0287 ~0:14:27 "पहला डब्ल्यू बनाएगा तो बाय करूंगा"; 16 Dec L0574 ~0:35:01 "इस सपोर्ट पे मैं बाय नहीं कर सकता… डबल बॉटम देखूंगा"; 16 Dec L0627 ~0:38:06; 18 Dec L1039–1041 ~1:05:19.
- Stated vs observed: W/double bottom present in **2 of 10** longs (8Dec-#2 swept both bottoms; 16Dec-#2 1m double bottom). Absent or not described in 1Dec-#1, #2, 2Dec-T1, T2, 11Dec-#1, #2, 16Dec-#1, #3a.
- Inference: shorts need only a failed candle (R8.1); buys are held to a stricter, stated standard ("buying the first sign of reversal works less often", 1 Dec L0288–0305) that he does not apply consistently.

**R9.5 [CONFIRMED] Confirmation quality sets size: graded in stars; 4-star = base size, 5-star = double / add.**
- Evidence: 11 Dec pt2 L0546–0551 ~0:36:58 "फोर स्टार क्वालिटी ट्रेड… फाइव स्टार आई विल डबल द नंबर"; 17 Dec L1068 ~0:59:30 4-star, won't add; 17 Dec L1100 ~1:01:10 add 5 lots only on double confirmation; 29 Nov L0129–0137 ~0:07:06 sweep + supply touch = big lots, straight fall = normal lots.
- Stated vs observed: 17Dec-#4 — he says he won't add (L1068) and the add plan is cancelled (L1244), then says "क्वांटिटी भी बढ़ा दी थी" (L1345); conflict unresolved.

**R9.6 [CONFIRMED] Cross-asset confirmation (NQ ↔ BTC, sometimes gold).**
- Evidence: 10 Dec L0571 ~0:38:26 NQ gives double confirmation for BTC; 17 Dec L0640 ~0:36:41; 18 Dec L0662–0665 ~0:40:54 nothing in gold with confirmation, but BTC/NQ low break gives a trade; 25 Nov L2339–2341 NQ low break used as a trigger for BTC (25Nov-T3).
- Stated vs observed: 16 Dec L0557 ~0:34:04 "ट्रेड लेने के बाद कोरिलेशन नहीं देखना चाहिए" — correlation is for entry only, not management.

**R9.7 [UNCERTAIN] "Double confirmation" for public calls = candle close then the next candle's open.**
- Evidence: 6 Dec L1122–1131 ~0:46:25 (one stream, crude recap). Reason UNCERTAIN: one stream, one example, and it lost (L1134–1138). Confirm with more streams where he waits for the next open.

---

---

## 10. Stop-loss placement

**One line:** Hard SL in the platform at entry; default placement is **the high of the trigger candle (sells) / its low (buys)**, or just beyond the sweep wick / recent swing, plus a buffer of about $1 + spread on gold; he wants small SLs and takes size from the SL, skipping trades where the logical SL is too big.

**R10.1 [CONFIRMED] Every trade gets a hard SL in the platform ("सिस्टम पे एसएल") immediately.**
- Evidence: 1 Dec L0396–0397 ~0:20:17 "तुरंत स्टॉप लॉस सिस्टम पर डालना है। ट्रेडिंग का सबसे पहला रूल"; 2 Dec L2903–2905 ~2:44:17 "100% स्टॉप लॉस प्लेसमेंट"; 26 Nov L0924 ~0:42:52 "विदाउट स्टॉप लॉस मैं ट्रेड नहीं करता"; 29 Nov L1113–1117 ~1:03:20; 13 Dec L1027–1031 ~0:52:15.
- Stated vs observed: broken in 1 of 47 — 18Dec-#1 NQ, "स्टॉप लॉस लगाना भूल" (forgot; placed later), 18 Dec L0158–0162 ~0:09:09. 10 Dec CPI order was planned with no SL ("total account blow trade", L1099) but never filled. Self-contradiction: 30 Nov L0557 ~0:31:15 "मेरे 92 93% ट्रेड्स में एसएल लगा है" vs "100%" on 2 Dec.

**R10.2 [CONFIRMED] Default SL = the trigger candle's extreme** (sell on break of the green candle's low → SL at the green or current/red candle's high; buy → entry candle's low). "If I say nothing else, that is always the SL."
- Evidence: 10 Dec L1654–1665 ~1:55:44 "ग्रीन का हाई या… करंट कैंडल का हाई एसएल लगेगा… रेड का हाई एसएल बनेगा"; 4 Dec L0712–0721 ~0:42:56 SL at the trigger candle high, not above the whole swing; 1 Dec L1212–1215 ~1:02:57 SL at the low of the entry green candle; 30 Nov L1121 ~1:02:23 SL above the green candle's high.
- Stated vs observed: used in ≥10 trades — 25Nov-T3, 30Nov-#2, #3 (5m candle high), 1Dec-#1, #2, 2Dec-T4, 4Dec-T1, T2, 8Dec-#3 (final), 13Dec-#2.

**R10.3 [CONFIRMED] Alternative/structural SL = just beyond the sweep wick, the most recent turning-point swing, the right shoulder, or the OB/FVG — not beyond the whole structure.**
- Evidence: 13 Dec L0919–0946 ~0:46:38 "टर्निंग पॉइंट ढूंढा करो… रिसेंटली ये टर्निंग पॉइंट है"; 17 Dec L1707 ~1:35:33 "स्विंग हाई इज योर स्टॉप लॉस"; 14 Dec L0681–0691 ~0:51:48 slightly above the right wing, "पूरा उसके ऊपर लगाने की जरूरत नहीं"; 2 Dec L966–968 ~0:55:06 slightly below the sweep wick; 16 Dec L0472 ~0:28:59 below the 1m/5m FVG (NQ).
- Stated vs observed: structural placement in ≥13 trades — 2Dec-T1 (below OB), T2, 9Dec-#5, 11Dec-#2, 13Dec-#1, 14Dec-#1, 16Dec-#1, #2, #3a, 17Dec-#2, #3, 27Nov-#1 (above the $10 zone), 27Nov-#2 (just above the 1m breakdown).

**R10.4 [CONFIRMED] (gold, CFD) Add a buffer beyond the wick: about $1 plus the broker's spread**, so the SL is not "hunted".
- Evidence: 17 Dec L1421 ~1:19:31 "$1 और स्प्रेड का नंबर सेट करके रखो" (spread "2.2" SUSPECT vs 0.2 at L2133); 17 Dec L2133 ~1:59:44 SL ~$5 + $0.20–0.22 spread; 13 Dec L2583–2591 ~2:09:24 $11 spread on BTC CFD, check each broker; 25 Nov L1535 ~1:13:36 above the wicks + spread; 11 Dec pt2 L0396 "एक डॉलर और… स्पेस" (garbled).

**R10.5 [CONFIRMED] Prefer a small SL; size is derived from the SL (small SL → big lots; big SL → small lots or skip).** SL is set by structure, never by capital.
- Evidence: 13 Dec L2233–2248 ~1:52:22 "SL का कोई रिलेशन थोड़ी ना… कैपिटल से… बड़ा स्टॉप लॉस… क्वांटिटी कम"; 14 Dec L0889–0899 ~1:06:48 precise entries → small SL → bigger size; 2 Dec L438–440 ~0:24:20 big lots only with a small SL; 25 Nov L2593 ~2:05:33 small SL so he raised size; 29 Nov L2108–2111 big SL forced small size.
- Stated vs observed: skips for an SL he judged too big — 25 Nov L1463 (NQ 200 pts), L2433 (gold $10–12), 26 Nov L0717, 4 Dec L1560, 8 Dec L1390 ($15), 9 Dec L1002 (BTC 400), L1089, 16Dec-P4 (L1185), 18 Dec L0855, L0946 ($7, 1:1). Stated vs observed on size of "small": 4 Dec L0113 "8, 10, 15, 9 का स्टॉप लॉस तो लेते ही नहीं" and 8 Dec L0060 "$5 feels big", yet 27Nov-#1 SL sat above a $10 zone (L0270) and 18 Dec L0958 a $7 SL was "OK".
- Typical distances he states (price distance, not account $): gold $2–$7 (26 Nov L1097 $2, L1680 $2.66; 17 Dec L2133 ~$5; 18 Dec L0958 $7); BTC $48–$300 / 100–180 points (27 Nov L0474 $78; 29 Nov L0167 $250, L0628 170–180 pts; 13 Dec L1050 $50, L0626 100–150 pts; "$50 is nothing in BTC", 29 Nov L2714); NQ: 200 points is too big (25 Nov L1463). Account-$ risk figures ($1,700–$28,000) are SUSPECT as distances and are not used.

**R10.6 [CONFIRMED] Give the SL "space" at entry; tighten later** (contradicts "very small SL" talk).
- Evidence: 25 Nov L1398 ~1:06:48 "शुरू में… स्पेस अच्छा दिया करो बाद में ट्रेल"; 27 Nov L0365 ~0:17:17 tight SLs cause repeated stop-outs; 9 Dec L1775 ~2:08:21 lesson: SL was too tight, should have given space; 11 Dec pt2 L1610–1613 ~1:51:27 under the wick so a sweep doesn't stop him "the mistake I make every day".
- Stated vs observed: same week also "बी रेडी टू टेक स्मॉल एसएल" (26 Nov L0834) and "मेरे स्टॉप लॉस बहुत छोटे होते हैं" (29 Nov L2472). Inference: "small" comes from a precise entry; "space" is the buffer beyond the wick. Not a contradiction once read that way, but he does not say it.

**R10.7 [UNCERTAIN] Direction/instrument differences in SL size.**
- Longs need a bigger SL (16 Dec L0823–0826 ~0:50:38 "लॉन्ग साइड में… स्टॉप लॉस बड़ा रखना जरूरी"). One stream; 16Dec-#2 shown RR 1:1.12 with that wide SL. UNCERTAIN.
- Crude needs big SLs (6 Dec L1110–1111); not traded live.
- Pre-event NQ trade: SL below the body (16 Dec L0480 ~0:29:38); 16Dec-#1 SL hit.

---

---

## 11. Stop-loss management

**One line:** Stated system: don't touch the trade, move to breakeven only after structure confirms (new low / level break / ~50% of target), trail loosely behind candles or levels with space, never widen risk, never close by hand; in practice he moves to BE on volume, time or stress, tightens early, widens SLs in ~6 trades and closes by hand in ≥11.

**R11.1 [CONFIRMED] Never close a trade by hand; exit only via the platform SL, TP or trailing stop.**
- Evidence: 17 Dec L2539–2541 ~2:24:21 "मेरे रूल में लिखा हुआ है नेवर कट विद हैंड"; 27 Nov L0674 ~0:31:38 "उसको ना सिस्टम को काटने दो"; 29 Nov L1121–1137 ~1:03:44; 11 Dec pt2 L1782–1787 ~2:03:39 "सिस्टम से ऑर्डर को निकालने दो"; 18 Dec L1117–1134 ~1:10:04.
- Stated vs observed: broken in **≥11 of 47** — manual exits in 25Nov-T1 ("डन बुक कर देता हूं"), 25Nov-T3 (cut on Exness), 27Nov-#1, 29Nov-#3 (small original position closed by hand, L1089), 30Nov-#2, 1Dec-#2, 2Dec-T2, 2Dec-T3 ("बंद करो"), 16Dec-#2 (mouse press), 17Dec-#3 ("बंद करो, बुक कर लो", L2011 — same stream as the L2539 rule), 18Dec-#3. Unclear: 4Dec-T3, 10Dec-#3.

**R11.2 [CONFIRMED] Never widen the risk after entry; only manage the profit side.**
- Evidence: 2 Dec L1118–1120 ~1:04:03 "रिस्क में छेड़छाड़… नहीं। प्रॉफिट में छेड़छाड़ करना चाहिए"; 27 Nov L2581 ~2:03:58 "स्टॉप लॉस बड़ा किया हूं। नहीं करना चाहिए".
- Stated vs observed: SL widened after entry in **6 of 47** — 25Nov-T2 (risk 6000→6800, then SL hit), 27Nov-#1 (L0360), 27Nov-#3 (admitted), 8Dec-#3 ("3000→4000", then exact "5"; SL hit), 11Dec-#2 ($3000 → ~5400 under the wick), 16Dec-#2 ("रिस्क बढ़ा देता हूं", L0766). 16 Dec L0905: he also moved the SL back from BE to below a big candle.

**R11.3 [CONFIRMED] Move to breakeven only after structure confirms** — for shorts a new low / low break / the whole zone broken (buys: the high breaks), or about 50% of target; not right after entry. "BE" means just beyond the OB/entry with spread space, not the exact entry ("चीप मत करो" = don't be cheap).
- Evidence: 25 Nov L1492 ~1:11:26 "जब ये पूरा ज़ोन तोड़ेगा तब मैं इसको ब्रेक इवन करूंगा"; 26 Nov L0869 ~0:40:02; 1 Dec L0938–0944 ~0:48:25 "हाई तोड़ेगा तो… ब्रेक इवन करूंगा"; 14 Dec L0768–0770 ~0:58:11 "नया लो बनेगा तो ब्रेक इवन के पास"; 27 Nov L0808 ~0:38:27 BE at 50% of target with spread space; 2 Dec L1099–1108 ~1:02:51 BE = below the OB, "चीप मत करो"; 17 Dec L2320 ~2:11:16 "चीप ब्रेक इवन नहीं".
- Stated vs observed: BE/risk-free moves seen in ~20 trades (25Nov-T3, 26Nov-#1, 27Nov-#1, #2, 29Nov-#5, 30Nov-#1, #3, 2Dec-T2, T3, T4, 4Dec-T2, 8Dec-#1, 10Dec-#3, 11Dec-#2, 13Dec-#2, 16Dec-#2, 17Dec-#1, #6, 18Dec-#1; 29Nov-#6 one account, unclear). Trigger not structural in ≥7: 27Nov-#2 (2 min before US open, L2150), 29Nov-#5 ("weekend stress", L2183), 30Nov-#3 (moved before the low broke — "मेरे से गलती हुई", L1646), 2Dec-T2 (sell volume appeared, L1066), 4Dec-T2 (volume "could push either way", L1392), 13Dec-#2 (night-time stress, L2532–2545; volume numbers, L2829), 11Dec-#2 (refused BE at L1675, then "पैसा तो नहीं जाने दे सकते", L1746). Stopped at BE/cost in 7: 25Nov-T3 (part), 26Nov-#1, 29Nov-#5, 4Dec-T2, 8Dec-#1, 11Dec-#2, 13Dec-#2. He blames BE for lost winners: 8 Dec L1072, L1700 ("BE बंद ही कर दूं क्या लाइव में"), 11 Dec pt2 L1675–1683 (BE saves 4k but can cost a 15–20k run).
- R11.3a [UNCERTAIN] No BE on small/scalp trades (30 Nov L0431 ~0:24:19). One stream.

**R11.4 [CONFIRMED] Trail loosely, behind structure, with space; never "cheap"/tight trailing.** Trail units he names: 5m candles; two 1m candles back (SL at that candle's high for a short); the recent red/rejection candle; new lower highs; a marked line or FVG. Book on a very big candle in your favour.
- Evidence: 29 Nov L2950–2960 ~2:47:40 "दो कैंडल ट्रेल करेंगे… वी विल बुक ऑन अ वेरी बिग रेड कैंडल"; 27 Nov L2073 ~1:39:54 trail 5m candles; 13 Dec L2688–2695 ~2:14:32 "टाइट ट्रेलिंग नहीं करनी है, लूज़ ट्रेलिंग"; 18 Dec L0170–0173 ~0:09:54 trailing every candle is too tight; 14 Dec L1231–1233 "चीप ट्रेलिंग मत करो"; 29 Nov L2553–2562 ~2:25:28 over-trailing is his repeated mistake since starting YouTube live.
- Stated vs observed: exited on a trailing stop in ~9 trades (29Nov-#3, #6, 30Nov-#1, 1Dec-#1 Exness leg, 2Dec-T4 remainder, 10Dec-#2 part, 10Dec-#3 Exness, 17Dec-#1, 18Dec-#1). Self-admitted too-tight trailing/tightening: 10Dec-#3 ("just because of cheap trailing", L1889), 30Nov-#3 (L1646), 8Dec-#3 (halved SL then reverted, L2071), 6 Dec recap L0995–1001 (stopped on the trail, then price ran). On 17 Dec he says "ट्रेलिंग किल्स योर ट्रेड" (L1203) and "नो ट्रेलिंग एनीवेअर" (L1231–1233), then trails 17Dec-#3 to the white line and a system SL at 26756 (L1923–1938) and exits 17Dec-#1 on a trail.
- **R11.4a [CONFIRMED] (BTC) Don't trail BTC tightly — its pullbacks are wild; gold is different.** 27 Nov L1687–1700 ~1:21:19 (says he wrote this in his journal); 27 Nov L0948; 30 Nov L1519 ~1:23:55 "$64 कुछ भी नहीं" refuses to tighten. Observed consistent in 27Nov-#2 and 30Nov-#3 (until the early move at L1646).

**R11.5 [CONFIRMED] Don't touch a running trade early; a small-SL trade gets the full SL, no trailing.**
- Evidence: 1 Dec L0242–0247 ~0:12:24 "ट्रेड मैं छूता नहीं हूं ट्रेड लेने के बाद"; 29 Nov L0801–0804 ~0:46:14 could tighten but won't; 8 Dec L2007 ~2:07:56 "छोटा ही एसएल है क्या ही ट्रेल करूं… पूरा एसएल देते हैं"; 17 Dec L1175 ~1:05:27 "विनिंग ट्रेड को छेड़ना नहीं चाहिए".
- Stated vs observed: SL tightened right after entry in 4Dec-T1 ("touch", then first SL hit), 4Dec-T3 (reduced at once); exception he states himself: tighten if the trade doesn't move at once (1 Dec L0414–0419).

**R11.6 [CONFIRMED] Adding (pyramiding) goes with a tighter SL; main position risk removed before pyramids.**
- Evidence: 2 Dec L1669 ~1:35:06 "क्वांटिटी बढ़ाएंगे स्टॉप लॉस छोटा करेंगे… यही मैनेजमेंट है"; 26 Nov L1092 ~0:50:25 tightened after adding lots; 27 Nov L2236 ~1:47:41 main quantity risk removed, pyramid quantities still at risk; 11 Dec pt2 L1378 SL below the FVG if he adds.
- Stated vs observed: adds executed in only 3–4 trades (26Nov-#1 three adds with SL tightened; 27Nov-#2 +5 lots; 29Nov-#3 re-entry with bigger size; 17Dec-#4 claimed but conflicting). Planned adds not executed in ≥8 (2Dec-T2, T3, 8Dec-#1, #3, 11Dec-#2, 13Dec-#2, 14Dec-#1, 17Dec-#2).

**R11.7 [CONFIRMED] Re-entry after a stop hunt: allowed once, counts as the same trade, needs a fresh trigger (new low / failed candle / below the line), else close the day.**
- Evidence: 9 Dec L1716–1725 ~2:04:07 "स्वीप करके निकाला है… रीएंटर कर सकता हूं… एक बार एंटर करूंगा… वाइट लाइन के नीचे"; 9 Dec L1737 ~2:05:43 "इट्स नॉट अ न्यू ट्रेड"; 16 Dec (sec3 #3b) "सेम ट्रेड है"; 14 Dec L0813–0826 re-entry "with a very small SL" if the hunt candle fails.
- Stated vs observed: 5 re-entries — 29Nov-#3 (after red candle, bigger size; exited in profit on trail), 9Dec-#5 (hunted again, 2nd SL), 16Dec-#3b (likely SL; "two NQ trades, close the day"), 17Dec-#5 (out: "गोल्ड हमको निकाल दिया"), 18Dec-#2 (TP hit at VWAP). 1 re-entry planned and not taken: 14Dec-#1a ("फिर मैंने नहीं किया", L0984). "Once only" respected in all 5 observed.

---

---

## 12. Targets, RR and partial booking

**One line:** Targets are the next liquidity pool (heat map), round number, day high/low, recent swing, OB/FVG/support zone (VWAP for NQ); he states a minimum RR that drifts from 1:1.5–1:2 to "never below 1:3", prefers an open TP and trailing, and says he never takes partials — but books at TP, books by hand, and splits exits across accounts.

**R12.1 [CONFIRMED] Targets = the next liquidity / structure level, not a fixed distance.** Successive targets: big-candle low → OB → round number; or heat-map liquidity, day high/low, recent lows.
- Evidence: 29 Nov L2502–2516 ~2:22:35 first target big-candle low, then OB, then 60,000; 29 Nov L0968–0981 ~0:55:30 successive OBs and supports, "ट्रेडिंग में लालच जरूरी है" (greed is necessary); 8 Dec L1745 ~1:51:18 heat-map high liquidity as target; 30 Nov L0538 day low as TP; 6 Dec L0453–0459 FRVP high-volume zones as targets.
- Stated vs observed: TP reached at the named liquidity/level in 25Nov-T1 (3430 liquidity, L1636), 27Nov-#2 (liquidity "$200 below… perfect touch", L2449), 29Nov-#5 (60,000 round number), 18Dec-#2 (NQ VWAP).
- By instrument: gold intraday $10–20 in December (29 Nov L0473–0476 $10–15 then trail; 14 Dec L1072–1080 "$15, $10, $20 depending"), occasionally $30–40 (8 Dec L2087 ≥$30; 18 Dec L0991 $40, "510" SUSPECT); BTC $500–1,000 on a $250 SL / 300–500 points (29 Nov L0167, L0637, L2242); NQ 50–100 points or VWAP (18 Dec L0155, L0087; 16 Dec L0465 "100 पॉइंट").

**R12.2 [CONFIRMED] Minimum RR — stated, but the stated number changes.**
- Evidence (chronological): 25 Nov L0054 ~0:02:17 "रिस्क रिवॉर्ड फिक्स होता है 1:1.5 या 1:2"; 27 Nov L0485 ~0:22:34 BTC "थ्री तो मिनिमम है"; 30 Nov L0198 ~0:10:44 "हम लोग 1:4 1:5 ट्रेडर्स हैं"; 1 Dec L0964–0970 ~0:49:52 "1 4 एट लीस्ट देन यू आर अ ट्रेडर"; 13 Dec L1050–1060 ~0:53:21 "थ्री के नीचे ट्रेड नहीं करता मैं… 1:3 मिनिमम… इज़ द किंग"; 17 Dec L2129 ~1:59:31 "एटलीस्ट 1.5 का और टू का".
- Tiered version (two streams): beginners exit at 1:1.5, regular traders 1:2, "to trade like me" minimum 1:3 (13 Dec L2402–2417 ~2:00:37; 14 Dec L0734–0742 ~0:55:48).
- Stated vs observed (his own RR statements, not verified): of ~25 taken trades with an RR mentioned, **~11 were planned or settled below 1:3** — 26Nov-#1 (1:2 first), 26Nov-#2 (1.8), 29Nov-#3 (~1:2.6), 30Nov-#1 (1:2), 30Nov-#2 (1:2), 4Dec-T2 (RR 2 set), 13Dec-#2 (TP at 1:2), 16Dec-#2 (1:1.12 shown), 17Dec-#4 (1:1.5, ~1:1.52), 17Dec-#6 (1.5–2, book at 1:1.5), 18Dec-#3 ("1:1 for me"). ≥1:3 planned/claimed in ~14 (25Nov-T3, T4, 27Nov-#1, #2, 29Nov-#6, 1Dec-#1, #2, 2Dec-T1, T2, T4, 8Dec-#3, 13Dec-#1, 17Dec-#1, #2).
- R12.2a [CONFIRMED] Exception: counter-trend trades, or selling at the day's low, are planned at 1:2 only (25 Nov L0789 ~0:37:36; 30 Nov L1128 ~1:02:48; 16 Dec L0668 gold in a bearish market "1:2 तो एक्सपेक्ट कर ही सकता हूं"). Consistent with 30Nov-#2.

**R12.3 [CONFIRMED] Keep the TP open (no TP order); hold winners beyond the planned target; SL is the only order.** New traders may set a TP.
- Evidence: 8 Dec L0775 ~0:50:22 "टीपी बिल्कुल नहीं लगाना कभी लाइफ में। हां नया ट्रेडर है लगा ले"; 27 Nov L0396 ~0:18:43 "टीपी भाई हमेशा ओपन रहेगा"; 2 Dec L469–481 ~0:26:09 "ट्रेडिंग टीपी हमेशा ओपन रखो"; 13 Dec L1083–1094 ~0:54:55 "I never exit early… hold my winners more than TP"; 29 Nov L2502–2516 "कोई टीपी नहीं होता। एसएल होता है".
- Stated vs observed: a TP was set or booked at a fixed level in ≥7 trades — 26Nov-#1 ("टीपी लगा रहा हूं", L0861), 30Nov-#1 (fixed 1:2), 1Dec-#1 (auto-booked on one account, L0602), 10Dec-#3 ("TP भी सेट है", L1774), 13Dec-#2 (1:2 TP), 17Dec-#4 ("TP here… manage by hand", L0987), 18Dec-#2 (VWAP). Opposite rule on 17–18 Dec: "जैसे वो टीपी टच हुआ यू हैव टू बुक" (17 Dec L2672 ~2:32:01); "टीपी हिट हो गया है, होशियारी नहीं मारता" (18 Dec L1310 ~1:22:16). He also pulled a TP further as it approached and says that cost him (30 Nov L0711, L0766).
- Inference: TP handling seems tied to account and day: TP orders on the smaller accounts, open/trailed on the main account (1 Dec, 2 Dec), but 10 Dec is the reverse (Exness booked, other trailed). UNCERTAIN.

**R12.4 [CONFIRMED] "Never take partial exits — trail your profits."**
- Evidence: 2 Dec L2015–2020 ~1:54:41 "पार्शियल एग्जिट… प्लीज भाई ये सब दूर रहो… नेवर एग्जिट पार्शियल ट्रेल योर प्रॉफिट्स"; 13 Dec L1167–1170 ~0:59:08 mocks people who exit half out of fear.
- Stated vs observed: partial or account-split exits in **8 of 47** — 25Nov-T3 (part cut on Exness, part BE), 27Nov-#2 (reduced at US open, L2363), 1Dec-#1 (one account TP, other trailed), 2Dec-T2 ($1,000 booked on Superior, L1312), 2Dec-T3 (staged "48 44" booking, L1730), 2Dec-T4 (booked on one account, rest trailed), 10Dec-#2 (Exness booked, other trailed), 16Dec-#2 (second piece booked, L0963). Three of these are on 2 Dec, the day he stated the rule.

**R12.5 [UNCERTAIN] Who books vs who holds.**
- Beginners/"trading for money" book at the TP; experienced/"trading for process" hold (27 Nov L1819 ~1:27:53; 16 Dec L0914 ~0:56:26; 2 Dec L1187). Small accounts: book small RR until the account grows (16 Dec L1378 ~1:26:28 "100 से जब तक… 1:1… 1.5… बुक करते जाओ").
- Big lot → trail/hold; normal lot → book (25 Nov L1079–1087, read from his flight journal). One stream; not testable from sec3 because lot sizes are mostly not stated.

**R12.6 [CONFIRMED] At ~50% of the target, reduce the SL (halve risk or BE).**
- Evidence: 29 Nov L1455–1457 ~1:22:55 "50% हुआ छोटा करेंगे अपने एसएल को"; 27 Nov L0808 ~0:38:27 BE at 50% of target; 13 Dec L0437–0442 recap "बस 50% हुआ स्टॉप लॉस छोटा करें"; 13 Dec L2532–2545 "आधा कर लो" (halve it).
- Stated vs observed: applied in 27Nov-#1, 13Dec-#2; considered and declined in 30Nov-#1 (L0418, L0431 "no BE on small trades").

---

---

## 13. Position sizing

**One-line answer:** He sizes from a fixed money risk and the SL distance (lots are an output of a risk calculator, not an input), states his own risk only as raw $ amounts (no % for himself), gives viewers % rules (1–2 %, up to 5 % on small capital), and keeps his real size on a separate, largely hidden "risky" account whose deposited balance is itself the risk.

**R13.1 [CONFIRMED]** Decide the money you can lose → place the SL at the structural level → let the calculator set the lots; a wider SL means fewer lots, a tighter SL more lots. Leverage and lot count are irrelevant.
- Evidence: "आई डोंट बिलीव इन लॉट साइज। आई डोंट बिलीव इन लिवरेज" (1 Dec L1117 ~0:57:53); trade 2 sized with "रिस्क कैलकुलेटर फॉर्म ... सिर्फ $5,000 रिस्क" (1 Dec L0863–L0877 ~0:44:35); "द राइट क्वेश्चन इज ... 100 डॉलर का रिस्क ... 1.6 लॉट ... लेवरेज ... 1:300" — leverage doesn't matter, loss must equal the $ risk (13 Dec L2281–L2293 ~1:54:50); "लेवरेज ये सब सोचना बंद कर दो ... लॉस होगा तो कितना पैसा उड़ेगा" (29 Nov L2409 ~2:17:02); "स्टॉप लॉस के नंबर छोटे होंगे तो क्वांटिटी ज्यादा आएगी" (14 Dec L0896 ~1:07:20); "स्टॉप लॉस थोड़ा बड़ा था। इसलिए पांच लॉट मारा हूं, नहीं तो ... 10 ... 15-20 लॉट" (17 Dec L1015 ~0:56:37); "ब्रेकआउट ट्रेड में स्टॉप लॉस बड़े मिलते हैं तो ... क्वांटिटी छोटी" (4 Dec L0434 ~0:25:44); "एक ट्रेड पहले से डिसाइड कर लेता हूं कितना रिस्क लूंगा" (17 Dec L2085 ~1:56:58).
- Calculators named: boomingbulls.com risk calculator (gold, NQ, BTC, EUR) by account balance (29 Nov L0222–L0227 ~0:12:40); broker "risk calculator / one-click form" capped at 10 lots per click (13 Dec L0969–L0977 ~0:49:15; 9 Dec L1554 ~1:53:11 "10 ही लगा सकते हैं तो दो बार 10"); Market Genius app lot calculator (25 Nov, sec1).
- Stated vs observed: calculator use seen in 3 streams (1 Dec T2; 13 Dec BTC #1 + two demos; 18 Dec gold "तीन हजार डॉलर का रिस्क ... 20 लॉट", L1248–L1253 ~1:18:09). Execution slips: 13 Dec #1 fired by "मेरे से बटन दब गया" (accidental press) and showed only "$500–600" risk vs $3,000 planned (L0993–L0997 ~0:50:33); 26 Nov T2 "पांच पांच के बदले लॉट भी डबल लग गए" (L1705 ~1:18:35); 27 Nov BTC "दब गया था बटन ... 20 लॉट" (L0472 ~0:21:56). 3 accidental-size events in 3 streams.
- Inference: the sizing input is always a $ amount, never a % of his own equity.

**R13.2 [CONFIRMED]** Own risk is stated per trade in raw dollars; he gives no % of capital for himself.
- Evidence (raw, all SUSPECT for units unless noted): "पांच-पांच हज़ार, छह-छह हज़ार ... 10-10 हज़ार" as his usual risk (11 Dec pt2 L0559–L0561 ~0:38:03); 25 Nov BTC T2 "6000 का रिस्क ... 6800 कर दिया" and gold T4 "3452 पे डालूंगा एसएल ... 28 हजार डॉलर" (sec3, 25 Nov L2086, L2589 ~2:05:26); 27 Nov gold T3 "$10,000 का रिस्क" (L2575); 29 Nov BTC #6 "12,300 का लॉस" vs "$1,000 का स्टॉप लॉस" vs "$52 का एसएल" (L2277 ~2:09:20; L2643 ~2:30:36; L2281); 1 Dec "4000 ... 2000" on two accounts (L0437 ~0:22:23); 4 Dec T1 "$10,000 का एस आएगा पहला" then tightened (sec3 L0227–L0236); 11 Dec pt2 T2 "$3000" → "5400 का रिस्क" (sec3 L1334, L1369); 13 Dec "$3000" planned / "500–600" shown / "हज़ार ही गया" (L1209 ~1:01:16); 16 Dec NQ "$1000 → $1300" then "1500 ... 2000 का लॉस" with slippage (L0412 ~0:25:06; L0497 ~0:30:33); 18 Dec NQ "5000 का रिस्क ... स्टार्टिंग में तो 20 का" and gold "$3,000" then "$6,000" (L1248, L1273 ~1:19:46).
- Implied cap: scrolling his statement, "10 के ऊपर लॉस नहीं है ... एक बार 10,000 पार किया" (1 Dec L1005–L1024 ~0:51:47) — shown as evidence, not stated as a rule.
- Stated vs observed: within single trades the risk figure changes 2–4 times in 6 of 9 trades where he names one (25 Nov T2, 29 Nov #6, 11 Dec T2, 13 Dec #1/#2, 16 Dec NQ #1, 18 Dec gold).
- Inference: typical spoken risk band is roughly "1k–10k" per trade on the shown accounts, with outliers (25 Nov "28 हजार"). Units unresolved.

**R13.3 [CONFIRMED]** Real size lives on a "risky" Exness account funded with a limited amount; that deposit is treated as the risk (sometimes with no SL); the account shown on stream (Zuperior/"Superior") carries viewer-sized lots.
- Evidence: "एक्सेस में मैं लिमिटेड पैसे डालता हूं। आज मैंने $33,000 डाले थे" (25 Nov L2094 ~1:41:47); "33,000 डॉलर डाले हुए थे ... कोई एसएल नहीं था। पूरा 33 रिस्क किया था" (25 Nov L2519–L2525 ~2:01:54, verified); "अपन अपने मात्र $20,000 रखें अकाउंट में हमेशा 20 30 ... उतना ही मेरा रिस्क होता है" (16 Dec L1010 ~1:02:36); "एक्स नेस में ... एक डॉलर का डेढ़ डॉलर का एसएल मिलता है तो ही मैं घुसता हूं ... पूरा 20 को रिस्क करता हूं" (17 Dec L2208 ~2:04:16); "बड़े लॉट जो मैं मारता हूं वो मैं दिखाता नहीं" / Superior shows viewer-appropriate size (2 Dec L1778–L1787); doesn't show 200-lot trades because viewers would copy (25 Nov L2052–L2055 ~1:39:42).
- Stated vs observed: R13.1 (system SL, $-risk) vs this mode ("कोई एसएल नहीं था") — the two coexist; 25 Nov T1 showed 5+5 lots on the visible account while 40 lots were on Exness (sec3 25 Nov T1).
- Inference: lot sizes seen on screen do not represent his total exposure; any lot-based replication of his trades is unreliable.

**R13.4 [CONFIRMED — advice to viewers, not his own practice]** Risk per trade as % of capital: 1–2 % for big capital, up to ~5 % for small "tuition-fee" capital; on prop accounts keep a tighter personal limit than the firm's.
- Evidence: "बड़ा कैपिटल है तो फिर 1% 2% ... छोटा कैपिटल ... ट्यूशन फीस वाला ... 5% आरपीटी" (9 Dec L1123 ~1:22:43); $650 account: 10 % = $60, suggests ~5 % ≈ $30 (25 Nov L2163–L2180 ~1:45:26); $1,000 account → "50 के ऊपर का ना रिस्क नहीं लेना", calculator sets 0.49/0.45 lots (13 Dec L2002–L2017 ~1:40:46); $100 → "$5 का रिस्क", 2 trades/day (16 Dec L1373 ~1:26:05; "$57" SUSPECT); prop 3 % limit → "तुम दो रखना" (26 Nov L0284 ~0:13:18).
- Inference: 13 Dec $50 on $1,000 = 5 %, consistent with the 9 Dec ceiling; he never states this % about himself.

**R13.5 [CONFIRMED — for VIP/system signals only]** Followers of his VIP (Market Genius) signals should use one fixed lot size (1 lot big capital / 0.1 small / 0.01 smaller) because system SLs fall in a narrow range and arrive late.
- Evidence: "एक लॉट बड़े कैपिटल वाले के लिए छोटे वाले के लिए o लॉट और छोटे वाले के लिए 0.01 लॉट लॉट फिक्स" (29 Nov L1503–L1515 ~1:26:01, verified; "o" = 0.1, caption); "कंसिस्टेंट लॉट साइज रखो ... 0.01" / "डोंट चेंज योर लॉट साइजिंग" (30 Nov L1211 ~1:07:02; L1452).
- Stated vs observed: contradicts R13.1 ("I don't believe in lot size") — he separates discretionary live trades (risk-based) from system signals (fixed lot).

**R13.6 [CONFIRMED]** Size up only at the A+ location / highest-quality setup; size down for low-quality, counter-strength, breakout, scalp, low-target, holiday, event or post-break conditions.
- Evidence: "ऊपर से मिले तो अपन क्वांटिटी ज्यादा लगाएंगे" (25 Nov L0523 ~0:25:17); "ये वाला एरिया। यहां पे मैं दबा के क्वांटिटी डालता" (27 Nov L0228 ~0:10:36); big lots on sweep + supply, normal lots otherwise (29 Nov L0132–L0139 ~0:07:15); "अभी इसको पांच रख रहा हूँ बिकॉज़ फोर स्टार ... फाइव स्टार आई विल डबल" (11 Dec pt2 L0546–L0553 ~0:36:58); scalp "छोटी क्वांटिटी ... फन के लिए" (30 Nov L0187 ~0:10:02); "सेलिंग का देख के ... कम क्वांटिटी" (1 Dec L0142 ~0:07:12); US closed → "बहुत कम क्वांटिटी" (26 Nov L0518 ~0:23:40); event trades "छोटे-मोटे लॉट्स में" (4 Dec L0051 ~0:02:27); "क्वांटिटी छोटी रखना ब्रेकआउट ट्रेड है" (11 Dec pt2 L1331 ~1:31:19); after a break "ज्यादा लॉट ओवर नहीं बढ़ा रहा" (25 Nov L1324 ~1:03:20).
- Stated vs observed: 26 Nov "very low quantity today" vs trade 1 built to 10 lots / ~"$2000" risk (L0978, L1090) and trade 2 doubled by mistake. 1 of ~6 checkable cases broken.

**R13.7 [CONFIRMED (stated); observed broken once]** After a big winning trade, the next trade risks about one-tenth of that profit.
- Evidence: "1.5 लाख बनाया और फिर इसे 10 रिस्क किया ... हमेशा नंबर 10 गुना कम रखता हूं" (27 Nov L2597–L2602 ~2:04:36, verified); "एक 70000 कमाया, 10 को रिस्क कर दिया" and "नोबडी इस गोना रिस्क मोर देन 1/th ऑफ योर प्रॉफिट" (30 Nov L1408 ~1:17:51; L1420 ~1:18:26 — fraction garbled, SUSPECT).
- Stated vs observed: 25 Nov gold T4 (after BTC/gold wins): raw "रिस्क 1 लाख कमाया है तो 30-40 हजार डॉलर और रिस्क" with SL "28 हजार डॉलर" (sec3 25 Nov T4) — far above one-tenth as spoken. 1 of 3 cases broken.

**R13.8 [UNCERTAIN — usual lot numbers, raw]** Stated "usual" sizes: "10, 15, 20, 30, 50" (27 Nov L0218 ~0:10:04); "मैं हमेशा 10 से ट्रेड करता हूं" (17 Dec L1098 ~1:01:02, verified); gold "10 ... 30", BTC "20 ... 50 ... 70" (11 Dec pt1 L0316–L0333 ~0:18:41); "डबल लॉट रहते हैं मेरे। यूजली" (2 Dec L1303 ~1:14:46).
- Observed lots (raw, SUSPECT units): 25 Nov gold 5+5 shown / 40 Exness / T4 60; 26 Nov 10 (+10+10 error); 27 Nov gold 5, BTC 20→~35; 29 Nov BTC 15; 1 Dec 10 planned; 2 Dec "40 ... प्लान था 80"; 4 Dec "10" (unit unclear); 8 Dec 10; 10 Dec "30-30" Exness; 11 Dec 5; 13 Dec BTC 10; 14 Dec "5" (absent in duplicate, SUSPECT); 16 Dec gold 10; 17 Dec gold 5; 18 Dec NQ 40, gold 20.
- Why UNCERTAIN: lot = unknown contract; R13.1 says lots are an output. Would confirm: broker/contract named on screen.

**R13.9 [UNCERTAIN — contradictory]** Leverage: "क्यों नहीं मैं पूरा लेवरेज ले लेता 2000 ... 1500 ... 1000" — never full leverage (27 Nov L0629 ~0:29:26) vs "मैं कम से कम मेरे पूरा ओवर लेवरेज लेता हूं" (25 Nov L2052–L2055 ~1:39:42). 1 statement each way; R13.1 makes leverage irrelevant to sizing.

**R13.10 [CONFIRMED — capital-level advice]** Event/gamble trades: keep in the account only what you are ready to lose; small capital → demo equal to planned real capital, Superior under $10k, or a prop firm; never all-in.
- Evidence: "जितने का ट्रेड लेना है उतना ही पैसा रखना इवेंट ट्रेडिंग" (10 Dec L0981 ~1:07:59) and he cut the account "15 रखा है 70 था" for the CPI attempt (10 Dec L1072 ~1:14:25); "ये अकाउंट में उतना पैसा रखो जितने का तुमको लेने का मन है" (16 Dec L0455 ~0:28:00); demo balance = real capital (27 Nov L1544 ~1:14:29); "अंटिल यू आर बिलो $10,000 यू कैन ट्रेड इन सुपीरियर" (8 Dec L0363 ~0:23:34); "कम पैसे को पूरा दबा के गैंबल" no (8 Dec L1052 ~1:07:48); small capital → prop firm (16 Dec L1354 ~1:24:52).

---

---

## 14. Scaling in and out

**One-line answer:** He plans pyramid adds (usually +5 lots, one SL above all) only on confirmation — a new low break for shorts, or a rejection/hold at the level or FVG on a pullback — but most planned adds were never filled; scaling out is done mainly by account (book the big/Exness account at TP, trail the other), and re-entries after a stop are called "the same trade".

**R14.1 [CONFIRMED (stated); observed mostly unexecuted]** Add only after confirmation: for shorts, a break of the new low (or a red-candle conversion), or price returning to the level/FVG and rejecting; never add after an extended move; keep one SL above all units.
- Evidence: "मैं क्वांटिटी बढ़ाऊंगा अगर मार्केट इसका लो तोड़ेगा" (25 Nov L1354 ~1:04:52); "एक और लॉट बढ़ाया जाएगा लो टूटेगा तो ... स्टॉप लॉस तो उसके ऊपर ही आएगा" (25 Nov L2281 ~1:50:51); "नेवर डू क्वांटिटी ऐड लाइक दिस ... ओनली ऐड ... व्हेन इट इज़ कमिंग हियर एंड स्टार्टिंग गोइंग डाउन" (29 Nov L0860–L0869 ~0:49:31); "ग्रीन कैंडल का लो टूटेगा तो क्वांटिटी डालना है सेल का और फिर पूरे स्टॉप लॉस के ऊपर रख देंगे" (8 Dec L2211 ~2:19:43); "पुल बैक लेगा तो बढ़ाऊंगा ... फेयर वैल्यू गैप ... अगर उस पे सपोर्ट लिया" (11 Dec pt2 L1371–L1377 ~1:34:05); add plan cancelled once the FVG broke (14 Dec L0797–L0803 ~1:00:21); "गोल्ड पे ना मैं क्वांटिटी बढ़ाऊंगा अगर ये लो तोड़ेगा ... अगर हाई ब्रीच हो गया तो नहीं" (17 Dec L1238 ~1:09:10); add only with "सॉलिड वॉल्यूम" (8 Dec L0966 ~1:02:25); add on good volume at low break (29 Nov L3134 ~2:58:12).
- Stated vs observed: adds **executed** in 5 streams — 25 Nov T1 (5 then 5 at entry, L1292 ~1:01:47), 26 Nov T1 ("तीन बार लॉट बढ़ाया" while tightening SL, L1118 ~0:51:29), 27 Nov BTC (+5 lots, L1030 ~0:49:29), 29 Nov #3 (closed small, re-entered bigger after a pin rejection, L1087–L1095 ~1:01:58), 13 Dec #1 (one-click top-up, amount unknown, L1011 ~0:51:27). Adds **planned but not filled / cancelled** in ≥9 cases: 25 Nov T1 (L1516), 27 Nov BTC new-low add (L2231), 2 Dec T2 (L1017–L1019) and T3 ("40 लॉट ही ले पाया ... 80", L1713), 8 Dec #1 and #3 (not confirmed), 11 Dec T2 (L1400 ~1:36:13), 14 Dec (FVG broke), 17 Dec gold (L1244 "प्लान अभी कैंसिल"), 18 Dec ("काश क्वांटिटी बढ़ाने का मौका", L0134 ~0:07:39). 17 Dec "क्वांटिटी भी बढ़ा दी थी" (L1345 ~1:15:09) conflicts with his own cancellation → UNCLEAR.
- Inference: the add rule is real as intent; in practice the base position usually is the whole position.

**R14.2 [CONFIRMED (habit)]** Pyramid increments are fixed chunks, usually +5 lots (sometimes +10), called "pyramiding".
- Evidence: "पांच-पांच करके बढ़ाएंगे ... 15 लॉट और बढ़ाऊंगा" (25 Nov L2205–L2213 ~1:47:32); "वी कैन ऐड फाइव मोर लॉट्स" (27 Nov L1030 ~0:49:29) and "पिरामिड क्वांटिटीज़" (27 Nov L2238 ~1:47:47); "थोड़ा पांच लॉट और बढ़ाऊंगा" / "पांच लॉट और ऐड किया जाएगा" (2 Dec L988 ~0:56:13; L2802 ~2:38:31); "10 लॉट और बढ़ाऊंगा" (8 Dec L0977 ~1:03:12); 17 Dec gold +5 on double confirmation (sec3 17 Dec #4).

**R14.3 [UNCERTAIN — 1 stream]** Once the main quantity is risk-free, only the pyramid units stay at risk ("main-quantity risk removed, pyramids at risk", 27 Nov L2236–L2239). Would confirm: same statement in another stream.

**R14.4 [UNCERTAIN — 1 stream each]** No add while emotionally shaken — "इमोशनली थोड़ा सा हिला हुआ हूं तो क्यों बढ़ाऊं" (11 Dec pt2 L1505–L1508 ~1:43:50); viewers should enter only when he adds — "मेरी क्वांटिटी बढ़ाने पे ही ट्रेड लेना" (8 Dec L0966 ~1:02:25); first unit on the breakout, second on the FVG tap (11 Dec pt2 L1386–L1389 ~1:35:15).

**R14.5 [CONFIRMED (applied in 3+ streams)]** Scale out by account: take TP / book on one account (often the bigger Exness size), trail the rest on the other account.
- Evidence: 1 Dec T1 TP auto-booked on Zuperior, Exness leg trailed (L0679–L0680 ~0:35:25; L0813 ~0:41:56); 2 Dec T4 booked on one account, remainder trailed out (sec3 2 Dec T4, L2878–L2880 ~2:42:55); 10 Dec #2 big account booked "क्योंकि इवेंट का टाइम है", small account held (L1528 ~1:46:29; L1558 ~1:48:46); 2 Dec T3 booked in parts "48 44 ... 44 एक और बुक" (L1730–L1733, SUSPECT numbers); 16 Dec second gold piece closed separately "बुक कर लेते हैं 7,000" (L0962 ~0:59:34); 27 Nov BTC reduced at US open (L2363 ~1:53:39).
- Stated vs observed: he criticises "आधा पार्शियल क्वांटिटी एग्जिट" (13 Dec L1169 ~0:59:15) yet partial exits appear in ≥5 streams.

**R14.6 [CONFIRMED (applied in 3+ streams)]** After an SL hunt or a trailing stop-out, re-enter the same idea and count it as "the same trade".
- Evidence: 9 Dec gold sell re-entered after the hunt, "same trade" (L1716–L1741; sec3 9 Dec #5); 16 Dec NQ "सेम ट्रेड है … कोई नया ट्रेड नहीं" (sec3 16 Dec #3b, L1572); 18 Dec NQ "ट्रेलिंग में निकाला, दोबारा एंटर किया" (L0820–L0824 ~0:51:16); 17 Dec gold #5 after the hunt (sec3 L1448–L1459); 6 Dec recap "फिर से बाय किया था" (L1002).
- Stated vs observed: "अगर एग्जिट कर दिए हो ना दोबारा एंटर मत करना" (27 Nov L0871 ~0:41:28) — contradicted by re-entries in 5 streams. Relevant to item 15 counting (9 Dec).

**R14.7 [UNCERTAIN]** Split entries for sizing: two fills because the RPT calculation finished after the first click (29 Nov L1460–L1469 ~1:23:14); two sell clicks with two separate SLs (17 Dec L2121 ~1:59:02). 2 cases, different reasons.

---

---

## 15. Max trades, daily loss limit, stop-trading rule

**One-line answer:** He pre-plans a maximum number of stop-losses per day (2, sometimes 3; "3" once he trades both NQ and gold), allows "one more try" after the first SL, does not count breakevens, aims for 1–3 trades a day, and ends with a shutdown ritual (PC off, broker kill switch, PC lock); no numeric daily loss limit in $ or % is ever stated for himself.

**R15.1 [CONFIRMED]** Before trading, fix the day's maximum number of SLs (2 normally; up to 3; 3 across assets once NQ is added); 2 for viewers.
- Evidence: "हमेशा अपन मैक्स दो एसएल का प्लान करते हैं" (25 Nov L0324 ~0:15:15); "टुडे वी आर प्लानिंग फॉर थ्री एसएल्स" (27 Nov L0379 ~0:18:00); "तीन एसएल मैक्सिमम का प्लान बना के आओ ... तुम्हारे लेवल पे ... दो पे करो" (2 Dec L319–L331 ~0:17:38); "तीन एसएल हो गया टोटल दिन बंद कर देंगे। दो एसएल हो गया शायद दिन बंद" (2 Dec L832–L838 ~0:47:18, verified); "अपना तीन एसएल का रूल है" (8 Dec L1679–L1681 ~1:47:16, verified); "टू स्टॉप लॉस का प्लान" (9 Dec L0148 ~0:10:20); "अब से तीन एसएल का प्लान ... क्योंकि अभी नैस्डैक भी" (18 Dec L0102–L0110 ~0:05:59).
- Stated vs observed: see table. Highest SL count observed in one day: 2 (8 Dec, 9 Dec) or 3 (16 Dec, 17 Dec — one SL each UNCLEAR). No day clearly exceeded 3.

**R15.2 [CONFIRMED]** After the first SL, one more try; if that also stops out, close the day.
- Evidence: "एसएल हिट होगा तो एक बार और ट्राई करेंगे" (25 Nov L1298 ~1:02:02); "एक अगर यह ले जाएगा एक और ट्राई करूंगा। फिर दिन बंद" (2 Dec L655–L661 ~0:37:09); "इसमें एसएल हिट होता है तो ... दिन बंद" (4 Dec L0271–L0274 ~0:15:40); "दिन बंद कर दो भाई दो बार ट्राई करके" (9 Dec L0584 ~0:43:58); "एक ट्राई और करेंगे ... उसमें एसएल है दिन बंद ... आई विल फॉलो दिस एवरी डे" (14 Dec L0783–L0787 ~0:59:21); "दिन बंद कर दो अगर दूसरा एसएल हुआ तो ... ना कंप्यूटर, ना मोबाइल" (11 Dec pt2 L0979–L0986 ~1:06:49).
- Stated vs observed: 9 Dec he tightened to "ओनली वन एसएल डे" (L1642–L1643 ~1:58:55, verified) then re-entered after the first SL (R14.6) and took a second — broke the revised limit, kept the original 2-SL plan. 14 Dec stricter: stopped after 1 SL.

**R15.3 [CONFIRMED (stated); applied inconsistently]** A breakeven exit is not an SL and frees another trade.
- Evidence: "अभी तक एक ब्रेक इवन और एक एसएल हुआ है तो आई कैन ट्रेड" (8 Dec L1679–L1681 ~1:47:16); "अपना ब्रेक इवन हुआ। लॉस नहीं हुआ ... तो अपन एक ट्रेड और बना सकते हैं" (4 Dec L1458–L1460 ~1:30:28).
- Stated vs observed: 26 Nov he stopped after BE + SL as if two SLs (L1717 ~1:19:04); 11 Dec pt2 "ब्रेक इवन पे भी बंद करूंगा" (L1764 ~2:02:27). 2 streams apply it, 2 do the opposite.

**R15.4 [CONFIRMED]** Trade few: 1–3 trades a day; no overtrading, including after a profitable day.
- Evidence: "मैं दिन के 10 ट्रेड नहीं करता मैं दिन के दो तीन ट्रेड करता हूं" (2 Dec L1078–L1080 ~1:01:32); "एक या दो मैक्स तीन ट्रेड बस" (14 Dec L1126–L1128 ~1:24:23); "दो ट्रेड कर लिया। बढ़िया प्रॉफिट हो गया। क्यों ओवर ट्रेडिंग करूंगा" (1 Dec L1047–L1050 ~0:54:02); "प्रॉफिट में भी ओवर ट्रेडिंग नहीं करनी चाहिए" (17 Dec L2746 ~2:36:18); "जस्ट टेक वन ट्रेड" (29 Nov L1232–L1235 ~1:10:02); NQ "दिन के दो ट्रेड्स" (17 Dec L0889 ~0:50:12).
- Stated vs observed: days with more own trades than his stated 2–3: 25 Nov (4), 2 Dec (4), 17 Dec (6); 29 Nov 3 trades vs "one trade". "Last trade" declared and then another taken in 5 streams: 25 Nov (L2218 → L2557), 27 Nov ("दैट्स इट फॉर द डे" L2484 → FOMO T3, admitted L2616 ~2:05:30), 29 Nov (L2097 → L2221), 4 Dec (L1160 → T3), 8 Dec (L1612 → reopened L1651).

**R15.5 [CONFIRMED]** Stop ritual: once the limit is used (or the day is done), shut the PC, press the broker kill switch, no broker login/charts on mobile; he has also built a PC lock (2/8/12/24 h).
- Evidence: "स्टॉप लॉस हिट कर देंगे ... पीसी मेरा शट डाउन ... मेरे मोबाइल में अकाउंट्स लॉग इन ही नहीं है" (25 Nov L2635 ~2:07:43); kill switch pressed (25 Nov L2643 ~2:08:12; 2 Dec L2952–L2956 ~2:46:55); "किल स्विच नाम का बटन ... इसको दबा दिया करो" (27 Nov L1159 ~0:55:45); "ज़ुपीरियन में किल स्विच ... पीसी के लिए भी किल स्विच … 12 घंटे" (17 Dec L1622 ~1:30:31); "मैं पीसी लॉक करूंगा मेरा 24 घंटे के लिए" (17 Dec L2564 ~2:25:44); "मैं तो पीसी लॉक कर दिया था" (18 Dec L0282 ~0:16:46); "मोबाइल से ट्रेड करना छोड़ दिया है" (30 Nov L2090 ~1:55:23).

**R15.6 [CONFIRMED]** Stop when mental energy / "emotional capital" is gone, even before the SL count is reached.
- Evidence: "कभी भी एनर्जी डन हो जाती है तो ... दिन बंद करना है" (26 Nov L1708 ~1:18:44); "तीन स्टॉप लॉस का प्लान किया था ... बट मैं दो में रुक जाऊंगा आज ... इमोशनल कैपिटल कम हो गया" (4 Dec L1160–L1167 ~1:11:11); "थर्ड स्टॉप लॉस ... मेरा इमोशनल कैपिटल खत्म हो जाएगा। मैं चौथा नहीं लूंगा" (25 Nov L2684–L2699 ~2:10:10, verified); "तीसरा स्टॉप लॉस लेंगे तो मूड खराब हो जाएगा" (4 Dec L1627 ~1:40:46).

**R15.7 [CONFIRMED]** Also stop after a strong win / when greed appears.
- Evidence: "काश 3 करोड़ कमा लेता" → shut computer (27 Nov L2639 ~2:06:41); "50,000 लेके खुशी से मैं अपना कंप्यूटर बंद करूंगा। बिल्कुल दूसरा शॉर्ट ट्रेड नहीं ढूंढूंगा" (29 Nov L3190 ~3:01:16); "ओवर ट्रेड ... लाइव बंद करके मैं कंप्यूटर बंद करूंगा" (30 Nov L2084 ~1:55:00); "ये मेरे को निकाले तो 75 हजार ले लें और बंद करें" (18 Dec L1323 ~1:23:06).

**R15.8 [UNCERTAIN — no numeric own limit]** Daily loss limit in $ or %: **unknown — not settled by transcripts.** Proxies he states: (a) account balance as the day's risk — Exness funded with only "$33,000" (25 Nov L2094) / "$20,000 ... 20 30" (16 Dec L1010); "मेरे दिन का अकाउंट बैलेंस रिफिल नहीं होगा, मैं गोल्ड में ट्रेड नहीं लूंगा" (17 Dec L1691–L1694 ~1:34:35, verified); (b) a session $ budget — "3 हज़ार का रिस्क था, हज़ार ही गया है ... दो और बचा है" (13 Dec L1209–L1218 ~1:01:16); (c) "कल जितना प्रॉफिट बनाया था उससे ज्यादा लॉस ... दिन बंद करने का हिम्मत" (2 Dec L304–L314 ~0:16:38); (d) "हफ्ते में जो रिस्क करना है बना के बैठते हैं" (29 Nov L0812 ~0:46:53, no figure); (e) viewer/prop: keep 2 % under a 3 % firm limit (26 Nov L0284), "मैक्स डेली 3% ... थ्री के ऊपर कभी" (8 Dec L0464 ~0:30:21). Would settle: a stated $/% figure for his own accounts.

**R15.9 [UNCERTAIN — 1 stream, repeated 3×]** With two assets, the second asset is gated by the first: gold only after the NQ trade profits and "refills" the day's balance; if NQ stops out, day closed.
- Evidence: 17 Dec L1581 ~1:28:12; L1691 ~1:34:35; L1862 ~1:44:13 "माय रिस्क मैनेजमेंट विल नॉट अलाउ". 18 Dec allocates SLs per asset ("दो-दो एसएल दोनों एसेट्स में", L0601–L0607 ~0:37:11, garbled).
- Stated vs observed (17 Dec): he had already taken and lost gold #4 and #5 before this gate was stated; then took gold #6 "for you" after the NQ win (sec3 17 Dec #6).

**R15.10 [CONFIRMED]** After a losing streak or a loss that damages psychology, take days off (2–4) and journal. Cross-ref R18.12.
- Evidence: "तीन दिन से लूजिंग स्ट्रीक ... ब्रेक लेना है ... दो-तीन दिन चिल करो" (8 Dec L0118 ~0:07:13; whether about himself or viewers UNCLEAR); "यू शुड टेक अ ब्रेक फॉर थ्री फोर डेज़ … जर्नल" (17 Dec L0495 ~0:28:25); "उसका एक ही तरीका है ब्रेक लेना ... लिखो चीजें जर्नल में" (18 Dec L0614–L0623 ~0:37:54).
- Stated vs observed: no break observed in the corpus window (streams on 8, 9, 10, 11 Dec despite "दो दिन की लूजिंग स्ट्रीक टूटी" on 10 Dec, L1801 ~2:06:12).

**Per-stream table** (own taken trades only; recaps, viewer, VIP/system and demo trades excluded; outcomes from sec3 as stated by him)

| date | own trades taken | SLs | breakevens | stated daily limit that day | did he stop per his rule? |
|---|---|---|---|---|---|
| 25 Nov | 4 (gold T1, BTC T2, BTC T3, gold T4) | 1 (T2) | 1 partial (T3: part BE, part cut in profit) | max 2 SLs (L0324 ~0:15:15); one more try after SL (L1298); stop after 3rd SL (L2684–L2699) | SL limit not reached. Broke own "last trade" call (T3 declared last L2218 ~1:48:11, then T4 L2557). T4 still open at end; kill switch pressed (L2643). |
| 26 Nov | 2 (gold sells) | 1 (T2) | 1 (T1; later called a small loss "850", SUSPECT) | 2–3 scalps (L0938 ~0:43:32); T2 = last (L1674) | Yes — stopped after BE + SL (L1717 ~1:19:04). |
| 27 Nov | 3 (gold T1, BTC T2, gold T3) | 1 probable (T3, outcome UNCERTAIN) | 0 | plan 3 SLs / 3 trades (L0379 ~0:18:00) | Within the 3-trade plan, but broke "that's it for the day" (L2484 ~1:59:19) with a FOMO trade (L2616); stopped after it (L2612). |
| 29 Nov (BTC) | 3 (#3 with hand-close + bigger re-entry, #5, #6) | 0 | 1 (#5, "-472" SUSPECT) | one trade (L0019 ~0:00:42; L1232 ~1:10:02) | No — 3 trades vs 1; #5 called "last of the night" (L2097 ~2:00:01) then #6 (L2221). Stopped after #6 (L3213 ~3:02:32). |
| 30 Nov | 3 (gold scalp "extra", gold, BTC) + 1 UNCLEAR at start | 0 | 0 (scalp SL at BE, then trailed out in profit) | 3 SLs; 3 trades = 1 extra + 2 real (L0162 ~0:08:30; L0192 ~0:10:21) | Yes — stopped after BTC profit (L1845 ~1:42:33; L2084). |
| 1 Dec | 2 (gold longs) | 0 | 0 | "if stopped, close day" (L0787 ~0:40:38) | Yes — stopped after 2 winners (L1047 ~0:54:02). |
| 2 Dec | 4 (BTC T1, gold T2–T4) + T0 BTC pre-stream (UNCLEAR) | 1 (T1) | 0 (T4 remainder trailed out) | 3-SL plan, normally max 2 (L655–L661); 2–3 trades/day (L1078) | SL limit not reached; 4 trades > stated 2–3 (his tally "चौथा ट्रेड ... एक एसएल और दो टीपी", L2907 ~2:44:33). Kill switch at end (L2952). |
| 4 Dec (NFP) | 3 (gold shorts) | 1 (T1) | 1 (T2) | 3 SLs, "will stop at 2 today" (L1160 ~1:11:11) | Partly — T2 called last (L1160), T3 taken because BE "is not a loss" (L1458); T3 cut to avoid a 3rd SL (L1627). Event day traded (item 16). |
| 6 Dec (weekend) | 0 | – | – | none | n/a (analysis/recap stream). |
| 8 Dec | 3 (gold sell, buy, sell) | 2 | 1 | "my rule is 3 SLs, BE not counted" (L1679–L1681 ~1:47:16) | Yes (within 3) — but trade 2 called last (L1612 ~1:43:08) then reopened (L1651 ~1:45:26); stopped after 2 SL + 1 BE (L2242 ~2:22:12). |
| 9 Dec (FOMC night) | 1 idea / 2 entries (gold sell, SL, re-entry "same trade", SL) | 2 | 0 | 2 SLs (L0148 ~0:10:20), revised to "only one SL today" (L1642 ~1:58:55) | No vs revised limit (second entry after first SL); yes vs original 2-SL plan. Stopped and closed PC (L1765 ~2:07:36). |
| 10 Dec (CPI) | 2 filled gold sells (+1 no-SL CPI order not filled) | 0 | 1 UNCLEAR (T3 BE, then Exness trailed out) | "only one [gamble] trade, then levels" (L1155 ~1:20:13); no numeric limit | Yes — stopped after two sells (L1880 ~2:11:52). |
| 11 Dec pt1+pt2 | 2 (gold longs, both in pt2) | 1 | 1 | close after 2nd SL (pt2 L0979 ~1:06:49); T2 = last (L1345 ~1:32:17) | Yes — closed after 1 SL + 1 BE (pt2 L1816 ~2:05:53). |
| 13 Dec (BTC) | 2 (+2 calculator demos excluded) | 1 | 1 | session budget "3 हज़ार" (L1209 ~1:01:16); "second trade = compromise" (L1253 ~1:03:24) | Mixed — took the second trade anyway; ended at BE within the stated budget. |
| 14 Dec | 1 (gold short) | 1 | 0 | 2 SLs / one more try (L0578, L0783), then "close after one SL" (L1552 ~1:52:28) | Yes, stricter — closed after 1 SL (L1671 ~2:00:55). |
| 16 Dec | 3–4 (NQ buy, gold buy, NQ buy + re-entry "same trade") | 2–3 (NQ #1, NQ 3a; 3b likely) | 0 | 3 SLs (L0447 ~0:27:25); "kicked out again → no more NQ" (L1600 ~1:39:13) | Yes — stopped NQ after the re-entry failed, citing overtrading (L1716 ~1:46:09). |
| 17 Dec | 6 (NQ ×3, gold ×3) | 3 (NQ #2, gold #4, gold #5 likely) | 0 | NQ 2 trades/day, 2 SL NQ + 2 gold (L0889 ~0:50:12); gold only after NQ refills balance (L1691) | Partly — 3 NQ trades vs stated 2; "today not technical, close" (L1573 ~1:27:40) reversed; gold #6 taken "for you" after NQ win. |
| 18 Dec | 3 (NQ short, NQ re-entry, gold short) | 0 | 0 (second-account leg of NQ #1 to BE) | 3-SL plan from now (L0102 ~0:05:59) | Yes — limit not reached; ended before US open after "75 हजार ले लें और बंद" (L1323). |

Counts: 17 of 18 trading sessions had own trades (6 Dec none). SL limit (as stated that morning) exceeded: 1 day (9 Dec, revised limit). Trade-count statement exceeded: 4 days (25 Nov, 29 Nov, 2 Dec, 17 Dec). "Last trade" broken: 5 days. Days stopped at or before the stated SL limit: all days where it was reached (8, 9 [original], 11, 14, 16 Dec).
Inference: the SL-count limit is the rule he keeps; the trade-count and "last trade" statements are the ones he breaks, mostly through re-entries and after breakevens.

---

---

## 16. News and event handling

**One-line answer:** He checks his own high-impact-only calendar (boomingbulls.com) every stream, says he never trades the release, ignores medium ("orange") events, and from 9 Dec adopted "no trading on any high-impact event day" — yet traded around NFP (4 Dec), FOMC day (9 Dec), CPI day incl. a no-SL gamble attempt (10 Dec) and retail sales (16 Dec), then skipped the 15 Dec event entirely.

**R16.1 [CONFIRMED]** Check the event calendar (his own site, high-impact only, with countdown) before/while trading.
- Evidence: "न्यूज़ है 7:00 बजे... 1 दिन 2 घंटे बाद न्यूज़ है" (30 Nov L0564 ~0:31:41); "boomingbuls.com खोलें ... एक दिन बाद इवेंट है पीएमआई" (2 Dec L484–L487 ~0:27:03); "कोई फॉरेक्स फैक्ट्री जाने का जरूरत नहीं ... सिर्फ हाई इंपैक्ट" (6 Dec L319–L330 ~0:12:34); "4 घंटे 47 मिनट 54 सेकंड्स के बाद हाई इंपैक्ट न्यूज़" (9 Dec L1171 ~1:26:11); 14 Dec L0082–L0099 ~0:05:44; 17 Dec L1614 ~1:30:03; 18 Dec L0359–L0372 ~0:21:54.

**R16.2 [CONFIRMED (stated); observed broken 3×]** Never trade the release or position before it: slippage beats the SL, technicals stop working, it is gambling.
- Evidence: "मैं कभी न्यूज़ ट्रेडिंग नहीं करता ... टोटल अवॉइड" (29 Nov L3075–L3089 ~2:54:51); "इवेंट पे कभी ट्रेड नहीं करना चाहिए... स्लिपेज" (30 Nov L2014 ~1:51:16); "इवेंट के टाइम पर ट्रेड करना मेरे नेचर में नहीं है" (4 Dec L0044 ~0:02:02); pre-positioning = "गैंबलिंग ... वो वाली चीज तो करनी नहीं है" (4 Dec L0331 ~0:19:12); "डोंट डू इवेंट ट्रेडिंग" (8 Dec L0213 ~0:13:32); "आई डोंट ट्रेड एफएमसी एनी न्यूज़ ... ना स्टॉप लॉस काम करेगा" (9 Dec L0493 ~0:36:57); "डेफिनेटली न्यूस ट्रेड डिसिप्लिन किलर है" (10 Dec L1029 ~1:11:30).
- Stated vs observed: 4 Dec T1 short entered ~10 min after NFP inside the spike (sec3 4 Dec T1, L0222 ~0:12:29) → SL; 10 Dec deliberate no-SL contrarian CPI sell "दिस इज प्योर टाइम पास गैंबलिंग" with balance cut to 15 of 70 — order failed to place (L0914 ~1:03:13; sec3 10 Dec #1); 16 Dec NQ pre-event "इवेंट टाइप का ट्रेड ... एक्स्ट्रा ट्रेड" (L0408 ~0:24:48) → SL.

**R16.3 [CONFIRMED (stated from 9 Dec); observed mixed]** From 9 Dec: no trading at all on a high-impact event day, even if the event is later; announce no-live days in advance.
- Evidence: "रूल बनाना पड़ गया ... इवेंट के दिन ट्रेड करना मेरे को बंद करना पड़ेगा भले इवेंट बाद में हो" (9 Dec L1743 ~2:06:05); "इवेंट के दिन अब से मैं ट्रेड करना बंद कर रहा हूं। जिस भी दिन हाई इंपैक्ट इवेंट होगा" (9 Dec L1803–L1806 ~2:10:19, verified); "अपन पहले से Telegram पे डाल देंगे" (10 Dec L0959 ~1:06:17); "अगली बार से इवेंट ट्रेड शून्य" (10 Dec L1475 ~1:42:46); Tuesday event → no live (13 Dec L0278–L0292 ~0:13:55); "मैं पर्सनली ट्रेड ही नहीं करूंगा कल, इवेंट के पहले भी, इवेंट में भी, इवेंट के बाद भी" (14 Dec L0192–L0196 ~0:14:22, verified).
- Stated vs observed: 10 Dec (CPI, the day after the rule) — traded before (attempt) and after; 15 Dec — no stream in the corpus (Inference: consistent with the announcement); 16 Dec retail-sales day — traded, after downgrading the event (R16.6). 1 kept, 2 broken.

**R16.4 [CONFIRMED]** Before an event: finish or exit open trades (or withdraw the money from the account), cut exposure, skip pre-event setups; expect sideways/fake moves before and SL hunts after.
- Evidence: "सीपीआई तक ट्रेड नहीं मिला तो पूरा सीपीआई देखने के बाद ... नहीं होगा तो ... अकाउंट से पूरे पैसे निकाल के होल्ड" (10 Dec L0423 ~0:27:46); "इवेंट के तो इवेंट के पहले ही अपन को एग्जिट करना पड़ेगा या पूरा पैसा निकालना" (10 Dec L0087 ~0:04:59); skipped a good PA buy "थोड़ी देर में इवेंट है" (10 Dec L0945 ~1:05:18); booked the big account "क्योंकि इवेंट का टाइम है" (10 Dec L1530 ~1:46:43); "न्यूज आने के पहले मार्केट बेकार, साइडवेज, नकली, न्यूज आने के बाद ... स्टॉप लॉस हंट" (14 Dec L0082–L0099); before event "सिर्फ रिवर्सल ट्रेडिंग ही मैं देखूंगा" (9 Dec L1115 ~1:22:15); "न्यूज़ तक कंसोलिडेटेड होगा" (11 Dec pt2 L0703 ~0:47:34); last 15 min pre-event clears the opposite side (16 Dec L0231 ~0:14:06); "अभी बाय नहीं करना जब तक इवेंट ख़त्म नहीं होता" (16 Dec L0362 ~0:22:15).

**R16.5 [UNCERTAIN — conflicting]** After the event: trading is allowed once it cools — "न्यूज के बाद तो फॉर श्योर ट्रेड करेंगे" (10 Dec L0988 ~1:08:24); "perhaps trade after the event" (13 Dec L0278) — vs "इवेंट के बाद भी" no trading (14 Dec L0195). Observed: 10 Dec post-CPI sells were taken and worked as he states (sec3 10 Dec #2, #3).

**R16.6 [CONFIRMED]** Medium-impact (orange) events are ignored; retail sales are "not big news".
- Evidence: "वो ऑरेंज है। येलो रेड नहीं है। डोंट केयर दैट न्यूज़" (4 Dec L0988 ~1:00:02); "मीडियम इंपैक्ट न्यूज़ से कोई फर्क नहीं पड़ता" (4 Dec L1483 ~1:31:54); "इट्स अ ऑरेंज इवेंट, डोंट केयर" (18 Dec L0359–L0372 ~0:21:54); "कोर रिटेल सेल्स ये कोई इतनी बड़ी न्यूज़ नहीं है" (16 Dec L0044 ~0:02:15); "ये इतना बड़ा इवेंट नहीं है कि तुम्हारा सिस्टम में स्टॉप लॉस ना लगे" (16 Dec L0453 ~0:27:51).

**R16.7 [CONFIRMED]** An unexplained, non-technical spike is assumed to be news: don't chase it; follow money management or stop for the instrument.
- Evidence: BTC spike "ये तो कुछ खतरनाक वाला न्यूज़ है" — didn't short into it (29 Nov L2073 ~1:58:53); "कोई न्यूज़ है... हमको सिर्फ अपना मनी मैनेजमेंट फॉलो करना" (8 Dec L0951 ~1:01:23); "मार्केट में न्यूज़-व्यूज़ कुछ है। डन विद गोल्ड" (17 Dec L1559, L1479 ~1:22:43).

**R16.8 [CONFIRMED]** Holidays and thin sessions: US holiday → low volume, small size, scalps/reversals, no NQ, no breakouts; Black Friday → no long move; 15–31 Dec holiday period → avoid swing, intraday OK.
- Evidence: "यूएस मार्केट बंद है तो वॉल्यूम कम है ... थोड़ा अलग तरीके से ट्रेड" (26 Nov L1132 ~0:52:13; L0518; topic17 L0176, L0538); "ब्लैक फ्राइडे ... इंस्टीटशंस आरेंट" (27 Nov L0313 ~0:14:41; L1906 ~1:32:06); "स्विंग ट्रेडर हो तो ... शायद ... अवॉइड" (29 Nov L0449 ~0:26:29); "अगर तुम स्विंग ट्रेडर हो तो सेंस नहीं बनता ... इंटरडे ... कर सकते हैं" (14 Dec L1066–L1080 ~1:19:46).

**R16.9 [UNCERTAIN]** Data reading: CPI above forecast = bearish gold, below = bullish (10 Dec L0800 ~0:55:19; values "3.1/3.7" SUSPECT); NFP "एक्चुअल -6 के फॉरकास्ट 92 ... डॉलर डाउन, गोल्ड अप" (4 Dec L0080 ~0:04:02, SUSPECT numbers) — but "price action over the news label" (4 Dec L1549 ~1:36:21; 8 Dec L0870 ~0:56:20; 2 Dec L1036 ~0:59:00 "न्यूज़ यूज़ तेल लेने गया"). He uses the reading as context only.

**Per-event table**

| date | event (as he names it) | what he said | what he did |
|---|---|---|---|
| 25 Nov | US data ("जीडीपी", already out) | read release time on calendar (L0021–L0035 ~0:00:42) | traded normally after it (4 trades). |
| 26 Nov | US Thanksgiving (holiday) | low volume, very small size, no NQ, no breakouts (L0018, L0518, L1132) | 2 small gold scalps; BE + SL. |
| 27 Nov | Black Friday (early close) | no big trend, no long move (L0313, L1906) | 3 trades; small gold size pre-US-open. |
| 29 Nov (Sun) | PMI (timer on site), Fed 9 Dec ahead | "never news-trade" (L3075–L3089); Fed: "deal with it then" (L0527) | BTC only; stayed out of a news spike (L2066–L2075). |
| 1 Dec | unnamed news "in 2 hours" | details on site (L0646 ~0:33:35) | finished both trades before it. |
| 2 Dec | PMI next day; lists FOMC/CPI/PPI dates (garbled) | "PMI next day, no problem" (L484); "न्यूज़ ... तेल लेने गया" (L1036) | traded 4. |
| 4 Dec | NFP (high) + 8:30 IST orange news | "not my nature" (L0044); pre-positioning = gambling (L0331); "इवेंट वाले दिन ट्रेड ... करता भी नहीं" (L0774); orange ignored (L0988) | T1 short ~10 min after release (SL), then 2 more; concluded "इवेंट वाला दिन बेकार" (L1630 ~1:40:56). |
| 8 Dec | next news "1 day 4 h", 00:30 | "डोंट डू इवेंट ट्रेडिंग" (L0213); suspected news → money management (L0951) | traded 3 (no event that day). |
| 9 Dec | FOMC / Fed rate, ~midnight IST | "won't trade FOMC" (L0241); reversals only pre-event (L1115); new rule: no trading on high-impact days (L1743, L1803) | traded gold before the event: 2 SLs; then announced the rule. |
| 10 Dec | CPI 19:00 IST | exit or withdraw before; no event trades (L0087, L0423); "pure gambling" (L0914) | skipped a good pre-CPI buy (L0945); attempted a no-SL CPI sell with reduced balance — order did not fill; 2 post-CPI sells; "next time zero" (L1475). |
| 11 Dec | none today; PPI on 15 Dec | "no news today ... consolidate till news" (pt2 L0703); "4 days, no hurry" (pt1 L0084) | traded 2. |
| 13–14 Dec | Tuesday 15 Dec event, 19:00 IST | no live, no trading before/during/after (13 Dec L0278; 14 Dec L0082, L0192) | — |
| 15 Dec | event day (PPI per 11 Dec) | — | no stream in the corpus (Inference: consistent with the plan). |
| 16 Dec | Core retail sales ~19:00 IST | "not big news" (L0044); "still trade carefully" (L0216); no buying till over (L0362) | NQ pre-event "event-type extra trade" → SL (L0408); gold + NQ after; "Fed, NFP, PPI, core retail सब हो गया" (L0745). |
| 17 Dec | event "one day later" | "everyone gambles on event day" (L2336) | traded 6; stopped gold on a news-like move (L1559). |
| 18 Dec | orange event in 2 h; Japan earthquake | orange ignored (L0359); earthquake affects yen/Japan stocks, not his assets (L1079 ~1:07:40) | traded 3; ended before US open. |

---

---

## 17. No-trade conditions

**One-line answer:** No trade unless price comes to his pre-marked level and gives his trigger with volume; he skips chasing (selling a straight fall or buying a top), mid-range chop, setups needing a large SL or poor RR, low-quality/no-volume signals, BTC longs, event days, and any day his own state (mood, energy, travel, setup) is off.

**R17.1 [CONFIRMED]** Don't chase: no selling into a straight fall / at the bottom, no buying at the top or after the move.
- Evidence: "एकदम गिरते मार्केट में ... $12 ... कैंडल कहां भाई तुम झेलोगे" (25 Nov L1025–L1031 ~0:49:02); "गोल्ड डायरेक्टली गिर रहा है। ट्रेड नहीं लूंगा" (26 Nov L0702 ~0:32:17); "बीटीसी ... फॉलिंग नाइफ ... कभी भी इसको बाय नहीं करना" (27 Nov L2439 ~1:57:16); "आई एम नॉट गना सेल इट सो लो, आई एम नॉट गना बाय इट सो हाई" (4 Dec L0898 ~0:54:30); "टॉप पे नहीं करता यार मैं ... रिवेंज ट्रेडिंग होती है" (8 Dec L0524 ~0:34:14); "फॉलिंग नाइफ बॉटम पे तो सेल नहीं करूंगा" (11 Dec pt2 L0389 ~0:25:58); "इतने टॉप पे तो बाय करूंगा नहीं" (17 Dec L1556 ~1:26:43); NQ short signal "फिर भी नहीं करूंगा ... बॉटम पे" (17 Dec L2151 ~2:00:48); also 30 Nov L1982, 2 Dec L1421, 9 Dec L0772, 10 Dec L0475, 14 Dec L1580, 16 Dec L0073/L1403, 18 Dec L0072 (late = let go). 15 streams.

**R17.2 [CONFIRMED]** Price must reach his level/area and react there; if it leaves without giving the entry, let it go.
- Evidence: "ना मिले डायरेक्टली गिर जाए जाने दो" (6 Dec L706 ~0:29:06); "गोल्ड में मेरे को लेवल पे मार्केट आएगा तो ही ट्रेड" (9 Dec L0158 ~0:11:05); breakout came without entry → nothing (9 Dec L0207 ~0:14:56); "यहीं से गिर गया तो मैं इस मूव को छोड़ दूंगा" (14 Dec L0937–L0945 ~1:10:17); "गोल्ड अगर पहले ही हाई मार देगा … मैं उसको जाने दूंगा" (17 Dec L0318 ~0:18:31); BTC sell only at the high (18 Dec L0403 ~0:24:39); "परफेक्ट लोकेशन पे ही सेल" (6 Dec L99 ~0:03:20).

**R17.3 [CONFIRMED]** Middle of the range / chop = sideline.
- Evidence: range centre = worst zone (26 Nov L0222 ~0:10:15); "इस पॉइंट पे मैं बाय भी नहीं ... साइड लाइन बैठना पड़ेगा" (30 Nov L0341 ~0:19:21); "आई डोंट वांट टू गिव एनी फ्रेश एंट्री हियर... चौ कर रहा है" (30 Nov L0527 ~0:29:29); no trades mid-range (9 Dec L0311 ~0:22:51); NQ "चॉप ना कर दे" (10 Dec L0186 ~0:11:51); "वी आर एंटरिंग अ वेरी चॉपी एरिया" (11 Dec pt2 L0777 ~0:52:42); "गोल्ड इज़ टोटली साइडवेज … अवॉइड" (16 Dec L1707 ~1:45:32).

**R17.4 [CONFIRMED]** Skip when the required SL is too large or the RR is poor.
- Evidence: 200-pt NQ SL → skip (25 Nov L1463 ~1:09:59); "$10-12 SL" → skip gold sell (25 Nov L2433 ~1:58:04); "शॉर्ट ट्रेड नहीं लिए ... बड़ा स्टॉप लॉस मिल जाता" (29 Nov L1839 ~1:45:22); "इतनी लंबी विक! इतना लंबा स्टॉप लॉस कौन लेगा" (11 Dec pt2 L1187 ~1:21:39); "$10 vs $6 SL" at the top (11 Dec pt1 L0222 ~0:12:42); "रिस्क रिवॉर्ड बहुत बेकार है" (16 Dec L1189 ~1:14:06); big SL + 1:1 RR → no (18 Dec L0946–L0960); BTC long RR 2.69 too low (9 Dec, sec3 #3).
- Stated vs observed: 11 Dec pt1 later planned a high-break long "भले $10 का टारगेट" with smaller size (sec4) — RR rule bent for a breakout (missed anyway).

**R17.5 [CONFIRMED]** No signal / no confirmation / low quality / no volume → no trade; better no trade than a loss; boredom is not a reason.
- Evidence: "गोल्ड भाई कोई सिग्नल नहीं दिया ... चिल बैठते हैं" (8 Dec L0291 ~0:18:34); "ट्रेड मैं तभी लूंगा अगर कुछ प्रॉपर सेटअप" (8 Dec L1665 ~1:46:18); "लो क्वालिटी ट्रेड लेने नहीं चाहिए" (9 Dec L0981 ~1:12:32); "ट्रेड में लॉस करने से अच्छा ट्रेड ही मत करो" (9 Dec L1041 ~1:16:59); "बोरियत के कारण सबसे ज्यादा लोग लॉस में" (9 Dec L1500 ~1:49:42); "लो क्वालिटी सेटअप" BTC not taken (10 Dec L1383 ~1:36:26); "नो सिग्नल टू बाय, नो सिग्नल टू सेल" (11 Dec pt2 L0767 ~0:51:58); "We don't do low quality trades" (13 Dec L1233 ~1:02:27); "इसमें वॉल्यूम्स नहीं, इसको छोड़ रहा हूं" (18 Dec L0655 ~0:40:26); liquidity equal both sides → "नो कन्फर्मेशन" (16 Dec L0318 ~0:19:42); low volume = big players absent (9 Dec L0947 ~1:10:04).

**R17.6 [CONFIRMED (stated); observed broken]** BTC: sells only, no longs for trading (long BTC = investment only).
- Evidence: "बिटकॉइन में जब सेल ट्रेड बने तो ही ट्रेड लो बाय वाले छोड़ दो" (27 Nov L1332 ~1:04:17); "ट्रेडिंग में कोई बाय नहीं करेगा बिटकॉइन" (30 Nov L1343 ~1:14:02); no BTC longs without full checklist (1 Dec L0307–L0313); "ट्रेडिंग के लिए बाय नहीं करना है। टोटल सेल बायस" (6 Dec L714–L716); no BTC buys for trading (14 Dec L1459–L1464).
- Stated vs observed: 2 Dec BTC long T1 (SL) and a pre-stream BTC long T0 (sec3 2 Dec). 1 stream broken.

**R17.7 [CONFIRMED]** Instrument/session skips: crude oil not for intraday (wicky); NQ skipped in opening chop, sweeps or holidays; gold before the US open is troublesome; weekends only at a perfect location, low momentum, no night low-volume entries.
- Evidence: crude "too wicky" (11 Dec pt1 L0113–L0120 ~0:06:21); crude 0/10 intraday (18 Dec L0931); US oil avoided (30 Nov L0922 ~0:51:24); NQ "बहुत स्वीप करता रहता है ... नॉट टुडे" (9 Dec L0471 ~0:35:14); NQ opening chop (2 Dec L2642–L2650); no NQ on holiday (26 Nov L0176); gold before US open troublesome (27 Nov L0661 ~0:31:00; L1612 ~1:17:43); weekend clear top only (29 Nov L0143–L0160); "फालतू रिस्क नहीं लेंगे वीकेंड को" (6 Dec L630–L632); "सैटरडे ... बहुत बड़े-बड़े मोमेंटम" not expected (13 Dec L0024 ~0:00:58); no new entry in night low-volume hours (13 Dec L2620–L2622).

**R17.8 [CONFIRMED (stated); observed broken]** Late breakout trades are usually skipped (or taken only small).
- Evidence: "अगर ब्रेकआउट ट्रेड होगा तो मैं शायद ना करूं" (4 Dec L0438 ~0:25:55); "इतने आगे ब्रेकआउट ट्रेड मैं करता नहीं हूं" (14 Dec L1330–L1336 ~1:37:22); no breakouts on holiday (26 Nov L0538 ~0:24:42).
- Stated vs observed: 11 Dec pt2 T2 was a breakout long above the 3750 round number (sec3); 8 Dec T2 buy on a 5-min close back above 3800. 2 cases.

**R17.9 [CONFIRMED]** No FOMO or late entries; a missed trade is not a reason to enter.
- Evidence: "मत तड़पड़ाओ। अगर बिटकॉइन में ट्रेड मिस हो गया। जाने दो" (29 Nov L1620–L1629 ~1:33:00); "फोमो ... यहां शॉट नहीं मारना चाहिए। सबसे गंदी जगह" (4 Dec L0871–L0879 ~0:52:44); "फोमो नहीं करना है, नहीं लेना है तो नहीं लेना है" (14 Dec L1415–L1419 ~1:43:13); "आई वुड मिस दिस वन बिकॉज़ वी आर लेट" (18 Dec L0072–L0077 ~0:04:05); an unactivated setup "मिस नहीं हुआ" (1 Dec L0248 ~0:12:45).
- Stated vs observed: 27 Nov gold T3 admitted FOMO (L2616 ~2:05:30).

**R17.10 [CONFIRMED]** Personal-state no-trade conditions: low mood/no scalping mood, psychology disagreeing, emotional shake, after travel, after drinking, with a loan, without his full multi-screen setup, on mobile.
- Evidence: skipped a good buy — "स्कैल्पिंग करने वाला मूड नहीं है" (4 Dec L0586–L0602 ~0:35:08); "बढ़िया टेक्निकल सेटअप है। बट साइकोलॉजी अग्री नहीं कर रही" (2 Dec L2114–L2118 ~2:00:16); grip lower after travel (25 Nov L0852 ~0:40:20); "अगर पिया हुआ होता तो मैं कभी ट्रेड नहीं करता" (13 Dec L2806 ~2:20:36); "लोन लेके तो कभी ट्रेडिंग नहीं करना चाहिए" (13 Dec L2155 ~1:48:45); "ये सेटअप चाहिए। इसके बिना मैं ट्रेड नहीं करूंगा" (8 Dec L1081 ~1:09:44); no TradingView on mobile (25 Nov L1443 ~1:09:00).

**R17.11 [CONFIRMED]** Event days and the minutes around a release: see item 16 (R16.2–R16.4).

**R17.12 [UNCERTAIN — 2 streams]** A huge impulsive candle cancels a pending plan: "$5000 की कैंडल बनी तो मैं सेल करने का प्लान छोड़ दूंगा" (29 Nov L1813 ~1:43:53); BTC long plan exited before entry on a big red candle (2 Dec L143–L152 ~0:07:49). Would confirm: a third instance.

**R17.13 [UNCERTAIN — contradicted]** No correlation trading — "BTC के साथ किसी का चार्ट नहीं देखना है" (8 Dec L0491 ~0:32:11; L0924) vs NQ used as the trigger/confirmation for BTC (25 Nov T3 L2339–L2341; 27 Nov L2289–L2291; 10 Dec BTC plan "NQ confirmation", sec3). 1 statement, 3 counter-cases.

---

---

## 18. Psychology rules

**One-line answer:** Process over money: always a hard SL on the platform, accept the loss before entry, never cut a trade by hand, no revenge or FOMO trades, trade what you see, protect "emotional capital" with a daily routine (meditation, sleep, gym, journaling) — with manual exits being the most frequently broken rule.

**R18.1 [CONFIRMED (stated); observed broken 3×]** The platform ("system") SL is everything; accept the loss before entering; outcome is not in your hands.
- Evidence: "सबसे पहला सीक्रेट कि तुम लोग का स्टॉप लॉस सिस्टम पे नहीं डलता ... एक्सीडेंट इज़ प्रीटी कॉमन" (27 Nov L0587 ~0:27:25); "ट्रेड लेके एक्सेप्ट करो कि लॉस होगा" (27 Nov L0626 ~0:29:13); "क्या मैं ये एक्सेप्ट कर सकता हूं ... जो भी ... आउटकम" (29 Nov L1147–L1150 ~1:05:12); "सिस्टम एसएल इज़ एवरीथिंग ... बिगेस्ट रूल ऑफ ट्रेडिंग" (1 Dec L0440 ~0:22:34); "सिस्टम का एसएल ही तुम्हारा सब कुछ है" (9 Dec L1669 ~2:00:55); no anxiety because SL always placed (9 Dec L1263 ~1:32:38); "दैट्स व्हाई स्टॉप लॉस एट सिस्टम" (17 Dec L0675 ~0:38:36).
- Stated vs observed: 25 Nov Exness "कोई एसएल नहीं था" (L2523 ~2:02:07, verified); 10 Dec CPI order with "कोई स्टॉप लॉस नहीं" by design (sec3 L1099); 18 Dec NQ #1 "स्टॉप लॉस लगाना भूल" at entry (sec3).

**R18.2 [CONFIRMED (stated); most-broken rule]** Never cut a running trade by hand; let the system SL/TP exit; don't tamper or "get clever".
- Evidence: "अपने हाथ से मत काटो" (27 Nov L0667 ~0:31:16); "हाथ से काटने वाला जो काम है गलत है, सिस्टम निकालेगा तो निकल जाएंगे" (30 Nov L0472 ~0:26:41); "टीपी के एसएल के पहले कभी नहीं काटना चाहिए" (8 Dec L1929 ~2:02:55); manual cutting → re-entry → overtrading (8 Dec L2037 ~2:09:45); "कभी भी समय से पहले एग्जिट नहीं करना है" (13 Dec L2779 ~2:19:17); "छेड़ता-छाड़ता नहीं है ट्रेड को, होशियारी नहीं देता" (17 Dec L1137 ~1:03:12); "ये जाएगा तो जाएगा, हाथ से नहीं काटूंगा ... मिलियन डॉलर हैबिट" (18 Dec L1100–L1118 ~1:08:47); "ट्रेड चल रहा है उसको नहीं छेड़ना है" (29 Nov L3008 ~2:51:03).
- Stated vs observed: manual exits in 7 streams — 27 Nov gold T1 booked by hand (sec3 L1855–L1879); 29 Nov small position closed by hand (L1089–L1091); 30 Nov T2 "कर लेता हूं" (L1278); 1 Dec T2 "अब बुक कर रहा हूं" (L0984); 2 Dec T2 ("आई विल कट द ट्रेड" L1316) and T3 ("सेल ट्रेड डर के निकल गया" L2137); 16 Dec gold closed by an accidental mouse press (L0956); 17 Dec NQ #3 "बंद करो, बुक कर लो" (L2011). He distinguishes booking at the TP level ("when TP is touched you have to book", 17 Dec L2672) — UNCLEAR whether that covers these exits. 10 Dec "आज से नहीं काटना यार मेरे को" (L1841 ~2:09:14) itself admits the habit.

**R18.3 [CONFIRMED]** No revenge trading; after a loss, shut down and come back with a fresh mindset; never compare with past trades or trade to recover losses.
- Evidence: "रिवेंज ट्रेड नहीं करते। तुम कट कर देते हो अपने लॉस को" (26 Nov L0984 ~0:45:34); "कभी भी लॉस रिकवर करने, पुराना रिवेंज लेने नहीं हमेशा नया फ्रेश माइंडसेट" (1 Dec L0951 ~0:49:11); "लर्न टू शट डाउन योर पीसी ... ओनली वन सॉल्यूशन" (11 Dec pt2 L0810 ~0:54:48); revenge → stop, leave the house, delete apps (14 Dec L1154–L1169 ~1:26:16); "लॉस रिकवर करने के लिए ट्रेडिंग ... कभी नहीं" (13 Dec L0413 ~0:20:44); as a new trader he flipped after SLs, "this time controlled" (17 Dec L1838 ~1:42:48).

**R18.4 [CONFIRMED]** FOMO is the biggest killer; misses are acceptable; don't follow chat, other creators or their profits.
- Evidence: "फोमो ... बिगेस्ट किलर ऑफ ट्रेडर्स" (25 Nov L1008 ~0:48:14); "मिस होता है तो कोई बात नहीं" (25 Nov L0859 ~0:40:43); "मेरी स्ट्रेटजी मेरे को सिग्नल नहीं देती है और मेरा ट्रेड मिस हो जाता है ... एक्सेप्टेबल" (4 Dec L1106 ~1:07:37); "तुम्हारे चक्कर में ना मेरे को फोमो तो मैं ले लेता हूं रैंडम ट्रेड" (14 Dec L0438–L0444 ~0:33:00); "कभी किसी और के प्रॉफिट सपने सर चढ़ने मत देना" (26 Nov L0115 ~0:04:56); "ट्रेडिंग का किसी से बात नहीं करना" (13 Dec L2752 ~2:17:52).
- Stated vs observed: FOMO admitted 27 Nov (L2616); 17 Dec gold #6 taken "for you/likes" (sec3).

**R18.5 [CONFIRMED (stated)]** Trade for the process, not the money; don't watch P&L while in a trade; "unrealised is not your money".
- Evidence: "पैसा या प्रोसेस? ओबवियसली प्रोसेस" (26 Nov L1514 ~1:09:49); "नेवर ट्रेड फॉर मनी। ट्रेड फॉर प्रोसेस" (27 Nov L0904 ~0:43:04); "पिछले 15-20 मिनट में एक बार भी मेरा पीएनएल नहीं देखा ... लालाच आ जाएगा" (29 Nov L2476 ~2:21:02); "एनीथिंग अनरियलाइज्ड इज़ नॉट योर मनी" (1 Dec L0443 ~0:22:42); "मन डिटैच मनी प्रोसेस नंबर वन" (18 Dec L1208 ~1:15:42).
- Stated vs observed (Inference): he narrates open P&L aloud during trades in most trading streams (e.g. 17 Dec NQ #3 "$1 लाख … $2 लाख पार … $2,06,000", sec3 L1893–L1994); "ये नंबर्स मैं देख चुका हूं इसलिए होल्ड कर रहा हूं" (2 Dec L2894 ~2:43:46) ties holding to P&L size.

**R18.6 [CONFIRMED]** Trade what you see, not what you think; don't predict or force; drop ego and adapt to the market.
- Evidence: "जो मार्केट में दिख रहा है वो करो" (30 Nov L0302 ~0:17:02); "ट्रेड व्हाट यू सी नॉट व्हाट यू थिंक" (2 Dec L631–L638 ~0:35:44; 4 Dec L1013 ~1:01:35); "यू कैन ओनली रिएक्ट एंड ट्रेड नेवर जज द मार्केट" (8 Dec L1776 ~1:53:08); "मार्केट जो कर रहा होता है मैं उसमें अपने आप को मोल्ड ... ईगो" (14 Dec L0649–L0667 ~0:49:20).

**R18.7 [CONFIRMED]** Protect "emotional capital", mood and energy; trade again only with both money (in profit) and mood; trade less aggressively after a break or travel.
- Evidence: "ट्रेड करने के लिए ... दो चीज ... पहला पैसा ... दूसरा मूड" (27 Nov L1042 ~0:50:03); "इमोशनल कैपिटल ... फिर तुम गलत चीजें करते हो" (2 Dec L316–L319); "मूड मेरे को सही रखना है। सबसे इंपॉर्टेंट" (16 Dec L0307 ~0:19:00); after a break "थोड़ा कम अग्रेसिव" (25 Nov L0108 ~0:04:37); "इमोशनल कैपिटल कम हो गया है" (4 Dec L1166 ~1:11:37). Cross-ref R15.6.

**R18.8 [CONFIRMED]** Daily routine as a trading precondition: meditation (Om, Sudarshan Kriya, Wim Hof breathing), long sleep, gym, morning without phone, journaling.
- Evidence: sleep 8 hours (25 Nov L0695 ~0:33:17); daily meditation, logs it in Whoop (2 Dec L597–L616 ~0:33:38); bad morning, no meditation → mind fog (4 Dec L1059–L1072 ~1:04:29); "हल्का सा मेडिटेशन करके अभी मैं लाइव आ गया हूं" (6 Dec L18); Wim Hof morning, Sudarshan Kriya night (8 Dec L1500–L1523); morning: no phone 15–30 min, book, coffee, sunlight, meditate (14 Dec L1142–L1153 ~1:25:20); low sleep hurt mood → overtrading urge (16 Dec L1272 ~1:19:43); meditated twice (15 min Om + 1 h Sudarshan Kriya) to fix mood (17 Dec L0184 ~0:10:30); gym + meditation + visualisation before trading (18 Dec L0971–L0975 ~1:01:05).

**R18.9 [CONFIRMED]** Always expect the SL; never celebrate on entry; prepare for the worst.
- Evidence: "प्रिपेयर फॉर द वर्स्ट ... नेवर थिंक टू मच पॉजिटिव" (27 Nov L2191 ~1:45:32); "मत ... खुशी मनाया करो ट्रेड लेते ही ... हमेशा सोचो एसएल हो सकता है" (29 Nov L2248–L2252 ~2:07:50); "आई एम ओके टू बी आउट ... पहले से प्रिपेयर रहोगे तो बुरा नहीं लगता" (1 Dec L0795 ~0:40:59); "एक्सेप्ट कर लो पहले ही वो ज़ीरो होना है" (10 Dec L1287 ~1:29:39); "ऑलवेज थिंक इन योर माइंड कि तुम्हारा लॉस हो सकता है" (16 Dec L0834 ~0:51:22).

**R18.10 [CONFIRMED (stated); observed broken under stress]** Holding winners (and enduring pullbacks) is his edge; once TP is set, sit back.
- Evidence: "ट्रेडिंग की सबसे टफ बात ... आप पुलबक कैसे झेलते हो" (29 Nov L1272–L1279 ~1:12:15); "माय ट्रेडिंग एज इज माय होल्डिंग साइकोलॉजी" (9 Dec L1395 ~1:42:17); "सबसे बड़ी पावर होती है ट्रेड को होल्ड करने की" (11 Dec pt2 L1561 ~1:47:51); "TP डाल के सो जाओ" (13 Dec L2649–L2660 ~2:12:30); "गिव मी द स्ट्रेंथ टू होल्ड माय विनर" (17 Dec L1961 ~1:49:53).
- Stated vs observed: "काश मैं होल्ड कर पाता बट होल्ड नहीं कर पाया क्योंकि इसके पहले लॉस हुआ था" (2 Dec L1397–L1403 ~1:20:11); fatigue — "हिम्मत नहीं हो रहा है होल्ड करने का" (2 Dec L2813); "मेरा तो सबसे बड़ा ट्रेड मैंने काट दिया" (10 Dec, sec3 L1910). 3 cases in 2 streams.

**R18.11 [CONFIRMED (stated)]** Focus: "sniper, not machine gun"; one trade at a time; no Instagram/WhatsApp when an entry is near.
- Evidence: "बी अ स्नाइपर अदर देन अ मशीन गन" (4 Dec L0501–L0514 ~0:29:53); one trade held longer is better for psychology (25 Nov L1574 ~1:15:37); "जो ट्रेड करते हैं उसी फोकस" (25 Nov L2344 ~1:53:48); "पुट ऑल योर फोकस इन द चैट्स ... ना Instagram ... ना WhatsApp" (11 Dec pt1 L0465–L0472 ~0:27:57).
- Stated vs observed (Inference): from 16 Dec he trades NQ and gold in parallel, and sales/giveaway segments run while trades are open (sec1 off-topic lists).

**R18.12 [CONFIRMED]** After damaging losses or anxiety, take a break and journal (see R15.10).

**R18.13 [CONFIRMED]** No overconfidence / stay humble, especially on big capital; scalping leads to loss of control.
- Evidence: "डोंट बी ओवर कॉन्फिडेंट। ऑलवेज बी हम्ल" (30 Nov L1461 ~1:20:51); "ओवर कॉन्फिडेंस मैं दिखा सकता हूं छोटे कैपिटल पे, बड़े कैपिटल पे … नहीं" (16 Dec L0945 ~0:58:22); "नो ओवर कॉन्फिडेंस" (17 Dec L0675); "स्कैल्पिंग मैं भी करूंगा ना आउट ऑफ कंट्रोल हो जाऊंगा" (2 Dec L1081–L1089).

**R18.14 [UNCERTAIN — 2 streams]** Pre-made decisions avoid decision fatigue: exit is decided in advance (SL or TP) — "डिसीजन ले रखा है … डिसीजन फटीक" (17 Dec L2631 ~2:29:43); "मेरा जो सेट ऑफ रूल्स है ... तभी करूंगा जब मेरे को मेरे पूरे रूल सेट होंगे" (11 Dec pt2 L1054–L1080 ~1:12:15).

**R18.15 [UNCERTAIN — money habit]** Withdraw profits immediately — "तुरंत विड्रॉल लेता हूं" (18 Dec L1155 ~1:12:28); weekend routine "विड्रॉ करते हैं, मेडिटेशन करते हैं, जर्नल लिखते हैं" (18 Dec L1389 ~1:27:18); live withdrawals shown on 25 Nov, 26 Nov, 27 Nov (sec1 off-topic segments) and "$2 लाख 6 हजार" withdrawn on 17 Dec (sec3 L2204). Stated in 1 stream; observed demos are partly promotional.

**R18.16 [UNCERTAIN — self-assessment, not a rule]** Self-rated execution: "हमेशा अपना 90% कर पाता हूं" (30 Nov L1313 ~1:12:19); "एग्जीक्यूशन में आज 60 70%" because of the first SL (2 Dec L1492–L1497 ~1:25:20); "आज मेरे से ग़लत एक्जीक्यूशन हुआ" (14 Dec L1672–L1676); "my execution is better live than alone" (11 Dec pt2 L1023 ~1:09:58). Inference: he grades himself but no scale or format is given.

---

---

## 19. Journaling and recap format

**One-line answer:** He says he writes a daily handwritten journal (plan, rules, lessons, "how to make the best trade") and links skipped journaling to losses, but in 8+ promises he never showed its contents; what is observable is a verbal in-stream SL/TP tally, account-balance recaps, broker analytics screens, and a weekly "Trade Logic" recap with a fixed level → trigger → SL → RR structure.

**R19.1 [CONFIRMED (stated); format unknown]** Writes a journal every day (pen and paper / notebook, "journal-synced"), often late at night, and after closing the trading day.
- Evidence: "वेडनेसडे और आज ... लिखा जर्नल में कैसे मैं बेस्ट ट्रेड बनाऊं" (27 Nov L2558 ~2:02:52); "जर्नल लिखूंगा, सो जाऊंगा" (29 Nov L2324 ~2:12:06); "मैं रोज जर्नल लिख रहा हूं... रात को एक से पांच, चार घंटा" (30 Nov L1545 ~1:25:31); "मैं हर दिन जर्नल लिखा हूं" and "कल तक मैंने क्या ट्रेड किया, मेरे कॉपी में लिखा हुआ है" (16 Dec L1256 ~1:18:37; L1266 ~1:19:17); "ट्रेडिंग नाम का फोल्डर … हर दिन ... क्या मेरे को करना है" (17 Dec L0393 ~0:22:42); "पेपर पेन निकालो, लिखो अपने आप से मीटिंग करो" (17 Dec L2364 ~2:13:56); 6–7 h journaling/review on a flight (25 Nov L2312 ~1:52:17).
- Stated vs observed: promised to show it ≥8 times — 25 Nov L1162, 26 Nov L0331, 27 Nov L0183 (and at 25k likes L2172), 29 Nov L0876/L2116, 1 Dec L0238, 13 Dec L0698 ("after a strong day"), 18 Dec L0584/L0911 — and showed contents 0 times (17 Dec showed a folder only; fields not read out). Fields of the journal: **unknown — not settled by transcripts.**

**R19.2 [UNCERTAIN — known content items, 1 stream each]** What the journal contains, by his mentions: rules/lessons ("कभी भी ना बीटीसी को ट्रेल नहीं करना है ज्यादा", 27 Nov L1697 ~1:21:51); the next day's plan (30 Nov L1545); after an early cut, "इट्स पार्ट ऑफ ट्रेडिंग" (30 Nov L0504 ~0:28:23); trades up to yesterday (16 Dec L1266); "five pages I read daily before trading" in an album "ट्रेडिंग 2027" (11 Dec pt1 L0167–L0172 ~0:09:14).

**R19.3 [UNCERTAIN — advice, 1 stream]** Method recommended to viewers: speak thoughts into ChatGPT voice, get a summary, hand-write it with pen, review (8 Dec L0299 ~0:19:04); "अकेले बैठना डायरी पेन लेना, लिखना कि मैं क्यों करता हूं ऐसा" (8 Dec L1125 ~1:12:45). General advice "जर्नल्स लिखो मेडिटेट करो" (27 Nov L1582; 2 Dec L3016 ~2:50:33).

**R19.4 [CONFIRMED (stated); a claim]** Skipping the journal/ritual is linked to losses.
- Evidence: "जिस दो दिन जर्नल नहीं लिखा, उसी दिन लॉस हुआ" (16 Dec L1256 ~1:18:37); "जहां मैं ये करना छोडूंगा, मेरा लॉस होने लगेगा" (30 Nov L1559 ~1:26:22). Two streams; untested claim.

**R19.5 [CONFIRMED (applied in 3+ streams)]** Weekly "Trade Logic" recap of the week's real trades (live + Telegram/system), each trade walked through in the same order: timeframe used for the level → why the level → entry timeframe and trigger candle → SL placement → RR/result; plus a running in-stream version of the same structure.
- Evidence: "जो इस हफ्ते ट्रेड्स किए ... क्या सीखने मिला? कौन सी स्ट्रेटजी थी" (29 Nov L1308–L1313 ~1:14:09; recap block L1307–L2003); "लेट्स स्टार्ट द ट्रेड लॉजिक ... रियल ट्रेड्स" with format "लेवल मार्क किया ... 5 मिनट ... 1 मिनट ... फेयर वैल्यू गैप ... खोली कैंडल ... रिस्क रिवॉर्ड" (6 Dec L811–L837 ~0:33:13; L964–L982); "ट्रेड लॉजिक सीरीज ... मेरे रियल ट्रेड्स" covering CL, BTC, Nifty ×4, gold ×2, ending "struggling week ... ≈ breakeven" (13 Dec L0341–L0347 ~0:17:08; L0369–L0690); in-stream recap 1 Dec in 7 steps: reset chart → 5m trend → 30m context → target level (3700) → 1m entry location (retest/OB) → entry candle, SL at its low → exit and RR (1 Dec L1157–L1256 ~1:00:02); 14 Dec reference to the series (L0988 ~1:13:50).
- Stated vs observed: 29 Nov says most recapped trades are "सिस्टम ट्रेड्स जो टीम करती है" (sec1 L1343–L1345) — the recap mixes team/system trades with his own.

**R19.6 [CONFIRMED]** In-stream tally: running count of SLs/TPs/BEs and trades, plus account-balance "started at X, now Y".
- Evidence: "एक एसएल हो गया एक टीपी हो गया एसएल बड़ा था टीपी छोटा था" (2 Dec L1382 ~1:19:20); "ये चौथा ट्रेड है ... एक एसएल और दो टीपी" (2 Dec L2907 ~2:44:33); "एक तो ब्रेक इवन हुआ है, एक एसएल हिट हुआ है" (26 Nov L1717 ~1:19:04); "अपना एक एसएल हो गया है और एक ब्रेक इवन" (8 Dec L1649); "अब तक जीरो ट्रेड्स" repeated (9 Dec L0420, L0925, L1062, L1313); "एक एसएल, एक ब्रेक इवन" (11 Dec pt2 L1818); balance "70 से स्टार्ट ... 54 पे ... 16000 का ड्रॉ डाउन" (8 Dec L2244 ~2:22:21); "अकाउंट एट 185 स्टार्टेड फ्रॉम 70" vs "70 ... 176 ... 1,06,000" three minutes later (10 Dec L1874 ~2:11:30; L1921 ~2:14:35 — SUSPECT, conflicting); weekly day-by-day recap "Mon profit, Tue/Wed loss, Thu profit, Fri one small SL" (11 Dec pt2 L1224–L1229 ~1:24:01); losing-streak tracking (10 Dec L1801 ~2:06:12).

**R19.7 [UNCERTAIN — broker analytics, claims not verified]** Uses broker analytics pages as a review: TradePulse "मेरा स्टॉप लॉस 92% ट्रेड्स में" (29 Nov L1716–L1723 ~1:38:24); Superior 3-month stats "100 रेट 39% ... एक्सपेक्टेंसी $500 ... प्रॉफिट फैक्टर 1.4" (30 Nov L2025 ~1:51:53, SUSPECT caption); Zuperior 1-month "विन रेट 51% ... प्रॉफ़िट फ़ैक्टर 2.87 ... एवरेज एक्सपेक्टेंसी $1700" (13 Dec L1673–L1683 ~1:24:22); Trade Zilla (30 Nov, sec1). The two win-rate figures (39 % / 51 %) are for different windows and possibly different accounts; neither is evidence of performance.

**R19.8 [UNCERTAIN — 1 stream each]** Other review habits: market analysis on Sundays (8 Dec L0094 ~0:05:42); reviews which old strategies stopped working (14 Dec L0525–L0530 ~0:39:50); backtesting is done by his team, not him — "बैक टेस्टिंग ... टीम वाले करते हैं भाई मैं तो नहीं करता" (13 Dec L2737–L2745 ~2:17:06); chat direction poll to compare with outcome (14 Dec L0957–L0962); weekly psychology video and monthly P&L video (1 Dec L1257–L1260; L0471–L0475).

---

---

## 20. Broker / platform specifics

**One-line answer:** He executes on **Exness** (his large-size "risky" account; he rates it the best broker, but it is unavailable to Indian residents) and **Zuperior** (the account shown on stream at viewer size, with a kill switch; recommended for Indians). He works in broker web terminals, not MT5, on PC only. Data comes from paid CME/COMEX feeds through Bookmap/Rithmic, ATAS and similar tools. **Disclosure: he earns referral income from these brokers**, so his broker opinions are not independent.

### Rules

**R20.1 [CONFIRMED]** Two execution accounts → Exness carries his big or "risky" size (often not shown). Zuperior shows "systematic", viewer-sized copies of the same trades.
Evidence: "एक्स में मतलब रिस्की ट्रेड जहां पे मैं अच्छी क्वांटिटी डालता हूं" (Exness means the risky trades where I put good quantity), 27 Nov L0224 ~0:10:23. "Exness account is where I take risk", 25 Nov L1652 ~1:19:29. "बड़े लॉट जो मैं मारता हूं वो मैं दिखाता नहीं… सुपीरियर पे लगा के दिखाता हूं जैसे तुमको लेने चाहिए" (the big lots I hit I don't show… I place them on Zuperior to show how you should take them), 2 Dec L1778–1787 ~1:40:55. "Follow my systematic trading on Zuperior", 25 Nov L2526.
Stated vs observed: "I take a trade on Exness only when I get a very small SL", 17 Dec L2199–2203 ~2:03:42. Nothing contradicts that, but it is a narrower framing.
Inference: the sizes he shows are not his real size (relevant to item 13).

**R20.2 [CONFIRMED (stated)]** Broker ranking → Exness first ("best", outside India), Zuperior for India-based traders. Avoid XM (spread widening and slippage after big lots), Vantage (bad feedback) and Delta Exchange (high fees, low leverage, can't do a 1m tight SL).
Evidence: "ब्रोकर आई प्रेफर इज एक्सनेस नंबर वन इन द वर्ल्ड एंड देन सुपीरियर फॉर इंडियन पीपल" (the broker I prefer is Exness, number one in the world, and then Zuperior for Indian people), 11 Dec pt1 L0080–0083 ~0:04:22. "Exness best, Zuperior second", 8 Dec L1765. "India mein Exness nahi chalta… use Zuperior" (Exness doesn't work in India… use Zuperior), 29 Nov L2541–2543. XM, 29 Nov L1763–1781. Vantage, 29 Nov L2392–2403. Delta, 27 Nov L0487 and 8 Dec L0346.
Conflict of interest: "हम ब्रोकर से भी कमाएंगे" (we'll earn from the broker too), 6 Dec L301–303. Admits referral income, 25 Nov sec1 L1803–1813. Referral links pinned, 8 Dec L0007. Funded Friday is his "support group" or affiliation, 11 Dec pt1 L0364–0372.

**R20.3 [CONFIRMED (stated)]** Platform → broker web terminal with a one-click / risk-calculator order form and a kill switch. Not MT5 (disliked; used only as a fallback). Trade from a PC only, never mobile.
Evidence: "MT5 यूज़ कर रहे हैं सिर्फ बेवकूफ टाइप" (only fools use MT5), 27 Nov L0690. Web terminals preferred, 25 Nov L2494–2503. "MD5 [MT5] बड़ा बकवास है" (MT5 is big rubbish), 11 Dec pt2 L0844. "One-click form, risk-management form, kill switch button", 27 Nov L0685. "मैं मोबाइल से ट्रेड ही नहीं करता… पीसी" (I don't trade from mobile at all… PC), 2 Dec L3000–3006. No broker apps on phone, 8 Dec L1084 and 30 Nov L2088. Risk form max 10 lots per click, 13 Dec L0975.
Stated vs observed: he used MT5 when the Zuperior terminal hung, 27 Nov L2494 and L2621–2634. Zulu is described as "no need for MT5", 10 Dec L1709.

**R20.4 [CONFIRMED]** Kill switch (Zuperior) → press it at the end of the day or to stop overtrading. Exness has none.
Evidence: kill switch on Zuperior, not on Exness, 25 Nov L2648 ~2:08:31 and 17 Dec L1626 ~1:30:42. "किल स्विच दबेगा सुपीरियर में और पीसी बंद होगा" (the kill switch gets pressed in Zuperior and the PC goes off), 8 Dec L1855. Pressed, 25 Nov L2645–2647 and 2 Dec L2952–2956. Used to stop overtrading, 18 Dec L0476–0478.

**R20.5 [CONFIRMED (stated)]** Stop placement → leave room for the broker spread.
Evidence: "leave room for spread when placing SL", 25 Nov L1540 ~1:13:50. "स्पेस दे दो स्प्रेड का" (give space for the spread), 17 Dec L1266 ~1:10:43. SL moved above wicks plus spread, 25 Nov sec3 T1 (L1535–1540).
Spreads quoted: Zuperior gold "19 to 22 cents", BTC "11", 8 Dec L0985 and L1225. BTC spread 11 vs XM 40, 14 Dec L0140–0150. The 13 Dec L2592–2598 figures (40 / 11 / "4.45–4.48") are SUSPECT, since the instrument-to-number mapping is garbled.

**R20.6 [UNCERTAIN, numbers inconsistent]** Leverage → brokers offer up to 1:2000 (Exness, including during HMR periods). Zuperior cuts leverage (crypto 1:40 at weekends). He says he doesn't use full leverage and calls leverage "irrelevant".
Evidence: "brokers 2000/1500/1000, doesn't use full", 27 Nov L0629. "Leverage irrelevant", 29 Nov L2406–2418. "Superior… crypto 1:40 at weekends; Exness gives full leverage", 6 Dec L279–297 and L361–371. Exness 1:2000 in HMR, 10 Dec L1298. "Exness keeps lowering my leverage", 1 Dec L0585. NQ leverage low at one broker, 17 Dec L0532. Demo calculator shows 1:300, 13 Dec L2287.
Note: Exness HMR (higher margin requirement) at the CPI release left his order unfilled, 10 Dec L1306 ~1:31:01.

**R20.7 [CONFIRMED (stated)]** Account type and symbols → Exness Pro account (no "m" suffix). NQ is the CFD symbol "US Tech/US TEC". Gold pip convention: $1 move = 10 pips.
Evidence: "मेरा प्रो अकाउंट है… स्टैंडर्ड अकाउंट होगा तुम्हारे इसलिए तुमको एम दिख रहा है" (mine is a Pro account… yours will be a Standard account, that's why you see the 'm'), 10 Dec L1700 ~1:58:52. "US TEC, same as Exness", 16 Dec L0366. "$18 तो मतलब 180 पीप्स" ($18 means 180 pips), 27 Nov L1113. "$2 = 220 pip", 27 Nov L0857, is SUSPECT (likely $22).

**R20.8 [CONFIRMED (stated)]** Broker rules he states for Zuperior → no VPN, no hedging, no algos or bots (accounts banned). Scalping is allowed. He himself neither hedges nor uses HFT.
Evidence: 8 Dec L0566 ~0:37:07. Bans for hedging/bots ("eight trades in one second"), 14 Dec L0205–0229. "ना मैं हेज करता हूं, ना मैं कोई एचएफटी करता हूं" (I neither hedge nor do any HFT), 30 Nov L1755.

**R20.9 [CONFIRMED]** Data and analysis tools → TradingView premium for charts. Liquidity heat map and order flow from paid CME/COMEX data: Bookmap + Rithmic feed, ATAS ("best, hard interface"), MotiveWave, Deep Charts ("better for NQ/ES than gold"). CoinGlass for crypto (delayed). LuxAlgo Sessions indicator. He says the data is the same in all of them.
Evidence: 4 Dec L1512–1524 ~1:33:53. 6 Dec L602–615 ("data is the same in all"). 9 Dec L0505–0525 (Bookmap yearly + Rithmic per market). 9 Dec L0693 (CoinGlass). 8 Dec L0513 (Sessions LuxAlgo). 30 Nov L0061 (TradingView premium). Exact indicator settings belong to item 5.

**R20.10 [UNCERTAIN, 2–3 statements]** Money handling → keep funds split across two brokers, withdraw profits regularly, use USDT (TRC20/BEP20) for deposits and withdrawals.
Evidence: "कभी भी अपने पैसे दो ब्रोकर में बांट के रखना चाहिए" (always keep your money split across two brokers), 10 Dec L1709. "Keep taking money out of the trading account", 16 Dec L1022. "USDT is always better to deposit and withdraw", 30 Nov L0974. Live withdrawals by TRC20 (26 Nov L1341, 16 Dec L1000) and BEP20 (2 Dec L2956). Withdrawal amounts ($100k, $2,06,000, etc.) are claims, not evidence.

**R20.11 [CONFIRMED (stated)]** Separate accounts outside his discretionary trading → a Market Genius "system trading account" (team/system trades, which he can't enter manually) and prop-firm use (Funded Friday). Recaps of crude, Nifty and some gold trades are team "system" trades, not his live discretionary trades.
Evidence: "उस अकाउंट में सिस्टम ट्रेडिंग अकाउंट में एंटर्ड है… शॉर्ट ट्रेड" (in that account, the system trading account, a short trade is entered), 10 Dec L0130 ~0:08:08. "Most recapped trades are system trades the team does", 29 Nov L1343–1345. "I use Funded Friday… on prop firm", 9 Dec L1224. Copying him on Funded Friday needs much smaller lots (trailing drawdown), 29 Nov L2462–2473.
Inference: exclude recap and system trades from his live trade log (see trade-log.md).

**R20.12 [UNCERTAIN, 1 statement]** The stream runs about 10–20 s behind real time. Viewers copying entries are behind his fills.
Evidence: "अगर ये स्ट्रीम 10 15 20 सेकंड लेट है" (if this stream is 10, 15, 20 seconds late), 2 Dec L910–911.

**Not stated anywhere:** COMEX GC contract size or how it maps to broker lots, broker commission, and exact spreads per instrument beyond the figures above. All of these are unknown, not settled by transcripts.

---

---

## Appendix: citation spot-checks

Each section writer opened citations in the annotated transcripts (results below). Final check by the assembler: 12 random citations drawn across all five output files, all pointing to the right passage (within ±3 lines) with the right gist.

### Part A (§1–4, §20)

| Citation | Result |
|---|---|
| 1 Dec L0177–0185 (always India time zone) | OK |
| 27 Nov L1740–1742 (no entry until US open) | OK |
| 11 Dec pt2 L1295–1304 (NY session best; start 5–5:30) | OK |
| 8 Dec L1137–1142 (COMEX chart is everything; removes Zuperior chart) | OK |
| 18 Dec L0791–0797 (I trade at COMEX price) | OK |
| 9 Dec L0616–0619 (5m and 1m only) | OK |
| 17 Dec L2104–2106 (BTC runs at US open; trade NQ before the open) | OK |
| 2 Dec L0376–0377 (always BTC sells, but took a long because the data said so) | OK. Adds the explicit BTC-long admission, used in R2.3 |
| 2 Dec L0766–0767 (BTC sells, gold buys) | OK |
| 14 Dec L1703–1708 (no trade forming; 1–3 good trades a day; see you Wednesday) | OK. Stop reason added to table |
| 16 Dec L0356–0357 / L0408–0409 (trade "at that time" vs event-type extra trade) | OK |
| 13 Dec L1435–1438 (12:00 cut-off) | OK |
| 13 Dec L1236–1242 (execute wherever; execution is different) | CORRECTED: the caption says "MCX इज़ गुड फॉर एनालिसिस" (MCX is good for analysis), not "COMEX". From context the subject is COMEX; noted in R3.3 |
| 6 Dec L0748–0757 (prefers index for Nasdaq analysis) | OK |
| 17 Dec L0464–0466 (CME NQ, not NDQ) | OK |
| 17 Dec L2199–2203 (Exness only for very small SL) | OK |
| 4 Dec L0813–0818 (1-min is for SL management, not analysis) | OK |
| 16 Dec L1683–1686 (last day of Nasdaq; gold, BTC better) | OK |
| 26 Nov L0207–0209 (no other asset; gold high volume) | OK |

### Part B (§0, §5–7)

| Citation | Gist checked | Result |
|---|---|---|
| 13 Dec L0660–0663 | "फेयर वैल्यू गैप सिस्टम सेम रहता है ... ऑर्डर ब्लॉक उसपे लिक्विडिटी स्वीप" | OK |
| 9 Dec L0352–0354 | "प्राइस एक्शन एसएमसी ऑर्डर फ्लो सब कुछ कंबाइन" (text on L0353) | OK |
| 29 Nov L1597–1600 | golden zone only; context L1590 shows this is a Nifty recap | OK |
| 11 Dec pt2 L1041–1046 | FRVP "बंद कर दिया", beginner strategy | OK |
| 26 Nov L1611–1615 | heat map usual; VWAP-only today due to low volume | OK |
| 8 Dec L0580–0583 | OB = doji-type small candle + FVG | OK |
| 2 Dec L0868–0872 | EMA crossover "दे डू नथिंग" | OK |
| 18 Dec L0346–0354 | FVG not good, OBs best, respect FVG when respected | OK |
| 9 Dec L0578–0581 | one strategy: level, go above, close back inside | OK |
| 8 Dec L1999–2001 | trend = HH/HL, no trendlines | OK |
| 11 Dec pt2 L1128–1131 | golden ratio known only after it works | OK |
| 16 Dec L0799–0803 | CVD delta oversold/overbought like RSI | OK |
| 10 Dec L1455–1457; L1568–1570 | sell below VWAP; VWAP trap at OB | OK |
| 4 Dec L1257–1268 | trapped shorts' exits = buy orders, big seller crashes market | OK |
| 11 Dec pt2 L0316–0319 | liquidity = many resting orders, people expect price there | OK |
| 29 Nov L0117–0124 | sweep = SL hunt above a high | OK |
| 2 Dec L0997–1006 | good sweep candle wicks last low, moves fast | OK |
| 9 Dec L0361–0363 | two sweeps for buys, first sweep for sells | OK |
| 13 Dec L0883–0886 | let it sweep a level, trade opposite | OK |
| 18 Dec L0686–0690 | no retest wait after sweep, short immediately | OK |
| 14 Dec L0669–0673 | low break or high sweep = sell; body close = no sell | OK |
| 30 Nov L0689–0692; L1056–1060 | heat map only before trade; one-sided liquidity attracts | OK |
| 9 Dec L0106–0108; L0928–0930 | FVG 50% level; favourite trade (swept OB) | OK |
| 16 Dec L1217–1222 | viewer "inducement sweep" question called a ChatGPT question | OK |
| 8 Dec L0513–0520 | Sessions (LuxAlgo) indicator for NY open | OK |
| 13 Dec L0744; 11 Dec pt2 L1655 | only ICT hits: course plug; "आईसीटी वाले हैप्पी रहो" joke | OK |
| 26 Nov L0511–0512 | "नो ऑर्डर ब्लॉक ब्रेकर ब्लॉक" fragment amid chat replies; not his own breaker usage | CORRECTED (excluded from breaker evidence) |

### Part C (§8–12)
| # | Citation | Check |
|---|---|---|
| 1 | 6 Dec L0880–0882 — wait for close on 5m/15m, not 1m | OK (topic file gave L880–884; text at L0880–0882) |
| 2 | 10 Dec L1654–1665 — default SL = green/current/red candle high | OK |
| 3 | 17 Dec L2539–2541 — "मेरे रूल में लिखा हुआ है नेवर कट विद हैंड" | OK |
| 4 | 2 Dec L2015–2020 — never partial exit, trail | OK |
| 5 | 13 Dec L1050–1060 — "थ्री के नीचे ट्रेड नहीं करता… 1:3 मिनिमम" | OK |
| 6 | 29 Nov L2950–2960 — trail two 1m candles, book on very big red candle | OK |
| 7 | 13 Dec L0951–0958 — can't trade an open candle; 1m + 5m bearish | OK |
| 8 | 17 Dec L1203, L1231–1233 — "ट्रेलिंग किल्स योर ट्रेड" / "नो ट्रेलिंग एनीवेअर" | OK |
| 9 | 25 Nov L0572–0573 — "हर बार चार से पांच चीजें देखता हूं" | OK (topic gave L0572; sentence ends L0573) |
| 10 | 30 Nov "92 93% ट्रेड्स में एसएल" | CORRECTED: L0557 ~0:31:15 (topic file had L0553) |
| 11 | 9 Dec "एक बार एंटर करूंगा… वाइट लाइन के नीचे" | CORRECTED: L1723–1725 ~2:04:42 (topic file had L1718; L1716–1720 is "re-enter if swept out") |
| 12 | 2 Dec L1669, 16 Dec L0823–0826, 18 Dec L0158–0162, 2 Dec L1118–1119, 27 Nov L1687–1689 | OK (all five) |
| 13 | "Triple confirmation" search: ट्रिपल/triple across all 19 streams | OK — 0 confirmation hits; only triple top/bottom (26 Nov L1240, 9 Dec L0988, 10 Dec L1833, 17 Dec L0601–0606) |

### Part D (§13–19)

Opened the annotated transcripts and checked line number + gist:

1. 27 Nov L2597–L2602 ~2:04:36 — "1.5 लाख बनाया ... 10 रिस्क ... हमेशा नंबर 10 गुना कम रखता हूं" — OK.
2. 8 Dec L1679–L1681 ~1:47:16 — "अपना तीन एसएल का रूल है ... एक ब्रेक इवन और एक एसएल हुआ है तो आई कैन ट्रेड" — CORRECTED (topic file cited L1679 alone; the rule spans L1679–L1681).
3. 9 Dec L1803–L1806 ~2:10:19 — "इवेंट के दिन अब से मैं ट्रेड करना बंद ... हाई इंपैक्ट इवेंट" — OK.
4. 2 Dec L832–L838 ~0:47:18 — "तीन एसएल हो गया टोटल दिन बंद ... दो एसएल हो गया शायद दिन बंद" — OK.
5. 14 Dec L0192–L0196 ~0:14:22 — "कल ट्यूसडे को 7:00 बजे इवेंट ... इवेंट के पहले भी, इवेंट में भी, इवेंट के बाद भी" — OK.
6. 29 Nov L1503–L1515 ~1:25:57 — fixed lot "एक लॉट ... o लॉट ... 0.01 लॉट" for VIP followers, SLs in a narrow range — OK (time ~1:25:57–1:26:43).
7. 25 Nov L2684–L2699 ~2:10:10 — "थर्ड स्टॉप लॉस ... इमोशनल कैपिटल खत्म ... मैं चौथा नहीं लूंगा ... शटडाउन" — OK.
8. 25 Nov L2519–L2525 ~2:01:54 — "33,000 डॉलर डाले ... कोई एसएल नहीं था। पूरा 33 रिस्क" — OK.
9. 9 Dec L1642–L1643 ~1:58:55 — "नो टू एसएल ओनली वन एसएल डे है" — OK.
10. 17 Dec L1691–L1694 ~1:34:35 — "जब तक यूएस टेक ... प्रॉफिट नहीं देगा ... अकाउंट बैलेंस रिफिल नहीं होगा, मैं गोल्ड में ट्रेड नहीं लूंगा" — OK.
11. 1 Dec L1117 ~0:57:53 — "आई डोंट बिलीव इन लॉट साइज। आई डोंट बिलीव इन लिवरेज" — OK.
12. 17 Dec L1098–L1099 ~1:01:02 — "पांच लॉट इसलिए लगाया, मैं हमेशा 10 से ट्रेड करता हूं" — OK.
