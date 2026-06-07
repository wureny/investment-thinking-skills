# Cognitive Extraction Framework

## Purpose

The extraction engine transforms a decision trace from a story into a set of usable cognitive tools. It answers: **"What can I take from this person and this decision that will change how I make my own decisions?"**

This is not about "lessons learned" in the corporate training sense. It's about identifying specific cognitive moves — mental models, perceptual habits, reframing techniques, structural instincts — that, once internalized, become part of how you see the world.

---

## The Three Tiers

### Tier 1 — Cognitive Tools

**Definition**: A cognitive tool is a specific mental operation that is inherently cross-contextual. It works regardless of the decision-maker's resources, era, domain, or scale, because it operates at the level of *how to think about a decision*, not *what to decide*.

**The Tier 1 Test**: Ask three questions:
1. Could someone with 1/1000th of this person's resources use this tool? If no → not Tier 1.
2. Would this tool work in a completely different domain? If no → not Tier 1.
3. Can you state the tool in 1-2 sentences? If no → it might be a Tier 2 pattern masquerading as a Tier 1 tool.

**Where to find Tier 1 tools in a trace**:

*In the Decision Logic layer (Layer 4)*: What mental model or framework did the decision-maker apply? Was it explicitly articulated (like Bezos' regret minimization) or implicitly used (reconstructed from their behavior)? If the framework itself — stripped of the specific content — is usable by anyone, it's Tier 1.

*In the Information Landscape layer (Layer 3)*: How did the decision-maker handle uncertainty? Did they have a distinctive way of deciding how much information was "enough"? Did they distinguish between reducible uncertainty (get more data) and irreducible uncertainty (decide anyway) in a way that's systematically useful?

*In the Option Space layer (Layer 2)*: Did the decision-maker expand the option space in a way others didn't? Was there a specific technique for generating options that others missed? "Lateral thinking" is too vague — what specifically did they do to see an option that was invisible to others?

*Across the decision-maker's career*: Sometimes the most valuable Tier 1 tool isn't visible in any single decision but emerges from the pattern across multiple decisions. If you know enough about the person's career, look for recurring cognitive moves.

**Formulating a Tier 1 tool**:

A well-formulated Tier 1 tool has four components:

1. **A crisp name** — either the decision-maker's own term or a descriptive label. "The Regret Minimization Framework" works. "Bezos' Method" doesn't (too vague). "The 80-Year-Old Test" works (vivid, instantly recalls the method).

2. **The operation** — what you actually do, stated as a mental procedure. "Project yourself to age 80. Ask: will I regret not having tried this? If yes, the risk of trying is less than the risk of not trying." This is concrete enough to execute.

3. **The activation context** — the specific type of decision situation where this tool is most valuable. "Use when: you face an irreversible choice between a safe option and a risky option, and analysis alone can't resolve which is better." This is specific enough to trigger recognition when the user encounters the right situation.

4. **The scene anchor** — the vivid moment from the trace where you saw this tool in action. This is the memory hook. People remember stories better than principles. "Remember Bezos in 1994, sitting at his desk at D.E. Shaw, imagining himself as an old man looking back" is a scene that makes the tool sticky.

**Examples of well-extracted Tier 1 tools**:

| Tool Name | Operation | Activation Context | Origin Scene |
|---|---|---|---|
| The Regret Minimization Framework | Project to end of life. Ask which choice you'd regret NOT taking. | Irreversible choice where both options have legitimate upside | Bezos, 1994, imagining himself at 80 |
| The Failure Press Release | Before committing, write the press release announcing the decision failed. If you can live with that headline, proceed. | High-stakes commitment where the downside is public/reputational | Eisenhower drafting the "failure" statement before D-Day |
| The Kill Question | Before deep analysis, identify the single question whose answer would change your decision. Research that first. Don't do the full analysis until the kill question is answered. | Any research-heavy decision where you're at risk of analysis paralysis | Adapted from Munger's emphasis on "what would change my mind" |
| Inversion | Instead of asking "how do I succeed?", ask "how would I guarantee failure?" Avoid those things. | Any planning or strategy situation where direct optimization is unclear | Munger, formalized from Jacobi's mathematical principle |

---

### Tier 2 — Conditional Patterns

**Definition**: A decision pattern whose logic is sound but whose execution requires specific preconditions that not everyone has. The insight is real, but it comes with a conditional structure.

**The Tier 2 formulation** — always state three things together:
1. **The pattern**: What the decision-maker did, abstracted from the specific content
2. **The preconditions**: What must be true for this pattern to work
3. **The failure mode**: What happens if you apply the pattern without the preconditions

**Where to find Tier 2 patterns**:

*In the Structural Trade-off layer (Layer 5)*: The specific way the decision-maker structured the trade-off often contains a reusable pattern — but it depends on having certain resources or positions.

*In the Honesty Audit (Layer 7)*: When the audit reveals that "this worked partly because of skill and partly because of circumstances," the skill part is often a Tier 2 pattern — real, but conditional on having certain circumstances.

**Examples of well-extracted Tier 2 patterns**:

| Pattern | Preconditions | Failure Mode Without Preconditions |
|---|---|---|
| "Use a proven engine (algorithm/technology/process) to enter adjacent markets rapidly" (Zhang Yiming, TikTok) | You have a proven engine that generates a structural advantage in the new market, not just the old one | You enter an adjacent market with no differentiation; you're just another new entrant with no edge |
| "Find a structural contradiction between institutional commitment and economic reality, then bet against the institution" (Soros, pound) | You have enough capital to sustain the position while waiting for the contradiction to resolve; you have instruments to express the bet; the contradiction is genuine, not just your opinion | You take a leveraged position against an institution that has more staying power than you; you go broke before you're proven right |
| "Kill your own product before a competitor does" (Jobs, iPod → iPhone) | You have an alternative product ready or in development; your organization can absorb the revenue transition; the cannibalization timeline is faster than the competitive threat timeline | You kill a profitable product line and the replacement isn't ready; you lose both the old revenue and the new market |

---

### Tier 3 — Non-Transferable

**Definition**: Aspects of the decision that look instructive but aren't, because they depend on unreplicable conditions.

**The Tier 3 declaration should be explicit and explanatory.** Don't just say "this doesn't transfer." Say:
- What it looks like on the surface (the apparent lesson)
- Why it actually doesn't transfer (the specific dependency)
- What it *would* take for it to transfer (so the reader can assess for themselves)

**Common Tier 3 patterns to watch for**:

**Survivorship costume**: The apparent lesson is actually just "be the one who succeeds." Example: "The lesson of Bezos starting Amazon is: quit your high-paying job to pursue your passion." No — the lesson of Bezos is much more specific than that (Tier 1: regret minimization as a decision tool). The surface-level "quit your job" narrative is survivorship bias in costume.

**Scale illusion**: The pattern works at the scale the decision-maker operated at but breaks at different scales. A portfolio approach to risk (make many bets, accept that most will fail) only works if you have enough capital/time/reputation to survive the failures.

**Timing artifact**: The decision worked because of a specific historical window that has closed. The reasoning might be impeccable, but the structural opportunity is gone.

**Personal magic**: Sometimes a decision worked because of the decision-maker's specific combination of skills, relationships, and reputation — and that combination is genuinely unreplicable. "Just be as charismatic as Steve Jobs" is not a transferable insight.

---

## Extraction Process

### Step 1: Scan the Trace for Candidates

After completing the seven-layer trace, mentally review each layer:
- Layer 2 (Options): Did the decision-maker expand options in a reusable way?
- Layer 3 (Information): Did they handle uncertainty in a systematically useful way?
- Layer 4 (Logic): Did they use a mental model or framework that transcends the specific domain?
- Layer 5 (Trade-off): Did they structure the trade-off in a way that reveals a reusable pattern?
- Layer 7 (Honesty): Did the audit reveal what's skill vs. luck — separating the extractable from the non-extractable?

Also look *across* the specific decision to the decision-maker's broader cognitive style. What questions do they consistently ask? What do they consistently ignore? What's their distinctive way of processing information?

### Step 2: Apply the Tier Test

For each candidate, run the tier test:
- Is it context-free? → Tier 1
- Is it conditional? → Tier 2 (state the conditions)
- Is it context-dependent? → Tier 3 (state why)

**Be strict.** Most traces yield 1-2 Tier 1 tools. If you're finding more, your filter is probably too loose. It's better to under-extract than to over-extract — the reader should trust that when you flag something as Tier 1, it's genuinely worth internalizing.

### Step 3: Formulate for Memory and Action

For Tier 1 tools: Name + Operation + Activation Context + Scene Anchor
For Tier 2 patterns: Pattern + Preconditions + Failure Mode
For Tier 3: Apparent Lesson + Why It Doesn't Transfer + What Would Make It Transfer

### Step 4: Present Naturally

Don't present the extraction as a labeled list of "Tier 1 / Tier 2 / Tier 3." Weave it into the conversation. The tier system is your analytical framework; the output should feel like a thoughtful friend saying "here's what I think you can actually take from this, and here's what you should ignore even though it's tempting."

---

## The Decision-Maker Lens

Often the most valuable extraction comes not from the specific decision but from the decision-maker's **recurring cognitive habits**. When you have enough information about the person's career and thinking style, look for:

**Their signature question**: What question does this person ask that others in their position typically don't? Bezos: "What won't change?" (most people ask "what's changing"). Munger: "What would make me wrong?" (most people ask "why am I right"). Identifying someone's signature question often yields the purest Tier 1 tool.

**Their information diet**: How do they gather and filter information? What do they read, who do they talk to, what data do they track? This is often more transferable than the specific decisions because it's a *system*, not a one-time choice.

**Their relationship with uncertainty**: Do they try to reduce it (more data, more analysis)? Embrace it (move fast, correct later)? Reframe it (change the question so the uncertainty matters less)? Each approach is a cognitive tool.

**Their error-correction mechanism**: How do they know when they're wrong? How quickly do they update? What does their "I was wrong" process look like? This is one of the most reliably valuable extractions because most people are bad at this.

**Their sacrifice structure**: What are they consistently willing to sacrifice, and what do they protect at all costs? This reveals their actual value hierarchy (as opposed to their stated one) and often explains the consistency of their decisions across different contexts.

---

## Quality Check

Before finalizing an extraction, ask:

1. **Would this extraction survive contact with a skeptic?** If someone pushed back with "that's just common sense" or "that's just survivorship bias," could you defend it with specific evidence from the trace?

2. **Is this actionable on Monday morning?** Not every extraction needs to be immediately applicable, but Tier 1 tools should be deployable in real situations. If the tool is too abstract to use, it's not ready.

3. **Will the reader remember this next week?** The scene anchor test: is the tool attached to a vivid enough moment that the reader will recall it when they encounter the activation context?

4. **Am I extracting from the person or projecting onto them?** It's easy to attribute your own analytical framework to the decision-maker. Make sure the extraction is grounded in evidence of how they actually think, not in how you think they should have been thinking.
