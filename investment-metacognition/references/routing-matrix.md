# Routing Matrix

Use this file only when the correct skill stack is not obvious.

## Quick Routing

| User intent | Primary sub-skill | Secondary sub-skills |
|---|---|---|
| "Is this company a long-term asymmetric opportunity, or can it go to zero?" | `equity-zero-or-hundred` | `us-value-investing`, `tech-earnings-deepdive` |
| "Is this company worth holding long term?" | `us-value-investing` | `equity-zero-or-hundred`, `tech-earnings-deepdive` |
| "How should I read the latest earnings?" | `tech-earnings-deepdive` | `equity-zero-or-hundred`, `us-value-investing` |
| "Is this stock buyable at the current price?" | `equity-zero-or-hundred` | `tech-earnings-deepdive`, `us-value-investing` |
| "Why has it run so much, and is it vulnerable to a pullback?" | `us-market-sentiment` | `macro-liquidity`, `equity-zero-or-hundred` |
| "How much do macro and liquidity conditions matter here?" | `macro-liquidity` | `equity-zero-or-hundred`, `us-market-sentiment` |
| "Review this trade; why was I wrong?" | `investment-error-library` | `investment-metacognition`, relevant original analysis skills |
| "Add this failure to my checklist" | `investment-error-library` | `investment-metacognition` |
| "Give me a full buy-side judgment" | `investment-metacognition` | usually all relevant sub-skills |

## Stock Archetypes

### High-multiple platform software

Default stack:
- `equity-zero-or-hundred`
- `tech-earnings-deepdive`
- `us-value-investing`

Reason:
- These names are driven by regime, growth durability, and optionality more than static value metrics alone.

### Mature cash compounders

Default stack:
- `us-value-investing`
- `equity-zero-or-hundred`

Reason:
- Quality, FCF, and moat stability carry more weight than quarter-to-quarter narrative.

### Controversial or narrative-driven names

Default stack:
- `equity-zero-or-hundred`
- `us-market-sentiment`
- `macro-liquidity`

Reason:
- Positioning and rerating matter, but survival and unit economics still anchor the thesis.

### Post-earnings decision windows

Default stack:
- `tech-earnings-deepdive`
- `equity-zero-or-hundred`
- `us-value-investing`

Reason:
- The quarter may update the thesis, but the quarter should not be mistaken for the thesis.

### Outcome review and process repair

Default stack:
- `investment-error-library`
- `investment-metacognition`
- whichever original analysis skill dominated the original thesis

Reason:
- The goal is not to re-argue the stock, but to identify the broken assumption and convert it into process memory.

## Conflict Resolution Examples

### Strong quarter, weak long-term economics

Winner:
- `equity-zero-or-hundred` or `us-value-investing`

Why:
- A good print does not fix a broken business model.

### Great business, bad near-term stock setup

Winner:
- `equity-zero-or-hundred` plus `macro-liquidity`

Why:
- The business may remain attractive while the stock is still not buyable at current price or in current regime.

### Cheap stock, low-quality business

Winner:
- `us-value-investing`

Why:
- Low multiples are not a moat.

### Narrative momentum versus valuation discipline

Winner:
- If upside optionality is real and survival risk is low, let `equity-zero-or-hundred` lead.
- If optionality is vague and cash flow quality is weak, let `us-value-investing` lead.

## Minimum Useful Stack

Do not use more sub-skills than necessary.

- Fast opinion: `investment-metacognition` + 1 primary sub-skill
- Full single-stock memo: `investment-metacognition` + 2 or 3 sub-skills
- Complex macro-sensitive setup: `investment-metacognition` + 3 or 4 sub-skills
