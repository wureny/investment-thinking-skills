# Six Investment Philosophy Lenses

Read this file during the investment philosophy pass of `tech-earnings-deepdive`. The purpose is not to force every stock through six full memos. The purpose is to prevent one style of thinking from dominating the conclusion.

Each lens asks a different question about the same evidence. A strong report should identify which lens deserves the most weight for the current stock, horizon, and setup.

## 1. Quality Compounder

Represented by Buffett, Munger, Li Lu, and long-horizon owner-operators.

Core question: **If the market closed for ten years, would you be comfortable owning this business?**

Focus on:
- durability of the moat,
- pricing power,
- ROIC trend over at least five years,
- management capital allocation,
- ability to reinvest at high incremental returns.

Typical decision:
- Strong moat + reasonable price -> buy or hold for the long term.
- Weak durability -> pass, even if the quarter was strong.

Search prompts:
`[ticker] ROIC trend 5 year`, `[ticker] competitive moat`, `[ticker] capital allocation`, `[ticker] pricing power`.

## 2. Imaginative Growth

Represented by Baillie Gifford, ARK-style growth investors, and venture-style public equity thinking.

Core question: **Five years from now, would not owning this look like a failure of imagination?**

Focus on:
- TAM expansion,
- product optionality,
- nonlinear adoption curves,
- signs that the market is underestimating duration or magnitude of growth,
- ability to tolerate drawdowns without confusing volatility with thesis failure.

Typical decision:
- Large underappreciated upside + credible execution -> long, with volatility tolerance.
- TAM or adoption story is vague -> pass.

Search prompts:
`[ticker] total addressable market`, `[ticker] long term growth`, `[ticker] innovation pipeline`, `[ticker] ARK thesis`, `[ticker] Baillie Gifford`.

## 3. Fundamental Long/Short

Represented by the Tiger Cubs and deep bottom-up hedge fund research.

Core question: **Is there a variant view that the market has not priced in?**

Focus on:
- what is already priced in,
- the strongest long and short theses,
- channel checks or operating data that can reveal a gap,
- relative winners and losers within the same industry,
- quick exit discipline when the variant view is wrong.

Typical decision:
- Clear positive variant view -> long.
- Clear negative variant view -> short or avoid.
- No variant view -> pass.

Search prompts:
`[ticker] short interest`, `[ticker] hedge fund holdings 13F`, `[ticker] variant perception`, `[ticker] what is priced in`.

## 4. Deep Value

Represented by Seth Klarman, Howard Marks, and margin-of-safety investors.

Core question: **How far is the market price below conservative private value or liquidation value?**

Focus on:
- margin of safety,
- balance sheet protection,
- replacement cost,
- net cash or asset value,
- whether consensus fear has already reduced actual risk through price.

Typical decision:
- Large discount to conservative value + survivable balance sheet -> buy.
- Cheap multiple but deteriorating business -> avoid as a possible value trap.
- Most high-growth tech stocks will fail this lens unless they have been sold down near hard asset or cash value.

Search prompts:
`[ticker] book value`, `[ticker] net cash per share`, `[ticker] replacement cost`, `[ticker] margin of safety`.

## 5. Event-Driven / Catalyst

Represented by David Tepper, Bill Ackman, Carl Icahn, Paul Singer, and other catalyst-driven investors.

Core question: **What specific event in the next 6-18 months can force the market to reprice this stock?**

Focus on:
- named catalysts,
- timeline,
- probability-weighted upside and downside,
- management changes,
- spin-offs, restructurings, regulatory decisions, product launches, major customer contracts, and earnings inflections.

Typical decision:
- Clear catalyst + attractive probability-weighted return -> long or short.
- No named catalyst -> pass.

Search prompts:
`[ticker] upcoming catalysts`, `[ticker] spin-off`, `[ticker] restructuring`, `[ticker] activist investor`, `[ticker] regulatory decision`.

## 6. Macro-Tactical

Represented by Druckenmiller-style macro-aware stock selection.

Core question: **Is the macro and liquidity regime a tailwind or headwind for this stock?**

Focus on:
- Fed policy,
- liquidity conditions,
- rate sensitivity,
- sector rotation,
- risk appetite,
- whether macro direction can overwhelm company-specific fundamentals.

Typical decision:
- Macro tailwind + strong fundamentals -> allow higher exposure.
- Macro headwind + strong fundamentals -> reduce size or wait for better price.
- Macro headwind + weak fundamentals -> possible short or avoid.

If `macro-liquidity` or `us-market-sentiment` is installed, use them to refresh the current macro and positioning context.

Search prompts:
`fed policy outlook`, `financial conditions index`, `[ticker] macro sensitivity`, `[ticker] beta`, `liquidity cycle phase`.

## Synthesis Guide

After applying the relevant lenses:

1. Count which lenses are bullish, bearish, or pass.
2. Identify the root of disagreement: time horizon, valuation, business quality, macro regime, or catalyst timing.
3. Weight the lens that matches the user's game:
   - Core holding candidate -> higher weight to Quality Compounder and Imaginative Growth.
   - Tactical position -> higher weight to Fundamental Long/Short and Event-Driven.
   - Rate-sensitive or high-duration stock -> raise Macro-Tactical weight.
4. Even when the final answer is pass, state how a different investor style might see the stock.
