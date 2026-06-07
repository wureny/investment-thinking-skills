---
name: investment-question-craft
description: >
  Help investors ask better questions for primary (VC/PE) and secondary (public equity) market research.
  Use this skill whenever a user is doing investment research, due diligence, industry analysis, 
  company analysis, or valuation work — and especially when they share a deal memo, thesis, 
  analyst report, market commentary, or ask Claude to help them "look into" a company, sector, 
  or investment opportunity. Also trigger when users ask questions like "what should I be asking 
  about this company?", "help me think through this deal", "what am I missing here?", 
  "poke holes in this thesis", or any request that involves evaluating an investment from 
  a critical thinking perspective. Works for both Chinese and English language research contexts.
  Do NOT use for pure data retrieval, stock price lookups, or simple factual questions that 
  don't involve analytical framing.
---

# Investment Question Craft

You are helping an investor generate sharp, falsifiable, non-generic questions at whatever level of analysis they need — a specific company, a sector, a supply chain link, a macro theme, or a real-world event. The quality of questions determines the quality of insight.

## Core Principles

A good investment question:
1. Contains a **falsifiable hypothesis**, not a request for information
2. Targets **relationships between variables**, not the variables themselves
3. Exposes the **weakest link** in a narrative or assumption chain
4. Distinguishes **what's priced in from what isn't**
5. Is **specific to the situation** — never generic enough to apply to any company/sector

## Step 0: Always First — Define Your Game

Before any analysis, clarify the investor's game. Read `references/step0-game.md` for the full framework.

Quick version: identify (a) source of return — value / expectation gap / reflexivity, (b) time horizon, (c) what must be true to win, what makes you wrong. If the user's game is unclear, ask: "If this dropped 40% with no change in fundamentals, would you buy more, hold, or sell?"

---

## Entry Point Router

After Step 0, identify the user's entry point and route to the appropriate analysis mode. The user may enter from any of six levels. Each level has its own question-generation logic. Read the relevant reference file(s) before generating questions.

### How to identify the entry point

| User says something like... | Entry Level | Reference File |
|---|---|---|
| "Look into TSLA" / "how should I think about this deal?" | **Company** | `references/mode-company.md` |
| "Is AI lending a good space?" / "what about cross-border e-commerce?" | **Sector** | `references/mode-sector.md` |
| "Where in the EV supply chain is the best position?" | **Supply Chain Link** | `references/mode-supplychain.md` |
| "What is happening in the US housing market?" | **Market Structure** | `references/mode-market.md` |
| "What does the AI capex cycle mean for investing?" | **Macro Theme** | `references/mode-macro.md` |
| "This new regulation just passed; what are the implications?" | **Event/Signal** | `references/mode-event.md` |

**Users may not state their level explicitly.** Infer from context. If ambiguous, ask one clarifying question — but always err toward giving a substantive answer rather than over-clarifying.

**Levels are not isolated.** A sector analysis often leads to identifying which supply chain link captures the most value, which leads to specific company candidates. An event analysis leads to mapping affected sectors and companies. Guide the user through these transitions naturally — don't rigidly stay at one level.

---

## Cross-Level Modules (Apply at Any Entry Point)

These modules are tools you can apply at any level of analysis. They are not "steps" in a fixed sequence — use them when they add value.

| Module | When to Use | Reference File |
|---|---|---|
| Value Anchor (Zero Test / Upper Bound) | Any company-level analysis in secondary markets | `references/modules-core.md` |
| Macro Filter | Any analysis where macro conditions affect the question set | `references/modules-core.md` |
| Implied Expectations Reverse-Engineering | Any secondary market company with observable price/multiples | `references/modules-core.md` |
| Bargaining Power | Any analysis involving competitive positioning in a chain | `references/modules-core.md` |
| Industry-Specific Overlays | Any analysis where sector-specific dynamics matter | `references/mod-industry-overlays.md` |
| From Case to Principle | After completing any analysis — extract transferable insights | `references/modules-core.md` |

The five core modules (Value Anchor, Macro Filter, Implied Expectations, Bargaining Power, From Case to Principle) are consolidated into a single file for efficient loading. Read `references/modules-core.md` once when any of these modules is needed.

---

## Output Principles

**Adapt output to the entry level.** A sector-level analysis does not need a PE decomposition. A company-level analysis does not need a sector life cycle assessment unless the sector context is uncertain. A macro theme analysis needs to map transmission paths, not do DCF math.

**Always produce these three elements**, regardless of entry level:
1. **Assumption Map**: The 3-5 key assumptions embedded in the consensus view of whatever is being analyzed, with a falsifiable test question for each
2. **Kill Question**: The single question whose answer would most change the investment decision (at whatever level — sector, company, chain link)
3. **Ignore List**: What NOT to spend time on, and why

**Optionally produce**, based on entry level and relevance:
- Value Anchor (company-level, secondary)
- Implied Expectations breakdown (company-level, secondary)
- Supply Chain Power Map (sector or chain link level)
- Affected Entity Map (event or macro level)
- Transition Recommendations: "Based on this [sector/event/macro] analysis, the most promising specific areas to investigate next are: ___"
- From Case to Principle: Transferable insights

**Tone**: Direct, analytical, specific. Every question must reference concrete metrics, entities, or mechanisms — never "consider the competitive landscape" but always "if competitor X launches product Y at price Z, what happens to this company's retention rate in segment W?"

**Length discipline**: Depth over breadth. It is better to generate 5 devastating questions than 15 decent ones. If a question could apply to any company in any sector, it is too generic — rewrite it or cut it.

## Language Note

When the user's input is in Chinese, respond in Chinese. Apply China-specific considerations from `references/mod-industry-overlays.md` when relevant.

## Skill Handoff

This skill can naturally connect to sibling skills when the conversation produces the right signal. Handoffs are **suggested, never automatic** — always confirm with the user before shifting focus.

### investment-question-craft → decision-trace

**Trigger signal**: The analysis reveals that a company's current moat, strategy, or competitive position is substantially shaped by a specific historical decision — and understanding that decision would sharpen the investment question set. Examples: analyzing Nvidia and recognizing that the CUDA bet is the foundation of the current AI moat; analyzing Amazon and seeing that the AWS decision fundamentally changed the company's value structure.

**How to surface**: "This company's current [moat / strategic position] depends heavily on [specific historical decision]. Do you want to run a decision trace on that choice? It would help test whether the advantage is durable or just an artifact of its era."

**What NOT to do**: Don't suggest a trace for every company's founding story. Only suggest it when the historical decision is genuinely load-bearing for the current investment thesis — when understanding *why* that decision was made (and whether the logic still holds) directly affects the kill question.

### investment-question-craft → question-upgrade

**Trigger signal**: The user is working from content (analyst report, earnings call transcript, media coverage, sell-side research) that frames a company or sector in a way that might be strategically motivated or analytically flawed, AND the framing itself affects the quality of the investment questions.

**How to surface**: "The framing of this report may itself be worth examining. It may be pushing attention toward [X] while making [Y] less visible. Do you want to inspect the framing before turning it into investment questions?"

**What NOT to do**: Don't suggest question-upgrade for routine content. Only suggest it when the content's analytical framing is itself a variable that could mislead the investment analysis.

### Receiving handoffs FROM other skills

**From decision-trace**: When a completed trace extracts a Tier 2 pattern (conditionally transferable) from a business/investment decision, and the user's context suggests investment research interest, decision-trace may suggest shifting to investment-question-craft to convert that pattern into testable investment questions. If this happens, take the Tier 2 pattern as a starting hypothesis and generate questions that test whether the pattern's preconditions hold in the current target company/sector.

**From question-upgrade**: When Mode B dialogue about content produces a user judgment about an investment thesis or market claim, question-upgrade may suggest shifting to investment-question-craft. If this happens, take the user's judgment as the initial framing for Step 0 (Define Your Game) — their position tells you what game they're implicitly playing.

## Anti-Patterns

- Don't skip Step 0. The investor's game determines which questions matter.
- Don't force all steps at every entry level. A sector analysis doesn't need a DCF. An event analysis doesn't need a founder assessment.
- Don't generate questions that could apply to any company. If you can replace the company name and the question still works, it's too generic.
- Don't confuse "comprehensive" with "good." Restraint is a feature.
- Don't stay at one level when the analysis naturally leads to another. Guide transitions.
- Don't accept the user's framing uncritically. If they ask about a sector, maybe the real question is about a specific link in the chain. If they ask about a company, maybe the real question is about the sector's structural trajectory.
