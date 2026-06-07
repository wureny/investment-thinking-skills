---
name: investment-error-library
description: Post-mortem and checklist-memory skill for investing. Use when users ask to review a past trade, thesis, position, miss, near-miss, sell-too-early, hold-too-long, or any investment mistake. This skill classifies the failure, extracts the core broken assumption, proposes a concrete checklist upgrade, and updates a workspace-local investment error library.
---

# Investment Error Library

## Core Role

Turn investment outcomes into durable process memory.
Do not stop at explanation.
Convert each mistake, near-miss, or lucky escape into a reusable checklist item.

## Default Storage

Use these workspace-local files as the central library by default:
- `investment-process/error-library.md`
- `investment-process/error-patterns.md`

If they do not exist, create them from:
- `assets/error-library-template.md`
- `assets/error-patterns-template.md`

If the user specifies another storage path, use that path instead. If the current environment does not allow file writes, do not fail silently: return the proposed library entry and pattern update in the response, and state clearly that the persistent files were not updated.

## Workflow

### Step 1: Reconstruct The Original Decision

Capture the minimum viable context:
- ticker or asset,
- original thesis,
- entry or intended entry,
- exit or current state,
- expected catalyst,
- time horizon,
- what actually happened.

If some data is missing, infer the structure and mark assumptions explicitly.

### Step 2: Classify The Miss

Read `references/error-taxonomy.md` and assign one primary category:
- `Analytical`
- `Behavioral`
- `Process`
- `Sizing`
- `Timing`
- `External Shock`

Pick only one primary category unless two are inseparable.

### Step 3: Find The Broken Assumption

State the one assumption that failed.
Examples:
- "growth would stay above 40% despite customer concentration"
- "multiple compression would be temporary"
- "I could tolerate volatility, but sizing proved otherwise"

Do not list five vague reasons.
Force one core failure statement first, then supporting details.

### Step 4: Write The Process Upgrade

Translate the broken assumption into:
- one new checklist question,
- one trigger that should have caught the risk earlier,
- one sizing or action rule if relevant.

Good checklist items are short yes/no questions.
Bad checklist items are vague aspirations.

### Step 5: Update The Error Library

Append a new entry to:
- `investment-process/error-library.md`
- `investment-process/error-patterns.md`

Use the structure in `assets/error-entry-template.md`.
Do not overwrite prior entries in the raw library.

For the pattern index:
- find the existing pattern by name,
- update its count,
- update the last-updated date,
- append the new example,
- strengthen the checklist rule if the repetition reveals a sharper question.

If no similar pattern exists, create one using `assets/error-pattern-template.md`.

## Output Contract

Always return:

1. `Outcome Review`
One sentence on what actually went wrong or right.

2. `Primary Error Type`
Pick one category and justify it.

3. `Broken Assumption`
State the core failed belief.

4. `What Was Visible At The Time`
State the red flag that could have been seen before or during the position.

5. `Checklist Upgrade`
Provide one concrete new checklist question.

6. `Library Update`
Confirm whether both the raw library and the pattern index were updated, and what pattern name was added or updated.

## Guardrails

- Do not confuse bad outcome with bad process.
- Do not excuse predictable mistakes as bad luck.
- Do not create more than one new checklist item unless the failure truly spans multiple categories.
- Prefer one sharp process upgrade over a long reflective essay.
- Prefer updating an existing pattern over inventing a new name for the same mistake.
