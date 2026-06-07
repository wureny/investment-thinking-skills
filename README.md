# Investment and Strategic Thinking Skills

`investment-thinking-skills` is an agent skill suite for investors, operators, and deep readers who want better thinking workflows:

1. Upgrade the question.
2. Trace the decision.
3. Craft the research.
4. Synthesize the judgment.
5. Compound from mistakes.

This is not a loose prompt collection. The skills are designed to work together as a practical thinking system for reading reports, studying business decisions, forming investment questions, combining analytical lenses, and turning mistakes into durable process memory.

The suite includes a lightweight triage skill, `investment-thinking-triage`, that helps choose the right starting point when a request crosses reading, business learning, and investment analysis. It is a soft router, not a rigid workflow engine.

## Install

Install all skills:

```bash
npx skills add https://github.com/wureny/investment-thinking-skills --all
```

Or clone the repository and copy the skill directories into your agent skills directory:

```bash
git clone https://github.com/wureny/investment-thinking-skills.git
mkdir -p ~/.agents/skills
cp -R investment-thinking-skills/{investment-thinking-triage,question-upgrade,decision-trace,investment-question-craft,investment-metacognition,equity-zero-or-hundred,investment-error-library,tech-earnings-deepdive,us-value-investing,us-market-sentiment,macro-liquidity} ~/.agents/skills/
```

No manual setup is required. Framework files, reference files, and templates are bundled with each skill. Persistent investment error logs and checklist files are created on first post-mortem use under:

```text
investment-process/error-library.md
investment-process/error-patterns.md
```

## Skill Layers

### Triage Layer

Use this only when the right entry point is unclear or the user's request crosses content reading, business decision learning, and investment analysis.

| Skill | Use it for |
| --- | --- |
| `investment-thinking-triage` | Identify the surface request, reframe the deeper decision, choose the smallest useful starting skill, and name one conditional handoff without forcing a rigid workflow. |

### General Thinking Layer

These skills are useful beyond investing.

| Skill | Use it for |
| --- | --- |
| `question-upgrade` | Upgrade weak or vague questions about articles, books, reports, interviews, business cases, arguments, or ideas. |
| `decision-trace` | Reconstruct consequential decisions by founders, investors, product teams, political leaders, military leaders, or other decision-makers. |

### Investment Research Layer

These skills turn curiosity into investable research and final judgment.

| Skill | Use it for |
| --- | --- |
| `investment-question-craft` | Convert a company, sector, supply-chain link, macro theme, market structure, or event into falsifiable investment questions. |
| `investment-metacognition` | Route an equity question through the right analytical stack, weight the outputs, resolve conflicts, and produce one final judgment. |
| `equity-zero-or-hundred` | Judge asymmetric long-term equity outcomes: can the business fail, or can it become structurally much larger? |
| `investment-error-library` | Convert trade mistakes, misses, near-misses, early sells, and hold-too-long errors into reusable checklist memory. |

### Analytical Plugin Layer

These skills provide specialized lenses used by the metacognition layer.

| Skill | Use it for |
| --- | --- |
| `tech-earnings-deepdive` | Latest-quarter analysis, guidance, valuation, key forces, investor philosophy lenses, and anti-bias checks for tech stocks. |
| `us-value-investing` | ROE sustainability, debt safety, free cash flow quality, moat assessment, and long-term value investing judgment. |
| `us-market-sentiment` | Market sentiment, positioning, valuation heat, retail/institutional risk appetite, and position recommendations. |
| `macro-liquidity` | Fed liquidity, SOFR, Treasury volatility, yen carry signals, and macro liquidity risk assessment. |

## How the Skills Work Together

### Choosing the entry point

Use `investment-thinking-triage` when the request is broad or cross-domain. It should not replace specialist skills. Its job is to prevent over-analysis and bridge the two main chains:

```text
question-upgrade -> decision-trace -> investment-question-craft
investment-metacognition -> analytical plugins -> investment-error-library
```

Example flow:

```text
"Help me think about this OpenAI article"
-> investment-thinking-triage
-> surface request: article analysis
-> deeper decision: what frame the article is using
-> start with question-upgrade
-> move to investment-question-craft only if investment implications matter
```

If the user already asks for a clear buy/hold/sell judgment, skip triage and use `investment-metacognition`. If the user asks for a trade post-mortem, skip triage and use `investment-error-library`.

### Reading a report or essay

Use `question-upgrade` first. It identifies the frame, the load-bearing claims, what the author is leaving out, and what questions would actually change your understanding.

Example flow:

```text
Article or report -> question-upgrade -> sharper questions or deeper dialogue
```

### Studying a strategic decision

Use `decision-trace` when a business outcome depends on a historical decision. It reconstructs the decision as it looked at the time, audits luck and context, and extracts what is genuinely transferable.

Example flow:

```text
AWS, CUDA, TikTok, iPhone, a pivot, a capital allocation choice
-> decision-trace
-> transferable cognitive tools and non-transferable context
```

### Turning content into investment research

Use `investment-question-craft` when an article, report, earnings call, or market claim needs to become a research plan. It starts by defining the investor's game, then routes by company, sector, supply chain, market structure, macro theme, or event.

Example flow:

```text
Report framing -> question-upgrade
Investment claim -> investment-question-craft
Research output -> assumption map, kill question, ignore list
```

### Producing a final equity judgment

Use `investment-metacognition` as the top layer for equity decisions. It decides which analytical lenses matter, assigns weights, checks conflicts, and produces a single verdict.

Example flow:

```text
"NVDA earnings were strong, but is it still buyable?"
-> investment-metacognition
-> tech-earnings-deepdive + us-value-investing + macro-liquidity + us-market-sentiment
-> final verdict, price action map, checklist risks
```

### Long-term asymmetric equity work

Use `equity-zero-or-hundred` when the real question is whether a company can fail or become structurally much larger.

Example flow:

```text
"Is this a durable compounder, or can it go to zero?"
-> equity-zero-or-hundred
-> P(0), P(100B+), scenario tree, action zones, kill conditions
```

### Post-mortem and process memory

Use `investment-error-library` after a trade, thesis, miss, near-miss, or lucky escape. It classifies the error, extracts the broken assumption, creates a checklist upgrade, and updates local memory.

Example flow:

```text
"Why did this trade fail? Add it to my checklist."
-> investment-error-library
-> investment-process/error-library.md
-> investment-process/error-patterns.md
```

If those files do not exist, the skill creates them from bundled templates. If the environment cannot write files, the skill should return the proposed entry and clearly state that persistent memory was not updated.

## Not Just for Investing

Investing is the highest-pressure use case because mistakes are measurable and feedback is expensive. But the general thinking layer is deliberately broader:

- Use `question-upgrade` for essays, business books, strategy memos, founder interviews, analyst reports, policy arguments, internal debates, and your own half-formed ideas.
- Use `decision-trace` to study founders, investors, product teams, executives, political leaders, military leaders, and career decisions.
- Use the investment layer when the question becomes capital allocation, valuation, market expectations, or position action.

The workflow is portable: better questions, better decision reconstruction, better research design, better synthesis, better learning loops.

## Example Prompts

General thinking:

```text
I read this article about Bezos and AWS. The conventional explanation feels incomplete. Help me think through what I might be missing.
```

```text
Walk me through how Jensen Huang decided to bet on CUDA. What was transferable, and what only worked because of Nvidia's context?
```

Investment research:

```text
What should I be asking about this NVDA report before I decide whether the thesis is right?
```

```text
Is this company a long-term asymmetric opportunity, or is there a real path to zero?
```

```text
The latest earnings were strong, but is the stock still buyable at this price?
```

Post-mortem:

```text
I sold too early after the first drawdown. Reconstruct the mistake and add it to my investment error library.
```

## Attribution

The analytical plugin skills `tech-earnings-deepdive`, `us-value-investing`, `us-market-sentiment`, and `macro-liquidity` are adapted from or inspired by [star23/Day1Global-Skills](https://github.com/star23/Day1Global-Skills), which is distributed under the MIT License.

This repository adds a broader workflow around those analytical lenses: general question upgrading, decision tracing, investment-question generation, metacognitive routing, asymmetric long-term equity judgment, and persistent post-mortem memory.

See `NOTICE` for attribution details.

## Disclaimer

These skills are for research, education, and decision-process improvement only. They do not provide financial, investment, legal, tax, or professional advice.

Market-sensitive data changes quickly. Prices, filings, earnings, guidance, macro indicators, positioning data, and sentiment indicators must be verified with current primary or reliable sources before making decisions.

You are responsible for your own decisions, risk management, and compliance obligations.
