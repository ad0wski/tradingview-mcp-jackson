# 01 — Strategy Map v0.1 (First-Pass)

Source: mentor material ("Dodgy" / DodgysDD), catalogued in [[00_SOURCE_INVENTORY]]. This is a structured restatement of what the sources say — **not** a validated or codable spec, and **not** confirmed as Adam's personal final rules. Every section notes source file(s), and flags where wording is ambiguous, contradictory, or undefined. See [[02_CODABILITY_MATRIX]] for codability classification and [[03_OPEN_QUESTIONS]] for what's missing. See [[04_GLOSSARY]] for term definitions.

---

## 1. AM Checklist
**Source:** `Images/Dodgys_AM_Checklist.png`

A wake-up routine "focused on 8:30–11AM trades" (timezone not stated — see OPEN QUESTIONS). Sequential checks:
1. Are we inside an FVG?
2. Is there a major reaction to the M15 or H1 high/low?
3. Do we have red-folder news?
4. Did it make an abnormal/giant wick?
5. If **not** inside an FVG → wait. If **no reactions** → wait, watch price until intraday EQH/EQL forms or an obvious 15m level to inverse.

If no news → "expect low probability trades." If news + abnormal wick → look for an iFVG setup toward "One Setup for Life" strategy (external reference, not detailed in sources).

## 2. No-Trade Conditions
**Source:** `Images/Dodgys_AM_Checklist.png` (footer)

Explicit list: JPOW (Fed Chair Powell) speaking; the day following NFP (Non-Farm Payrolls); the afternoon of FOMC day. No other no-trade conditions specified anywhere in sources.

## 3. HTF Context and Bias
**Source:** `Strategy_Breakdown/Page 12–13.png`, `Images/Dodgys_AM_Checklist.png`, `Images/iFVG Point System Checklist.png`

The same reversal/continuation model (§9–10 below) is applied on a higher timeframe to establish bias/DOL. A reversal model sweeping an HTF low implies DOL is now higher (and vice versa). "Clear higher time frame bias" is one of the 6 entry-checklist point criteria (binary yes/no, undefined how "clear" is judged). No fixed HTF/LTF pairing is specified (examples show 1H→30s and 4H→5m, i.e. arbitrary pairings chosen per trade).

## 4. Draw on Liquidity (DOL)
**Source:** `Strategy_Breakdown/Page 12–13.png`, `Images/iFVG_Model_4.png`

DOL = the liquidity target the model is aiming toward. "There are two types of liquidity pools: fair value gaps along with highs/lows." Preferred/favored DOL is **engineered liquidity** — highs/lows that have not already taken out another high/low (e.g., EQH/L, REQH/L [relative EQH/L], ITH/L, LRLR). Found the same way on HTF as it is used for entries on LTF (i.e., DOL-finding = running the reversal/continuation model one timeframe up).

## 5. Liquidity Pools
**Source:** `Strategy_Breakdown/Page 12.png`, `Images/Liquidity_Pool_Tier_List.png`, `Images/iFVG_Model_4.png`

Two categories: (a) highs/lows (EQH, EQL, REQH/REQL, ITH, ITL, LRLR, Data Highs/Lows, NWOG/NDOG, previous-session highs/lows), (b) fair value gaps. Full tiering in §17 (Liquidity-Pool Tiers).

## 6. Liquidity Sweep
**Source:** `Strategy_Breakdown/Page 3.png`, `PDFs/V-Shape Recovery.txt`, `Images/iFVG_Model_4.png`

"The #1 objective is to find a clear sweep of an obvious liquidity pool (EQH, EQL, LRLR, etc.). Some form of buy side (BSL) or sell side (SSL) has to be taken in order for an entry to be considered valid." A sweep = price taking out (trading through) a liquidity pool. Required for the Reversal Model; V-Shape Recovery separately calls it mandatory ("Must have a Liquidity Sweep"). No numeric definition of how far price must trade beyond the level to count as "swept" (wick-through vs. close-through not specified).

## 7. Reversal Model
**Source:** `Strategy_Breakdown/Page 3–4.png`

After sweeping BSL or SSL: look for a fair value gap (bearish FVG if SSL was swept, bullish FVG if BSL was swept) to get "inversed" (iFVG). Entry = a candle body close above (bullish) or below (bearish) the FVG, then target liquidity (the DOL). This is the base reversal pattern underlying almost the entire strategy.

## 8. Continuation Model
**Source:** `Strategy_Breakdown/Page 3–4.png`

Following a completed reversal, if price continues to "displace," a continuation entry is possible. Requirement: a retracement to equilibrium (50%) of the initial price leg **and/or** a FVG retracement must occur. Then find a fair value gap on that retracement leg, invert it (iFVG), and target the next liquidity pool. Ambiguity: "and/or" between the 50% retrace condition and the FVG-retrace condition is not resolved — unclear if either alone suffices or if specific combos are required.

## 9. Fair Value Gap (FVG)
**Source:** `Images/iFVG_Model_4.png`, `Images/1.png`, `Images/2.png`

Standard three-candle imbalance/inefficiency concept (ICT-style), referenced but never explicitly defined with a formula in the sources (e.g., "candle 1 high vs candle 3 low" wording is never spelled out). Diagram labels it directly on charts as a shaded zone between candles.

## 10. Inverse Fair Value Gap (iFVG)
**Source:** `Images/iFVG_Model_4.png`, `Strategy_Breakdown/Page 3.png`

"A inverse fair value gap (iFVG) is made with a strong candle close through with momentum" — an FVG that price has closed through (body close, not wick) with strength, "inverting" it from support/resistance in one direction to the other. This is the core trigger structure for entries in both the Reversal and Continuation Models.

## 11. Singular Gap Theory (SGT)
**Source:** `Images/2.png`, `PDFs/V-Shape Recovery.txt` (item 2), `Strategy_Breakdown/Page 9.png`

"There are way too many FVGs in this leg to use, so I go to the higher time frame until I see one obvious gap — once I find a singular obvious gap, that's the gap I use." Alternative: if multiple tiny FVGs exist, treat the *whole cluster* as one "singular gap" zone. V-Shape Recovery adds: "If it's not singular it has to be obvious and both have to break" (both = ambiguous — likely both bounds of the gap zone, unconfirmed). Advanced Discretion (Page 9) explicitly permits a **series of multiple gaps** combined and traded as one, waiting for all of them to invert — presented as an exception to normal singular-only rule.

## 12. Gap Clarity Theory (GCT)
**Source:** `Images/1.png`

"I like to use the most obvious gaps relative to candles around us, I don't mess with the tiny gaps or ones that are too big, I will just be patient and wait for cleaner ones." Three visual categories, entirely qualitative:
- **Too big** — "likely more of a void that is going to be filled," stop loss would be too big, avoided.
- **Too tiny** — "not obvious at all relative to the candles around it," avoided.
- **Just right** — "the most ideal size gap... The classic ICT trader can see it, not too big, but not tiny." No numeric ratio given (e.g., no ATR multiple or % of range).

## 13. V-Shape Recovery
**Source:** `PDFs/V-Shape Recovery.txt` — "the most common winning setup of my 1000+ students"

5 rules:
1. **6 candles or less to reverse.** Example given: 3 red candles with a gap + 3 green candles back up "counts."
2. **Singular Inversed FVG.** "If it's not singular it has to be obvious and both have to break."
3. **Must have a Liquidity Sweep.** Bouncing/rejecting off another FVG is optional but "makes it 10x better."
4. **Target 1R or higher.** For beginners, 1R compounded over wins is described as "a healthy way to start."
5. **Move stop to breakeven** once you know the market "should not slow down (if it does, that's a bad sign)."

This is presented as a distinct, named pattern within (or overlapping) the general Reversal Model — relationship between V-Shape Recovery and the Reversal Model/iFVG Model is not explicitly reconciled in sources (see OPEN QUESTIONS).

## 14. Entry Validity
**Source:** `Strategy_Breakdown/Page 5–6, 9–10.png`

"An entry is valid only if the next internal high/low has not been taken. This is important because the same high serves as the break-even (BE) point. If an inversion co-occurs with reaching the internal high, the entry is invalid." Invalidation of a specific entry does **not** invalidate the overall bias — a new entry remains possible while model + DOL persist.

**Discretionary override (Advanced Discretion, Page 9–10):** trades that hit the next internal high/low are "usually invalid, but there are scenarios where they are still good. If liquidity is obvious and you have high conviction, taking it is fine if it's profitable in the long run." This is a retrospective justification ("if it's profitable"), not a forward-looking rule — flagged as unresolvable without further definition.

## 15. Internal Liquidity
**Source:** `Images/iFVG_Model_4.png`, `Strategy_Breakdown/Page 5.png`, `Strategy_Breakdown/Page 11.png`

The "internal" high/low inside the current leg, used two ways: (a) as a scaling point ("Scale at internal liquidity" — see §18), and (b) as the default break-even trigger point (§16). The iFVG Model diagram states: "Model is only valid if internal liquidity is untaken" — i.e., before entry, the internal high/low must not yet have been swept, or the whole setup is invalidated (ties directly to §14 Entry Validity).

## 16. Break-Even Logic
**Source:** `Strategy_Breakdown/Page 5.png`, `Strategy_Breakdown/Page 11.png`

Default: move to breakeven when price reaches the internal high/low (same level that determines entry validity — see §14–15). V-Shape Recovery's version: move to BE "when you know market should not slow down" (momentum-based, not level-based — see §21 for the "momentum/chop" ambiguity this shares).

**Alternate BE points (Page 11):** if there's no internal high/low available to use, use a fair value gap instead — once the gap is tapped, move to BE. Same logic applies if a gap occurs before the internal high/low. Explicit discretionary note: "the more trading experience you get, the more you tend to ignore this, especially if the draw is clear" — i.e., experienced traders may skip the BE move entirely if conviction in the DOL is high. This is an unquantified, experience-gated override.

## 17. Stop-Loss Alternatives
**Source:** `Strategy_Breakdown/Page 7–8.png`

"The typical stop loss is determined by the candle body closure above or below the inversion fair value gap. The placement of a hard stop loss varies based on factors such as trade quality, conviction, conditions, risk-reward ratio, and momentum" (all five of these modifiers are undefined/discretionary). Three named stop types:

| Type | Status | Definition | When used (per examples) |
|---|---|---|---|
| **Fail Stop** | Recommended (default) | "Stop out [on] body close below" + hard stop at or between the swing low | As soon as inversion fails, trade closes — prevents a full stop-out run to the swing low |
| **Swing Stop** | Situational | Full stop placed at the swing low | Used when RR is already high and safety matters more — even a small retracement could otherwise stop out a tight stop |
| **Narrow Stop** | Situational | Tight stop placed right at the iFVG | Used after a high-momentum candle close — price is not expected to revisit the FVG |

Selection between the three is discretionary (no rule for when "trade quality/conviction/conditions/RR/momentum" should trigger Swing vs. Narrow vs. default Fail Stop).

## 18. Scaling
**Source:** `Images/iFVG_Model_4.png`

Diagram shows "Scale" labeled at the internal-liquidity level, between "Entry" and "Exit" (which is at the DOL). No percentage or lot-sizing rule given for how much to scale out at internal liquidity — only that internal liquidity is the scale point and DOL is the final exit point.

## 19. Final Targets
**Source:** `Images/iFVG_Model_4.png`, `PDFs/Dodgys_iFVG_Setups_Rating.txt`, `PDFs/V-Shape Recovery.txt`

Final exit = the DOL. "Clear liquidity target" checklist item names 7 acceptable target types (iFVG Setups Rating PDF, repeated across all letter grades): EQH, EQL, ITH, ITL, Data Highs, Data Lows, trendline liquidity (LRLR). V-Shape Recovery separately states a minimum target of "1R or higher," with 1R compounding suggested for beginners. No reconciliation given between "target = DOL/one of the 7 types" and "target = minimum 1R" — these may be complementary (DOL defines direction/level, 1R defines minimum acceptable distance) but this is not stated explicitly.

## 20. Premium and Discount
**Source:** `Images/iFVG_Model_4.png`, `PDFs/Dodgys_iFVG_Setups_Rating.txt`, `Images/iFVG Point System Checklist.png`

Core rule: "Long in discount, short in premium" — i.e., only take long setups when price is in the discount half of "the range," and only take shorts in the premium half. Range is referenced ("of the range" / "of the price range") but never explicitly defined (not stated whether it's the HTF leg, a specific swing, a session range, etc. — see OPEN QUESTIONS). The iFVG Setups Rating rubric **relaxes this by grade**: A+ requires proper premium/discount positioning; A allows the FVG delivery itself to be "an obvious FVG in discount (for longs) or premium (for shorts)" with the overall trade positioning implied looser; A-/B+ explicitly allows "longs in premium and shorts in discount" (inverted from the "ideal" rule) as an accepted lower grade, not a disqualifier; B and B- likewise describe premium/discount positioning as gradient quality signals rather than hard pass/fail. So premium/discount is graded as a spectrum of setup quality, not purely a binary filter — contradicts the "iFVG Model" diagram's unconditional "long in discount, short in premium" framing. **This is a flagged contradiction** between two sources.

## 21. SMT (Smart Money Technique / Divergence)
**Source:** `Images/iFVG Point System Checklist.png`, `PDFs/Dodgys_iFVG_Setups_Rating.txt`

Referenced only as "SMT that supports the direction of the trade" — one of 6 entry-checklist point criteria (binary, worth 1 point). In the Setups Rating PDF, SMT is consistently described as "a bonus" at every grade level (A+ through B-), never a requirement. No definition of what correlated pair(s)/instrument(s) are used for SMT divergence, or what qualifies as "supporting."

## 22. Momentum and Chop
**Source:** `PDFs/Dodgys_iFVG_Setups_Rating.txt`, `Images/iFVG_Model_4.png`, `Images/iFVG Point System Checklist.png`

Graded qualitatively across setup letter grades (Setups Rating PDF):
- A+: "Must have strong momentum without chop through the iFVG and a quick reaction to the low/high."
- A: "Doesn't need momentum right away like the A+ setup but still good momentum on the break (no chop)."
- A-/B+: "Likely to have momentum with a bit of chop... trade can't take place until the body closes fully over/under the FVG."
- B: "Likely to have momentum with a lot of chop... trade can't take place until the body closes fully over/under the FVG."
- B-: "Low or very little momentum with bad market conditions or low volume."
- C: "Momentum will vary... isn't predictable."

None of "strong," "good," "a bit of chop," "a lot of chop," or "low momentum" are quantified (no ATR, no velocity metric, no candle-count metric). Flagged as unresolved terms in [[04_GLOSSARY]].

## 23. Setup Grades
**Source:** `PDFs/Dodgys_iFVG_Setups_Rating.txt`

Whole-setup letter grades A+, A, A-/B+ (explicitly treated as adjacent/overlapping), B, B-, C. Each grade defined by a 5-factor qualitative bundle: (1) liquidity sweep + FVG delivery presence, (2) momentum/chop, (3) target clarity (which of 7 target types is present), (4) FVG singularity, (5) premium/discount positioning. **This is a separate scoring system from** the numeric Entry Checklist Points (§24) and must not be merged with it — see methodology rule in [[04_GLOSSARY]].

## 24. Entry Checklist Points
**Source:** `Images/iFVG Point System Checklist.png`

"Assign points based on the following to determine how you could rate the trade" — 6 binary yes/no boxes (1 point each): clear HTF bias? discount/premium (positioned correctly)? swept liquidity? delivering from an FVG? good momentum? SMT supporting direction? Point-to-grade mapping:

| Points | Grade |
|---|---|
| 1 | C |
| 2 | B- |
| 3 | B |
| 4 | B+/A- |
| 5+ | A+ |

Max possible points = 6, but grade table stops labeling distinctly at "5+." **This is a separate scoring system from** the qualitative Setup Grade rubric (§23) — both produce similar-looking letter grades (A+ through C/B-) but via different mechanics (qualitative bundle vs. summed binary points) and must be kept distinct per source methodology rules.

## 25. Candle-Closure Rating
**Source:** `PDFs/Candle Closure Ratings.txt`

A third, separate scoring system — rates the **quality of the inversion candle closure itself** (not the whole setup, not the checklist). Three sub-scores summing to a 0–10 total:
- Candle Strength: X/4
- Inversion Speed: X/3
- Risk to Reward: X/3

Grade bands with example sub-scores from the source (worked examples, not formulas):

| Grade | Total | Example sub-scores (Ex.1 / Ex.2) |
|---|---|---|
| A+ | 10/10 | 4/4, 3/3, 3/3 |
| A | 9/10 | 4/4, 2/3, 3/3 / 4/4, 2/3, 3/3 |
| A- | 8/10 | 4/4, 2/3, 2/3 / 4/4, 2/3, 2/3 |
| B+ | 7/10 | 2/4, 2/3, 3/3 / 3/4, 2/3, 2/3 |
| B | 6/10 | 1/4, 2/3, 3/3 / 2/4, 1/3, 3/3 |
| B- | 5/10 | 1/4, 1/3, 3/3 / 2/4, 1/3, 2/3 |
| C | 3–4/10 | 1/4, 1/3, 2/3 / 1/4, 1/3, 2/3 |
| F | 0/10 | 0/4, 0/3, 0/3 |

No written rubric defines what earns each point within Candle Strength, Inversion Speed, or Risk to Reward — only example totals per grade band are given ("Explained with Examples" refers to chart images not captured as extractable text). **This is a third, separate scoring system** — distinct from Setup Grade (§23) and Entry Checklist Points (§24). Do not merge.

## 26. Liquidity-Pool Tiers
**Source:** `Images/Liquidity_Pool_Tier_List.png`

A **fourth, separate** tiering system — ranks the quality of liquidity pools/targets themselves (not the trade, not the setup, not the candle close):

| Tier | Types |
|---|---|
| S | Perfect EQH/EQL more than 3 candles apart; Data High/Low with a giant wick |
| A | Perfect EQH/EQL 1–3 candles apart; LRLR with 5+ perfect touches |
| B | High/Low inside an old FVG; LRLR with 2–3 touches; NWOG/NDOG; Relative EQH/EQL; Previous Session(s) Highs/Lows |
| C | Unbalanced Inefficiencies; Volume Imbalances |
| F | Highs/Lows that took out another high/low inside an FVG; Order Blocks |

Footnote (verbatim): "Note that these can be combined: For example, a London High that's Inside of an FVG will be two 'B's which can combine into an 'A' or Unbalanced Inefficiencies from C + LRLR/EQH/EQL = 'A'." Combination rule is stated by example only — no general formula for how many/which tier combinations upgrade to which resulting tier.

## 27. Advanced Discretion and Rule-Breaking
**Source:** `Strategy_Breakdown/Page 9–10.png`, `Strategy_Breakdown/Page 14.png`

Explicit, named exceptions to the "objective" rules elsewhere in the model:
- **FVG series exception** (§11): multiple gaps may be combined and traded as one singular unit.
- **Inconspicuous gap exception**: "beginners learn to trade only obvious fair value gaps, but this causes blindness to good setups... some trades may not be immediately obvious, but they can still be just as good due to liquidity alone."
- **Invalid-entry exception** (§14): trades hitting the next internal high/low are "usually invalid" but may still be taken "if liquidity is obvious and you have high conviction... if it's profitable in the long run."
- **BE-point exception** (§16): experienced traders tend to ignore the BE rule "especially if the draw is clear."

Key Takeaways page (14) frames this as core philosophy: "The model itself is simple; it's the context that matters," "there comes a point when you have to bend the rules to become a better trader." Explicitly instructs the trader to eventually build "a personalized version of the model that aligns with your specific trading style" — i.e., the source material self-identifies as a *starting template*, not a finished, codable rule set.

## 28. Psychology, Backtesting, and Forward Testing
**Source:** `PDFs/Psychology PDF - Dodgy.txt`, `Strategy_Breakdown/Page 14.png`

Mentor's personal account: early trading years were dominated by loss-driven psychological damage (cutting winners early due to "losing PTSD," confusion from mixing multiple strategies). Fix described in two stages:
1. **Backtesting** heavily (mainly cited: FX Replay) until setup recognition becomes instant/automatic.
2. **Forward testing** — 6 months to 1 year of watching the *same* setup play out in live time (not backtest/replay), specifically because replay's instant candle playback does not build the trust/conviction that watching live (slower) price action does. Recommended live study window: "9:30–4" (implicitly US market hours, timezone unstated) or "3–5am if you live in Europe."

Key Takeaways page reinforces this: "Learning is the easy part; the hard part comes when you actually have to put in the work and trade on your own... back-test the model on your own until you absolutely perfect it."

No specific psychology *rules* are given (e.g., position sizing after a loss streak) — this section is narrative/motivational, not a rule set.

---

## Summary table — mentor rule vs. Adam's confirmed rule

**All of the above is mentor-sourced content only.** Per task instructions, none of it should be treated as Adam's confirmed final personal rule set. No file in `00_source_materials` is attributed to Adam directly; no separate "Adam's rules" document exists in the source materials reviewed. This gap is logged in [[03_OPEN_QUESTIONS]] (P0).
