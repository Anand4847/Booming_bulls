# Booming Bulls / Anish Singh Thakur: reconstructed live trade log, 25 Nov – 18 Dec 2026

**Summary (3 lines)**
1. 54 own trade rows: 52 live setups (gold 31, BTC 12, Nasdaq 8, 1 unclear instrument) plus 2 risk-calculator demo orders on 13 Dec; 40 shorts, 13 longs. Outcomes as he stated them: 7 TP, 16 SL, 6 breakeven, 12 manual closes, 7 trailing exits, 1 mixed, 5 not stated.
2. Most entries are a break of a trigger candle's low/high (29 of 52); 20 name a liquidity sweep; 5 cite VWAP (26 Nov, 10 Dec, 18 Dec only); none cite Fibonacci, Stochastic RSI or EMA.
3. Sizes shown understate his real exposure (he says his larger Exness account is mostly hidden), and all P&L figures are his claims, often garbled; nothing is computed or totalled.

**Coverage.** 20 transcript files = 19 unique streams (14 Dec duplicate counted once; 11 Dec one session in two parts), 25 Nov – 18 Dec 2026, ~39 hours, all read line by line. Times are estimates (± a few minutes); citations are `DD Mon L#### ~h:mm:ss`.

Educational research only. This is not financial advice and makes no claim about performance. No P&L is computed or totalled. A dollar or rupee figure appears only inside an outcome cell, quoted as "he says: …", and it is his on-stream claim, not evidence.

## 1. Header

**Scope.** Every trade he says he took live (own account), plus planned/missed trades, recaps of earlier trades, and viewer trades mentioned on stream. Main instruments: gold (COMEX GC levels as spoken), BTC (CFD), Nasdaq (NQ / "US TEC" CFD). No forex pair other than gold was traded live.

**Coverage.** 19 unique streams (20 transcript files), about 39 hours, 25 Nov – 18 Dec 2026. Sources: `bytopic/sec3.md` (per-stream trade tables built by readers who read every line), `sec1.md`, `sec4.md`, `sec0.md`, `evidence/*.md`. Unclear rows were checked against `annotated/*.txt`.

**Times are estimates.** The cleaned captions have no real timestamps. Every `~h:mm:ss` is a linear interpolation of character position over the video length, so it can be off by **± a few minutes**. Citation form: `DD Mon L#### ~h:mm:ss`. Inside a main-log row, a bare `L####` refers to that row's date transcript.

**14 Dec duplicate.** `3bgiJnITv0w` and `JmVjJeflijk` are the same broadcast. It is cited as 3bgiJnITv0w and counted once.

**11 Dec two-part session.** `kwy5uDkvkoQ` (31 min) was cut off by a streaming glitch (sec0: no sign-off, "लैग पता नहीं क्यों हो रहा है", 11 Dec pt1 L0524 ~0:31:33). `LXOCUz3NFFg` is the restart ("ये दूसरी बार चालू की स्ट्रीम है", 11 Dec pt2 L1626 ~1:52:38). The two parts are treated as one session, cited "11 Dec pt1" / "11 Dec pt2". He took no trade in pt1.

**Shown vs hidden size.** He says the account shown on stream is viewer-sized and his larger Exness account is mostly not shown, or is entered earlier on other data (25 Nov L2028–2036; 2 Dec L1778–1787). Sizes in this log are only what he said. They do not show his full exposure.

**Legend**
- **OWN-TAKEN**: he says he entered, or the entry is inferred from his own exit or SL words. Inferred entries are flagged UNCLEAR.
- **DEMO**: a real order placed to show the risk calculator and cut at once. Not a setup trade (13 Dec T39, T40).
- **Outcome codes** sort his own words; none is checked against price. TP = he says the TP was hit. SL = stop hit. BE = out at breakeven or "cost to cost". MANUAL = closed or booked by hand. TRAIL = out on a trailing stop. MIXED = parts ended in different ways. UNKNOWN = the end is not stated.
- **raw**: the number as the auto-caption gives it. Hindi is quoted.
- **SUSPECT**: a number that looks like a caption error, is off-scale, or conflicts with another number. **UNCLEAR**: the meaning or the event is not settled.
- **Inference:** marks synthesis, not transcript evidence.
- **Brokers.** Exness (captions: एक्सनेस, XNS, एक्स) is the larger account. The other one is captioned Superior, Zupiter, जुपिटर, ज़बीर or जुपियो. The 14 Dec reader identifies "जुपिटर" as the auto-translated name of **Zuperior** (14 Dec L0313–0326). Inference: all of these spellings are that one broker, written **Zuperior\*** here.
- Slang used below: ब्रेक इवन (breakeven, BE); कॉस्ट टू कॉस्ट (cost to cost, exit at entry price); हंट (hunt, a stop-loss sweep); लॉट (lots).

**Rule codes used in the "rule check" column** (stated rules, one or more source lines each; full status is in rules.md)
- **HAND**: never cut by hand; let the system cut (27 Nov L0674–0675; 29 Nov L1126–1137; 30 Nov L0472–0476; 2 Dec L1721; 10 Dec L1841–1842; 17 Dec L2539–2541; 18 Dec L1117–1134).
- **LAST**: he declares a trade the "last trade" (line given per row).
- **CLOSE**: wait for the candle close before entering, M5 (25 Nov L2197; 13 Dec L0951–0963). Stated exception: on 1-min, no close wait (29 Nov L1446–1449; 6 Dec L0880–0884).
- **SYS-SL**: hard SL on the system at entry (25 Nov L1342; 27 Nov L0345–0352).
- **EVENT**: no trading around events (4 Dec L0044–0046; 9 Dec L0019–0021; 10 Dec L0087–0093).
- **MAXSL**: stop the day after 2 SLs (25 Nov L0324; 9 Dec L0148; 11 Dec pt2 L0980–0981; 14 Dec L0591–0593). A 3-SL plan is stated elsewhere (25 Nov L2684–2699; 4 Dec L1161–1162; 18 Dec L0102–0110).
- **RR3**: minimum 1:3 (13 Dec L1050–1060; 14 Dec L0741–0742). Contrast: a 1:2 scalp (26 Nov L0855–0860; 30 Nov L0146–0153).
- **NOTRAIL**: don't trail early or tight (2 Dec L0664–0665; 29 Nov L2226–2235; 17 Dec L1203, L1231–1233; BTC journal rule 27 Nov L1687–1700).
- **TPOPEN**: keep the TP open and hold (27 Nov L0396–0407; 2 Dec L0469–0481; 8 Dec L0775).
- **NOTOUCH**: don't touch a trade after entry (26 Nov L0965–0969; 1 Dec L0242–0247).
- **BTCSELL**: BTC is sell-only for trading (2 Dec L0376; 6 Dec L0714–0716; 10 Dec L0109–0110).
- **WEEKEND**: weekend BTC is not for a regular trader, weekends are "useless" (29 Nov L0147–0148; 13 Dec L0024–0027).
- **REENTRY**: re-enter if the SL-hunt candle fails (14 Dec L0813–0826). Contrast: "don't re-enter after exiting" (27 Nov L0871–0873).
- **QUALITY**: skip low-probability setups (11 Dec pt2 L0441–0442).
- **NOSLWIDEN**: the SL belongs at the level, don't widen it (27 Nov L2586–2589).
- **NQREV**: on NQ trade only reversals, no breakout buys (18 Dec L0065–0067); NQ two trades / two SLs a day (17 Dec L0889–0896).
- **DBLBOTTOM**: a buy needs a double bottom (16 Dec L0574, L0627).
- **PULLBACK2**: don't trade the first pullback (18 Dec L1143–1147).

## 2. Summary per stream

Outcome counts: TP / SL / BE / MAN(ual) / TRL (trail) / MIX / UNK. Only codes that occur are listed. No P&L.

| date | stream id | instruments traded | own trades taken | planned, not taken | recaps (excluded) | outcomes as he stated them |
|---|---|---|---|---|---|---|
| 25 Nov | mO7_QDrhovY | Gold, BTC | 4 (T01–T04) | 3 | 1 | SL1 MAN1 MIX1 UNK1 |
| 26 Nov | 4niO2hOWJ-E | Gold | 2 (T05–T06) | 2 | 2 | SL1 BE1 |
| 27 Nov | OsfyVvrRhqk | Gold, BTC | 3 (T07–T09) | 2 | 2 | TP1 MAN1 UNK1 |
| 29 Nov (Sun) | qpr7hvSOtuI | BTC | 4 (T10–T13; T11 is a re-entry) | 3 | 8 | BE1 MAN1 TRL2 |
| 30 Nov | ArED9uVwA2g | Gold, BTC, +1 unclear | 4 (T14–T17; T14 UNCLEAR) | 2 | 1 | TP1 MAN1 TRL2 |
| 1 Dec | J7k0w5fy6kg | Gold | 2 (T18–T19) | 2 | 0 | TP1 MAN1 |
| 2 Dec | XrNrUNrBlUU | BTC, Gold | 5 (T20–T24; T20 opened before stream) | 6 | 2 | TP1 SL1 MAN2 UNK1 |
| 4 Dec | 7nGWgNLIgAA | Gold | 3 (T25–T27) | 2 | 0 | SL1 BE1 UNK1 |
| 6 Dec (Sat) | t6ZXFFoCPh4 | none | 0 | 3 | 4 | none |
| 8 Dec | bl1iSGe73YY | Gold | 3 (T28–T30) | 2 | 0 | SL2 BE1 |
| 9 Dec | GJwOYzRP99M | Gold | 2 (T31–T32; T32 is a re-entry) | 4 | 0 | SL2 |
| 10 Dec | pFgTtvv0s-0 | Gold | 2 (T33–T34) | 3 (incl. an unfilled CPI order) | 0 (+1 system-account signal, see §5) | TP1 TRL1 |
| 11 Dec pt1 | kwy5uDkvkoQ | none | 0 | 1 (+1 carried into pt2) | 1 | none |
| 11 Dec pt2 | LXOCUz3NFFg | Gold | 2 (T35–T36) | 3 | 1 | SL1 BE1 |
| 13 Dec (Sun) | PeJSYfsSV9Q | BTC | 2 setup + 2 DEMO (T37–T40) | 3 | 8 | SL1 BE1 MAN2 (demos) |
| 14 Dec | 3bgiJnITv0w (dup JmVjJeflijk not counted) | Gold | 1 (T41) | 5 | 0 | SL1 |
| 16 Dec | jtmSCmv7nyU | NQ, Gold | 4 (T42–T45; T45 is a re-entry) | 4 | 0 | SL2 MAN1 UNK1 |
| 17 Dec | VYvai6Zbxlw | NQ, Gold | 6 (T46–T51; T50 is a re-entry) | 3 | 0 | TP1 SL3 MAN1 TRL1 |
| 18 Dec | R1UvNB04K74 | NQ, Gold | 3 (T52–T54; T53 is a re-entry) | 5 | 1 | TP1 MAN1 TRL1 |
| **Total** | **19 streams** | | **54 rows = 52 setup + 2 DEMO** | **58** | **31** | **TP7 SL16 BE6 MAN12 TRL7 MIX1 UNK5** |

## 3. Main log: own trades taken

Columns: # | date | call line ~time (est.) | instrument | chart/account if stated | direction | entry (raw) | SL (raw) | TP(s) (raw) | size/lots (raw) | scale-ins | management | exit/outcome AS STATED | stated setup/reason | rule check | flags

| # | date | call line ~time | instr. | chart/account | dir. | entry (raw) | SL (raw) | TP(s) (raw) | size (raw) | scale-ins | management | exit/outcome AS STATED | stated setup/reason | rule check | flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T01 | 25 Nov | L1287 ~1:01:29 | Gold | shown acct (Zuperior\*) 5+5 lots; Exness 40 lots (L1616, L2030) | short | not stated; on a break of the candle low ~22 s before close, "ब्लू लाइन" | "स्टॉप लॉस डाल दो 3000 समथिंग का" (L1308–1312); later moved above wicks + spread (L1535–1540) | 3430 heat-map liquidity; day low | 5+5 shown; 40 Exness | none ("माहौल नहीं दिखा", L1516) | no early trail (L1496–1498); BE planned on zone break (L1499) | MANUAL at stated TP area: "डन बुक कर देता हूं" (L1617); "टीपी सोचे थे 34 … एग्जैक्ट वहीं तक गिरा … 3430" (L1636–1638). he says: "1,02,000 … 1,17,000 40 लॉट में" (L1613–1616), "33,000 10 लॉट में" (L1623) | after the US open: high-volume seller retest, sell bias, candle-low break (L1357–1365) | CLOSE borderline (entry before close); HAND: booked by hand at target | SUSPECT SL "3000 समथिंग" ($ risk or a price? gold is 34xx); P&L units not stated |
| T02 | 25 Nov | L2037 ~1:39:04 | BTC | not stated | short | "290 पर 30000 पर" | risk "6000" → "7000 कर दो 6800" (L2086); invalidation = high break | "62 टाइप का" | 20 lots | none | SL widened for "space" (L2045) | SL: "6800 अपन का जेब से चला गया। बैलेंस 43 बचा" (L2115–2116) | BTC sell setup | broke CLOSE, admitted: "क्लोज होने का वेट नहीं किया" (L2059–2062, L2117–2119); broke NOSLWIDEN | SUSPECT entry (BTC is 56–59k elsewhere); SUSPECT TP "62" |
| T03 | 25 Nov | L2239 ~1:49:07 (plan L2197 ~1:47:13) | BTC | 5 lots shown; Exness size not stated | short | below the setup candle's low, M5 close required (L2197) | "एकदम इसके ऊपर"; later "इसी कैंडल के हाई" (L2390–2392) | "59290 56800" (L2252); RR "1:5" (L2325) | 5 lots | planned +15 "पांच-पांच करके" on a low break (L2208–2213); execution not stated | BE "पूरा का पूरा ब्रेक इवन कर दो" (L2333); exit Exness if the 2nd candle's high breaks (L2368–2373) | MIXED: Exness part cut by hand, "वहां पे कट कर दिया" (L2403); rest "ब्रेक इवन पे निकल गए" (L2483). he says: "$37,000 और आ गया" (L2374), "80,000" (L2379) | M5 candle failure + low break, sweep, inverted H&S "lollipop for buyers"; Nasdaq low break as the trigger (L2339–2341) | followed CLOSE; LAST: called "last trade" (L2218), then T04 | money units not stated |
| T04 | 25 Nov | L2557 ~2:03:59 | Gold | Exness only, 60 lots ("इसमें तो लगा नहीं पाए" on the other account, L2572) | short | not stated; "3453.3" read out, role unclear | 3452 = "$28,000" risk | not stated; RR "1:2 1:3 1:2.5" (L2600); "ओपन टीपी" (L2664) | 60 lots | none | "धीरे से मेरा काम है इसको ट्रेल करना" (L2578) | UNKNOWN: stream ends with the trade open; kill switch pressed (L2645–2647) | retest after a big fall, lower high then breakdown, swept twice (L2602–2628) | broke LAST (taken after T03 "last trade") | SUSPECT: a short's SL 3452 sits below the "3453.3" said beside it |
| T05 | 26 Nov | L0820–0867 ~0:37:48–0:40:01 | Gold | GC chart; non-Exness terminal (likely Zuperior\*) | sell | not stated | "एकदम छोटा" (L0834); tightened to $2 (L1097); BE above red candle (L1322–1338) | 1:2 at zone (L0861); then $10 (L1101); "97" / day low (L1205) | small → "10 लॉट है" (L1090) | lots added 3 times (L1120–1123) | SL to BE when the low broke | BE: "ब्रेक इवन निकाल दिया। लॉस तो नहीं हुआ" (L1494); later "850 का लॉस … 500 1000 का लॉस" (L1571–1572) | VWAP breakdown on a 5-min close + OB retest (L0844–0846, L0910–0915) | broke NOTOUCH (adds, SL moves); broke "centre of range = low quality" (L0396), admitted (L1541–1548); held past the stated 1:2 scalp | SUSPECT loss figures vs "no loss"; "97" shorthand |
| T06 | 26 Nov | L1659 ~1:16:31 | Gold | not stated | sell | on a break of "इस लो" | $2 / $2.66 (L1680) | RR ≥1.8 (L1682) | intended 5+5, placed 10+10 by mistake (L1668, L1705) | none | none | SL: "निकाल दिया। ओके। डन।" (L1716); day closed | at VWAP + zone + liquidity sweep, low break (L1674–1677) | broke his own size plan ("very low quantity today", L0518–0520) | UNCLEAR total lots (accidental size) |
| T07 | 27 Nov | L0204–0222 ~0:09:30–0:10:17 | Gold | TradingView/GC; executed Zuperior\* | sell | breakdown on a 5-min close; price not stated (near 3687?) | above the "$10" zone (L0271); "$5000" on system (L0351); widened (L0360); tightened above candle (L0723) | first $5 from 3687 (L0288); zone; "260 pips" (L0921) | 5 lots (L0222) | none | BE at 50% of target (L0808); risk 5 → 3 (L0917); trail above rejection candle (L1137–1140) | MANUAL: "अब कट कर रहे हैं … गोल्ड के $1,000 बुक कर लिया … पोजीशन क्लोज्ड" (L1877–1879). he says: "$26 … 1:3" (L1836–1838); later "11000 बुक किया" (L2316) | daily sell bias (L0309); zone breakdown; small size before the US open | broke HAND (L0674–0675, same stream); broke TPOPEN; broke NOSLWIDEN (L0360); entered pre-US-open vs his advice to viewers (L1612–1616) | SUSPECT "$1,000" vs "11000"; "$2 = 220 pip" |
| T08 | 27 Nov | L0428–0474 ~0:20:00–0:22:03 | BTC | TradingView 1m/5m; Zuperior\*; also "XNS" (L2458) | sell | 1-min break below a marked low; price not stated (BTC ~61–62k) | "$78" (L0482–0484) | min 1:3, aim 1:10 (L0485–0550); "$800" liquidity (L0555); final TP at liquidity (L2449) | 20 lots from an accidental early press (L0472) → "35 लॉट" (L2169) | "क्वांटिटी बढ़ाई थोड़ी सी" (L0598); +5 (L1030–1032); planned +5 not filled (L2220–2231) | no tight trail on BTC (L1687–1700); BE 2 min before the US open (L2150–2158); reduced at the open (L2363); SL tightened above "blue line" (L2377) | TP: "टीपी फाड़ दिया है" (L2446–2474). he says: "1:9" (L2277), "$1.5 लाख XNS … सुपीरियर $28,000" (L2458–2460) | daily sell bias; 1-min low break; heat-map liquidity targets; NQ open-drop pattern | followed NOTRAIL (BTC journal) and SYS-SL; partial manual reduce (HAND, partial); broke "small quantity today" (L0119) | SUSPECT "1639"; "35 लॉट" total; profit claims |
| T09 | 27 Nov | L2569 ~2:03:18 | Gold | not stated | sell (breakdown) | not stated; support "54 से 45" | widened: "स्टॉप लॉस बड़ा किया हूं। नहीं करना चाहिए" (L2581); risk "$10,000" (L2575) | "8 से $10"; "$9 का टीपी" (L2592) | not stated ("ओनली फाइव", L2574, unclear) | add on a new low planned (L2582) | none | UNKNOWN: "लॉस ट्रेड" (L2597); "इसको एक्सेप्ट करना पड़ेगा अगर आएगा" (L2605); then "नो मोर ट्रेडिंग" (L2612). Likely SL (UNCERTAIN) | "इट्स अ गुड सेटअप" (L2576); breakdown; FOMO admitted (L2616) | broke "that's it for the day" + kill switch (L2481–2484, L1159–1166); broke NOSLWIDEN (L2586–2589) | SUSPECT "54 से 45" shorthand |
| T10 | 29 Nov | L0737 ~0:42:39 ("ओके गोइंग इन") | BTC (CFD) | not stated | short | not stated; at the Saturday-high supply touch (~60k) | "$300" on system (L0745) | "$59748" (L0794); RR planned 1:4, ~"1: 2.6" | "15 लॉट" (L0744) | none | won't tighten (L0801); trail on the blue line, 5m (L0966–0967) | MANUAL: closed by hand to re-enter bigger: "इसको बंद कर देते हैं। छोटा नंबर है … क्लोज हो गया" (L1089–1091) | supply-zone touch; 1m green-candle failure, small SL (L0720–0727) | broke HAND (L1126–1137, same stream); WEEKEND | SUSPECT "$335", "2000 पॉइंट" |
| T11 | 29 Nov | L1093 ~1:02:18 | BTC (CFD) | not stated | short; re-entry of T10 after a manual close (not a stop hunt) | red-candle low break (L1074–1080) | at 60,000 liquidity (L1248, L1265–1269); "59950 का 59 951" (L1111) | 60k round-number liquidity | "बहुत ज्यादा लॉट" (L1095), number not stated | is itself the bigger re-entry | BE planned (L1050–1072) | TRAIL/stop in profit: "गया गया गया" (L1294); "हमारा पहला ट्रेड प्रॉफिट में ही कटा है" (L1328–1330); "भले आधा टारगेट" (L1802–1804). he says: "27,000 मिलेगा" (L1112) | add on a return to the level (L0864–0869) | followed his scale-in rule; WEEKEND | SUSPECT "27,000", "59950 / 59 951" |
| T12 | 29 Nov | L2097 ~2:00:01 | BTC (CFD) | several accounts | short | low break of a weak 1m candle after the 61,000 liquidity grab (L2077–2089) | "बहुत बड़ा स्टॉप लॉस" (L2108), level not stated | 60,000 round number (L2166–2172) | "नॉर्मल क्वांटिटी" (L2141) | none (L2108–2111) | SL to BE, "शिफ्ट करो ब्रेक इवन" (L2182–2183) | BE, cut by hand: "रिमूव कर दिया … ब्रेक इवन काट दिया … -472" (L2189–2193); "गुड एग्जिट" (L2198) | 61k liquidity taken, 1m weakness; called "last trade of the night" (L2097) | broke LAST (T13 followed); HAND (cut at BE); broke "one trade" plan (L0019, L1232); WEEKEND | SUSPECT "-472" units |
| T13 | 29 Nov | L2221 ~2:06:22 | BTC (CFD) | several accounts (L2254–2261, L2729–2735) | short | not stated ("लो थोड़ा मैं सेल कर रहा हूं ये वाला") | "$52 का एसएल" (L2281); "12,300" loss at SL (L2277); later 60669, risk 12,000 → 8,000 (L2814–2817) | ≥1:5 (L2233); 60,000 round number (L2282–2285); ~1:10 (L2306) | not stated ("इतने बड़े लॉट", L2643) | add considered on volume (L3134–3136) | said "won't trail, full SL" (L2226–2235), then tightened, BE on one account (UNCLEAR, L2939), 2-candle 1m trail (L2950–2960) | TRAIL: "51000 तो लेके निकलेंगे" (L3175); "बढ़िया। एग्जिट" (L3199–3200); one account stopped earlier (L2729–2735) | rejection at highs/OB after a liquidity run; consolidation break, "lollipop" for bears | broke NOTRAIL, stated on this same trade (L2226–2235); broke LAST (after T12); WEEKEND | SL figures conflict ($52 / $50 / $1,000 / 12,300); "6070", "$74,000" SUSPECT |
| T14 | 30 Nov | mentioned L0751 ~0:42:23; entry not shown ("पहले बाय के") | UNCLEAR (gold and/or BTC) | not stated | long | not stated | not stated | not stated | "दो दो लॉट"; "20 स्लॉट" (L0753–0754) | not stated | trailing | TRAIL: "ये भी ट्रेलिंग में निकल गया … 49 52 निकल गया" (L0754–0756); also "कट कर दिया" (L0752) | wanted longs in gold and BTC at the start (L0027–0030) | not assessable | UNCLEAR instrument, entry and number of positions; numbers SUSPECT |
| T15 | 30 Nov | L0121–0160 ~0:06:21–0:08:26 | Gold | not stated | sell (an "extra" scalp "for fun") | not stated; retest zone after a rejection | "एकदम छोटा स्टॉप लॉस" | fixed 1:2 ("टीपी जस्ट जैसा इसका 1:2"), later pulled further (L0711) | "छोटी क्वांटिटी" | none | BE declined at 50% (L0431), then SL at BE by L0513; trail to the recent red candle (L0633) | TRAIL: "ट्रेलिंग में निकल गए … 1100, 1100, 3000 ही मिला" (L0745–0749); he also says "वी आर हिट द टीपी" (L0733) | retest zone + good rejection while waiting for a pullback buy | broke his "no BE on such small trades" (L0431–0432); broke the fixed-TP plan (L0146–0153); took a scalp right after "scalping makes no sense to me" (L0124–0126) | SUSPECT TP-hit vs trailing exit |
| T16 | 30 Nov | L1102–1131 ~0:55:58 | Gold | also on Zuperior\* (L1265) | sell ("पहला ट्रेड") | on a day-low break | above the green candle's high ("छोटा एसएल") | "1:2 का ही प्लान"; "$5 का" (L1145) | not stated ("क्वांटिटी ठीक-ठाक", L1854) | none | trailed (L1154, L1180) | MANUAL: "$80,000 कर लूं? कर लेता हूं … 7000 $900" (L1278–1280); later "70000" (L1408) | liquidity printed (100 contracts); waited for the low break | broke HAND (L0472–0476, same stream); broke "we are 1:4–1:5 traders" (L0199–0200) with a 1:2 plan | P&L SUSPECT (garbled) |
| T17 | 30 Nov | L1382 ~1:16:21 | BTC | not stated | sell | low break below a 5-min candle | 5-min candle high; "6000 का रिस्क" (L1415) | recent low ("$340 … रीसेंट लो") | not stated | possible add at retest (L1949), UNCLEAR | refused an early tighten (L1519–1531), then moved the SL before the low broke, "मेरे से गलती हुई" (L1646–1650); risk removed (L1678); 1m green-line trail (L1825) | TP: "टीपी हिट हो गया है" (L1762); "लंबा टीपी हिट" (L1896). he says: "$43,000" (L1965–1967) | good volume collected; BTC sell-only bias | followed BTCSELL; broke "move SL only after the low breaks" (L1599–1603), admitted | many SUSPECT numbers; TP described as hit twice |
| T18 | 1 Dec | L0394 ~0:20:10 | Gold | Zuperior\* leg auto-booked; Exness leg (L0602–0604, L0679, L0813) | long | not spoken; near the 3679/3675 OB; red-candle high break + close (L0388–0390) | low of the entry candle (L1214–1215); on system at once (L0396–0397) | day high / 3700 round number, ~$15 (L0314–0317); 1:2 → 1:3 | planned "10 लॉट" (L0377) | none | locked "11,000 + 13,000" (L0586–0590); trail under the green candle (L0663) | TP on one account: "ज़बीर में ऑटोमेटिकली बुक हो जाएगा। 6600" (L0602–0604); Exness leg "बुक कर ली 21,000 22000 डन" (L0813); recap: out on trailing at 1:4 (L1217–1223) | 5m uptrend; pullback into OB; sweep then reclaim (L0407, L0421–0426) | followed SYS-SL and CLOSE; partly broke NOTOUCH; went long after "the trade is still sell" (L0033–0037) | "6600", "$51000" SUSPECT |
| T19 | 1 Dec | L0906 ~0:46:53 | Gold | not stated | long | 1m candle with good volume (L0899–0903) | low of the entry candle (L1242); "$5,000" risk via calculator (L0867–0877) | 1:4 at "$3674" (L0972–0974); 1:5 / 5.5 | not stated (~1/3 of "60 लॉट्स"? L0949, UNCLEAR) | none | no trail; BE if the high breaks (L0938–0944) | MANUAL: "अब बुक कर रहा हूं … बुक कर लिया" (L0984–0986), after 3700 was crossed (L0989–0990). he says: "1:10" (L0982); recap 1:5.5–1:6 (L1249–1251) | bullish candle after a pullback + sellers trapped at a double-top neckline (L1227–1239) | broke TPOPEN / HAND (booked by hand); followed no-overtrading (stopped after two wins, L1047–1050) | SUSPECT "$3674"; 1:10 vs 1:5.5 |
| T20 | 2 Dec | L0026 ~0:01:11 ("10 मिनट पहले ये ट्रेड ले चुका हूं") | BTC (likely) | not stated | long (inferred, "लॉन्ग कर सकते", L0050) | not stated; entered before the stream | "स्टॉप लॉस तक" (L0054) | not stated | not stated | re-entry offered to viewers only on a pullback | none | UNKNOWN: "आ तो गया ब्रेक इवन के पास" (L0046); later "बीटीसी ट्रेड में दो बार मैंने कोशिश करी" (L1339) | "लिक्विडिटी स्वीप हुई थी" (L0020) | broke BTCSELL (L0376, same stream) | opened before the stream; instrument UNCLEAR; not in his own "fourth trade" count (L2907) |
| T21 | 2 Dec | L0170–0198 ~0:09:14–0:10:51 | BTC | not stated | long | break of the high (1-min, after a red-candle-high break) | "स्टॉप लॉस विल बी द लोज़ बहुत ही छोटे"; on system; later below OB (L0364) | open (L0469–0481), or cut at 1:3–4 (L0553–0555) | not stated | none | held through a ~30-min sideways move (L0727–0730) | SL: "फर्स्ट एसएल टेकन" (L0755 ~0:42:58). he says: loss "30-40" (L1326) | pullback → consolidation breakout; sweep + OB on momentum; volume absorption | broke BTCSELL (he answers "ट्रेड व्हाट यू सी", L0631) | loss units SUSPECT |
| T22 | 2 Dec | L0961–0991 ~0:54:49–0:56:21 | Gold | partial booked on Zuperior\* (L1312) | long | on the low-sweep candle, not his chosen zone (L0977–0981) | just below the sweep wick; on system; trailed to 3643.8 (L1253–1276) | liquidity / round number (L1026); "8.7 $ … 3654" (L1206–1208) | "लॉट अच्छे लगा था" | +5 planned (L0988), NOT done (L1008–1019) | BE (L1066 ~1:00:52); trailed on "data change"; partial "$1,000" (L1312) | MANUAL: around "3645.5", "$72,000 लेके उठेंगे" (L1316–1324 ~1:15:51); "वी आर एग्जिटेड आउट" (L1351); "TP $26 मैं नहीं कर पाया होल्ड" (L1472) | "स्वीपिंग द लोज़", special sweep candle; daily bullish | broke HAND ("आई विल कट द ट्रेड", L1316); broke NOTRAIL (L0664–0665), regretted (L1397–1403); "नॉट माय फेवरेट वन" (L0993) | SUSPECT $72,000 / $1,000 units |
| T23 | 2 Dec | L1654 ~1:34:13 | Gold | not stated | short (inferred: SL at 3700 above; "सेल ट्रेड", L2137) | not stated; after the 3700 round-number touch (L1558) | first a big "जेन्युइन एसएल" (L1656), then 3700 (L1680–1681) | not stated | "40 लॉट ही ले पाया … प्लान था 80 लॉट" (L1713–1714) | planned adds not done (L1708) | BE (L1685–1706); trail (L1720); booked in parts, "48 44" (L1730–1733) | MANUAL: "बंद करो" (L1736 ~1:38:40); "सेल ट्रेड डर के निकल गया" (L2137) | counter-trend short after the 3700 sweep; FVG; retest 3688 | broke HAND ("अपने हाथ से नहीं काटता", L1721, said just before); broke the small-SL rule (L0438–0440); counter-trend despite his warning (L0404–0415) | "48 44" SUSPECT; entry unknown |
| T24 | 2 Dec | L2654 ~2:30:10 | Gold | two accounts | short | below 3689 after a red-candle close ("3688.5") | above the signal candle; on system | recent lows (L2792); "1 2.8 333 मिनिमम" (L2794) | not stated | +5 if the candle turned red (L2802–2805); not confirmed | BE (L2811 ~2:38:59); trail (L2849) | TP on one account (L2878–2880 ~2:42:55); rest trailed out: "जब कोशिश किया पूरा लेने का तो मार्केट ने निकाल दिया" (L2935). he says: day "$1,16,000" (L2939) | sell zone at a COMEX gap / 3688–3689 level; daily candle exhausted | broke "2–3 trades a day" (L1078–1080); offered against a likes target (L1801–1803) | RR, P&L SUSPECT |
| T25 | 4 Dec | L0215–0224 ~0:12:11 | Gold | not stated | short | on a close below 3725 | "$10,000" first, then tightened to just above the high (L0227–0236) | not stated | "लेट्स गो विद 10" (unit unclear) | none | SL tightened right after entry | SL: "फर्स्ट एसएल हिट" (L0241 ~0:13:48) | after the NFP spike: high sweep/rejection, close below 3725 | broke EVENT (L0044–0046), entered ~10 min after NFP; followed CLOSE | size unit UNCLEAR |
| T26 | 4 Dec | L1294–1296 ~1:20:09 | Gold | not stated | short | low break after a high sweep into liquidity ("लिक्विडिटी है 3775 पे", L1271–1274) | above the red candle (L1301–1303) | RR 2 set; aims 3–5; "$14 का टारगेट … 1:3" (L1414–1416) | not stated | none | "मेक इट टोटल ब्रेक इवन" (L1392) | BE: "अपना ब्रेक इवन हुआ। लॉस नहीं हुआ उस ट्रेड में" (L1458–1459), after touching 1:2 (L1406–1413) | resistance broken, sellers pulled in, liquidity grabbed (L1319–1321) | broke "hold the target" (L0451–0456); LAST: called last (L1160–1161, L1213–1214), then T27 | "10:2" garble |
| T27 | 4 Dec | L1594–1603 ~1:39:19 | Gold | not stated | short | close below the wick at the 3740 line / breakdown line | "18 से" of space, then "छोटा कर दो" (L1604–1613) | not stated | not stated | none | SL reduced right after entry | UNKNOWN: "खत्म करो भाई, दिन सही नहीं है" (L1614); "तीसरा स्टॉप लॉस लेंगे तो मूड खराब हो जाएगा … छोड़ देते हैं आज" (L1627–1628) | "अभी कोई ये परफेक्ट ट्रेड नहीं है, बट ब्रेकडाउन हो गया है" (L1602–1603) | broke LAST; broke "rarely trades breakouts" (L1472–1476); broke QUALITY (admits not a perfect trade); EVENT day | outcome UNCLEAR (likely a manual close) |
| T28 | 8 Dec | L0688–0709 ~0:44:48–0:46:07 | Gold | Exness (L1020) | sell ("पहला ट्रेड", L0881) | low break after a failed breakout above 3800 (plan "3820 के नीचे") | "बड़ा स्टॉप लॉस" (L0703) | none set ("टीपी बिल्कुल नहीं लगाना", L0775) | not stated | +10 planned (L0944–0947), not confirmed | SL to BE (L0850–0853, L0888–0891) | BE: "अच्छा खासा प्रॉफिट आके ब्रेक इवन पे निकाल दिया … ब्रेक इवन टाइप का ही है" (L1018–1023); he regrets the BE (L1694–1699) | failed breakout above 3800; waited ≥1 candle; 5-min rejection (L0736–0742) | followed TPOPEN and "wait a candle" (L0588–0598); broke "give the full SL, don't tighten" (L0743–0747), admits it | "$1" SL SUSPECT; P&L SUSPECT |
| T29 | 8 Dec | L1568–1599 ~1:40:34 | Gold | not stated | buy | high break / 5-min close back above 3800 | "बहुत ही छोटा स्टॉप लॉस"; "थोड़ा स्पेस दे देते हैं" (L1621) | not stated | not stated | none | none | SL: "अपना एक एसएल हो गया है और एक ब्रेक इवन" (L1649–1650) | at the neckline, swept the lows of both bottoms (L1606–1608, L1642–1647) | broke the day's sell-only bias (L1407–1413); LAST: called last (L1612–1617), then T30 | none |
| T30 | 8 Dec | L1800 ~1:54:40 | Gold | Exness and Zuperior\* (L1654–1659) | sell ("लास्ट ट्रेड ऑफ़ द डे") | after a bullish candle above 3800; fill not stated | "3000 का होगा" → "3000 से 4000" → "पांच" with 10 lots (L2030–2032); tightened, reverted, tightened (L2065–2079, L2199–2206); finally "इस लाल कैंडल के ऊपर" (L2223) | ≥ "$30" (L2087); "पांच रिस्क करके 35" (L2106–2111); none on system (L2119) | 10 lots (L2032) | add planned, not confirmed | SL moved 3+ times | SL: "नॉट आवर डे गाइज़ … दो एसएल हो गए" (L2242–2243). he says: "16000 का ड्रॉ डाउन" (L2245–2246) | sell after a strong bullish candle at the top; liquidity consumed; needs a close below 3800 | broke LAST (after T29); broke "don't spoil by tightening" (L2007–2011), admitted (L2071–2072); followed MAXSL (stopped at 2 SLs) | several SUSPECT figures |
| T31 | 9 Dec | L1600–1612 ~1:56:08 | Gold | not stated | sell | at the marked level after a second sweep of a high | hard SL "slightly above this wick" (L1661) | not stated ("RR moderate", L1653) | not stated ("10 ही लगा सकते हैं तो दो बार 10", L1554, UNCLEAR) | none | none | SL by hunt: "हमारे एल हंट करके हमको निकाला" (L1739 ~2:05:53) | proper level; red candle / low break; high swept twice (L1770–1773) | broke EVENT (Fed day, "never trade any event", L0019–0021), entered before the event; stated at entry "only one SL day" (L1642–1643) | entry, SL and TP prices never stated |
| T32 | 9 Dec | L1737 ~2:05:43 ("री एंटर किया है सेम ट्रेड में") | Gold | not stated | sell; re-entry of T31 after the SL hunt ("same trade, not a new trade", L1737–1738) | "below the white line" | not stated | not stated | not stated | none | none | SL (likely): "दूसरी बार भी हंट होने वाला है" (L1774); recap "एक ट्रेड में दो बार इसे लेट हुआ" (L1795) | re-entry after a hunt | followed REENTRY; broke his "only one SL day" (L1642–1643): two SLs on one idea; MAXSL (2) reached | "इसे लेट" likely = "एसएल हिट" (caption) |
| T33 | 10 Dec | L1426–1437 ~1:39:21 | Gold | Exness "30-30 लॉट"; second account smaller | sell ("दिस इज़ अ फर्स्ट ट्रेड") | at an OB rejection, on a break of the green candle's low below VWAP | not stated (default = signal-candle high, L1654–1665) | heat-map "numbers" level; then "$20 more, 74 से 54" | "30-30 लॉट" (UNCLEAR: two clips?) | none | TP hit → trail; Exness portion booked (L1529) | TP: "Hit the TP" (L1480); "एक ट्रेड में हो गया टीपी एक में ट्रेलिंग" (L1594–1596); "गलत एग्जिट कर दिया" (L1545) | OB + VWAP trap ("VWAP के ऊपर जाके मार खा रहा था", L1568–1570); heat-map TP | entered ~10 min after CPI on an event day he called PA-useless (L0939–0941); booked the large size at TP1 vs "holding is my nature" (L1500–1501) | "74 / 54" shorthand SUSPECT; "$73,000" probably a balance |
| T34 | 10 Dec | L1749–1767 ~2:02:42 (plan L1639 ~1:54:41) | Gold | Exness + other account | sell ("सेकंड एंट्री") | candle failure / red candle / low break after a sweep | "small SL" (L1761) | "TP भी सेट है" (L1774); TP worth "$29,000" (L1884–1886) | not stated | none | BE (L1813–1817); Exness trailed (L1890–1891) | TRAIL: retraced at a COMEX round number / FVG fill; Exness trailed out ("cheap trailing"); "मेरा तो सबसे बड़ा ट्रेड मैंने काट दिया" (L1910–1911). he says: balance "185" → "176" (L1874, L1922) | sweep, "ट्रेंड के फेवर में" (L1768–1771); unfilled gap at the lower OB | broke "आज से नहीं काटना" (L1841–1842, same stream); broke NOTRAIL | money figures inconsistent |
| T35 | 11 Dec pt2 | L0544–0553 ~0:36:50 | Gold (COMEX ref) | not stated | long | not stated; near support after missing the top sell | on platform; "छोटा $1700" risk | not stated (heat-map liquidity above) | 5 lots ("फाइव लॉट्स डन", L0553) | planned to double if 5-star (L0546–0551); none | none | SL: "निकाल दिया। ओके सो वी आर आउट। इट वाज फर्स्ट एसएल" (L0595–0596) | "नॉट अ ब्यूटीफुल सेटअप बट अ प्रोबेबिलिटी इज़ हाई टू गो अप" (L0561–0563); 4-star | broke QUALITY (L0441–0442, ~7 min earlier); may have entered before the high broke (L0568, UNCLEAR) | "$1700" SUSPECT |
| T36 | 11 Dec pt2 | L1311–1333 ~1:29:54 | Gold (COMEX ref) | not stated | long | breakout above the 3750 round number / retest; "थोड़ा सा अर्ली एंट्री हो गया" (L1333) | "$3000" below the big candle → pin-bar low → under the wick, "5400 का रिस्क" (L1369–1370) | day high / 3770; TP3 = 3800 round number (L1638–1639) | not stated | add at the FVG tap not filled (L1400–1401); refused while "shaken" (L1505–1508) | BE refused (L1675–1680), then set (L1746–1751) | BE: "कॉस्ट टू कॉस्ट ब्रेक इवन निकाल दिया" (L1800). he says: peak "54,000" (L1806) | breakout above the round number / retest; sellers absorbed (delta); liquidity above; declared last trade (L1349) | broke "अर्ली एंट्री नहीं दबाना" (L0208–0209); BE against his own reasoning (L1675–1680); followed MAXSL, stricter (stopped after 1 SL + BE) | currency of "54,000" not stated |
| T37 | 13 Dec (Sun) | L0968 ~0:49:11 | BTC (CFD) | not stated | short | not stated; fired by an accidental press ("मेरे से बटन दब गया") | "मात्र 48 डॉलर" / "$50" distance | 1:3 ("थ्री के नीचे ट्रेड नहीं करता") | 10 lots (calculator max per click) | possibly more via one-click (L1012–1015), amount not stated | none | SL: "मुबारक हो, उड़ गया है" (L1204 ~1:01:02); "3 हज़ार का रिस्क था, हज़ार ही गया है" (L1209–1212) | high/structure break, bearish candle | broke CLOSE / "can't trade an open candle" (L0951–0953); broke "wait for the sweep" (L1531–1533), the sweep came after (L1221–1227); WEEKEND | risk 500–600 vs loss 1,000 SUSPECT |
| T38 | 13 Dec (Sun) | L2336 ~1:57:36 | BTC (CFD) | Zuperior\* + Exness | short | low break by an open 1m candle after a green-candle failure; Zuperior price "47682" (L2452) | above "this candle"; "मात्र 1300"; later "$86 का स्टॉप लॉस" (L2622) | 1:3 for him; 1:2 TP; OB 1:2.12 for viewers; day low | "रेगुलर फ्रॉम 10 लॉट" (UNCLEAR) | conditional add, not triggered (L2829–2845) | SL halved at the retest (L2532–2545); "रिस्क फ्री"; BE with $11 spread room (L2829–2848) | BE: "कॉस्ट टू कॉस्ट निकल गए … एक्सनेस में भी कॉस्ट टू कॉस्ट" (L2865–2875) | trapped buyers at the top + low break; sell bias | broke the open-candle rule; broke "never exit early" (L1083–1094); RR3 vs 1:2 talk; WEEKEND | risk 1,300 / 2,300 / "$86" conflict |
| T39 | 13 Dec (Sun) | L2004 ~1:40:57 | BTC | not stated | not stated | not stated | system SL | "$5" | ".49" → ".45" lots ($50 risk) | none | none | MANUAL: "काट लो भाई मस्ती नहीं ट्रेडिंग के साथ" ("$3 तो दे हैं") | DEMO of the risk calculator | n/a | DEMO, not a setup trade |
| T40 | 13 Dec (Sun) | L2281 ~1:54:50 | BTC | not stated | short ("सेल बटन") | not stated | above the candle | not stated | "1.6 स्लॉट" ($100 risk) | none | none | MANUAL: "ये जेन्युइन ट्रेड नहीं है। मैं अर्ली ले लिया हूं ट्रेड तो उसको काट देना चाहिए" | DEMO of $-risk sizing | n/a | DEMO, not a setup trade |
| T41 | 14 Dec | L0675–0683 ~0:51:26–0:51:56 | Gold (COMEX ref) | not stated | short | break of the "white line" on the open candle; levels near "3731" / "3735" | slightly above the right shoulder (L0688–0691) | day low (L0722–0724); RR tiers 1:1.5 / 1:2 / min 1:3 (L0734–0765) | "5" (L0682), UNCLEAR | pyramid on the FVG reaction planned, cancelled when the FVG broke (L0799–0803) | BE planned after a new low, never reached | SL: "एकदम एसएल हिट हो गया" (L0812 ~1:01:23); price then fell without him (L0971–0972) | red candle + low break; rejection; sweep present (L0617–0620); 5m → 1m | followed "when confused, wait" (L0064–0066); did NOT take the REENTRY he described ("फिर मैंने नहीं किया", L0984); followed MAXSL, stricter (stopped after 1 SL) | "5" SUSPECT |
| T42 | 16 Dec | L0408 ~0:24:48 | NQ (US TEC CFD) | not stated | buy | not stated; pre-event, 5m morning-star area | below the 1m/5m FVG (L0472–0482); on system (L0452) | "$100 से ऊपर का टीपी" (L0426); "100 पॉइंट" (L0465–0466) | risk "$1000" → "$1300" (L0412–0415); "small quantity" (L0455) | none | SL tightened, size increased (L0477–0478) | SL: "यूएस टेक में स्टॉप लॉस उड़ गया? उड़ गया" (L0756 ~0:46:03) | "event-type extra trade"; 5m bullish structure; liquidity below, then breakout | broke "will trade after the event" (L0360, L0492) and EVENT; broke NQREV (breakout buy) | risk figures conflict |
| T43 | 16 Dec | L0613–0768 ~0:37:11–0:46:59 | Gold | Exness (L0928) | buy | at the red line = neckline breakout after a 1m double bottom (L0703–0707, L0762–0764) | below the wick (L0629); then "रिस्क बढ़ा देता हूं" (L0766–0768) | 3665 retest (L0809–0812); 3658 = "+$7" (L0815–0818); RR shown "1:1.12" (L0822) | "10 लॉट" (L0696); risk "$20,000" (L0933) | none | BE (L0874, L0890), then undone: SL under the big candle (L0908–0911) | MANUAL (accidental): "दब गया है माउस … $20,000 का रिस्क लेके 80,000 बुक कर लिया" (L0956–0961); second piece "बुक कर लेते हैं 7,000" (L0963–0964) | multi-day levels broken; 1m double bottom; sellers absorbed; delta oversold (L0658–0804) | followed DBLBOTTOM; broke "buying here = gambling" (L0505) and "no buying" (L0725); RR 1:2 wanted (L0769–0773) vs 1:1.12; broke NOSLWIDEN | SUSPECT "$10,000" vs "80,000" |
| T44 | 16 Dec | L1503–1519 ~1:33:47–1:34:40 (entry not announced) | NQ (US TEC) | not stated | buy | above the breakout high after a sweep, at the US open | below the wick low (L1521–1522) | not stated | not stated ("20-20 लॉट", L1511, UNCLEAR) | none | none | SL by hunt: "अबे भाई सेल बन गया यार" (L1545); "अपन एसएल हंट हुआ है इसलिए भी अपन निकले हैं" (L1574–1575) | sweep + morning-star-like + US open | broke "at the open wait a bit" (L1492–1493); broke NQREV (breakout buy) | entry inferred, UNCLEAR |
| T45 | 16 Dec | L1572–1576 ~1:37:35 | NQ (US TEC) | not stated | buy; re-entry of T44 ("ये सेम ट्रेड है … कोई नया ट्रेड नहीं है") | not stated | "50 तो रखा है … कम से कम" (L1630), UNCLEAR | "टीपी $100 तो बहुत इजीली" (L1581–1582); "26500" (L1660–1662) | not stated | none | none stated | UNKNOWN: "ले भाई निकाल यार ख़त्म कर" (L1633–1636); "दो बार ट्रेड ले लिया नैस्डैक में। ख़तम करते हैं आज का दिन" (L1703–1706) | same setup after the SL hunt; BTC taking support (L1564–1581) | followed REENTRY and "if kicked out again, no more NQ" (L1600–1603); broke "after entry don't look at correlation" (L0557–0560) | "50" UNCLEAR |
| T46 | 17 Dec | open at stream start, L0014 ~0:00:23 | NQ (CFD) | system order (L0357–0360) | sell (inferred: TP below 27,000) | not stated; built on 1m (L0025–0027) | not stated | "26 900" (L0020–0023, L0215–0217) | not stated | pyramid at the 27,000 retest offered to viewers; own add not confirmed | trailing; risk-free advised (L0200) | TRAIL: "ट्रेलिंग में निकल जाएंगे" (L0362–0364). he says: "$38 हज़ार" while running (L0352); later "20 हजार डॉलर दिया" (L0707–0708), "22 हज़ार" (L0778) | 1m entry; 5m double-top neckline + retest; RR "1:9" | broke "no trailing anywhere" (L1203, L1231–1233) | opened before the stream; profit figures conflict, SUSPECT |
| T47 | 17 Dec | L0411–0446 ~0:23:38 | NQ (CFD) | broker "XTS" (L0777), UNCLEAR | sell | on a break of the low / wick (1m), close or open-candle break | above the wick (L0445); on system (L0550–0551); later shifted (L0619) | RR "1:7" after the shift (L0620) | not stated | conditional add below the blue line, not observed | SL shifted (L0611, L0619) | SL by hunt: "स्टॉप लॉस हंट हो गया है" (L0760 ~0:43:23). he says: "20 हज़ार का लॉस … 22 हज़ार … पूरा ले गया" (L0777–0779) | high sweep wanted, liquidity collected, triple top (L0411–0438, L0600–0607) | followed SYS-SL | SUSPECT "XTS" and $ amounts |
| T48 | 17 Dec | L0940 ~0:52:49 ("बन गया एंट्री") | NQ (CFD) | Exness (L1893, L2711) | sell ("last trade of the day in NQ", L0914–0923) | break of the rejection candle's low after the highs were swept | above the swept high; "swing high is your SL" (L1707) | level TP (L0929); 26,900, then 26,650 (L2192–2193) | not stated | none | "बिल्कुल ट्रेल मत करो" (L1046, L1231) → then trailed to the white line, system SL 26756, "$64,000 लॉक" (L1923–1942) | MANUAL: "बंद करो, बुक कर लो, एग्जिट कर दो" (L2011–2012 ~1:52:43). he says: "$2,06,000" (L1994); "$1,06,000 … कल का लॉस रिकवर" (L1995–1998) | NQ is a short; SL hunting at CME highs; enter on a candle-low break after the sweep; H&S | broke HAND (L2539–2541), possibly a TP-level exit (L2672), UNCLEAR; broke NOTRAIL; broke NQ "two trades a day" (L0889–0896), his third NQ trade | ₹ / $ mix |
| T49 | 17 Dec | L0962 ~0:53:53 | Gold | not Exness (L2199–2203) | sell | 1m entry after a 5m closing-basis rejection at the day-high sweep / double top | small, "here" (L0970–0972); later "$2500", then "3400, 3500" (L1192–1198, UNCLEAR); rule "$1 + spread beyond the wick" (L1421–1430) | 1:1.5, then "10 हज़ार … 1:3" (L0987–0996) | "पांच लॉट" (L1015–1016) | +5 conditional; "won't add, 4-star" (L1068–1072); "cancelled" (L1244); yet "क्वांटिटी भी बढ़ा दी थी" (L1345–1346) | SL reduced by the candle size (L1189–1192) | SL by hunt: "अब ये हंट हो गया है" (L1448 ~1:21:04) | 4-star, "made on your force" (L1013–1014); liquidity at the day high | broke "I always trade with 10 lots" (L1098–1099), explained by the SL; add contradiction | SUSPECT add claim; spread "2.2" vs "0.2" |
| T50 | 17 Dec | ~L1458–1510 ~1:21:40–1:24:19 (entry not announced) | Gold | not stated | sell; re-entry of T49 ("ये मेरा लास्ट ट्रेड रहेगा", L1458–1459) | after the hunt, on the FVG / low break ("गैप टूटा आई एम गोना एंटर", L1477) | "Stop loss wo 6000 kar dete hain" (L1507–1508) | not stated | not stated | add once the FVG breaks (L1499–1500) | none stated | SL (likely): "गोल्ड हमको निकाल दिया ना?" (L1713 ~1:35:50); "कोशिश मैंने की दो बार" (L1740) | SL hunt, then a fall expected | followed REENTRY; broke LAST (T51 later); 3rd SL of the day (with T47, T49), above MAXSL 2 | entry UNCLEAR (L1507 may be an SL change on T49); "6000" units unknown |
| T51 | 17 Dec | L2115 ~1:58:40 | Gold | not Exness (L2199–2203) | sell; two entries ("दो बार सेल दबा दिया") | pullback after support → double top → neckline break (L2180–2181) | two SLs (L2121–2123); ~"$5" + "22 से 20 सेंट" spread (L2133–2139) | RR 1.5–2 (L2124–2132); 1:1.5 booking line (L2147–2148) | not stated | none | BE when the low breaks, "not cheap BE" (L2320–2324); "टोटल ब्रेक इवन कर दो" (L2390–2392); trailing placed (L2417) | TP: "टीपी हिट हो गया है" (L2411–2414); "दोबारा टीपी हिट किया है" (L2615). he says: "$10,000 $11,000" (L2677) | taken "for you / likes" after the NQ profit (L2183–2186); liquidity above | broke LAST (after T50); followed "gold only after NQ profit" (L1576–1593); RR3 not met | ".5" SUSPECT (L2140) |
| T52 | 18 Dec | L0086–0110 ~0:04:56 | NQ | + Zuperior\* leg moved to BE (L0199–0201) | short | not stated; "first red candle" after a pullback (~27475 area, L0153) | none at entry: "स्टॉप लॉस लगाना भूल" (L0160); then "5000 का" (L0162) | VWAP (= 27475, L0089); "75 / 50 points" (L0155) | "40 लॉट" ("बहुत ही छोटा लॉट") | none ("काश क्वांटिटी बढ़ाने का मौका", L0134) | BE (L0139–0140); trailed to a level; "27298" (L0194) | TRAIL: "बुक हो गया है … 21000 बुक हो गया है" (L0196–0197); Zuperior leg at "टोटल ब्रेक इवन", end not stated | VWAP target; pullback + first red candle | broke SYS-SL (forgot the SL); followed NQREV | "21000" vs "11 हजार" (L1093) SUSPECT; "28298" garble |
| T53 | 18 Dec | L0820–0824 ~0:51:16 | NQ | not stated | short; re-entry after T52's trail exit (not a stop hunt) | "दोबारा एंटर किया हूं यहां पे", price not stated | not stated at entry; later trailing SL at the FVG, "27 265" (L0977–0984) | "483 से वीवैप तक" (L0761–0762); VWAP (L1201) | small ("कम-कम क्वांटिटी"), lots not stated | none possible (L0869) | trailing SL at the FVG; "हाथ से नहीं काटूंगा" | TP: "बुक टीपी हिट हो गया है" (L1310); "टीपी हो गया गोल्ड में और नैस्डैक में" (L1384–1385). he says: "75 हजार" (L1323), "नैस्डैक में 80 हजार" | hold to VWAP; trail on the FVG | followed HAND and TPOPEN | 480 / 483 = 3-digit shorthand (likely 274xx); P&L figures vary |
| T54 | 18 Dec | L1246 ~1:18:01 | Gold (COMEX price) | not stated | short | not stated: "सेल का टाइम आ गया है", on the first pullback | not stated as a price; risk "तीन हजार डॉलर", then "$6000" (L1249, L1273–1274) | TP kept open (L1259) | "20 लॉट" | none | none stated | MANUAL: "गोल्ड भी दे दिया भाई $15 हजार। बुक कर रहा हूं भाई गोल्ड में। डन, एग्जिट इन गोल्ड" (L1317–1319 ~1:22:45); later calls it TP (L1384) | sell bias after the gold rally; "risky because first pullback" (L1253–1255) | broke PULLBACK2 (L1143–1147, same stream); booked by hand (calls it TP) | risk $3k vs $6k SUSPECT; profit "11 12" vs "15" |

## 4. Planned / conditional trades not taken

Plans that turned into a logged trade are left out here and noted in that trade's row: 29 Nov plans at L0161 and L0615 became T10; 30 Nov "3655" became T16; 8 Dec "3790" became T30; 16 Dec Plan A/B/C became T44–T45; 18 Dec Plan A became T54.

| # | date | line ~time | instr. | dir. | condition / level (raw) | why not taken (as stated) |
|---|---|---|---|---|---|---|
| P01 | 25 Nov | L0174 ~0:08:04 | Gold | short | zone "3488-3500", 5m OB + heat map | "एंट्री मॉडल पे फिट नहीं हुआ" (L0929) |
| P02 | 25 Nov | L0218 ~0:10:17 | Nasdaq | short | "25000 का राउंड नंबर" FVG after a sweep | "नैस्डैक तो मेरे को कुछ भी नहीं दे पाया" (L0776); 200-pt SL too big (L1463) |
| P03 | 25 Nov | L0495 ~0:23:52 | BTC | short | daily retest level | missed: "बिटकॉइन ट्रेड मिस हो गया है" (L0822); "48000" SUSPECT |
| P04 | 26 Nov | L0243 ~0:11:22 | BTC | sell | retest; alert "24,500 … 450" (L0765) | "BTC nothing" (L1259–1263); 64000 vs 24,500 SUSPECT |
| P05 | 26 Nov | L0599 ~0:27:35 | Gold | long | break of the current-day high | not taken; conflicts with "no breakout today" (L0538) |
| P06 | 27 Nov | L0036 ~0:01:17 | Gold | sell | above the "3700 का राउंड नंबर" / trendline | market broke down instead (became the T07 context) |
| P07 | 27 Nov | L1899 ~1:31:44 | Gold | buy | "3657 से 3650 दिस इज़ द बाइंग ज़ोन" | not taken |
| P08 | 29 Nov | L1745 ~1:40:16 | BTC | short | low break | "लो नहीं टूटा … ट्रेड गॉन" |
| P09 | 29 Nov | L0396 ~0:23:18 | Gold (Mon) | long / short | buy if the 3700 OB breaks and closes; sell an NY double top | gold closed (weekend plan) |
| P10 | 29 Nov | L0610 | Nasdaq | long | above the weekly high / "27,100" | weekend plan |
| P11 | 30 Nov | L0047 ~0:02:22 | Gold | buy | pullback zones, adding at each | "अपॉर्चुनिटी मिस कर दी" (L0068) |
| P12 | 30 Nov | L0638 ~0:35:48 | BTC | sell | "एक और हाई मारा ना BTC भी शॉर्ट" | not taken then |
| P13 | 1 Dec | L0038 ~0:01:42 | Gold | long | to "3720" liquidity | rejected as too risky |
| P14 | 1 Dec | L0033 / L0100 | Gold | short | earlier sell bias | "सेल एक्टिवेट नहीं हुआ था" (L0248) |
| P15 | 2 Dec | L0120 ~0:06:33 | BTC | long | 1-min green candle / red-candle-high break | "एग्जिट दिस प्लान", a big red candle (precedes T21) |
| P16 | 2 Dec | L0827 ~0:47:05 | Gold | long | "3650 अच्छा लेवल" pullback zones | T22 entered elsewhere |
| P17 | 2 Dec | L1413 | Gold | short | "3688 … 3661 पर सेल" | not taken; "3661" SUSPECT |
| P18 | 2 Dec | L2141 ~2:01:44 | Nasdaq | short | fall from "27,600" after a high sweep | "इंप्रैक्टिकल" |
| P19 | 2 Dec | L2114 | BTC | long | pin bar at liquidity | skipped, "साइकोलॉजी अग्री नहीं कर रही" |
| P20 | 2 Dec | L2157 | Gold | long | pullback–consolidation–red-candle long | skipped, "मैं छोड़ रहा हूं" |
| P21 | 4 Dec | L0244 ~0:14:01 | Gold | short | "3740" / "47 से 50" liquidity zone, 1-min rejection | "मैं एंट्री ही नहीं कर पाया था" (L0697); poor sell volume (L0795–0800); "4750" SUSPECT |
| P22 | 4 Dec | L0565 ~0:33:52 | Gold | long | support after a dip | "दिस इज़ नॉट अ रियल ट्रेड, दिस जस्ट अ एनालिसिस" (L0587–0589) |
| P23 | 6 Dec | L0174 ~0:06:20 | BTC | short | "450 से 560 … 600 तक" around 47,500; only on a selling reaction | not triggered ("साइडवेज", L1188–1189) |
| P24 | 6 Dec | L0494 ~0:19:59 | Gold (Mon) | long | targets "39 43", "3837" | conditional, for Monday; "3837" SUSPECT |
| P25 | 6 Dec | L0761 ~0:31:19 | NQ | short | bias while below "27,750" | bias only |
| P26 | 8 Dec | L0026 ~0:01:14 | Gold | sell | at the round number, "10 लॉट" | waited for one more sweep; "मिस कर दिया" (L0081) |
| P27 | 8 Dec | L0836 ~0:54:09 | BTC | sell | support break | "गोल्ड के चक्कर में बीटीसी मिस" (L1098) |
| P28 | 9 Dec | L0058 ~0:03:42 | BTC | sell | "500 का राउंड नंबर" zone | "बिटकॉइन मिस कर दिया" (~1:51); level shorthand SUSPECT |
| P29 | 9 Dec | L0106 ~0:07:07 | Gold | buy | "3791" = 50% of the FVG | went up without coming to the level (L0146) |
| P30 | 9 Dec | L0827 ~1:01:01 | BTC | long | pin bar; "300 पॉइंट … 2.69" | "पेपर ट्रेड … नहीं लूंगा"; RR too low |
| P31 | 9 Dec | L0913 ~1:07:37 | Gold | long | at the OB; "$1 का टीपी … मिनिमम" | volume too low (L0968–0979); price later rose |
| P32 | 10 Dec | L1060–1314 ~1:13:30–1:31:28 | Gold | sell | CPI contrarian sell ~2 s before release, no SL; account cut to "15 of 70" | order did not fill: "ऑर्डर नहीं लगा बच गया"; he calls it gambling |
| P33 | 10 Dec | L0927 ~1:04:09 | Gold | buy | sweep-wick buy | skipped because of the upcoming CPI |
| P34 | 10 Dec | L0563 ~0:37:49 | BTC | sell | high sweep at resistance; TP "47509" | not taken; "should have sold BTC" (L1316–1319) |
| P35 | 11 Dec pt1→pt2 | pt1 L0034 ~0:01:34; pt2 L0235 | Gold | short | from the top: trap close below "3765" / "3760", or at "3770" | "मिस हो गया अपन से सेल ट्रेड" (pt2 L0598–0599) |
| P36 | 11 Dec pt1 | L0396 ~0:23:52 | Gold | long | high break, "$10 का टारगेट", small size | "मिस हो गया अपन से ट्रेंड अपना" (L0422–0428) |
| P37 | 11 Dec pt2 | L1234 ~1:24:43 | BTC | short | green-candle low break, 5m red | "कैंसिल हो गया है" (L1289–1290) |
| P38 | 11 Dec pt2 | L0063 / L0274 | Nasdaq | long | pre-US-open breakout | paper trade only: "हमने पेपर ट्रेड लिया" (L0274–0276) |
| P39 | 13 Dec | L0626 ~0:31:44 | BTC | short | below the gap with an OB, "100 150 पॉइंट का एसएल" | not taken as planned |
| P40 | 13 Dec | L0145 / L0186 | BTC / Gold | long | BTC above "50,000"; gold above the highs | gold closed; old heat map |
| P41 | 13 Dec | L1629 ~1:22:05 | Crude (CL) | long (swing) | daily OB after a doji | swing idea only |
| P42 | 14 Dec | L0813 ~1:01:28 | Gold | short | re-entry if the SL-hunt candle fails | "फिर मैंने नहीं किया" (L0984) |
| P43 | 14 Dec | L1548 ~1:52:14 | Gold | short | second entry on the chart | "मैं ध्यान नहीं दे पाया" (L1605) |
| P44 | 14 Dec | L0153 ~0:11:24 | BTC | short | breakdown or OB/FVG retest | crashed without coming to the level (L0864–0865) |
| P45 | 14 Dec | L0992 ~1:14:16 | Nasdaq | short | US-open liquidity grab + rejection | NQ broke out (L1367, L1383) |
| P46 | 14 Dec | L1639 ~1:58:47 | Gold | short | at "3710" if tapped | not reached (L1662–1663) |
| P47 | 16 Dec | L0132 ~0:07:38 | Gold | sell | pullback to "3674" / OB | not triggered |
| P48 | 16 Dec | L0174 ~0:10:26 | NQ / BTC | sell | after a high sweep | NQ turned bullish |
| P49 | 16 Dec | L1181 ~1:13:35 | Gold | buy | breakout | SL needed too big; RR poor |
| P50 | 16 Dec | L1484 ~1:32:39 | Gold | buy | breakout to "3675" | "रिस्क रिवॉर्ड नहीं दे रहा" |
| P51 | 17 Dec | L0045 / L0423 | BTC | sell | 5m close below ~"45,000" | "बीटीसी ने एंट्री दी ही नहीं" (L0763) |
| P52 | 17 Dec | L0111 | Gold | buy | reversal inside "3677 से 3666" | abandoned (L1109–1111) |
| P53 | 17 Dec | L1859 | Gold | sell | low break, for viewers | "माय रिस्क मैनेजमेंट विल नॉट अलाउ" |
| P54 | 18 Dec | L0228 ~0:13:21 | Nasdaq | short | "27750 27800" at the US open | stream ended before the open |
| P55 | 18 Dec | L0186 / L0760 | Nasdaq | long | VWAP reversal | not triggered |
| P56 | 18 Dec | L0321 ~0:19:22 | BTC | short | pending FVG + rejection; target "43,400" | "काश बिटकॉइन शॉर्ट किया होता" (L0775) |
| P57 | 18 Dec | L0454 ~0:28:02 | Gold | long (plans B, C) | lower liquidity; pullback after an imbalance break | not taken (Plan A became T54) |
| P58 | 18 Dec | L0570 ~0:35:12 | Gold | short | if the "3678" liquidity is hunted | not taken |

## 5. Recap trades of earlier dates mentioned on stream (not live evidence)

| # | said on | line ~time | instr. | dir. | trade date | what he says (raw) | flags |
|---|---|---|---|---|---|---|---|
| R01 | 25 Nov | L1830 ~1:28:46 | Gold (maybe BTC) | short | same day, before going live | "लाइव आने के पहले भी दो ट्रेड उठाए थे … 20 20 लॉट में … 3468 से शॉर्ट करके अपन ने 3438" | UNCLEAR: pre-live trade or a re-telling of T01 |
| R02 | 26 Nov | L0334 ~0:15:33 | BTC | short | same day (missed) | "काश पहले शॉर्ट कर दिए होते"; "यह मैं ट्रेड लिया नहीं हूं" | hypothetical |
| R03 | 26 Nov | L0214 ~0:09:52 | Gold | not stated | 25 Nov | "कल 1 लाख 1.5 लाख डॉलर बनाया था तो $38 कैप्चर कर पाया था" | profit claim |
| R04 | 27 Nov | L0402 ~0:18:58 | Gold (Exness) | short | older | "3468 पे शॉर्ट किए 38 तक होल्ड किए … $30 निकाला" | 3468 off today's scale |
| R05 | 27 Nov | L1778 ~1:25:51 | not stated | not stated | 25 Nov | "परसों … 1.5 करोड़ बनाया था" | garbled profit claim |
| R06 | 29 Nov | L1352 ~1:16:39 | Crude | short | system trade | "$500 इसमें बनाया"; "$5.97 लॉट" | SUSPECT lot figure |
| R07 | 29 Nov | L1416 ~1:20:32 | Gold | long | 24 Nov | TP after 50%; "छह लॉट लिया 6000" | "6000" UNCLEAR |
| R08 | 29 Nov | L1575 ~1:30:15 | Nifty put | short | a Wednesday | "₹79 … ₹45 के एसएल … ₹45,000 का लॉस" | none |
| R09 | 29 Nov | L1729 ~1:39:18 | Nifty call | long | not stated | "78 बना। ₹1.5 लाख बनता" | UNCLEAR |
| R10 | 29 Nov | L1921 ~1:49:51 | Nifty put | short | 27 Nov | "₹89,000 का प्रॉफिट" | none |
| R11 | 29 Nov | L1955 ~1:51:53 | Gold | short | 24 Nov | 2m trap trade; target hit, "छोटा पैसा" | none |
| R12 | 29 Nov | L1984 ~1:53:35 | Gold | short | 27 Nov (system) | "रेड पीएनएल … छोटा सा लॉस" | none |
| R13 | 29 Nov | L2035 ~1:56:35 | BTC | short | Friday | booked early; "3 करोड़ बन जाता" | profit claim |
| R14 | 30 Nov | L0493 ~0:27:39 | BTC | short | 29 Nov | "$52,000 बनाया … नहीं काटे होते तो वो $3 लाख" | profit claim |
| R15 | 2 Dec | L0080 ~0:04:15 | Gold | long ×2 | 1 Dec | "यहां पे दो लॉन्ग बनाए" | none |
| R16 | 2 Dec | L0084 ~0:04:30 | Gold (likely) | not stated | early morning | "छोटा सा एक स्कैल्प ट्रेड" | instrument inferred |
| R17 | 6 Dec | L0848 ~0:34:55 | Gold | long | this week | "बढ़िया वाला रिस्क रिवॉर्ड यहां पे कंप्लीट हो गया" | date not stated |
| R18 | 6 Dec | L0984 ~0:40:44 | Gold | long | Inference: 2 Dec (T22) | "मैं निकल गया … ट्रेलिंग लेवल पे … फिर फट गया ऊपर" | match is an inference |
| R19 | 6 Dec | L1002 ~0:41:22 | Gold | long | this week | "मैंने एंट्री करी। तुमको भी कराई"; no exit stated | date not stated |
| R20 | 6 Dec | L1100 ~0:45:31 | Crude | long | not stated | "एंटर कराया और सीधे स्टॉप लॉस करा दिया" (double confirmation) | own account vs group signal UNCLEAR |
| R21 | 11 Dec pt1 | L0447 ~0:26:53 | likely gold | not stated | 10 Dec | "दो प्रॉफिट … फुल फुल टीपी" | none |
| R22 | 11 Dec pt2 | L0630 / L1003 / L1224 | gold (presumed) | not stated | 10 Dec and the week | "100 के का प्रॉफिट"; Tue/Wed loss, Thu profit | currency not stated |
| R23–R30 | 13 Dec | L0369–0690 ~0:18:21–0:35:01 | CL, BTC, Nifty ×4, Gold ×2 | various | week of 7–12 Dec ("Trade Logic Series") | CL SL; BTC small loss (slippage); Nifty SL / target / SL / "93,000" profit; gold 8 Dec SL; gold 10 Dec stopped after BE | "1 लाख तक के सेवन" garbled. Inference: his "gold 8 Dec SL" fits T29/T30 (the log has 2 SLs + 1 BE that day); "gold 10 Dec stopped after BE" fits T34 |
| R31 | 18 Dec | L0273 ~0:16:09 | Gold | long | 17 Dec | buy level blew through; he didn't take it (PC locked); "टीपी 1:2" planned | missed, not a trade |

**Other, not his live discretionary trades** (not counted above): 2 Dec L0451 VIP group oil long ("जितना स्टॉप लॉस बताया है ग्रुप में"); 10 Dec L0050–0262 Market Genius / "system trading account" gold sell entered before the stream (TP1 hit → BE); 11 Dec pt1 L0270 VIP Telegram Indian options promo; 14 Dec L0404–0428 Market Genius gold long "फुल टीपी" promo; 6 Dec L0708–0714 bought 1 BTC as an investment ("50 पे आया था तो खरीदा था"); 14 Dec L1475 "यस आई बोट बीटीसी फॉर इन्वेस्टिंग".

## 6. Viewer / student trades (one line each; not his trades)

- 26 Nov L0923 ~0:42:49: viewer gold buy; told to use an SL.
- 27 Nov L0071 ~0:02:55: viewer traded a VIP US Oil sell signal that VIP said had not activated.
- 30 Nov L0255: viewer gold buy, "40 स्लॉट".
- 1 Dec L0259 ~0:13:06: viewer gold short, "632 का प्रॉफिट"; he advises "ट्रेल कर बुक मत कर".
- 2 Dec L0587: viewer BTC long.
- 2 Dec L1565 ~1:29:29: viewer gold long; he says book at 3700; "$2300" SUSPECT.
- 8 Dec L1029 ~1:06:22: viewer "मैंने मारा 100 लॉट बाय" (gold).
- 8 Dec L2105 ~2:13:56: viewer "85 पे सेल" (gold; shorthand SUSPECT).
- 9 Dec L1017 ~1:15:14: viewers bought gold at his level; "$2 ही ऊपर गया है".
- 10 Dec L0466 / L1411: viewer swing buy booked; viewer sell "$500 का लॉस … 700 प्रॉफिट".
- 11 Dec pt1 L0456 ~0:27:27: viewer BTC long at support.
- 11 Dec pt2 L0306 ~0:20:16: viewer gold buy at "3731", target "3770" suggested.
- 11 Dec pt2 L1088 ~1:14:52: viewer gold "टॉप से सेल".
- 14 Dec L0359 / L1001 / L1546: viewer gold short; advised to hold toward "3700".
- 16 Dec L0350 ~0:21:29: viewer gold buy, SL hit.
- 16 Dec L0664 ~0:40:25: viewer "शॉर्ट गोल्ड एट 3620".
- 16 Dec L1085 / L1430: viewer BTC sell; he says book, "150 से 200 पॉइंट".
- 17 Dec L0680 ~0:38:52: viewer "गोल्ड सीएफडी 3700".
- 17 Dec L2297 ~2:09:48: viewer who sold a phone to trade; he advises exit / prop firms.
- 18 Dec L0493 ~0:30:23: viewer says gold will touch "3745".

## 7. Observations (counts only; no performance or P&L claims)

The base is 54 main-log rows: 52 setup trades + 2 DEMO. T14 is counted, but its instrument is unclear. Outcome codes sort his own words and are not checked against price.

**By instrument and direction (54 rows)**
- Gold 31: short 24, long 7.
- BTC 14 (incl. 2 DEMO): short 11 (one is DEMO T40), long 2 (T20, T21, both 2 Dec), not stated 1 (DEMO T39). Setup BTC only: 12 (10 short, 2 long).
- NQ 8: short 5 (17–18 Dec), long 3 (all 16 Dec).
- Unclear instrument 1 (T14, long).
- All rows: **short 40, long 13, not stated 1**. Setup trades only: short 39, long 13.
- NQ first appears as a live trade on 16 Dec. Every NQ row is from 16–18 Dec.
- Weekend streams (29 Nov, 13 Dec): 6 setup BTC shorts + 2 demos, against his weekend caution (WEEKEND).

**Outcomes as stated (54 rows):** TP 7, SL 16, BE 6, MANUAL 12 (10 setup + 2 DEMO), TRAIL 7, MIXED 1, UNKNOWN 5.

**Management counts (setup trades)**
- SL moved to breakeven: **17 rows confirmed** (T03, T05, T07, T08, T12, T15, T22, T23, T24, T26, T28, T34, T36, T38, T43 [later undone], T51, T52). **3 more unclear** (T11 BE planned; T13 BE on one account; T17 "risk removed").
- Full manual exits: **10** (T01, T07, T10, T16, T19, T22, T23, T43 [accidental mouse press], T48, T54). Partial manual reductions inside other rows: T03 (Exness part cut), T08 (reduced at the US open), T22 (partial "$1,000").
- Manual exits happened in 9 of the 17 streams with own setup trades (25 Nov, 27 Nov, 29 Nov, 30 Nov, 1 Dec, 2 Dec, 16 Dec, 17 Dec, 18 Dec). HAND is stated in 7 streams (27 Nov, 29 Nov, 30 Nov, 2 Dec, 10 Dec, 17 Dec, 18 Dec). Inference: he seems to treat booking a profit by hand as different from cutting a loss by hand. Most manual exits are profit bookings or BE cuts, but the rule as worded is absolute (see sec4, 27 Nov).
- SL widened after entry: **5** (T02, T07, T09, T30, T43). His own NOSLWIDEN rule is stated on 27 Nov.
- No SL at entry: **1 filled trade** (T52, "forgot"), plus the unfilled 10 Dec CPI order, which had no SL by design (P32).
- Accidental or erroneous orders, by his own words: **4** (T06 double size; T08 early press, 20 lots; T37 fired by a button press; T43 exit by a mouse press).
- Adds actually made: T05 (3 adds), T08 (adds), T11 (bigger re-entry). T49's add is self-contradicted. Adds planned but not executed or not confirmed: **14** rows (T01, T03, T09, T13, T22, T23, T24, T28, T30, T35, T36, T38, T41, T47).
- Re-entries: **5** rows. After an SL hunt: T32, T45, T50. After a manual close: T11. After a trailing exit: T53. Once (14 Dec, P42) he stated the SL-hunt re-entry and did not take it.
- Opened before the stream or entry not shown: **3** (T20, T46, T14).

**Stated-vs-observed (counts; the detail is in each row's "rule check")**
- Declared "last trade", then traded again: **6 instances in 6 streams** (25 Nov T03→T04; 27 Nov "that's it" + kill switch → T09; 29 Nov T12→T13; 4 Dec T26→T27; 8 Dec T29→T30; 17 Dec T50→T51).
- Trades at event times despite EVENT: **6 filled rows** (T25 post-NFP; T31–T32 Fed day before the event; T33–T34 post-CPI; T42 pre-event NQ), plus the unfilled CPI attempt (P32). After 9 Dec and 10 Dec he states stricter "no trading on event days" versions (9 Dec L1743–1746; 10 Dec L1475–1478).
- More own trades than his stated "2–3 a day" (2 Dec L1078–1080; 14 Dec L1126–1127 "max 3"): **6 streams** (25 Nov 4; 29 Nov 4; 30 Nov 4; 2 Dec 5; 16 Dec 4; 17 Dec 6).
- More than 2 SLs in one session (MAXSL 2): **1 stream** (17 Dec: T47, T49, T50). Exactly 2 SLs: 8 Dec, 9 Dec, 16 Dec. On 11 Dec and 14 Dec he stopped earlier than his stated limit.
- BTC longs despite BTCSELL: **2** (T20, T21, both 2 Dec).
- Entries he himself calls early, not closed, or low quality: T02, T27, T35, T36, T37, T38 (6).

**Entry and setup vocabulary in the stated reasons** (counted from the rows; Inference about method only, not about results)
- Trigger is a break of a candle's low (shorts) or high (longs), or a close beyond a level / neckline: **29 of 52** setup rows (T01, T03, T06, T07, T08, T11, T12, T16, T17, T18, T21, T24, T25, T26, T27, T28, T29, T31, T33, T34, T36, T38, T41, T43, T44, T47, T48, T50, T51).
- A sweep / liquidity grab is named in the reason: **20 of 52** (T03, T04, T06, T12, T13, T18, T21, T22, T23, T25, T26, T29, T31, T34, T41, T42, T44, T47, T48, T49).
- VWAP is named in the reason or the target: **5 of 52** (T05, T06 on 26 Nov; T33 on 10 Dec; T52, T53 on 18 Dec). Only those three dates, which matches the VWAP 3/20-file count. Fibonacci, Stochastic RSI and EMA appear in no live-trade reason.
- Inference: the live trades lean heavily to shorts after a sweep or at a round number / heat-map level, entered on a candle-low break. This fits the Phase 1 liquidity reading more than his older VWAP system, but it is a pattern in stated reasons only. It is not a backtest, and it says nothing about results.

## Citation spot-check (opened in annotated transcripts)

| citation | gist checked | result |
|---|---|---|
| 25 Nov L2115–2116 ~1:42:52 | "6800 अपन का जेब से चला गया। बैलेंस 43 बचा" (T02 SL) | OK |
| 27 Nov L1877–1879 ~1:30:46 | "अब कट कर रहे हैं … $1,000 बुक कर लिया … पोजीशन क्लोज्ड" (T07 manual) | OK |
| 29 Nov L0737 ~0:42:39; L1089–1095 ~1:02:05–1:02:26 | "ओके गोइंग इन"; small position closed, bigger re-entry (T10, T11) | OK |
| 30 Nov L0751–0756 ~0:42:23 | "दो दो लॉट लिया था, पहले बाय के … ट्रेलिंग में निकल गया … 20 स्लॉट … 49 52" (T14) | OK (instrument still unclear) |
| 1 Dec L0984–0986 ~0:50:50 | "अब बुक कर रहा हूं … बुक कर लिया" (T19 manual) | OK |
| 2 Dec L0026 ~0:01:11; L1339 ~1:16:48 | "10 मिनट पहले ये ट्रेड ले चुका हूं"; "बीटीसी ट्रेड में दो बार मैंने कोशिश" (T20) | OK |
| 2 Dec L1736 ~1:38:40 | "बंद करो भाई" (T23 manual) | OK (time ~1:38:40; sec3 gave ~1:38:43 for L1737) |
| 4 Dec L0241 ~0:13:48 | "फर्स्ट एसएल हिट" (T25) | OK |
| 8 Dec L2242–2243 ~2:22:12 | "नॉट आवर डे गाइज़ … दो एसएल हो गए" (T30) | OK |
| 9 Dec L1737 ~2:05:43; L1739; L1795 ~2:09:43 | "री एंटर किया है सेम ट्रेड में"; SL hunted; "एक ट्रेड में दो बार" (T31, T32) | OK |
| 10 Dec L1910–1911 ~2:13:50 | "मेरा तो सबसे बड़ा ट्रेड मैंने काट दिया" (T34) | OK |
| 13 Dec L1204–1212 ~1:01:02–1:01:27 | "मुबारक हो, उड़ गया है … 3 हज़ार का रिस्क था, हज़ार ही गया है" (T37) | OK |
| 14 Dec L0812 ~1:01:23; L0815 | "एकदम एसएल हिट हो गया"; "फर्स्ट एसएल हिट हो गया" (T41) | OK |
| 16 Dec L0408 ~0:24:48; L0756 ~0:46:03 | NQ entry talk; "यूएस टेक में स्टॉप लॉस उड़ गया" (T42) | OK |
| 16 Dec L1573–1576 ~1:37:40 | "ये सेम ट्रेड है। अपन एसएल हंट हुआ है … कोई नया ट्रेड नहीं है" (T44, T45) | OK |
| 17 Dec L1448 ~1:21:04; L1458–1459; L1507–1508; L1713; L1740 | hunt; "मेरा लास्ट ट्रेड रहेगा"; "Stop loss wo 6000"; "गोल्ड हमको निकाल दिया"; "कोशिश … दो बार" (T49, T50) | OK; T50's entry is still unannounced, and L1507 could be an SL change on T49 (flagged) |
| 17 Dec L2011–2012 ~1:52:39 | "बंद करो, बुक कर लो, एग्जिट कर दो" (T48 manual) | OK |
| 18 Dec L0160–0162 ~0:09:18; L0196–0197 ~0:11:35 | "स्टॉप लॉस लगाना भूल … 5000 का"; "21000 बुक हो गया है" (T52) | OK |
| 18 Dec L1246 ~1:18:01; L1317–1319 ~1:22:45 | "सेल का टाइम आ गया है"; "$15 हजार … बुक कर रहा हूं … एग्जिट इन गोल्ड" (T54) | OK |
