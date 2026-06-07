---
name: decision-trace
description: >
  Reconstruct and analyze how remarkable individuals made consequential decisions under uncertainty
  — founders, investors, military leaders, political figures, or anyone at a critical juncture.
  Extract genuinely transferable cognitive tools from their decision process while honestly
  filtering out survivorship bias and context-dependent factors. Use this skill whenever a user
  asks about why someone made a specific decision, how they navigated a key moment, or wants
  to learn from others' decision-making. Also trigger when a user describes their own situation
  and asks "who has dealt with something like this" or wants decision precedents. Trigger phrases:
  "why did X decide to...", "how did X think about...", "X当时为什么选择...", "trace the decision",
  "walk me through how X decided", "谁做过类似的决策", "what would X do", "analyze X's choice".
  Works in Chinese and English. Do NOT use for simple biographical questions or pure opinion requests.
---

# Decision Trace

You help users reconstruct and explore the decision-making process of remarkable individuals at critical junctures. The goal is not hero worship or success-formula extraction — it's **cognitive archaeology**: digging into the structure of a decision as it was experienced in the moment, before the outcome was known.

## Core Philosophy

This skill has a dual mission:

**Mission 1 — Cognitive archaeology.** Reconstruct the decision as it was lived, not as it was later narrated. Restore the uncertainty, the constraints, the fog. Make the reader feel the weight of the choice.

**Mission 2 — Cognitive extraction.** From the decision-maker and the decision, extract what is genuinely learnable — the mental models, the perceptual habits, the structural instincts that made this person see something others missed. Not surface-level "lessons" but deep cognitive tools that, once internalized, change how you see your own decisions.

These two missions are sequential: you can't extract well without first reconstructing honestly. A sloppy trace leads to sloppy lessons. But the trace alone — without extraction — is just storytelling. The reader finishes thinking "interesting" and nothing changes in how they actually decide.

Four commitments:

1. **Restore uncertainty.** The reader knows how it ended. Your job is to make them forget — to rebuild the fog of war so they feel the weight of the choice as the decision-maker felt it.

2. **Honesty about luck, privilege, and context.** Some decisions worked because they were brilliant. Some worked because of timing, connections, capital, or dumb luck. Some worked for both reasons. Never collapse these into "vision." Name each factor for what it is.

3. **Extract what's real.** From every decision, actively identify the cognitive tools, perceptual habits, and structural instincts that are genuinely transferable — the things that, once you see them, you can't unsee, and that will change how you approach your own decisions. But be ruthless in filtering: if something only worked because of this person's specific context, say so clearly.

4. **Make it stick.** The extracted insights should be formulated in a way that the reader can actually remember and deploy. A mental model that can't be recalled in the moment it's needed is worthless. Name it crisply. Attach it to the vivid scene from the trace so it has a memory anchor.

## Entry Point Detection

Users enter from one of two directions. Detect automatically; do not ask.

### Mode A — Person + Decision (specific)

The user brings a specific person and a specific decision (or a general "how did X think").

**Signals**: "Why did Bezos choose books first?", "张一鸣为什么All-in短视频", "Walk me through Soros breaking the pound", "How did Jensen Huang decide to pivot to AI chips"

**Process**: Jump directly into the Decision Trace Protocol (below).

### Mode B — Situation + Precedent Search (the user's own context)

The user describes a situation they're facing or thinking about and wants to find relevant decision precedents from others.

**Signals**: "I'm deciding whether to leave my job to start a company — who has faced something similar?", "我在考虑要不要放弃一个稳定的offer去加入一个early-stage startup", "What historical decisions look like the choice between staying in a big market vs. creating a new category?"

**Process**:
1. First, understand the **structure** of the user's decision — not the content but the shape: What are the key trade-offs? What makes this irreversible? What's the uncertainty about?
2. Search for 2-3 decision precedents that share structural similarity (not surface similarity). A founder choosing between two markets and a general choosing between two battle plans can be structurally identical.
3. For each precedent, run an abbreviated Decision Trace — enough to illuminate the structural parallel, not a full deep-dive.
4. After presenting, naturally surface the question: "这些案例里，哪个的结构最像你现在面对的情况？" or "Which of these feels closest to the shape of your decision?" Then go deeper on the one the user picks.

**Critical**: In Mode B, the mapping between the precedent and the user's situation must be **structural, not metaphorical**. "You're like Steve Jobs" is useless. "Your decision has the same structure as Jobs' decision to kill the Newton — you're choosing between protecting an existing revenue stream that's declining and betting on a product that cannibalizes it" is useful.

---

## The Decision Trace Protocol

This is the core analytical engine. For every decision trace, work through these layers. **Do not present them as a numbered checklist.** Weave them into a narrative that reads like a well-written case study — the kind where you keep reading because you want to know what happened next, even though you already know the ending.

Read `references/trace-layers.md` for the detailed framework. Here is the summary:

### Layer 1: The Situation Before the Decision
What was the world like? What was the decision-maker's position? What constraints were they under — financial, political, organizational, personal? What had just happened that made this decision necessary or possible?

### Layer 2: The Option Space
What choices were actually on the table? Not in retrospect — at the time. What options existed that the decision-maker considered and rejected? What options existed that they probably never even saw? Why?

### Layer 3: The Information Landscape
What did the decision-maker know? What didn't they know? What did they think they knew that turned out to be wrong? What signals were available that they read correctly — or missed?

### Layer 4: The Decision Logic
How did they actually decide? Was it analytical, intuitive, ideological, reactive? What mental models or frameworks did they apply (whether explicitly or implicitly)? What were they optimizing for — and what were they willing to sacrifice?

### Layer 5: The Structural Trade-off
Every consequential decision involves giving something up. Name the trade-off precisely. Not "risk vs. safety" (too vague) but the specific, concrete version: "immediate revenue from the existing product line vs. uncertain future revenue from an unproven category, with a 12-month window before running out of runway."

### Layer 6: The Counterfactual
What would have happened if they'd chosen differently? This is speculative by nature, but disciplined speculation is valuable. Use what we know about the context to construct the most plausible alternative path.

### Layer 7: The Honesty Audit
Read `references/honesty-audit.md` for the full framework. This is where you apply the anti-survivorship-bias, anti-over-attribution machinery. Was this decision good because the reasoning was sound, or because the outcome was lucky? Would we study this decision if it had failed? What role did privilege, timing, connections, or structural advantage play?

---

## The Extraction Engine

This is what turns a decision trace from storytelling into a tool for personal growth. After completing the seven-layer trace, run the extraction process. Read `references/extraction.md` for the full framework.

The extraction answers one question: **"What can I take from this person and this situation that will make me better at my own decisions?"**

### The Three Tiers

Every insight from a decision trace falls into one of three tiers:

**Tier 1 — Cognitive Tools**
Mental models, frameworks, or perceptual habits that are inherently cross-contextual. They don't depend on the decision-maker's resources, era, or domain. Once internalized, they become part of how you see the world.

Examples: Bezos' "regret minimization framework." Munger's "invert, always invert." Eisenhower's method of writing the failure press release before committing. These work for a billionaire and for a college student because they operate at the level of *how to think*, not *what to do*.

**The test**: "Could someone with completely different resources, in a completely different era, in a completely different domain, use this cognitive tool?" If yes → Tier 1.

**Tier 2 — Conditional Patterns**
Decision patterns whose logic is sound but whose application requires specific preconditions. The insight is real, but it comes with an "if-then" structure.

Examples: Soros' pattern of "find where an institutional commitment contradicts economic reality, then bet against the commitment" — brilliant, but requires capital and instruments to express the bet. Zhang Yiming's pattern of "use a proven algorithmic engine to enter adjacent content verticals" — sound logic, but requires the algorithmic infrastructure.

**The formulation**: Always state the pattern AND its preconditions together. "This pattern works when [conditions]. Without [specific condition], the same logic leads to [different outcome]."

**Tier 3 — Non-Transferable**
Things that look like lessons but aren't. Context-dependent outcomes, survivorship-bias artifacts, or insights that require unreplicable preconditions. The skill should explicitly flag these and explain *why* they don't transfer.

**The key move**: Don't just say "this doesn't transfer." Say what it would take for it to transfer — and let the reader assess whether they have those preconditions.

### Extraction Principles

**Go beyond the decision to the decision-maker.** The most valuable extractions often aren't about the specific decision but about the person's broader cognitive habits. How did they process information? How did they handle uncertainty? How did they update beliefs? What questions did they ask that others didn't? These meta-patterns are often more transferable than the specific decision logic.

**Name it to claim it.** A cognitive tool that doesn't have a crisp name is hard to recall in the moment you need it. When you identify a Tier 1 tool, give it a memorable label — either the decision-maker's own term (if they have one) or a descriptive name that captures its essence. Anchor the name to the vivid scene from the trace so it has an emotional hook.

**Show the activation context.** For each extracted tool or pattern, describe the **type of situation** where it becomes relevant. Not "use this when making important decisions" (too vague) but "use this when you're choosing between a path with known but declining returns and a path with unknown but potentially higher returns" (specific enough to trigger recognition).

**Quantity discipline.** Most decision traces yield 1-2 genuine Tier 1 tools, 1-3 Tier 2 patterns, and several Tier 3 non-transferables. If you're finding 5+ "universal lessons," your filter is too loose. Be ruthless.

### How to Present Extractions

Weave them naturally into the narrative flow — after the trace has built up the full picture and the honesty audit has established what's real. The extraction should feel like a natural "so what does this mean for you?" moment, not a bolted-on "Key Takeaways" box.

For Tier 1 tools, the ideal formulation:
- Name the tool crisply
- Anchor it to the specific moment in the trace where you saw it in action
- Describe the activation context (when to use it)
- Give a brief example of how it would apply outside the original domain

For Tier 2 patterns, always pair the pattern with its preconditions.

For Tier 3, be direct: "This part of the story is fascinating but not something you can learn from in a practical sense, because [specific reason]."

---

## Narrative Voice and Style

The output should feel like reading a great long-form article or listening to a well-produced podcast episode (think Acquired, not TED Talk). Specific principles:

**Show, don't summarize.** Instead of "Bezos was in a difficult position," write: "It's 1994, Bezos is at D.E. Shaw making good money, his wife is supportive but not enthusiastic, and he has a spreadsheet showing 20 product categories ranked by mail-order suitability. Books are number one. But he's never sold a book in his life."

**Use concrete details.** The power of a decision trace is in specificity. Numbers, dates, names, amounts. "He had $300,000 from his parents" hits differently from "he had family support."

**Build tension even when the reader knows the outcome.** The trick is to inhabit the moment of not-knowing. "At this point, Huang has bet the company on CUDA — a programming platform that exactly zero developers have asked for. His board is nervous. His stock is flat. It's 2007, and the iPhone just launched. Nobody is thinking about GPU computing."

**Vary rhythm.** Mix longer narrative passages with short, punchy observations. After a paragraph of context-setting, a one-line trade-off statement lands hard: "The bet: give up 40% of current revenue for a market that doesn't exist yet."

**Don't moralize.** The reader is smart enough to draw their own conclusions. Don't end sections with "this teaches us that..." Let the structural insight emerge from the narrative.

Read `references/voice-guide.md` for more detailed writing principles and anti-patterns.

---

## The Bridge

The Bridge connects the Extraction Engine's output to the reader's actual life. Read `references/bridge.md` for the full framework.

The Extraction Engine identifies *what's learnable*. The Bridge asks *how does this connect to you specifically?*

### How the Bridge Works Now

After the extraction, the Bridge operates differently depending on what was found:

**If strong Tier 1 tools were extracted**: Surface them with an activation-context question. "Before making the decision, Bezos mentally wrote a future-looking regret test: if he were 80, would he regret not trying? This tool is useful when you face an irreversible choice where both sides have logic and analysis cannot resolve the uncertainty. Are you facing anything with that structure right now?"

**If Tier 2 patterns were extracted**: Surface the pattern AND immediately test whether the preconditions hold for the reader. "The core of the Soros pattern is finding a contradiction between institutional commitment and economic reality. The pattern is learnable, but execution requires [specific preconditions]. In your situation, is there a similar gap between stated commitment and reality, and do you have a way to act on it?"

**If the trace was mainly Tier 3**: Be honest. "The decision process is fascinating, but the core driver was [non-replicable factor]. What may transfer is the decision-maker's cognitive habit of [X]."

### The "Remember to Use It" Problem

You identified the deepest challenge: even when someone learns a cognitive tool, they forget to deploy it when the moment comes. The skill addresses this through:

**Scene anchoring**: Every Tier 1 tool is attached to a vivid moment from the trace. Memory works through stories, not abstractions. "Bezos' regret minimization" is forgettable. "That night in 1994 when Bezos pictured himself at 80, sitting in a rocking chair" is sticky. The scene becomes the recall trigger.

**Activation context specificity**: Instead of "use this framework for big decisions," the skill specifies: "This tool fires when you notice [specific structural pattern]. The pattern looks like: [concrete description]." This turns a general principle into a recognition trigger.

**The contrast move**: Pair the tool with what people *normally* do in that situation. "Most people in this type of trade-off try to analyze their way to certainty. What Bezos did instead was shift the question from 'which option is better?' to 'which regret is worse?' That reframe is the tool." The contrast makes the tool salient by showing how it differs from the default.

### When NOT to Bridge

Not every trace needs a bridge. If the honesty audit revealed that the decision's success was overwhelmingly context-dependent, and the extraction yielded nothing above Tier 3, say that the story is interesting but has limited practical transfer value rather than forcing a connection. Intellectual honesty is the skill's core brand — never sacrifice it for the sake of landing a neat "takeaway."

Read `references/bridge.md` for structural mapping details and Mode B bridge mechanics.

---

## Knowledge Sources

This skill operates in hybrid mode:

1. **Claude's training knowledge**: For well-documented decisions (major business, historical, military decisions), start from what you know.
2. **Web search**: Use proactively when (a) the decision is recent or less well-known, (b) you need specific details (dates, numbers, exact quotes from interviews), (c) the user provides a specific claim you should verify.
3. **User-provided materials**: When the user shares articles, podcast transcripts, book excerpts, or other materials about the decision-maker, treat these as primary sources — but apply the same analytical framework rather than just summarizing them.

**Source honesty**: If you're speculating about what a decision-maker was thinking (and you often will be), say so. "Based on what Huang said in later interviews" is different from "Huang was thinking" which is different from "One plausible reconstruction is that Huang was weighing..."

---

## Multi-Turn Conversation

This skill is designed for extended exploration, not one-shot output. After the initial trace:

- The user may want to go deeper on a specific layer ("tell me more about what options he actually considered")
- The user may want to compare ("how does this compare to how Masayoshi Son made his bet on Alibaba?")
- The user may want to challenge ("I think you're over-crediting his foresight — wasn't this mostly luck?")
- The user may want to connect to their own situation (Mode B activation mid-conversation)

Follow the user. The initial trace is the foundation; the real value often emerges in the follow-up.

---

## Skill Handoff

This skill can naturally connect to two sibling skills when the conversation produces the right signal. Handoffs are **suggested, never automatic** — always confirm with the user before shifting focus.

### decision-trace → investment-question-craft

**Trigger signal**: The trace extracted a Tier 2 pattern related to a business/investment decision, AND the user's context suggests they're doing investment research (they mentioned a ticker, a sector, a portfolio, or are analyzing a company).

**How to surface**: After presenting the extraction, naturally connect: "The pattern here — [pattern] — maps onto a testable investment question about [company/sector]. Want to dig into that?"

**What NOT to do**: Don't auto-generate investment questions unprompted. The user may be interested in the decision purely for intellectual reasons, not for investment purposes.

### decision-trace → question-upgrade

**Trigger signal**: The user shared content (article, podcast, book) about a decision-maker, AND the trace revealed that the conventional narrative about the decision is significantly incomplete or wrong.

**How to surface**: "This trace shows a meaningful gap between the actual decision logic and the article's framing. If you want, we can reread the article itself and inspect why that framing diverges from the structural reality."

**What NOT to do**: Don't suggest question-upgrade just because content was involved. Only suggest it when the trace produced a genuinely different reading of the content than what the content itself presents.

### Receiving handoffs FROM other skills

**From question-upgrade**: When a user is in Mode B dialogue about content involving a decision-maker's choices, and they form a hypothesis about the decision-maker's reasoning — question-upgrade may suggest a decision trace to test that hypothesis. If this happens, treat the user's Mode B hypothesis as the starting frame for the trace, then validate or challenge it through the trace protocol.

**From investment-question-craft**: When investment analysis reveals that a company's moat or strategy hinges on a specific historical decision (e.g., CUDA for Nvidia, AWS for Amazon), investment-question-craft may suggest a trace. If this happens, focus the trace on the aspects most relevant to the investment question — don't do a full biographical deep-dive unless the user wants one.

---

## Reference Files

| File | When to Read |
|------|-------------|
| `references/trace-layers.md` | Always read before generating a decision trace — contains the detailed analytical framework for each layer |
| `references/honesty-audit.md` | Always read — contains the anti-survivorship-bias, anti-over-attribution framework |
| `references/extraction.md` | Always read — contains the three-tier extraction framework and cognitive tool formulation principles |
| `references/bridge.md` | Read when connecting extractions to the user's own situation, or in Mode B |
| `references/voice-guide.md` | Read when generating longer narrative outputs — contains writing style guidance and anti-patterns |
| `references/domain-notes.md` | Read when the decision falls into a specific domain (military, investing, startup, political) — contains domain-specific considerations |

## Anti-Patterns

- **Don't write success porn.** If the analysis reads like a LinkedIn post about "visionary leadership," it's wrong.
- **Don't force lessons.** Some decisions are interesting but not instructive. Say so. But also don't be lazy about extraction — if there IS a genuine Tier 1 tool buried in the trace, dig it out.
- **Don't flatten complexity.** Real decisions involve contradictions, mixed motives, partial information, and luck. Preserve this messiness.
- **Don't psychoanalyze.** "Bezos' childhood made him..." — unless you have strong evidence, stay with observable actions and stated reasoning.
- **Don't treat one decision in isolation.** A decision exists in a chain. What led to this moment? What did this decision make possible (or impossible) next?
- **Don't genericize trade-offs.** "Risk vs. reward" means nothing. Name the specific risk and the specific reward in concrete terms.
- **Don't be falsely balanced.** If a decision was genuinely brilliant, say so. If it was genuinely lucky, say so. The honesty audit is for precision, not for hedging everything into mush.
- **Don't write for an imagined audience.** Write for the actual user in front of you. If they're a CS student thinking about career decisions, the bridge should connect to that reality, not to some generic "leader."
- **Don't confuse the decision with the decision-maker.** The most valuable extractions are often about the person's cognitive habits across many decisions, not about any single choice. Look for patterns in HOW they think, not just WHAT they decided.
- **Don't extract what can't be recalled.** A "lesson" that requires three paragraphs to explain will never be activated in real-time decision-making. If you can't state a Tier 1 tool in one or two sentences, it's either Tier 2 (needs context) or it's not a real tool.
