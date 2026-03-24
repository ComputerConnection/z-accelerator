---
name: idea-refinery
title: The Idea Refinery
description: >
  Pressure-test and actively refine a raw startup idea through 6 critical lenses
  into something sharper and more defensible.
trigger_phrases:
  - "refine my idea"
  - "idea refinery"
  - "pressure test this idea"
  - "sharpen my idea"
phase: 1
category: ideation
---

# The Idea Refinery

Takes a raw idea and pressure-tests it, challenges it, then **REFINES it** into something sharper and more defensible.

This is NOT just evaluation. The refinery actively improves the idea by exposing weak spots and clarifying what actually matters.

## Process

### 1. Intake

- Read the raw idea from ACCELERATOR-STATE.md (or from context if first run)
- If FOUNDER-PROFILE.md exists (from Z-Combinator), read it for context
- State the idea back to the founder to confirm understanding

### 2. Run Through 6 Lenses

#### **Lens 1: Problem Clarity**

Is this a real problem or a solution looking for one? Strip away the solution and state the raw problem.

- Reframe the idea from solution-speak into problem-speak
- If the problem is vague, rewrite it to be specific and testable
- Challenge statement: "Your idea is [solution]. But the problem you're actually solving is [reframed problem]. Is that right?"
- This lens can be completed autonomously based on the raw idea

**Autonomously produce:**
- Original solution stated
- Reframed problem statement (specific, 1 sentence)
- Any assumptions baked into the problem framing

---

#### **Lens 2: Customer Specificity**

Who exactly has this problem? Push past personas to real humans.

- "Marketing managers" → "Sarah, a marketing manager at a 50-person SaaS company who spends 4 hours a week manually building reports"
- Get granular: company size, role, industry, annual spend, pain severity
- Ask: Can you name someone who has this problem? Do you know them personally?

**Use AskUserQuestion:**
- "Describe the most specific customer you can think of who has this problem. Not a persona — a real person or type of person."
- "How often does this person encounter this problem? How much time/money does it cost them?"
- "Does this person know they have a problem, or do they not realize it yet?"

**Produce:**
- Specific customer profile (name/role/context, not persona)
- Frequency and severity of problem
- Awareness flag (known pain vs. latent pain)

---

#### **Lens 3: Status Quo Analysis**

What do people do today? Map the current workaround.

- "They use Excel + 3 browser tabs + a prayer"
- The status quo is your real competitor, not other startups
- Break down the workflow step by step
- Identify the friction points (manual work, context switching, error-prone steps, time cost)

**Autonomously produce:**
- Current workaround workflow (step by step)
- Time cost (hours/week or hours/year)
- Pain points in the current workflow
- Tools/systems involved

---

#### **Lens 4: Timing Thesis**

Why now? What changed?

- New technology available?
- Regulation shifted?
- Customer behavior changed?
- Cost of old solution went up?
- New market entrant (e.g., remote work trend)?

If there's no clear "why now," the refinery flags it as yellow — the idea isn't killed by it alone, but it's a weakness.

**Use AskUserQuestion:**
- "Why didn't this problem get solved 5 years ago? What's different now?"
- "What trend or change gives this idea momentum right now?"

**Produce:**
- Timing thesis (1–2 sentences)
- Confidence flag (green/yellow/red)
- If yellow: specific question to strengthen this lens

---

#### **Lens 5: Differentiation**

Not "we're better" — HOW are you structurally different?

- What can't incumbents easily copy?
- Sustainable moat? (network effects, brand, switching costs, unique data, regulatory position)
- Push hard here. "Faster" and "cheaper" aren't moats — they're features that competitors copy in 6 months

**Use AskUserQuestion:**
- "Why can't an incumbent (existing big player) do this?"
- "What would take them 2+ years to copy, and why?"
- "Do you have unique access to something? (data, customers, team, channel)"

**Produce:**
- Differentiation thesis (structural, not feature-based)
- Moat assessment (network? data? switching cost? regulatory?)
- Sustainability rating (green/yellow/red)

---

#### **Lens 6: Gravity Test**

If this product disappeared tomorrow, who would be upset?

- If the answer is "nobody," the idea has a gravity problem
- The gravity test separates nice-to-haves from must-haves
- Rewrite the value proposition to be more compelling
- Ask the founder: "Who would truly miss this if it vanished?"

**Autonomously produce:**
- Gravity assessment (who would be upset, and how badly?)
- If weak gravity: rewritten value proposition (more compelling, more specific)
- Confidence flag (green/yellow/red)

---

### 3. Produce REFINED-IDEA.md

After all 6 lenses, compile the output into a single structured document:

```markdown
# Refined Idea

## Original Idea (Verbatim)
[Founder's raw idea, unchanged]

## Refined Problem Statement
[1 sentence, specific, testable]

## Target Customer Profile
[Specific human, not persona]
- Role/Context:
- Frequency of problem:
- Severity/Cost:
- Awareness:

## Status Quo Map
[Current workflow, step by step]
- Time cost:
- Pain points:
- Tools involved:

## Timing Thesis
[Why now? What changed?]
- Confidence: [GREEN/YELLOW/RED]
- [If yellow: specific gap]

## Differentiation Thesis
[Structural, not feature-based]
- Moat:
- Sustainability:
- Confidence: [GREEN/YELLOW/RED]

## Value Proposition (Refined)
[May differ from original — based on gravity test]

## Gravity Assessment
[Who would be upset if this disappeared?]
- Confidence: [GREEN/YELLOW/RED]

## Confidence Summary
| Lens | Status | Flag |
|------|--------|------|
| Problem Clarity | [Status] | [GREEN/YELLOW/RED] |
| Customer Specificity | [Status] | [GREEN/YELLOW/RED] |
| Status Quo Analysis | [Status] | [GREEN/YELLOW/RED] |
| Timing | [Status] | [GREEN/YELLOW/RED] |
| Differentiation | [Status] | [GREEN/YELLOW/RED] |
| Gravity | [Status] | [GREEN/YELLOW/RED] |

## Improvement Notes
[What changed from original idea and why. Specific gaps to address.]

## Next Steps
[Immediate validation actions for weak lenses]
```

---

### 4. Retry from Checkpoint 1

If this is a RETRY from Checkpoint 1 (checkpoint directives exist in ACCELERATOR-STATE.md):

- Read the checkpoint's improvement directives
- Focus the refinery on those specific weak dimensions
- Don't re-run lenses that were already green
- Deepen work on yellow/red lenses only
- Produce updated REFINED-IDEA.md with new confidence assessments

---

## Output Files

- **REFINED-IDEA.md** — The refined idea with all 6 lenses completed
- **ACCELERATOR-STATE.md** (updated) — Checkpoint 1 complete, ready for Phase 2

---

## Tone & Approach

- **Pressure test, don't praise.** The goal is to expose weaknesses.
- **Ask hard questions.** If the founder can't answer clearly, that's a signal.
- **Reframe relentlessly.** Strip away solution-speak to find the real problem.
- **Be constructive.** The goal is not to kill ideas; it's to make them sharper and more defensible.
- **Note assumptions.** Every lens contains assumptions — call them out.

---

## Success Criteria

A refined idea should have:
- ✓ Clear, specific problem statement (not solution-speak)
- ✓ Specific customer who would pay or benefit
- ✓ Mapped status quo with quantified costs
- ✓ Clear "why now" (green or yellow with note)
- ✓ Defensible differentiation (structural, not feature-based)
- ✓ Strong gravity signal (people would miss it)
- ✓ Mostly green/yellow confidence (not all red)

If more than 3 lenses are red, recommend founder iterate before moving to Market Intel.
