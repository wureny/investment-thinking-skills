# Checklist Evolution

Use this file when an investment decision needs explicit error prevention or when a past miss should update the process.

## Principle

Investment improvement comes more from removing repeated mistakes than from chasing ever more clever insight.

Checklist items should target:
- errors that are predictable,
- errors that recur,
- errors that cause large damage,
- errors that can be caught before the position is taken or sized.

## Pre-Decision Checklist

Run these before giving a buy recommendation.

### Business Reality

- Am I buying a real earnings engine, or a story financed by hope?
- Is the moat real, or just temporary growth?
- Does one customer, one product, or one regime dominate the thesis?
- Can this company self-fund, or does it need capital markets support?

### Valuation Discipline

- Am I underwriting business value or just extrapolating multiple expansion?
- What assumptions must be true for today's price to work?
- If revenue growth slows by one-third, does the thesis still survive?
- Am I confusing a great company with a great stock entry?

### Regime Awareness

- Is this thesis dependent on falling rates, easy liquidity, or hot sector rotation?
- Would the same conclusion hold in a flat or hostile macro environment?
- Is the market currently rewarding this factor set, or punishing it?

### Behavioral Mistakes

- Am I reacting to price instead of fundamentals?
- Am I anchoring to a previous price?
- Am I letting charisma, narrative, or community sentiment replace evidence?
- Am I overweighting recent data because it is vivid?

### Position Construction

- Is the size matched to confidence and downside?
- If this falls 30%, do I know whether to add, hold, or exit?
- Do I know the exact kill conditions before entry?

## Post-Mortem Checklist

Run these after a win or loss.

- Was the thesis correct but the entry poor?
- Was the thesis wrong because the business changed, or because I misread it?
- Did I ignore a red flag that was visible at the time?
- Did I size too large for the uncertainty?
- Did I sell too early because of volatility?
- Did I hold too long after disconfirming evidence appeared?

## Mistake Classification

Every miss should be classified as one of these:

- `Analytical`
  The business, economics, or valuation was misunderstood.
- `Behavioral`
  Fear, greed, FOMO, anchoring, or confirmation bias dominated.
- `Process`
  A check that should have been run was skipped.
- `Sizing`
  The thesis may have been fine, but the position size was wrong.
- `Timing`
  The direction was right, but entry or exit discipline failed.

## Checklist Update Rules

Add a new checklist item only if:
- the mistake was foreseeable,
- it is likely to recur,
- a short yes/no question could have caught it.

Do not add vague items like:
- "be smarter"
- "understand management better"
- "pay more attention"

Add concrete items like:
- "Is more than 40% of the bull case dependent on one customer concentration?"
- "If rates stay higher for 12 months, does the valuation still make sense?"
- "Is SBC dilution offset by buybacks or real earnings growth?"

## Output Rule

When using this checklist in an analysis, output:
- `Checklist Risks`
  The most likely avoidable errors in this setup.
- `Process Upgrade`
  One new checklist item that should be carried forward if this thesis later fails.

Store durable checklist memory in:
- `investment-process/error-library.md`
- `investment-process/error-patterns.md`

If those files do not exist yet, let `investment-error-library` create them from its bundled templates on first post-mortem use.
