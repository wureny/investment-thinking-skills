# Anti-Bias and Blind Spot Checklist

Use this file after earnings analysis and valuation. It is the safety net for the report. The goal is not to avoid investing. The goal is to make sure the decision is made with eyes open.

## Part 1: Cognitive Bias Checks

### 1. Confirmation Bias

Risk: You already like or dislike the company, then selectively collect evidence that supports your prior view.

Checklist:
- [ ] Did I actively search for the strongest bear case?
- [ ] If there is a sell rating or short thesis, did I read the reasoning instead of dismissing it?
- [ ] Are the positive and negative arguments balanced in depth?
- [ ] Am I more bullish because I already own the stock?

Required action: Search `[ticker] bear case`, `[ticker] risks concerns sell`, and `[ticker] short thesis`. Include at least two strong opposing arguments in the report.

### 2. Anchoring Bias

Risk: You judge value relative to the prior high, prior low, or your own cost basis instead of intrinsic value.

Checklist:
- [ ] Am I using the 52-week high/low as a shortcut for cheap or expensive?
- [ ] If I had never seen this stock before, would I buy it at today's price?
- [ ] Are my growth and margin assumptions independent, or anchored to history?
- [ ] Is my cost basis affecting the hold/sell decision?

Required action: Estimate fair value before looking at the current market price whenever possible.

### 3. Narrative Fallacy

Risk: A compelling story lowers your standards for evidence.

Checklist:
- [ ] If I remove the story and look only at financials, is the thesis still attractive?
- [ ] Does management's narrative have data support, or is it mostly vision?
- [ ] Are there similar narrative stocks that later disappointed investors?
- [ ] Is there a date or metric that would falsify the story?

Required action: State what the conclusion would be if the narrative were stripped away.

### 4. Herding / Authority Bias

Risk: You defer to a famous investor, consensus trade, or crowd enthusiasm.

Checklist:
- [ ] Is the thesis stronger than "smart people own it"?
- [ ] Has the trade become crowded?
- [ ] Are I confusing social proof with evidence?
- [ ] What would make the crowd change its mind?

Required action: Separate evidence from endorsement. Treat famous ownership as a signal to investigate, not as a conclusion.

### 5. Recency Bias

Risk: The latest quarter dominates your view of a multi-year business.

Checklist:
- [ ] Did one strong or weak quarter change the long-term thesis too much?
- [ ] Is the latest result cyclical, temporary, or structural?
- [ ] What would the trend look like across eight quarters?
- [ ] Are management comments supported by reported metrics?

Required action: Compare the latest quarter against multi-year trend, not only consensus expectations.

### 6. Overconfidence Bias

Risk: You overestimate forecast accuracy, underestimate uncertainty, or size the position too aggressively.

Checklist:
- [ ] Did I use ranges rather than a single-point estimate?
- [ ] What happens if the key assumption is 20% too high or too low?
- [ ] Is the position size too large for the uncertainty?
- [ ] What has my historical forecasting accuracy actually been?

Required action: Use bear/base/bull ranges and state a position-size ceiling.

## Part 2: Financial Red Flags

Check for:
- revenue growth that depends on one customer, one channel, or one geography,
- revenue acceleration without cash flow improvement,
- rising stock-based compensation without offsetting buybacks,
- aggressive capitalization or adjusted metrics,
- receivables growing faster than revenue,
- declining gross margin masked by operating leverage,
- debt or lease obligations that limit strategic flexibility.

Classify each finding:
- Red flag: material risk that must affect the decision.
- Yellow flag: monitor closely; may affect sizing or holding period.
- Green confirmation: actively verified strength, not merely absence of a problem.

Every flag should include short evidence, not just pass/fail.

## Part 3: Tech-Specific Blind Spots

### 1. AI Revenue Quality

Many companies label existing products as AI revenue, report one-time hardware pull-forward, or count trial-stage usage with unknown retention.

Checklist:
- [ ] How exactly does the company define AI-related revenue?
- [ ] Is the revenue recurring or one-time?
- [ ] Are customers experimenting, scaling, or fully deployed?
- [ ] What retention or expansion data proves durable demand?

### 2. Open-Source and Platform Risk

Technology moats can erode quickly when open-source alternatives, cloud platforms, or developer ecosystems improve.

Checklist:
- [ ] Is a free or cheaper alternative improving fast enough to pressure pricing?
- [ ] Does the company depend on another platform's distribution or API policy?
- [ ] Are switching costs real, or just asserted?
- [ ] What developer or customer behavior would signal displacement?

### 3. Stock-Based Compensation Dilution

SBC is not a cash expense, but it dilutes owners. Non-GAAP profits can look attractive while per-share economics deteriorate.

Checklist:
- [ ] What is SBC as a percentage of revenue?
- [ ] How fast are shares outstanding growing?
- [ ] Are buybacks offsetting dilution or just masking it?
- [ ] What is real per-share value growth after dilution?

### 4. Customer Acquisition Inflection

High growth can hide deteriorating acquisition efficiency.

Checklist:
- [ ] Is sales and marketing efficiency improving or worsening?
- [ ] Are new customers lower quality than older cohorts?
- [ ] Is net retention stable after the initial adoption wave?
- [ ] Is growth coming from price, volume, new logos, or upsell?

### 5. Regulatory and Geopolitical Risk

Tech companies often face regulatory, privacy, antitrust, export-control, or geopolitics risks that do not show up in current earnings.

Checklist:
- [ ] Are there active antitrust investigations or lawsuits?
- [ ] Could AI regulation restrict a material product or use case?
- [ ] What are the compliance costs of privacy rules?
- [ ] How exposed is the company to US-China or export-control risk?

## Part 4: Pre-Mortem

This is the most important anti-bias tool. Standard risk analysis asks what might go wrong. A pre-mortem assumes the investment already failed and asks how it happened.

Imagine it is two years from now and the position is down more than 40%.

Answer three questions:

1. What are the 2-3 most likely failure paths?
   - What happened?
   - Why did it happen?
   - What early warning signal is visible today?

2. What assumptions am I making today, and which assumption would cause the most damage if wrong?

3. If a very smart investor were on the other side of this trade, what would they see that I do not?

Search prompts:
`[ticker] short thesis`, `[ticker] bear case strongest argument`.

## Pre-Mortem Output Format

```markdown
## Pre-Mortem: How This Investment Could Fail

### Failure Path A: [Title]
- Scenario: [Specific description]
- Driver: [Why it happens]
- Probability: [Low/Medium/High]
- Early signal today: [Observable signal]
- Kill condition: [Exit trigger]

### Failure Path B: [Title]
[Same format]

### Failure Path C: [Title]
[Same format]

### Core Assumption Fragility
| Assumption | Consequence if wrong | Probability of being wrong |
| --- | --- | --- |
| ... | ... | ... |
```
