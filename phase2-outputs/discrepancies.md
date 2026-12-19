# discrepancies.md — Booming Bulls Phase 2 (live streams 25 Nov – 18 Dec 2026)

**Summary (3 lines)**
1. The old stated system (VWAP + Stochastic RSI + Fibonacci daily pivots, 5m, triple confirmation, ~1:1.5 RR) is not what he trades live: Stoch RSI and pivots never appear, there is no "triple confirmation", VWAP drives a decision in only 3 of 19 streams, and Fibonacci never drives a live gold entry.
2. Phase 1 undercounted VWAP (5 files, not 2; it missed the Devanagari spellings वी वैप / वीवप) and Fibonacci (6 files, not 0; spelled फिबोनाची); its liquidity count (19/20) holds; the 14 Dec duplicate is confirmed and 11 Dec is one session cut in two.
3. His discipline rules are broken often: "never cut by hand" vs manual closes in many streams, "last trade" followed by another in about half the cases, "no event trading" vs trades on most event days, and stated minimum RR drifting between 1:1.5 and 1:5.

**Coverage.** 20 transcript files = 19 unique streams (14 Dec duplicate counted once; 11 Dec one session in two parts), 25 Nov – 18 Dec 2026, ~39 hours, all read line by line. Times are estimates (± a few minutes); citations are `DD Mon L#### ~h:mm:ss`.

Educational research only. No financial advice, no performance claims. Every P&L / accuracy figure below is HIS on-stream claim, not evidence of results; nothing is totalled or computed.

**Times are estimates.** The cleaned captions carry no real timestamps; every `~h:mm:ss` is a linear interpolation of character position over the video length (± a few minutes). Citation format: `DD Mon L#### ~h:mm:ss`. Corpus: 20 files = 19 unique broadcasts = 18 trading sessions (14 Dec has a duplicate file, cited as 3bgiJnITv0w; 11 Dec is one session in two broadcasts, "11 Dec pt1" / "11 Dec pt2").

Hindi slang used below: *SL hunt* (स्टॉप लॉस हंट, stop-run), *cheap trailing* (चीप ट्रेलिंग, trailing too tight), *BE / cost-to-cost* (ब्रेक इवन / कॉस्ट टू कॉस्ट, stop moved to entry), *kill switch* (किल स्विच, broker button that disables trading for the day), *tukka* (तुक्का, a guess/gamble trade).

---

## 1. Stated (old) system vs observed live method

"Known stated system" (input to this phase): VWAP + Stochastic RSI + Fibonacci daily pivots, 5-min chart, triple confirmation, candle stop, ~1:1.5 RR.

| Element | Stated system | What the transcripts show | Verdict |
|---|---|---|---|
| VWAP | Core tool | Term in 5/19 broadcasts; used in a trade decision in only 3. 26 Nov: holiday substitute — "today we trade only VWAP levels" because the heat map lacks volume 26 Nov L1611 ~1:14:22; 5-min VWAP break/close 26 Nov L0910 ~0:42:08; he deletes the BTC VWAP as useless 26 Nov L1007 ~0:46:36 and price later returns to it 26 Nov L1525 ~1:10:21. 10 Dec (gold): VWAP retest + order-flow numbers 10 Dec L0453–0454 ~0:29:59, trigger "sell below VWAP on the green candle's low" 10 Dec L1455–1456 ~1:41:22, "VWAP trap" at an order block 10 Dec L1568 ~1:49:27; switched off when idea invalid 10 Dec L0591 ~0:39:53. 18 Dec: Nasdaq only, as a **target** ("27475 is exactly the VWAP… my target") 18 Dec L0087–0093 ~0:05:01, 18 Dec L0760–0764 ~0:47:16. 30 Nov: added, complains it opens with odd defaults, "too far", not used 30 Nov L0873–0877 ~0:48:50. 29 Nov: named only as usable in Indian stocks 29 Nov L1609–1610 ~1:32:24. Settings never stated beyond "bands on, main line blue" 26 Nov L1003 ~0:46:26. | **Not core.** Occasional context/target tool; absent from 14 of 19 broadcasts. |
| Stochastic RSI | Core tool | 0 hits in all 20 files. "RSI" appears twice, neither a use: viewer suggests "RSI Prime" 9 Dec L1377 ~1:40:55; RSI used as an analogy for a CVD/delta oscillator 16 Dec L0800 ~0:49:04. | **Absent.** |
| Fibonacci daily pivots | Core tool | "Pivot" 0 hits. Fibonacci appears, but not as pivots: "I work only on the golden zone in Fibonacci, nothing else" (Nifty recap) 29 Nov L1597–1600 ~1:31:39; "no need for the Fib tool in this situation" during live BTC 29 Nov L2670 ~2:31:57; golden zone as NQ/BTC sell-target range 6 Dec L0774–0781 ~0:31:49; laughs at a bounce "exactly off the 78% level" 8 Dec L2148–2150 ~2:16:42; body-to-body Fib in a Nifty recap 13 Dec L0460 ~0:23:13; "golden ratio works or not, you only know after… backtest it first" 11 Dec pt2 L1130–1137 ~1:17:50; loose "golden zone" 2 Dec L2274 ~2:09:02. No live gold entry uses a Fib level. | **Replaced.** Fib survives only as an occasional golden-zone retracement (recaps, targets). |
| 5-min timeframe | Primary chart | Partly consistent. 5-min for levels/structure: "I take levels on 5-min" 13 Dec L1171–1173 ~0:59:21; "I like 5 min and 1 min only" 9 Dec L0616–0617 ~0:46:27; "I come back to 5-min, my timeframe" 30 Nov L0836 ~0:47:06. But entries are mostly 1-min: "we are 1-minute-timeframe traders" 8 Dec L1690–1691 ~1:48:00; "1-min for a small SL; 5 or 15 gives too big an SL" 4 Dec L0803–0818 ~0:48:26; gold entry on 1-min 18 Dec L0375–0378 ~0:22:51. Daily used for bias 29 Nov L0284–0288 ~0:16:22, 15-min for structure/sweep validity 29 Nov L1889–1896 ~1:48:02. | **Shifted:** 5-min levels, 1-min trigger, daily bias. |
| Triple confirmation | 3 indicator confirmations | No fixed count; confirmations are order-flow, not indicators. "I check 4-5 things every time" 25 Nov L0572 ~0:27:37; "3-4 things" 25 Nov L0990 ~0:47:21; "I mix 2-3 things" 10 Dec L0505 ~0:33:43; list = price action, levels, volumes, heat map, delta 10 Dec L0738–0743 ~0:50:36; "sometimes double confirmation" 6 Dec L1122–1131 ~0:46:25; "trade only after one confirmation" 13 Dec L0821–0825 ~0:41:36. Volume/delta veto: skipped a top because delta was only 110 / −13 / 61 10 Dec L0771–0774 ~0:53:04. | **Replaced** by a discretionary confluence of liquidity/heat map + volume/delta + candle reaction. |
| Candle stop | SL beyond signal candle | Largely consistent but with a "space" overlay. Default = signal candle high/low: "red's high becomes the SL… if I say nothing, that's it" 10 Dec L1662 ~1:56:20; above the red candle 26 Nov L1332 ~1:01:55, 8 Dec L2223 ~2:21:00; slightly above the sweep wick 9 Dec L1661 ~2:00:17; below the wick 16 Dec L0629 ~0:38:15. Also: at heat-map liquidity / round number 29 Nov L1248 ~1:11:00; below the FVG on an add 11 Dec pt2 L1378 ~1:34:38; plus spread buffer ("$11 spread… give $11 space") 13 Dec L2583–2591 ~2:09:24, 17 Dec L1421 ~1:19:31. Exceptions: deliberate no-SL CPI gamble 10 Dec L1099 ~1:16:34; forgot SL on NQ 18 Dec L0160–0162 ~0:09:18; widened SLs (25 Nov L2045 ~1:39:19, 27 Nov L2581 ~2:03:58, 16 Dec L0823 ~0:50:38). He revises the rule live: "always give space to the SL" after being swept 9 Dec L1775 ~2:08:21. | **Kept, modified** (candle/wick + space + spread). |
| ~1:1.5 RR | Fixed ~1:1.5 | Stated once for "systematic trading": "RR is fixed, 1:1.5 or 1:2" 25 Nov L0054 ~0:02:17. Everywhere else he rejects 1:1.5 for himself: "at least 1:4… with 1:1.5 you won't make money" 1 Dec L0964–0970 ~0:49:55; "won't accept 1:1.5, want 1:2" 16 Dec L0769–0773 ~0:46:59; "minimum 3, I don't trade below 3" 13 Dec L1050–1052 ~0:53:21; "we are 1:4–1:5 traders" 30 Nov L0198 ~0:10:44. 1:1.5 kept only for Nifty option buying 13 Dec L1978–1981 ~1:39:38 and tiny-account advice 16 Dec L1378 ~1:26:28. Realised/planned RR live ranges from 1:1.12 16 Dec L0822–0826 ~0:50:33 to claimed 1:9–1:10 (see §5). | **Contradicted** — stated minimum now 1:2–1:4, but not applied consistently. |

Observed live method (summary, from §3–§4 evidence; see rules.md for full citations): COMEX gold (कॉमिक्स) chart for levels ("always look at COMEX only") 8 Dec L1137–1142 ~1:13:32; liquidity heat map (Bookmap/ATAS/DeepCharts named as equivalent) for resting orders and targets; sweep of a level/round number → reaction candle with volume/delta → 1-min break of the reaction candle; SL on the platform at the candle/wick with space; order block / FVG as zones; execution on a broker CFD account (Exness / the broker captioned "Superior/Zuperior/Zupiter"). Vocabulary overlaps ICT (liquidity, sweep, OB, FVG, CRT) but he names ICT only twice, peripherally: "C²RT… ICT people stay happy" 11 Dec pt2 L1651–1656 ~1:54:17; "ICT masterclass" promised in his app 13 Dec L0744 ~0:37:55.
Inference: the old VWAP/StochRSI/Fib system is not what he trades live in this month; the live method is liquidity/order-flow based. Whether he still teaches the old system elsewhere is open (open-questions.md).

---

## 2. Phase 1 claims vs this recount

| Phase 1 claim | Recount (raw text, Devanagari spellings included) | Status |
|---|---|---|
| "Liquidity" in 19/20 streams | 19/20 files as a concept (20th = 11 Dec pt1, "liquid feel"). Phase 1 counted the 14 Dec duplicate twice: **18 of 19 unique broadcasts = all 18 trading sessions.** "Sweep" 20/20 files; order block 19/20; fair value gap 18/20. | Correct as a file count; restated per unique broadcast. |
| VWAP only in 2 streams (10 & 18 Dec, English word) | **Wrong.** 26 Nov has the most VWAP of any stream: 23 hits spelled "वी वैप" (26 Nov L0389–0394 ~0:17:53, "VWAP is a very important thing" 26 Nov L0407 ~0:18:41). Spelling "वीवप" adds 30 Nov (2 hits, looked at and discarded 30 Nov L0873–0874 ~0:48:50) and 29 Nov (1 hit, Indian-stocks remark 29 Nov L1610 ~1:32:28). 10 Dec 7–8 hits; 18 Dec 10 hits (all Nasdaq). Term present in **5/19** broadcasts; used in a trade decision in **3** (26 Nov, 10 Dec, 18 Dec). Note: the synthesis brief's own "VWAP 3/20" also missed the "वीवप" spelling. | Corrected: 5 present / 3 used. |
| Stochastic RSI 0 | 0 (RSI word twice, neither a use: 9 Dec L1377 ~1:40:55, 16 Dec L0800 ~0:49:04). | Confirmed. |
| Fibonacci 0 | **Wrong.** "फिबोनाची"/"Fibonacci" in 6 files, 9 hits = 5 unique broadcasts (29 Nov, 6 Dec, 8 Dec, 13 Dec, 14 Dec; the 14 Dec hit 14 Dec L0953 ~1:11:24 is a stray single word). Related forms add 2 more broadcasts: "फिबोन" 29 Nov L1578 ~1:30:27, "फिप टूल" 29 Nov L2670 ~2:31:57, "golden zone" 2 Dec L2274 ~2:09:02, "golden ratio/zone" 11 Dec pt2 L1128–1139 ~1:17:44. Key quote: "I work only on the golden zone in Fibonacci" 29 Nov L1597–1600 ~1:31:39. Never a live gold entry. | Corrected: present but peripheral. |
| (Pivot) | 0 hits. | Confirmed absent. |
| (COMEX — not among the Phase 1 claims passed to this task) | "कॉमिक्स" in 14/20 files = 13 unique broadcasts (8 Dec heaviest, 12 hits: "COMEX chart is everything" 8 Dec L1137 ~1:13:32). | New count. |
| (ICT) | 2/20 files, 3 hits, both peripheral (11 Dec pt2 L1655 ~1:54:33, 13 Dec L0744 ~0:37:55). EMA 8/20 files (mostly dismissive). | New count. |
| Possible duplicate on 14 Dec | **Confirmed duplicate.** 3bgiJnITv0w and JmVjJeflijk are the same broadcast: near-identical term counts and the same lines a few lines apart (e.g. "फिबोनाची" at 3bgi L0953 vs JmVj L0946). Cite 3bgiJnITv0w; count once. | Confirmed. |
| Two streams on 11 Dec | **Corrected: one session, two broadcasts.** Pt1 (kwy5uDkvkoQ, 31 min) is complete as a file but ends mid-sentence on a stream glitch ("why did it lag?… maybe a YouTube problem") 11 Dec pt1 L0518–0521 ~0:31:11; pt2 opens as a restart ("are we live?… we're back") 11 Dec pt2 L0005–0012 ~0:00:03 and says "started a second time because of the glitch" 11 Dec pt2 L0288–0291 ~0:19:01. No trade in pt1; market story carries over. | Corrected. |

---

## 3. Rules he states vs what he does live

Format per theme: stated instances (date + lines) | observed instances | count. "Observed" = live, on-screen behaviour, not plans.

### 3.1 "Never cut by hand — let the system exit"
- Stated (14 instances, 6 broadcasts): 27 Nov L0674–0675 ~0:31:38, 27 Nov L1100–1103 ~0:52:57, 27 Nov L1487–1489 ~1:11:52; 29 Nov L1126–1137 ~1:04:01, 29 Nov L2614 ~2:28:56 ("नहीं काटना भाई"); 30 Nov L0472–0476 ~0:26:41, 30 Nov L0598–0599 ~0:33:44, 30 Nov L0622–0623 ~0:34:55, 30 Nov L1579–1580 ~1:27:39; 2 Dec L1721 ~1:37:52 ("अपने हाथ से नहीं काटता"), 2 Dec L2923–2925 ~2:45:21; 10 Dec L1841–1842 ~2:09:14 ("आज से नहीं काटना"); 17 Dec L2539–2541 ~2:24:21, 17 Dec L2620–2633 ~2:29:02.
- Observed manual exits (9, in 6 broadcasts): gold T1 booked by hand before target/trail 27 Nov L1855–1879 ~1:29:41; BTC reduced by hand at US open 27 Nov L2363 ~1:53:39; closed small BTC position by hand to re-enter 29 Nov L1089–1091 ~1:02:05; trade #5 "removed… cut at BE" 29 Nov L2189–2193 ~2:04:42; T2 booked at his own call ("कर लेता हूं") 30 Nov L1278–1280 ~1:10:40; T2 "I will cut the trade" 2 Dec L1316 ~1:15:30; T3 "बंद करो" 2 Dec L1736 ~1:38:40 and "exited out of fear" 2 Dec L2137 ~2:01:35; "my biggest trade I cut" 10 Dec L1910–1911 ~2:13:50; NQ #3 "close, book, exit" 17 Dec L2011–2012 ~1:52:39 (UNCLEAR: may be a TP-level exit, cf. "when TP is touched you have to book" 17 Dec L2672 ~2:32:01).
- Count: rule stated 14×; broken 8× clearly + 1 unclear. Note: he distinguishes booking profit from cutting a loss; the rule as worded is absolute.

### 3.2 Trailing / breakeven / "don't touch the trade"
- Stated anti-trailing / hold / don't touch (13 instances, 11 broadcasts): don't touch after entry 26 Nov L0965–0969 ~0:44:42; "won't trail, will take full SL" 29 Nov L2226–2235 ~2:06:40, over-trailing is his mistake 29 Nov L2553–2562 ~2:25:28; avoid touching SL repeatedly 30 Nov L1599–1603 ~1:28:50; don't touch after taking 1 Dec L0242–0247 ~0:12:24; don't trail early 2 Dec L0664–0665 ~0:37:43; hold to 3-4-5R 4 Dec L0451–0456 ~0:26:49; give full SL, don't trail a small SL 8 Dec L0743–0747 ~0:48:09, 8 Dec L2007–2011 ~2:07:56; BE not worth it 11 Dec pt2 L1675–1680 ~1:55:59; never exit early 13 Dec L1083–1094 ~0:54:55; no cheap trailing (to viewers) 14 Dec L1231–1233 ~1:31:46; "trailing kills your trade / no trailing anywhere" 17 Dec L1203 ~1:07:05, 17 Dec L1231–1233 ~1:08:46.
- Stated pro-trailing (5): trail when lot is big 25 Nov L1079–1087 ~0:51:47; space first, trail later 25 Nov L1398 ~1:06:48; "never exit partial, trail your profits" 2 Dec L2019–2020 ~1:54:56; "I'll trail" 11 Dec pt2 L1726 ~1:59:52; "my nature is a trailing one" 17 Dec L2455–2456 ~2:19:12.
- Observed tighten/BE/trail (≥20 actions, 13 broadcasts): 26 Nov L1083–1131 ~0:49:59, 26 Nov L1322–1338 ~1:01:23; 29 Nov L2814–2817 ~2:39:58, 29 Nov L2950–2960 ~2:47:40, 29 Nov L3119–3130 ~2:57:20, exit on the trailing stop 29 Nov L3175–3200 ~3:00:24; BE despite "plan says no BE" 30 Nov L0431–0432 ~0:24:19 → 30 Nov L0513–0514 ~0:28:50; moved SL before the low broke, "mistake" 30 Nov L1646–1650 ~1:31:31; locks 11k/13k, trails under green candle 1 Dec L0586–0590 ~0:30:22, 1 Dec L0663–0664 ~0:34:31; trailed on "data changed" then regretted 2 Dec L1253–1276 ~1:12:01, 2 Dec L1397–1403 ~1:20:11; BE "let's not take risk" 4 Dec L1392–1395 ~1:26:23; BE soon after entry 8 Dec L0850 ~0:55:07, 8 Dec L0888 ~0:57:31, tightened/reverted/tightened 8 Dec L2065–2079 ~2:11:34, 8 Dec L2199–2206 ~2:19:35, calls the early move a mistake 8 Dec L2071–2072 ~2:11:50; cheap trailing on Exness 10 Dec L1889–1895 ~2:12:31; BE then cost-to-cost exit after peak "54,000" open profit 11 Dec pt2 L1746–1751 ~2:01:13, 11 Dec pt2 L1800–1806 ~2:04:45; SL halved then BE 13 Dec L2829–2875 ~2:21:39; BE placed then undone 16 Dec L0874 ~0:53:49, 16 Dec L0908–0911 ~0:56:04; trailing system order exit 17 Dec L0357–0364 ~0:20:49, trailed to "white line" 17 Dec L1923–1942 ~1:47:49, trailing stop 17 Dec L2417 ~2:16:55.
- Count: anti-trailing stated in 11 broadcasts; early tightening/BE/trailing observed in 13. He self-labels it a mistake in ≥4 cases (30 Nov, 2 Dec, 8 Dec, 11 Dec pt2).

### 3.3 Max stop-losses per day
| Date | Stated limit | Observed | Match |
|---|---|---|---|
| 25 Nov | "always max 2 SL" 25 Nov L0324 ~0:15:15; "one more try" after SL 25 Nov L1298 ~1:02:02; later "3rd SL… won't take a 4th" 25 Nov L2684–2699 ~2:10:10 | 1 SL + BE/partial + 1 open; limit not reached | 2 vs 3 within one stream |
| 26 Nov | "two SLs hit → stop" (counts a BE as one) 26 Nov L1717 ~1:19:04 | 2 trades, stopped | consistent; BE counted as SL |
| 27 Nov | plan 3 SLs 27 Nov L0379 ~0:18:00 | no limit reached | n/a |
| 30 Nov | plan 3 SLs 30 Nov L0162 ~0:08:30; scalp not counted 30 Nov L1118 ~1:02:11 | — | n/a |
| 2 Dec | "plan 3, max is normally 2" 2 Dec L0655–0661 ~0:37:09 | 1 SL in 4 trades | within |
| 4 Dec | planned 3, "will stop at 2" 4 Dec L1161–1163 ~1:11:15; BE "no loss, can take one more" 4 Dec L1458–1460 ~1:30:28 | 1 SL + 1 BE + T3; stopped "to avoid a 3rd SL" 4 Dec L1627 ~1:40:46 | BE not counted |
| 8 Dec | "our 3-SL rule… 1 BE and 1 SL so far" 8 Dec L1679 ~1:47:16 | ended "two SLs" 8 Dec L2242 ~2:22:12 | BE not counted |
| 9 Dec | 2 9 Dec L0148 ~0:10:20, 9 Dec L0592 ~0:44:37, "will show you the 2-SL rule" 9 Dec L0602 ~0:45:22 → "only one SL day for me" 9 Dec L1642–1643 ~1:58:55 | re-entered after 1st SL calling it "same trade, not a new trade" 9 Dec L1737–1738 ~2:05:43; 2 SLs on one idea 9 Dec L1795 ~2:09:43 | **broken** (1-SL limit) |
| 11 Dec pt2 | close the day after the 2nd SL 11 Dec pt2 L0980–0981 ~1:06:54 | closed after 1 SL + BE 11 Dec pt2 L1764–1765 ~2:02:27 | stricter |
| 14 Dec | close after 2 SLs 14 Dec L0591–0593 ~0:45:06; "three stop, two SL plan" 14 Dec L0604 ~0:46:05 | closed after 1 SL 14 Dec L1103–1105 ~1:22:35 | stricter |
| 17 Dec | NQ: "two trades a day, two SLs" 17 Dec L0889–0896 ~0:50:12 | 3 NQ shorts 17 Dec L0920–0923 ~0:51:51 | **broken** (trade count) |
| 18 Dec | 3-SL plan 18 Dec L0102–0110 ~0:05:59 (per day or per asset unclear) | no SL hit | untested |
- Count: limit stated as 1 (1 broadcast), 2 (7), 3 (7); within-stream changes on 25 Nov, 4 Dec, 9 Dec, 14 Dec. Broken 2×, stricter 2×. A BE counts as an SL on 26 Nov but not on 4 Dec / 8 Dec.

### 3.4 "Last trade of the day" declarations
- Declared, then traded again (7 breaks, 6 broadcasts): BTC T3 "last trade of the day" 25 Nov L2218 ~1:48:11 → gold T4 25 Nov L2557–2565 ~2:03:59; "that's it for the day" 27 Nov L2481–2484 ~1:59:09 → gold T3 out of FOMO 27 Nov L2569–2616 ~2:03:22; "last trade of the night" 29 Nov L2097 ~2:00:01 → trade #6 29 Nov L2221 ~2:06:22; "this will be the last trade" 4 Dec L0538 ~0:32:26 → T2 4 Dec L1294–1296 ~1:20:01; "this is my last trade" 4 Dec L1161 ~1:11:15 → T3 4 Dec L1594–1603 ~1:38:52 ("BE = no loss" 4 Dec L1458–1460 ~1:30:28); "last trade of the day" 8 Dec L1612 ~1:43:08 → trade 3 8 Dec L1651–1683 ~1:45:26; "my last trade of the day" 17 Dec L1459 ~1:21:44, 17 Dec L1498 ~1:23:38 → gold #6 17 Dec L2115 ~1:58:40.
- Declared and kept (≥8): 25 Nov L2560 ~2:04:08, 26 Nov L1674 ~1:17:10, 2 Dec L2826 ~2:39:52, 8 Dec L1854 ~1:58:23, 11 Dec pt2 L1349 ~1:32:32, 16 Dec L1600 ~1:39:13 (NQ), 17 Dec L0914 ~0:51:33 (NQ), 1 Dec L1047–1050 ~0:53:59 (stops after two winners).
- Count: ~15 declarations, 7 broken (≈ half).

### 3.5 BTC sell-only
- Stated (4 broadcasts): "I always take sell trades in BTC; I took a long because the data says" 2 Dec L0375–0377 ~0:20:55; "for trading don't buy, total sell bias" 6 Dec L0714–0716 ~0:29:28; never plan BTC buys 10 Dec L0109–0110 ~0:06:28; separate written rule sets, BTC sell-only 17 Dec L2109–2113 ~1:58:20.
- Observed: 11 own BTC trades in the corpus (25 Nov T2, T3; 27 Nov #2; 29 Nov #3, #5, #6; 30 Nov #3; 2 Dec T0, T1; 13 Dec #1, #2): 9 shorts, **2 longs, both 2 Dec** (T1 2 Dec L0170–0198 ~0:09:14; T0 inferred long), justified "trade what you see" 2 Dec L0631 ~0:35:44. 1 BTC bought as investment 6 Dec L0709–0713 ~0:29:15 (labelled investing, not a breach).
- Count: 2/11 breaches, 1 broadcast; the rule and the breach are stated in the same breath on 2 Dec.

### 3.6 No event / news trading
- Stated (≥17 instances, 8 broadcasts): 29 Nov L3075–3089 ~2:54:51; 30 Nov L2014 ~1:51:12; "trading at event time is not my nature" 4 Dec L0044–0046 ~0:02:02, "I don't even trade on event days" 4 Dec L0774 ~0:46:43; 8 Dec L0213 ~0:13:32; "never trade any event" 9 Dec L0019–0021 ~0:01:02, 9 Dec L0241 ~0:17:39, 9 Dec L0493 ~0:36:57, new rule "no trading on event days at all" 9 Dec L1743–1746 ~2:06:05, 9 Dec L1803–1806 ~2:10:19; 10 Dec L0087–0093 ~0:04:59, 10 Dec L0265–0267 ~0:16:57, "news trading kills discipline" 10 Dec L1029–1030 ~1:11:30, "from next time event trades zero" 10 Dec L1475–1478 ~1:42:46; won't trade Tuesday's event 13 Dec L0278–0292 ~0:13:55, 14 Dec L0192–0196 ~0:14:22.
- Observed event-day own trades (4 days): NFP — T1 ~10 min after release 4 Dec L0222–0224 ~0:12:29 plus T2, T3; FOMC day — pre-event trades ending in SLs 9 Dec L1795 ~2:09:43; CPI — deliberate no-SL contrarian sell with reduced balance 10 Dec L1205–1209 ~1:23:54, 10 Dec L1271–1296 ~1:28:29, saved only because unfilled 10 Dec L1306 ~1:31:01, then post-CPI sells; 16 Dec NQ "event-type extra trade" 16 Dec L0408–0410 ~0:24:48 with an event ~15 min away 16 Dec L0231 ~0:14:06.
- Kept: skipped a good PA buy because of the upcoming event 10 Dec L0945 ~1:05:18; no stream on 15 Dec event day.
- Count: rule restated/tightened after each breach (9 Dec, 10 Dec); broken on 4 of the 5 event days that had a stream.

### 3.7 No early entry / wait for the close
- Stated: wait for M5 close 25 Nov L2197 ~1:47:13; "don't press early entry" 11 Dec pt2 L0208–0209 ~0:13:38; "can't trade an open candle", wait for 1m + 5m bearish close 13 Dec L0951–0963 ~0:48:18; "can't trust 1-min on BTC" 13 Dec L0933–0935 ~0:47:20; wait for confirmation even if missed 8 Dec L0588–0598 ~0:38:38; wait for the sweep before selling 13 Dec L1531–1533 ~1:17:10; don't take the first pullback 18 Dec L1143–1147 ~1:11:38. Counter-statement: on 1-min you can't wait for the close 6 Dec L0880–0884 ~0:36:26, 29 Nov L1446–1449 ~1:22:21.
- Observed early (9, 6 broadcasts): T1 with ~22 s left 25 Nov L1290–1293 ~1:01:40; T2 before close, lost 25 Nov L2059–2062 ~1:40:08, 25 Nov L2117–2119 ~1:42:57; entries ~1.5 h before US open while advising viewers to wait 27 Nov L1612–1616 ~1:17:43; T1 possibly before the high broke 11 Dec pt2 L0568 ~0:38:34; "a little early entry, but fine" 11 Dec pt2 L1333 ~1:31:25; #1 accidental button press 13 Dec L0975–0978 ~0:49:35, #1 before the 48k sweep 13 Dec L1221–1227 ~1:01:49, #2 on an open 1-min candle 13 Dec L2345–2348 ~1:57:57; NQ at the open vs "wait a bit" 16 Dec L1492–1493 ~1:33:10, 16 Dec L1497–1519 ~1:33:28; gold short on the first pullback, "risky" 18 Dec L1253–1255 ~1:18:30.
- Kept: waited through several failed low-break attempts 8 Dec L0641–0668 ~0:42:01.

### 3.8 TP open vs fixed TP / partials
- Stated TP open / no TP (8): 25 Nov L2664 ~2:09:16; "TP always open, I hold long" 27 Nov L0396–0407 ~0:18:43; "I never trust TP" 29 Nov L2509–2516 ~2:23:02; "keep TP open" 2 Dec L0469–0481 ~0:26:09; "never set a TP in life" 8 Dec L0775–0777 ~0:50:22, 8 Dec L0963 ~1:02:14, 8 Dec L2119 ~2:14:56. Stated no partials: 2 Dec L2015–2020 ~1:54:41; 13 Dec L1167–1170 ~0:59:08.
- Stated fixed TP: "TP at 1:2, nothing else" 30 Nov L0146–0149 ~0:07:41; scalp TP at zone 26 Nov L0861 ~0:39:41; TP1/TP2/TP3 11 Dec pt2 L1638–1639 ~1:53:23.
- Observed: TP at 3430 liquidity, booked 25 Nov L1617 ~1:17:50, 25 Nov L1636 ~1:18:41; booked at support 27 Nov L1855–1867 ~1:29:41; partial reduce 27 Nov L2363 ~1:53:39; names TP 60,000 and tells viewers to set it 29 Nov L2166–2172 ~2:03:24; drags TP as it nears, then exits on trail for less 30 Nov L0711 ~0:40:14, 30 Nov L0766–0775 ~0:43:13; partial books 2 Dec L1312 ~1:15:16, 2 Dec L1730–1733 ~1:38:23, 2 Dec L2878–2880 ~2:42:55; big account booked at TP1 because of event volatility 10 Dec L1528–1531 ~1:46:29.
- Count: "open TP" stated 8×; TP booked at a level / partial observed 9× across 6 broadcasts.

### 3.9 Position size
- "Very low quantity today" 26 Nov L0518–0520 ~0:23:40 vs Trade 1 built to 10 lots 26 Nov L0978 ~0:45:18, 26 Nov L1090 ~0:50:18, Trade 2 accidentally 10+10 26 Nov L1668 ~1:16:54, 26 Nov L1705 ~1:18:35.
- "Small quantity today" 27 Nov L0119–0122 ~0:05:19 vs 20 lots on an accidental press 27 Nov L0472–0474 ~0:21:56, ~35 lots 27 Nov L2169 ~1:44:30.
- "I don't believe in lot size" 1 Dec L1117 ~0:57:53 vs planned 10 lots 1 Dec L0377 ~0:19:17, 60 lots 1 Dec L0949 ~0:49:03 (consistent if lots derive from $ risk 1 Dec L0957–0962 ~0:49:32).
- "Big lots only when the SL is small" 2 Dec L0438–0440 ~0:24:20 vs T3 "genuine SL, keep it big" 2 Dec L1656–1661 ~1:34:19.
- "I always trade 10 lots" 17 Dec L1098–1099 ~1:01:02 vs gold #4 with 5 lots 17 Dec L1015–1016 ~0:56:37.
- "My SLs are very small" 29 Nov L2472–2473 ~2:20:48 vs stated loss at SL "12,300" 29 Nov L2277 ~2:09:23.
- On-screen size is not full size: the shown account is viewer-sized; the larger Exness account is entered earlier and mostly not shown 25 Nov L2028–2036 ~1:38:33, 2 Dec L1778–1787 ~1:40:55.
- Count: 6 stated-vs-observed size conflicts; plus hidden-account caveat in 2 broadcasts.

### 3.10 RR claims vs observed
- Stated minimums: 1:1.5–1:2 25 Nov L0054 ~0:02:17; 1:2 scalp 26 Nov L0855 ~0:39:25; min 1:3 BTC 27 Nov L0485 ~0:22:34; "1:23 minimum, 4 today" (SUSPECT) 29 Nov L0762–0765 ~0:44:06; target ≥ ~1:5 29 Nov L2231–2234 ~2:06:59; "1:4–1:5 traders" 30 Nov L0198 ~0:10:44; ≥1:4 1 Dec L0964–0970 ~0:49:55; 1:2 base, "beyond 1:2" 2 Dec L1203–1205 ~1:09:08; ≥1:3 8 Dec L0427 ~0:27:48; 2.69 "too low for me" 9 Dec L0838 ~1:01:56; min 1:3 13 Dec L1050–1052 ~0:53:21, 14 Dec L0741–0742 ~0:56:22; want 1:2 not 1:1.5 16 Dec L0769–0773 ~0:46:59.
- Observed below his own minimum: fixed 1:2 TP 30 Nov L0146 ~0:07:41; plans 1:2 on both gold trades on a day he calls himself a 1:4–1:5 trader 30 Nov L1128 ~1:02:48; 1:2 talk and 1:2 advice on a "min 1:3" day 13 Dec L2443–2457 ~2:02:30; 1:1.12 after widening SL 16 Dec L0822–0826 ~0:50:33; "$6 SL for $10 target is bad RR" then plans exactly that on a breakout 11 Dec pt1 L0222–0227 ~0:12:42 vs 11 Dec pt1 L0402–0412 ~0:24:10; "moderate RR" sell 9 Dec L1653–1655 ~1:59:45.

---

## 4. Contradictions between streams

| Topic | Statement A | Statement B (and more) |
|---|---|---|
| Take-profit | Fixed 1:2 TP, "nothing else" 30 Nov L0146–0149 ~0:07:41 | "Never set a TP in life" 8 Dec L0775–0777 ~0:50:22; TP1/TP2/TP3 named 11 Dec pt2 L1638–1639 ~1:53:23; "keep TP open" 2 Dec L0469–0481 ~0:26:09 |
| RR minimum | 1:1.5 or 1:2 fixed 25 Nov L0054 ~0:02:17 | 1:3 13 Dec L1050–1052 ~0:53:21, 14 Dec L0741–0742 ~0:56:22; 1:4 1 Dec L0964–0970 ~0:49:55; "1:4–1:5 traders" 30 Nov L0198 ~0:10:44; "proper RR is 1:5–1:7" 1 Dec L1104–1105 ~0:57:13; 1:1.5 fine for option buying 13 Dec L1978–1981 ~1:39:38 |
| Trailing | Trail when lot is big 25 Nov L1079–1087 ~0:51:47; "trail your profits" 2 Dec L2019–2020 ~1:54:56 | "Trailing kills your trade, no trailing anywhere" 17 Dec L1203 ~1:07:05; same stream "my nature is trailing" 17 Dec L2455–2456 ~2:19:12 |
| SL size | "Tight SL is a trap; give space" 27 Nov L0365 ~0:17:17, 9 Dec L1775 ~2:08:21 | "Very small SL" 26 Nov L0825 ~0:38:03; "$5 SL feels big" 8 Dec L0060 ~0:03:26; "tiny SL, big size" 8 Dec L0353 ~0:22:51 |
| Max SLs/day | 2 9 Dec L0148 ~0:10:20, 11 Dec pt2 L0980–0981 ~1:06:54 | 3 2 Dec L0655–0661 ~0:37:09, 8 Dec L1679 ~1:47:16; 1 9 Dec L1642–1643 ~1:58:55 |
| Session | NY session gives the good gold move 29 Nov L3221–3222 ~3:03:03 | "If it were NY session I probably wouldn't take it" 1 Dec L0456–0459 ~0:23:26; NQ "before US open; after open very hard" 17 Dec L2104–2108 ~1:58:00 vs NQ traded at the open 16 Dec L1497–1519 ~1:33:28 |
| BTC entry TF | "Can't trust 1-min on BTC" 13 Dec L0933–0935 ~0:47:20 | BTC entries on 1-min 13 Dec L2349 ~1:58:06; waits for a 1-min close 29 Nov L2084–2086 ~1:59:27 vs "on 1-min you don't wait for the close" 6 Dec L0880–0884 ~0:36:26 |
| Breakouts | Rarely trades breakouts 30 Nov L0231–0233 ~0:12:46, 4 Dec L1472–1476 ~1:31:11 | Entries on low-break / breakdown 30 Nov L1115–1118 ~1:02:04, 4 Dec L1603 ~1:39:28 |
| Sweep count | Buys need two sweeps, sells enter on the first 9 Dec L0361–0363 ~0:26:39 | His own sell after the second sweep 9 Dec L1770–1773 ~2:07:56 |
| FVG | "FVGs aren't good, order blocks are best" 18 Dec L0346–0350 ~0:21:00 | Adds on the FVG tap 11 Dec pt2 L1386–1389 ~1:35:10, 14 Dec L0799–0800 ~1:00:32; FVG zones and NQ trail in the same 18 Dec stream |
| Weekends | Professionals shouldn't trade BTC on weekends 29 Nov L0147–0148 ~0:08:06; "weekends are useless" 13 Dec L0024–0027 ~0:00:58 | Sunday BTC trades on both days |
| FRVP | FRVP = his reversal strategy 9 Dec L0762 ~0:56:24; draws FRVP 6 Dec L0412–0451 ~0:16:31 | "FRVP is a beginner strategy, switched off" 11 Dec pt2 L1041–1054 ~1:11:15 |
| VWAP (same stream) | "VWAP is a very important thing" 26 Nov L0407 ~0:18:41 | "VWAP is useless, deleting it" 26 Nov L1007 ~0:46:36 |
| Event days | "Price action doesn't work on event days" 10 Dec L0939 ~1:04:57 | His post-CPI PA/OB sells worked 10 Dec L1479–1481 ~1:43:01 |
| EMA | "EMAs do nothing, a shadow of price" 2 Dec L0868–0890 ~0:49:18; EMA only for stocks 9 Dec L1350 ~1:38:56, 14 Dec L0349–0356 ~0:25:47 | Looks for the weekly 200 EMA 6 Dec L0584–0592 ~0:24:01; demonstrates 200 MA on COMEX 9 Dec L1366–1374 ~1:40:02 (no decision) |

---

## 5. Claims vs evidence

### 5.1 Profit / accuracy claims made on stream (claims only — not evidence)
- "Around a 1.5 crore day" 25 Nov L1657 ~1:19:47; "1,30,000 here… 30,000… 1,80,000 dollars today" 25 Nov L2512–2514 ~2:01:35 (does not add up).
- Withdrew "$1 lakh" from Exness yesterday 26 Nov L1357 ~1:02:55.
- "$72,000" 2 Dec L1324 ~1:15:51; "$1,16,000 day today too" 2 Dec L2939 ~2:46:16.
- 3-month broker stats: "100 रेट 39%" (likely win rate 39%), expectancy $500, profit factor 1.4 30 Nov L2025–2028 ~1:51:53.
- "My SL is on 92% of trades" 29 Nov L1722 ~1:38:51; "92–93% of my trades have an SL" 30 Nov L0557 ~0:31:15.
- 1-month "Trade Pulse": best trade 16k, net profit "1 lakh 17 hazar", win rate 51%, PF 2.87, expectancy $1,700 13 Dec L1673–1683 ~1:24:22 (Zuperior account; period and currency unclear).
- Option buying "profitable for 1.5–2 years" 13 Dec L1977 ~1:39:35.
- "My TP here is $29,000; there it was 2.5–3 lakh dollars" 10 Dec L1884–1887 ~2:12:08.
- "$20,000 in the account is my risk" 16 Dec L1010 ~1:02:36; "$20,000 risk → 80,000" and withdrawal of 81,800 (open question in evidence) 16 Dec L1005 ~1:02:19.
- "$2,06,000… of which $1,06,000 was yesterday's [loss]" 17 Dec L1994–1996 ~1:51:39; "full $2 lakh 6 thousand from Exness" 17 Dec L2204 ~2:04:00.
- Drawdown "started at 70, came to 54, i.e. 16000 drawdown" 8 Dec L2242 ~2:22:12.
- "Two secrets: RR and big lot size" 4 Dec L0440–0442 ~0:26:00; "market gave me more money because of RR" 9 Dec L0210 ~0:15:11.

### 5.2 RR quoted live vs in his own recap
- 1 Dec trade 2: live "how a trader can book **1:10** in front of you" 1 Dec L0980–0983 ~0:50:37 vs recap "second trade RR **1:5.5 or 1:6**" 1 Dec L1249–1251 ~1:04:52; also "1:4 at $3674" 1 Dec L0972–0974 ~0:50:14 while saying "we had crossed 3700" 1 Dec L0989–0990 ~0:51:07.
- 27 Nov BTC: "1:5 sorry 1:9" 27 Nov L2277 ~1:49:40; gold "1:3 genuinely, $26" 27 Nov L1836 ~1:28:46.
- 25 Nov BTC T3 "1:5 type" planned 25 Nov L2325 ~1:52:58; outcome not stated at that ratio.
- 10 Dec: booked result "not a good RR for me" 10 Dec L1630 ~1:54:00 after describing a $20 goal 10 Dec L1512–1513 ~1:45:22.
- Inference: live RR statements run higher than his own recaps where both exist; only one direct pair (1 Dec) is available, so this is UNCERTAIN.

---

## 6. Data-quality discrepancies

### 6.1 Weekday vs file date
- 16 Dec file (calendar: Wednesday). Supports Wednesday: 14 Dec ends "see you Wednesday" 14 Dec L1709–1711 ~2:03:41; 14 Dec says the event is "15 Dec Tuesday" 14 Dec L0082–0099 ~0:05:44 and 16 Dec refers to "yesterday's news" 16 Dec L0046–0048 ~0:02:24. Neutral: "I regret Monday" 16 Dec L0300–0301 ~0:18:29.
- 17 Dec file (calendar: Thursday). Spoken weekday flips: "Friday" 17 Dec L1660 ~1:32:46, "Monday" 17 Dec L2020 ~1:53:12, weekend plans 17 Dec L2346–2350 ~2:12:53; then "not Friday, Thursday?… what are you saying… Wednesday today, great session tomorrow" 17 Dec L2659–2663 ~2:31:18, explaining he wrote his journal after midnight 17 Dec L2664–2666 ~2:31:32. Unresolved: either the label is off by a day or he misspoke. Needs YouTube stream timestamps.
- Weekend streams (29 Nov Sun, 6 Dec Sun, 13 Dec Sun) match the calendar; gold closed, BTC traded.

### 6.2 Garbled broker / platform names
- One broker appears under ≥8 spellings: जुपिटर / जुपिरियर / जूपियर / सुपीरियर (25 Nov L1652 ~1:19:29, 25 Nov L1837 ~1:29:11, 25 Nov L1903 ~1:32:33); सुपीरियर / zपीरे / ज़बीरे / जुपेरियर and "X प्लस" (29 Nov L2190 ~2:04:46); ज़बीर (1 Dec L0602–0604 ~0:31:17); ज़ुपिरिया (13 Dec L1684 ~1:24:59); ज़ुपीरियन / जुपिटर / Zupider / ज़ुपिरा / "XTS" (17 Dec L2657 ~2:31:13). Exness also as एक्सनेक्स / एक्सNS / "एक्स नेस". Whether "X plus" and "XTS" are separate accounts is unknown.

### 6.3 Inconsistent P&L / risk figures (his figures; not reconciled)
- 25 Nov: 1,30,000 + 30,000 ≠ 1,80,000 25 Nov L2512–2514 ~2:01:35.
- 26 Nov: "BE exit, no loss" 26 Nov L1494–1495 ~1:09:02 vs "850 / 500–1000 loss" 26 Nov L1571–1572 ~1:12:26 for the same exit.
- 27 Nov: gold booked "$1,000" in 5 lots 27 Nov L1877–1878 ~1:30:46 vs "11 profit" 27 Nov L2060 ~1:39:18 and "11000 booked in gold" 27 Nov L2316 ~1:51:25.
- 29 Nov trade #6 risk: 12,300 29 Nov L2277 ~2:09:23, "$52 SL" 29 Nov L2281 ~2:09:35, "$1,000 SL" 29 Nov L2645 ~2:30:44, "$50" 29 Nov L2714 ~2:34:16, "$8,000" 29 Nov L2817 ~2:40:06.
- 13 Dec: planned $3,000 13 Dec L0972 ~0:49:25; calculator $500–600 13 Dec L0993–0997 ~0:50:33; loss $1,000 13 Dec L1210–1212 ~1:01:20; trade #2 risk $1,300 13 Dec L2397–2399 ~2:00:23 then $2,300 13 Dec L2457 ~2:03:16.
- 17 Dec NQ #1: $38K running vs $20K vs $22K (evidence file §6); ₹ and $ mixed 17 Dec L2593–2595 ~2:27:29.
- 18 Dec gold risk: $3,000 18 Dec L1249 ~1:18:14 vs "only $6,000" 18 Dec L1273–1274 ~1:19:46.
- 10 Dec account figures "$73,000", "185/176", "70" within minutes (10 Dec L1528 ~1:46:29 and evidence §6).

### 6.4 SUSPECT numbers — top 20 (raw text kept; no silent fixes)
| # | Date / line | Raw text | Why suspect |
|---|---|---|---|
| 1 | 25 Nov L0279 ~0:13:03, 25 Nov L1064 ~0:51:04 vs 27 Nov L0038 ~0:01:24, 27 Nov L0288 ~0:13:30 | "3490", "3430 पे लिक्विडिटी" vs "3700 का राउंड नंबर", "3687" | Gold scale jumps ~$200 in two days (34xx on 25 Nov, 37xx from 27 Nov). Real move, caption "4" for "7", or different feed — check COMEX history. |
| 2 | 27 Nov L0404 ~0:19:04 | "3468 पे शॉर्ट किए 38 तक होल्ड किए" | Recap price at 34xx while live gold that day is 37xx. |
| 3 | 25 Nov L2512–2514 ~2:01:35 | "1,30,000 … 30,000 1,80,000 डॉलर" | Sum does not match. |
| 4 | 25 Nov L1308 ~1:02:33 | "स्टॉप लॉस डाल दो 3000 समथिंग का" | $ risk or price level? |
| 5 | 26 Nov L0338 ~0:15:46 vs 26 Nov L0765–0767 ~0:35:18 | "64000 का" vs "24,500 … 450" | Two BTC scales in one stream. |
| 6 | 27 Nov L1878 ~1:30:49 vs 27 Nov L2316 ~1:51:25 | "$1,000 बुक" vs "11000 बुक किया" | Same gold booking, 11× apart. |
| 7 | 29 Nov L0762 ~0:44:06 | "1:23 तो मिनिमम चाहिए" | Likely "1:2–3"; literal 1:23 is off-scale. |
| 8 | 29 Nov L2281 ~2:09:35 | "$52 का एसएल है" | Conflicts with 12,300 loss at SL 29 Nov L2277 ~2:09:23 and $1,000 29 Nov L2645 ~2:30:44; maybe $520 or price points. |
| 9 | 29 Nov L2228 ~2:06:47 | "पूरा एसएल लूंगा क्योंकि ये $1 का है" | "$1" SL on BTC is off-scale. |
| 10 | 30 Nov L2025 ~1:51:53 | "100 रेट 39%" | Probably "win rate 39%". |
| 11 | 30 Nov L1420–1421 ~1:18:26 | "रिस्क मोर देन 1/th ऑफ योर प्रॉफिट" | Fraction lost in captions (1/10th?). |
| 12 | 30 Nov L1400 ~1:17:25 | "$340 से $59 तक $340 का टारगेट" | BTC target unit unclear. |
| 13 | 1 Dec L0974 ~0:50:22 | "$3674. लो 1:4 हो गया" | Conflicts with "3700 crossed" 1 Dec L0989–0990 ~0:51:07; maybe 3704. |
| 14 | 4 Dec L0173 ~0:09:34, 4 Dec L0283–0285 ~0:16:28 | "$4950 पे", "4750 … 47 से 50" | Off-scale for 37xx gold; likely 3749.50 / 3747–3750. |
| 15 | 8 Dec L0698 ~0:45:25 | "$1 का स्टॉप लॉस लेना है… बड़ा स्टॉप लॉस है" | "$1" called big; likely $10 or a garble. |
| 16 | 8 Dec L2244 ~2:22:21 | "14 14 छोटे-छोटे एसएल हो गए" | Meaning unclear (two SLs observed that day). |
| 17 | 9 Dec L0937 ~1:09:29 | "$1 का टीपी है। मिनिमम" | Likely $10. Also "325" target 9 Dec L0321 ~0:23:36 (likely 3825). |
| 18 | 10 Dec L1513 ~1:45:27, 10 Dec L0034 ~0:01:39 | "74 से 54 यानी $20"; "ब्रेकआउट ऊपर टिल 3878" | Shorthand (3774→3754?); 3878 vs 3772–3800 levels the same day. |
| 19 | 11 Dec pt2 L0493 ~0:33:11 | "30,500 पे लिक्विडिटी है $20 ऊपर" | Off-scale for gold at ~37xx. |
| 20 | 16 Dec L0809 ~0:49:40; 17 Dec L1427 ~1:19:55 vs 17 Dec L2138–2139 ~2:00:03; 18 Dec L0991 ~1:02:09 | "35658 3665"; "स्प्रेड 2.2" vs "22 20 सेंट"; "टारगेट है 510 से … $40" | Garbled level; spread 2.2 vs $0.20–0.22; "510" shorthand. |

Total SUSPECT flags raised by stream readers: 110 across 19 evidence files (count of "SUSPECT" lines; the 14 Dec duplicate adds none).

---

## Citation spot-check (opened in annotated transcripts)
1. 29 Nov L1597–1600 — "फिबोनाची मार्क किया। गोल्डन ज़ोन… गोल्डन ज़ोन पे ही काम कर रहा हूं" — OK.
2. 26 Nov L0389–0390 — "वी वैप लगाता हूं / वी वैप" (Devanagari VWAP) — OK.
3. 30 Nov L0873–0877 — "वीवप लगा के भी देख लेंगे… बेकार टाइप का क्यों खुलता… बहुत दूर है" — OK (spelling missed by earlier counts).
4. 8 Dec L0775–0777 — "स्टॉप लॉस और टीपी बिल्कुल नहीं लगाना कभी लाइफ में" — OK.
5. 30 Nov L0146–0149 — "टीपी जस्ट जैसा इसका 1:2 है वही बना के रखूंगा… 1:2 बस" — OK.
6. 2 Dec L0376–0377 — "बिटकॉइन में सेल ट्रेड लेता हूं। मैंने लॉन्ग ट्रेड लिया है क्योंकि डाटा कहता" — OK.
7. 11 Dec pt2 L0208–0209 / L1333 — "अर्ली एंट्री नहीं दबाना है" / "थोड़ा सा अर्ली एंट्री हो गया बट ठीक है" — OK.
8. 9 Dec L1642–1643 — "नो टू एसएल ओनली वन एसएल डे है" — OK.
9. 17 Dec L2455–2456 — "मेरा नेचर ही ट्रेलिंग वाला है" — OK.
10. 30 Nov "92–93% trades have SL" — topic file gave L0553; actual line is L0557 — CORRECTED.
11. 1 Dec L0982 / L1249–1251 — "बुक 1:10" vs "1 5.5 या 1:6" — OK.
12. 17 Dec L2659–2666 — weekday correction and "12:00 बजे के बाद जर्नल" — OK.
