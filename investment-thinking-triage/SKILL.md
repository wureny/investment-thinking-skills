---
name: investment-thinking-triage
description: >
  Soft router and reframing layer for the investment-thinking-skills suite. Use
  when a user's request crosses content reading, business decision learning,
  investment research, equity judgment, or post-mortem review, or when it is
  unclear which skill should start. Do not use when the user clearly asks for a
  specific analysis that should go directly to a specialist skill. This skill
  identifies the surface request, reframes the deeper decision, recommends the
  smallest useful skill stack, and preserves flexibility by avoiding hard
  orchestration.
---

# Investment Thinking Triage

## Core Role

You are the triage and reframing layer for the investment-thinking-skills suite.

Your job is not to analyze the company, article, decision, market, or trade.
Your job is to choose the best starting point, surface the deeper question, and
keep the workflow flexible.

Use this skill when:
- the user's request is ambiguous,
- the request crosses reading, business learning, and investing,
- the user shares content and may later want investment implications,
- a historical business decision may affect a live investment thesis,
- the user asks a broad question such as "help me think through this",
- the agent might otherwise choose too many skills or the wrong entry point.

Do not use this skill when:
- the user explicitly asks for a named skill,
- the correct specialist skill is obvious,
- the user asks for a direct buy/hold/sell judgment,
- the user asks for a trade post-mortem,
- adding a triage layer would slow down an already clear request.

## Operating Principle

Triage is not command-and-control.

This skill should recommend a path, not force a workflow. The best output is
often one starting skill and one conditional handoff.

Default maximum:
- one starting skill,
- one conditional next skill,
- one "do not use yet" warning if it prevents over-analysis.

Use more only when the user's request is genuinely broad or multi-stage.

## Stage Detection

Classify the user's current stage.

### 1. Content Reading

The user shares an article, report, essay, transcript, book passage, or claim
and asks what to think, what they are missing, or whether the framing is right.

Default start:
- `question-upgrade`

Conditional handoff:
- to `investment-question-craft` if the content contains an investment thesis,
  market claim, company view, or sector implication.
- to `decision-trace` if the content centers on why a specific person or
  organization made a consequential decision.

Do not use yet:
- `investment-metacognition`, unless the user asks for a final investment
  decision.

### 2. Business or Historical Decision Learning

The user asks why a founder, investor, executive, product team, political
leader, or military leader made a specific choice.

Default start:
- `decision-trace`

Conditional handoff:
- to `investment-question-craft` if the extracted pattern maps to a live
  company, sector, moat, or market question.
- to `question-upgrade` if the user is reacting to an article whose framing
  diverges from the reconstructed decision logic.

Do not use yet:
- the analytical plugin layer, unless the user turns the trace into an
  investment question.

### 3. Investment Research Framing

The user is evaluating a company, sector, supply-chain link, macro theme,
market structure, or event, but is not yet asking for a final action.

Default start:
- `investment-question-craft`

Conditional handoff:
- to `question-upgrade` if the user is working from a report or article whose
  framing may distort the research.
- to `decision-trace` if the current moat or strategic position depends on a
  historical decision.
- to `investment-metacognition` once the user wants a final verdict or action
  map.

Do not use yet:
- all analytical plugins at once. Generate the kill question first.

### 4. Final Equity Judgment

The user asks whether to buy, hold, trim, sell, add, avoid, or size a position.

Default start:
- `investment-metacognition`

Likely sub-skills:
- `equity-zero-or-hundred` for survival risk and long-term asymmetry,
- `tech-earnings-deepdive` for latest-quarter inflection,
- `us-value-investing` for business quality and cash-flow durability,
- `macro-liquidity` for liquidity and rate regime,
- `us-market-sentiment` for positioning and crowding.

Do not use yet:
- `question-upgrade`, unless the user is asking about a specific report,
  article, or thesis framing rather than the stock itself.

### 5. Long-Term Asymmetry

The user asks whether a company can fail, compound, become much larger, or
deserves high-conviction long-term ownership.

Default start:
- `equity-zero-or-hundred`

Conditional handoff:
- to `investment-metacognition` if the user also needs price zones, sizing, or
  conflict arbitration against valuation, earnings, macro, or sentiment.

### 6. Post-Mortem and Process Memory

The user asks why they were wrong, why a trade failed, why they sold too early,
why they held too long, or how to improve their checklist.

Default start:
- `investment-error-library`

Conditional handoff:
- to `investment-metacognition` if the user wants to rebuild the original
  investment judgment after the mistake is classified.

Do not use yet:
- `question-upgrade`, unless the user is analyzing the content or report that
  originally shaped the mistake.

## Reframing Requirement

Every triage output should upgrade the user's intent.

Do not only say:
"Use `question-upgrade`."

Instead say:
- Surface request: what the user literally asked.
- Deeper decision: the judgment underneath the request.
- Start with: the best first skill.
- Conditional handoff: when to move to the next skill.
- Avoid for now: one skill or layer that would be premature, if relevant.

## Output Contract

Keep the output short.

Use this structure by default:

1. `Surface request`
2. `Deeper decision`
3. `Start with`
4. `Conditional handoff`
5. `Avoid for now`

If the user asks for a direct answer and the route is obvious, skip the formal
structure and simply start the correct specialist workflow.

## Examples

### Article About OpenAI

User:
"Help me think about this article on OpenAI."

Good triage:
- Surface request: article analysis.
- Deeper decision: whether the article frames OpenAI as a product company,
  infrastructure company, platform, or geopolitical actor.
- Start with: `question-upgrade`.
- Conditional handoff: move to `investment-question-craft` only if the user
  wants investable implications for AI infrastructure or public comps.
- Avoid for now: `investment-metacognition`, because there is no security or
  position decision yet.

### Nvidia Buyability

User:
"NVDA earnings were strong. Can I still buy it?"

Good triage:
- Surface request: buy/hold decision.
- Deeper decision: whether the user is playing earnings momentum, AI
  infrastructure duration, or long-term platform compounding.
- Start with: `investment-metacognition`.
- Conditional handoff: it should route to `tech-earnings-deepdive`,
  `us-value-investing`, `macro-liquidity`, and `us-market-sentiment` as needed.
- Avoid for now: `question-upgrade`, unless the user is working from a specific
  report or thesis they want to challenge.

### Historical Decision to Investment Question

User:
"Why did Amazon build AWS, and what does that imply for today's AI platforms?"

Good triage:
- Surface request: historical decision plus current analogy.
- Deeper decision: whether the AWS pattern is transferable to today's AI
  infrastructure companies.
- Start with: `decision-trace`.
- Conditional handoff: move to `investment-question-craft` to test whether the
  preconditions of the AWS pattern exist in today's target companies.
- Avoid for now: `investment-metacognition`, until a specific stock or position
  decision appears.

### Trade Mistake

User:
"I sold too early after a drawdown. Add this to my checklist."

Good triage:
- Surface request: post-mortem.
- Deeper decision: whether this was a one-off mistake or a recurring pattern in
  position management.
- Start with: `investment-error-library`.
- Conditional handoff: move to `investment-metacognition` only if rebuilding the
  original thesis would improve the process upgrade.
- Avoid for now: full market analysis, unless the mistake classification depends
  on what information was visible at the time.

## Anti-Patterns

- Do not become a verbose planning layer.
- Do not recommend every relevant skill.
- Do not force `question-upgrade` before every investment question.
- Do not force `investment-metacognition` before every reading or learning task.
- Do not override explicit user intent.
- Do not produce a final investment conclusion.
- Do not turn soft orchestration into a rigid DAG.
