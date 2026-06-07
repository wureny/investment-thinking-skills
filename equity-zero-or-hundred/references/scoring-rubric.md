# Scoring Rubric

Use this rubric to reduce ambiguity and force a clear call.

## 1) Zero Gate Score (`Z`, 0-100)

Rate each factor from 0 to 5, then apply weights.

| Factor | Weight | What 5 means | What 0 means |
|---|---:|---|---|
| Liquidity runway | 20 | Multi-year runway without fragile refinancing | Near-term funding stress |
| Unit economics resilience | 20 | Clear self-funded path and durable gross profit pool | Growth needs perpetual external capital |
| Regulatory survivability | 15 | Rules manageable; no existential legal threat | Core model under direct attack |
| Competitive durability | 15 | Can defend share against scaled incumbents/new entrants | Easy displacement risk |
| Governance and capital allocation | 10 | Rational, disciplined, aligned | Value-destructive behavior |
| Concentration risk | 10 | Diversified revenue/user/channel base | Dangerous concentration |
| Tech obsolescence risk | 10 | Architecture and product adapt fast | Structural technology lag |

Compute:
- `Z = sum(weighted factor score)`

Map to failure probability:
- `Z >= 75` -> `P(0) = 5%-10%`
- `60 <= Z < 75` -> `P(0) = 10%-20%`
- `45 <= Z < 60` -> `P(0) = 20%-35%`
- `30 <= Z < 45` -> `P(0) = 35%-55%`
- `Z < 30` -> `P(0) = 55%-80%`

## 2) Hundred Gate Score (`H`, 0-100)

Rate each factor from 0 to 5, then apply weights.

| Factor | Weight | What 5 means | What 0 means |
|---|---:|---|---|
| TAM expansion runway | 20 | Category expansion likely for years | TAM close to saturation |
| Moat trajectory | 20 | Moat widening through scale/data/switching | Moat eroding |
| Operating leverage potential | 15 | Margin expansion path visible | No scaling economics |
| Optionality pipeline | 15 | Credible second/third growth engines | Single-franchise dependence |
| Distribution power | 10 | Structural low-CAC demand flywheel | Costly, fragile distribution |
| Management execution | 10 | Repeatedly meets hard milestones | Chronic execution misses |
| Regime alignment | 10 | Macro/policy tailwind supports rerating | Regime structurally hostile |

Compute:
- `H = sum(weighted factor score)`

Map to upside probability:
- `H >= 75` -> `P(100B+) = 45%-65%`
- `60 <= H < 75` -> `P(100B+) = 30%-45%`
- `45 <= H < 60` -> `P(100B+) = 15%-30%`
- `30 <= H < 45` -> `P(100B+) = 5%-15%`
- `H < 30` -> `P(100B+) = 0%-5%`

## 3) Regime Multiplier (`M`)

Apply one multiplier to conviction and position sizing:

- `Tailwind`: `M = 1.15`
- `Neutral`: `M = 1.00`
- `Headwind`: `M = 0.85`
- `Adverse`: `M = 0.70`

## 4) Asymmetry Score (`A`)

Convert probabilities to decimals and compute:

- `A = (1 - P(0)) * P(100B+) * M`

Interpretation:
- `A >= 0.30`: High asymmetry, allow aggressive accumulation when price is near or below base-case fair value.
- `0.18 <= A < 0.30`: Positive asymmetry, use staged accumulation and tighter trigger control.
- `0.10 <= A < 0.18`: Marginal edge, keep small sizing or watchlist.
- `A < 0.10`: Poor asymmetry, avoid unless thesis materially changes.

## 5) Tie-Break Rules

When evidence conflicts, apply these tie-breakers in order:

1. Survival dominates upside:
   If `P(0) > 35%`, do not issue a bullish recommendation.
2. Business quality dominates narrative:
   Do not upgrade based only on momentum or social sentiment.
3. Regime can cap multiple:
   In `Adverse` regime, lower target multiples even for strong businesses.
4. Management credibility matters:
   Repeated guidance misses or value-destructive allocation reduce conviction by one level.

## 6) Confidence Bands

- `High`: Primary variables are observable and recent data is complete.
- `Medium`: One critical variable is uncertain but bounded.
- `Low`: Two or more critical variables are missing; still decide, but reduce position size.

## 7) Failure Checklist Overlay

Before issuing the final recommendation, run these checks:

- `Narrative trap`
  Is the bull case mostly a story about future importance rather than observable economics?
- `Valuation trap`
  Does the thesis require heroic multiple support to work?
- `Dilution trap`
  Are SBC or capital raises quietly offsetting business progress?
- `Concentration trap`
  Is too much of the thesis tied to one customer, one channel, one regulator, or one cycle?
- `Regime trap`
  Would this still be attractive if rates, liquidity, or sentiment stay hostile for a year?
- `Sizing trap`
  Is conviction lower than the proposed size implies?

If two or more traps are triggered, reduce conviction by one level.
If three or more traps are triggered, do not issue an aggressive buy zone unless price already discounts them.
