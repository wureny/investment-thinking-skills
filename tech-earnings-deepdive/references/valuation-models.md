# Valuation Models for Tech Earnings Analysis

Use this file during the valuation step of `tech-earnings-deepdive`. The goal is not to produce false precision. The goal is to triangulate value from multiple methods, expose what the current price already assumes, and convert valuation into an actionable price map.

## 1. Owner Earnings

Best for mature, profitable businesses with durable free cash flow.

Core logic:

```text
Owner Earnings ~= Net Income + D&A - Maintenance Capex - Required Working Capital Investment
```

Use this lens to ask:
- Is reported profit converting into cash?
- How much reinvestment is required to maintain the business?
- Is stock-based compensation offset by buybacks or real per-share growth?
- Does management allocate capital in a shareholder-aligned way?

Search prompts:
`[ticker] free cash flow`, `[ticker] owner earnings`, `[ticker] maintenance capex`, `[ticker] stock based compensation`.

## 2. PEG Ratio

Best for profitable growth companies where earnings growth is meaningful.

Core formula:

```text
PEG Ratio = Forward P/E / Expected EPS Growth Rate (%)
```

Interpretation:

| PEG | Read |
| --- | --- |
| < 0.5 | Potentially very attractive, but check whether growth estimates are credible |
| 0.5-1.0 | Attractive growth-adjusted valuation |
| 1.0-1.5 | Reasonable for high-quality tech companies |
| 1.5-2.0 | Expensive unless quality and durability are exceptional |
| > 2.0 | Very expensive unless there is a rare growth catalyst |

Use forward P/E and expected 3-5 year EPS growth when available.

Search prompts:
`[ticker] forward PE`, `[ticker] EPS growth estimate`, `[ticker] PEG ratio`.

## 3. Reverse DCF

Best for understanding what the current price already implies.

Core logic:

```text
Current market value -> implied growth / margin / FCF assumptions -> plausibility test
```

Use this lens to ask:
- What revenue growth, margin, and FCF conversion must occur to justify today's price?
- Are those assumptions above history, management guidance, and industry growth?
- Is the stock priced for ordinary execution, excellent execution, or perfection?

Decision guide:

| Implied expectation | Read |
| --- | --- |
| Below history and consensus | Market may be too pessimistic |
| Near reasonable expectations | Fairly priced |
| More than 20% above reasonable expectations | Needs upside surprise |
| Far above industry ceiling | Likely overvalued |

Search prompts:
`[ticker] reverse DCF`, `[ticker] implied growth rate`, `[ticker] WACC`, `[ticker] terminal growth`.

## 4. Magic Formula

Best for separating business quality from cheapness.

Core formulas:

```text
Earnings Yield = EBIT / Enterprise Value
ROIC = EBIT / (Net Working Capital + Net Fixed Assets)
```

Interpretation:
- High earnings yield + high ROIC -> attractive quality at a reasonable price.
- Low earnings yield + high ROIC -> good business, expensive stock.
- High earnings yield + low ROIC -> cheap but possibly low quality.
- Low earnings yield + low ROIC -> unattractive.

Search prompts:
`[ticker] EBIT enterprise value`, `[ticker] ROIC`, `[ticker] return on invested capital`.

## 5. EV/EBITDA Relative Valuation

Best for comparing companies in the same industry or maturity band.

Core formula:

```text
EV/EBITDA = Enterprise Value / EBITDA
```

Use this lens to ask:
- How does the company's multiple compare with the most relevant peers?
- Is the premium explained by growth, margin, retention, moat, or capital efficiency?
- Is a discount explained by temporary fear or structural deterioration?

Typical tech ranges must be refreshed with current data, but as a starting point:

| Subsector | Typical EV/EBITDA Range | Note |
| --- | --- | --- |
| Large SaaS / Cloud | 20-40x | Premium for high growth and recurring revenue |
| Mature Software | 15-25x | Stable cash flow |
| Semiconductors | 12-20x | Cyclicality discount |
| Consumer Internet | 15-30x | Depends on growth and monetization |
| Hardware / Equipment | 8-15x | Lower multiple profile |

Search prompts:
`[ticker] EV EBITDA`, `[industry] average EV EBITDA`, `Damodaran industry EV EBITDA`.

## 6. EV/Revenue + Rule of 40

Best for high-growth tech companies where earnings are negative, suppressed, or strategically reinvested.

Core metrics:

```text
EV/Revenue = Enterprise Value / Revenue
Rule of 40 = Revenue Growth (%) + Profit Margin (%)
```

Use FCF margin or EBITDA margin for the profitability side; for software companies, FCF margin is often more useful.

EV/Revenue guide:

| EV/Revenue | Growth > 30% | Growth 15-30% | Growth < 15% |
| --- | --- | --- | --- |
| < 5x | Very attractive | Attractive | Cheap, but check why |
| 5-10x | Attractive | Reasonable | Expensive |
| 10-20x | Reasonable | Expensive | Very expensive |
| 20-40x | Acceptable only for exceptional growth | Very expensive | Extreme overvaluation |
| > 40x | Requires extraordinary narrative and execution | Bubble risk | Bubble |

Rule of 40 guide:

| Score | Read |
| --- | --- |
| > 60 | Exceptional growth and profitability |
| 40-60 | Healthy balance |
| 25-40 | Below the bar; one dimension must improve |
| < 25 | Weak growth/profitability profile |

Special checks:
- AI revenue quality: distinguish real recurring AI revenue from relabeled existing revenue or one-time hardware pull-forward.
- Gross margin: EV/Gross Profit can be more useful than EV/Revenue when comparing software and hardware models.

## Sensitivity Analysis

Always run sensitivity analysis. A single fair value point creates fake precision.

For each major valuation model, choose two load-bearing assumptions and build a simple matrix.

Example: DCF / owner earnings sensitivity

| Growth \ Discount Rate | 8% | 9% | 10% | 11% | 12% |
| --- | --- | --- | --- | --- | --- |
| 15% | $XXX | $XXX | $XXX | $XXX | $XXX |
| 20% | $XXX | $XXX | $XXX | $XXX | $XXX |
| 25% | $XXX | $XXX | $XXX | $XXX | $XXX |

Example: EV/EBITDA sensitivity

| EBITDA Growth \ Multiple | 15x | 18x | 20x | 22x | 25x |
| --- | --- | --- | --- | --- | --- |
| 0% | $XXX | $XXX | $XXX | $XXX | $XXX |
| 10% | $XXX | $XXX | $XXX | $XXX | $XXX |
| 20% | $XXX | $XXX | $XXX | $XXX | $XXX |

## Action Price

Do not derive the buy price from a discount to the current market price. That is anchoring.

Correct sequence:

```text
Independent valuation -> Fair value range -> Margin of safety -> Action price -> Compare with current price
```

Use a 15-20% margin of safety for normal long positions, and demand more when uncertainty, leverage, cyclicality, or dilution risk is high.

## IRR Hurdle

Estimate expected annualized return:

```text
IRR ~= (Target Price / Current Price)^(1 / Years) - 1
```

Minimum hurdles:

| Position Type | Minimum IRR | Reason |
| --- | --- | --- |
| Long core holding | >= 15% | Must beat the index enough to justify concentration risk |
| Long tactical position | >= 20% | Higher opportunity cost and timing risk |
| Short | >= 20-25% | Compensates for asymmetric downside, borrow cost, and timing risk |

Rule: "Good company + fair price" is a pass, not a buy. "Good company + attractive price + IRR above hurdle" can be a buy.

## Synthesis Guide

After running the relevant models:

1. Count how many models point to undervalued, fair, or overvalued.
2. Reweight models by company type:
   - Profitable mature tech -> Owner Earnings and EV/EBITDA matter more.
   - High-growth unprofitable tech -> EV/Revenue + Rule of 40 and Reverse DCF matter more.
   - All companies -> peer comparison is a sanity check.
3. Treat model disagreement as information. A wide spread means the market is pricing a contested setup.
4. Apply the IRR hurdle after the valuation work.
5. Derive action price independently of the current quote.
