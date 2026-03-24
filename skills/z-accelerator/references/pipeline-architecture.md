---
title: Z-Accelerator Pipeline Architecture Reference
description: Detailed pipeline flow, checkpoint rubrics, loop-back logic, artifact dependencies, and optimization patterns
---

# Z-Accelerator Pipeline Architecture Reference

This document is the reference guide the orchestrator consults when making routing decisions, scoring decisions, and optimization choices.

---

## Pipeline Flow Overview

```
INPUT
  ↓
[INTAKE] → Gather idea, target user, problem, constraints
  ↓
[PHASE 1: IDEA REFINERY] → idea-refinery skill
  ↓ Output: REFINED-IDEA.md
  ↓
[PHASE 2: MARKET INTEL] → market-intel skill
  ↓ Output: MARKET-INTEL.md
  ↓
★ CHECKPOINT 1: VIABILITY GATE ★ → viability-checkpoint skill
  ├─ IF PASS (avg ≥ 55) → Optimize, proceed to Phase 3
  ├─ IF FAIL (avg < 55) → Loop back to Phase 1 with directives (max 2 loops)
  └─ IF HARD FAIL (2 loops exhausted) → STOP
  ↓
[PHASE 3: BUSINESS ARCHITECTURE] → business-architect skill
  ↓ Output: BUSINESS-MODEL.md
  ↓
[PHASE 4: PRODUCT BLUEPRINT] → product-blueprint skill
  ↓ Output: PRODUCT-BLUEPRINT.md
  ↓
★ CHECKPOINT 2: BLUEPRINT GATE ★ → blueprint-checkpoint skill
  ├─ IF PASS (avg ≥ 60) → Optimize, proceed to Phase 5
  ├─ IF FAIL (avg < 60) → Loop back to Phase 3 with directives (max 2 loops)
  └─ IF HARD FAIL (2 loops exhausted) → STOP
  ↓
[PHASE 5: LAUNCH ARCHITECTURE] → launch-architect skill
  ↓ Output: LAUNCH-PACKAGE.md
  ↓
★ FINAL VERDICT: MARKET READY ★ → market-ready-verdict skill
  ├─ IF PASS (score ≥ 70) → Assemble complete package
  ├─ IF CONDITIONAL (50-69) → Loop to weakest phase (max 1 loop)
  └─ IF FAIL (< 50) → STOP
  ↓
DELIVER COMPLETE PACKAGE

```

---

## Checkpoint 1: Viability Gate

**Triggered after:** Phase 1 (Idea Refinery) + Phase 2 (Market Intelligence)

**Purpose:** Screen the idea early. Kill bad ideas fast or improve promising ones.

### Rubric: 6 Dimensions (0-100 each)

#### 1. Problem Clarity & Validation (Weight: 20%)
Evaluate the clarity and validity of the problem statement.

| Score | Criteria |
|-------|----------|
| 90-100 | Problem is crystal clear, well-articulated, tied to real user pain. Validation evidence provided (interviews, research, data). Problem is urgent/frequent. |
| 75-89 | Problem is clear and appears real. Some validation (surveys, anecdotes). Urgency is implied but not quantified. |
| 60-74 | Problem is stated but lacks validation. Assumption-heavy. User need inferred rather than confirmed. |
| 45-59 | Problem statement is vague or partially valid. Significant risk of wrong problem. Needs major refinement. |
| 0-44 | Problem is undefined, fabricated, or solved by existing products. High risk. Major red flag. |

**Improvement Directives (if scoring < 60):**
- Conduct 3-5 user interviews to validate problem severity
- Document problem frequency + impact in quantified terms
- Identify existing solutions and why they fail users

---

#### 2. Solution Viability & Differentiation (Weight: 20%)
Evaluate whether the proposed solution actually solves the problem and is differentiated.

| Score | Criteria |
|-------|----------|
| 90-100 | Solution directly solves problem. Clear differentiation vs. competitors (feature, approach, price, UX). Founder can articulate "why us?" compellingly. |
| 75-89 | Solution addresses the problem. Differentiation is present but incremental. Some competitive advantage visible. |
| 60-74 | Solution is reasonable. Differentiation weak — might be a "me-too." Needs stronger positioning. |
| 45-59 | Solution is tangential or partial. Differentiation unclear or non-existent. High risk of market rejection. |
| 0-44 | Solution doesn't solve the problem or is fundamentally flawed. No clear differentiation. Stop or pivot. |

**Improvement Directives (if scoring < 60):**
- Sharpen solution focus to 1-3 core features
- Define differentiation vs. top 3 competitors (feature, model, go-to-market)
- Articulate unique insight or approach

---

#### 3. Market Size & Opportunity (Weight: 18%)
Evaluate the addressable market and revenue potential.

| Score | Criteria |
|-------|----------|
| 90-100 | TAM is large (>$1B). SAM is credible (>$50M). Sizing is researched with sources. Market is growing. |
| 75-89 | TAM is substantial ($100M-$1B). SAM is reasonable ($10M-$50M). Some research supporting numbers. Growth indicated. |
| 60-74 | TAM is moderate ($10M-$100M) or poorly researched. SAM is questionable. Growth assumptions not tested. |
| 45-59 | TAM is small (<$10M) or unresearched. SAM is vague. Questionable if market is large enough. |
| 0-44 | No discernible market or market is shrinking. TAM <$5M. Non-viable. |

**Improvement Directives (if scoring < 60):**
- Research and document TAM using bottom-up + top-down approaches
- Identify SAM (serviceable addressable market) with realistic assumptions
- Project market growth over 5 years

---

#### 4. Competition Landscape & Defensibility (Weight: 17%)
Evaluate competitive position and ability to defend against entrants.

| Score | Criteria |
|-------|----------|
| 90-100 | Few direct competitors or they're weak/outdated. Clear moat (IP, network effects, switching costs, brand). High defensibility. |
| 75-89 | Some competition but fragmented. Moat is moderate (first-mover, data, distribution). Decent defensibility. |
| 60-74 | Moderate competition from direct players. Moat is weak or unclear. Some defensibility but at risk. |
| 45-59 | Strong competition from well-funded players or category leaders. Moat is unclear or non-existent. High displacement risk. |
| 0-44 | Crowded market or dominated by entrenched competitors. No moat. Copying is trivial. Defensibility is near-zero. |

**Improvement Directives (if scoring < 60):**
- Map competitive landscape: feature comparison, pricing, positioning
- Analyze competitor weaknesses (e.g., customer service, pricing, segment focus)
- Define moat strategy: IP, data, network effects, or go-to-market

---

#### 5. Founder/Team Fit & Constraints (Weight: 15%)
Evaluate whether the founder(s) can execute on this idea given constraints.

| Score | Criteria |
|-------|----------|
| 90-100 | Founder has relevant domain expertise or similar execution history. Constraints are minimal (time, money, skills). Team is complete or can be built. |
| 75-89 | Founder has adjacent experience or strong learning ability. Constraints are moderate. Team can be assembled. |
| 60-74 | Founder is learning the domain or has execution gaps. Some skill/resource gaps. Team assembly is unclear. |
| 45-59 | Founder lacks domain expertise and execution history. Major skill gaps. Constraints are significant (part-time, low budget, skill mismatch). |
| 0-44 | Founder is unsuited for this idea. Critical skill gaps. Constraints are prohibitive (no budget, no time, no support). High failure risk. |

**Improvement Directives (if scoring < 60):**
- If team gap: hire co-founder or key early hire (engineer, sales, designer)
- If constraint gap: adjust timeline, seek funding, or narrow scope
- If expertise gap: propose learning plan or advisory board

---

#### 6. Timeline & Resource Fit (Weight: 10%)
Evaluate realistic timeline and resource requirements vs. what's available.

| Score | Criteria |
|-------|----------|
| 90-100 | MVP achievable in 3-6 months with available resources. Budget is clear and reasonable. Runway is sufficient. |
| 75-89 | MVP achievable in 6-12 months with available resources. Budget is estimated. Runway is likely sufficient. |
| 60-74 | MVP takes 12-18 months. Resource gap exists but addressable (fundraising, hiring). Runway is tight. |
| 45-59 | MVP takes >18 months or requires major resources (Series A raise). Runway is insufficient. Realistic? Questionable. |
| 0-44 | Timeline is undefined or unrealistic (>2 years). Resource gap is massive. Runway would be exhausted. Infeasible. |

**Improvement Directives (if scoring < 60):**
- Reduce MVP scope by 30-50% to fit 6-month timeline
- Create phased roadmap (MVP, Phase 1, Phase 2)
- Quantify seed/funding needs

---

### Checkpoint 1 Scoring Logic

**Step 1: Calculate average of 6 scores, weighted as listed above.**

```
Score = (Problem_Clarity * 0.20)
       + (Solution_Viability * 0.20)
       + (Market_Size * 0.18)
       + (Competition * 0.17)
       + (Team_Fit * 0.15)
       + (Timeline_Resources * 0.10)
```

**Step 2: Route based on average:**

| Average | Action | Next Step |
|---------|--------|-----------|
| ≥ 55 | **PASS** | Optimize and proceed to Phase 3 |
| < 55 | **FAIL THIS LOOP** | Send back to Phase 1 with improvement directives |

**Step 3: Loop logic**

- **Loop 1 Failure:** Identify the 2-3 lowest-scoring dimensions. Write specific improvement directives (e.g., "Conduct 5 user interviews to validate problem," "Map competitive landscape and define moat"). Re-run Phase 1 + Phase 2 with these directives. Then checkpoint again.
- **Loop 2 Failure:** Make a hard verdict. Either pass with conditional acceptance (proceed but flag risks) or STOP with honest feedback (this idea isn't ready, here's why, what would need to change).

**Max Loop Retries: 2**

---

### Checkpoint 1 Optimization (on PASS)

When checkpoint PASSES (avg ≥ 55), do NOT just greenlight. **OPTIMIZE the idea:**

1. **Refine problem statement** based on market intel findings
2. **Sharpen differentiation** given competitor analysis
3. **Adjust target market** if data shows different segment is stronger
4. **Update key assumptions** with research evidence
5. **Quantify market opportunity** (TAM/SAM/SOM)
6. **Document risks** identified during checkpoint

Write optimized REFINED-IDEA.md. This becomes the input to Phase 3.

---

## Checkpoint 2: Blueprint Gate

**Triggered after:** Phase 3 (Business Architecture) + Phase 4 (Product Blueprint)

**Purpose:** Validate that business model and product are coherent and viable together.

### Rubric: 6 Dimensions (0-100 each)

#### 1. Business-Product Fit (Weight: 22%)
Does the product actually serve the business model? Are features aligned to revenue levers?

| Score | Criteria |
|-------|----------|
| 90-100 | Product features directly enable all revenue streams. Unit economics are built into product design. Monetization is frictionless. |
| 75-89 | Product serves business model well. Some features are monetization enablers. Economics are clear. |
| 60-74 | Product broadly fits business model but some features are orphaned or poorly justified. Monetization feels bolted on. |
| 45-59 | Significant mismatch between product and revenue model. Features don't enable key revenue streams. Monetization unclear. |
| 0-44 | Product and business model are disconnected. Features don't serve revenue. Economics don't work at all. |

**Improvement Directives (if scoring < 60):**
- Map each product feature to revenue stream (which feature drives which revenue?)
- Eliminate features that don't tie to revenue or core problem
- Adjust pricing/packaging to match product capabilities

---

#### 2. Technical Feasibility & Stack Fit (Weight: 18%)
Is the tech stack appropriate? Can the team actually build this?

| Score | Criteria |
|-------|----------|
| 90-100 | Tech stack is proven, matches the scale, aligns with team skills. Architecture is sound. Build time is realistic for team. |
| 75-89 | Tech stack is appropriate. Some risk but manageable. Team has adjacent experience. Build time is reasonable. |
| 60-74 | Tech stack is reasonable but has tradeoffs. Team may have gaps. Build time is optimistic. |
| 45-59 | Tech stack may be overkill or underdeveloped. Team expertise gaps are significant. Build time is likely underestimated. |
| 0-44 | Tech stack is wrong for the problem. Team cannot execute. Build time is fantasy. High risk of project failure. |

**Improvement Directives (if scoring < 60):**
- Simplify tech stack (replace custom with off-the-shelf)
- Adjust MVP scope to fit team skills
- Add hiring/training plan for skill gaps

---

#### 3. Economic Viability (Weight: 20%)
Do the unit economics actually work? Can you reach profitability?

| Score | Criteria |
|-------|----------|
| 90-100 | Unit economics are favorable (LTV:CAC >3:1). Path to profitability is clear. Margins are healthy. Runway is sufficient. |
| 75-89 | Unit economics are reasonable (LTV:CAC 2-3:1). Profitability is achievable. Margins are adequate. Runway is comfortable. |
| 60-74 | Unit economics are borderline (LTV:CAC ~2:1). Profitability requires optimization. Margins are thin. Runway is tight. |
| 45-59 | Unit economics are questionable (LTV:CAC <2:1). Path to profitability is unclear. Margins are negative or razor-thin. Runway is short. |
| 0-44 | Unit economics don't work (LTV:CAC <1:1). No path to profitability. Negative margins. Unsustainable burn. |

**Improvement Directives (if scoring < 60):**
- Increase pricing or reduce CAC (improve go-to-market)
- Reduce COGS or increase LTV (improve margins)
- Extend runway through fundraising or self-funding
- Pivot pricing model (e.g., from SaaS to marketplace take rate)

---

#### 4. Timeline & Scope Coherence (Weight: 16%)
Does the MVP scope fit the timeline? Are roadmap phases realistic?

| Score | Criteria |
|-------|----------|
| 90-100 | MVP scope is tight and achievable in 3-6 months. Roadmap phases are realistic. Feature prioritization is clear. |
| 75-89 | MVP is achievable in 6-9 months. Roadmap is credible. Prioritization needs refinement. |
| 60-74 | MVP timeline is 9-12 months. Roadmap is loose. Prioritization is unclear. |
| 45-59 | MVP timeline is 12+ months or scope is bloated. Roadmap is vague. Prioritization is missing. |
| 0-44 | MVP timeline is unrealistic (>18 months) or scope is unfocused. Roadmap is a wishlist. Execution is unlikely. |

**Improvement Directives (if scoring < 60):**
- Cut MVP scope by 30-40%
- Deprioritize "nice-to-have" features
- Create explicit Phase 0, Phase 1, Phase 2 roadmap
- Quantify hours/weeks per feature

---

#### 5. Team Capability Match (Weight: 14%)
Can the actual team execute this blueprint?

| Score | Criteria |
|-------|----------|
| 90-100 | Team has all core skills (engineering, design, product). No major gaps. Team has shipped similar products. |
| 75-89 | Team has most core skills. Minor gaps are addressable. Team has adjacent experience. |
| 60-74 | Team has foundational skills but gaps exist. Some hiring/training needed. Experience is partial. |
| 45-59 | Major skill gaps (e.g., no engineer, no designer). Team lacks shipping experience. High execution risk. |
| 0-44 | Team is missing critical roles or skills. No shipping experience. Execution is unlikely. |

**Improvement Directives (if scoring < 60):**
- Hire key missing roles (engineer, designer, product)
- Bring on advisors for skills gaps
- Adjust scope to fit team (reduce complexity)
- Plan training/hiring timeline

---

#### 6. Risk Management (Weight: 10%)
Are key risks identified and mitigated?

| Score | Criteria |
|-------|----------|
| 90-100 | Top 5 risks are identified, severity rated, and mitigation plans exist. Contingency budget allocated. |
| 75-89 | Major risks are identified with mitigation plans. Some contingency planning. |
| 60-74 | Risks are partially identified. Mitigation plans are vague. Limited contingency. |
| 45-59 | Major risks are overlooked or unmitigated. No contingency planning. High surprise risk. |
| 0-44 | Risks are not identified at all. Zero mitigation or contingency. Project is high-risk. |

**Improvement Directives (if scoring < 60):**
- Identify top 5 execution/market/technical risks
- For each risk, define 2-3 mitigation tactics
- Allocate 20-30% contingency budget/timeline

---

### Checkpoint 2 Scoring Logic

**Step 1: Calculate weighted average.**

```
Score = (Business_Product_Fit * 0.22)
       + (Technical_Feasibility * 0.18)
       + (Economic_Viability * 0.20)
       + (Timeline_Scope * 0.16)
       + (Team_Capability * 0.14)
       + (Risk_Management * 0.10)
```

**Step 2: Route based on average:**

| Average | Action | Next Step |
|---------|--------|-----------|
| ≥ 60 | **PASS** | Optimize and proceed to Phase 5 |
| < 60 | **FAIL THIS LOOP** | Send back to Phase 3 with improvement directives |

**Step 3: Loop logic**

- **Loop 1 Failure:** Identify lowest-scoring dimensions. Write specific directives (e.g., "Reduce MVP scope by 40%", "Hire a lead engineer", "Switch to Stripe instead of custom payments"). Re-run Phase 3 + Phase 4, then checkpoint again.
- **Loop 2 Failure:** Hard verdict. Pass with conditional acceptance (note risks, add mitigations) or STOP.

**Max Loop Retries: 2**

---

### Checkpoint 2 Optimization (on PASS)

When checkpoint PASSES (avg ≥ 60), **OPTIMIZE both artifacts:**

1. **Tighten MVP scope** — remove marginally-valuable features
2. **Refine roadmap** — adjust phase sequencing based on business priorities
3. **Adjust unit economics** — incorporate team size/salary data, refine CAC assumptions
4. **Revise timeline** — use team capacity and scope refinement to set realistic milestones
5. **Document team assignments** — who owns what

Update BUSINESS-MODEL.md and PRODUCT-BLUEPRINT.md with optimizations. These become the input to Phase 5.

---

## Final Verdict: Market Ready

**Triggered after:** Phase 5 (Launch Architecture)

**Purpose:** Comprehensive evaluation of the complete package. Go/no-go decision.

### Rubric: 6 Dimensions (0-100 each)

#### 1. Overall Market Opportunity & Timing (Weight: 18%)
Is the market real, large enough, and is now the right time?

| Score | Criteria |
|-------|----------|
| 90-100 | Market is large (TAM >$500M), growing 15%+ YoY, and timing is urgent (trend tailwind or crisis). First-mover advantage clear. |
| 75-89 | Market is substantial ($100M-$500M), growing 10-15% YoY, and timing is favorable. Good positioning. |
| 60-74 | Market is adequate ($50M-$100M), growing <10% YoY, and timing is neutral. Execution must be strong. |
| 45-59 | Market is small ($20M-$50M), flat, or headwinds exist. Timing is suboptimal. Success depends on rapid learning. |
| 0-44 | Market is too small, shrinking, or headwinds are strong. Timing is poor. Likely to fail. |

---

#### 2. Product-Market Fit Potential (Weight: 18%)
Does the product have real potential to achieve PMF?

| Score | Criteria |
|-------|----------|
| 90-100 | Product directly solves urgent user pain. MVP is laser-focused. Go-to-market is clear. PMF is achievable in 6-12 months. |
| 75-89 | Product solves real problem. MVP is focused. GTM is plausible. PMF is achievable in 12-18 months. |
| 60-74 | Product addresses problem but feature set is unclear. MVP scope is reasonable. PMF timeline is 18-24 months. |
| 45-59 | Product has features but core need is unclear. MVP is bloated. PMF timeline is >24 months. High uncertainty. |
| 0-44 | Product-market fit potential is low. Feature bloat. GTM is unclear. PMF is unlikely. |

---

#### 3. Business Model Viability & Scalability (Weight: 18%)
Can the business model actually work and scale?

| Score | Criteria |
|-------|----------|
| 90-100 | Unit economics are strong (LTV:CAC >3:1). Gross margins >70%. Path to $10M ARR is clear in 3-4 years. |
| 75-89 | Unit economics are healthy (LTV:CAC 2.5-3:1). Gross margins 50-70%. Path to $5M ARR is credible. |
| 60-74 | Unit economics are acceptable (LTV:CAC 2-2.5:1). Gross margins 30-50%. Path to $1-2M ARR is plausible. |
| 45-59 | Unit economics are questionable (LTV:CAC <2:1). Gross margins <30%. Revenue model is unclear. Profitability is uncertain. |
| 0-44 | Unit economics don't work. Negative margins. No clear path to profitability. Unsustainable. |

---

#### 4. Execution Readiness & Team Fit (Weight: 17%)
Is the team ready to execute? Do they have the skills and stamina?

| Score | Criteria |
|-------|----------|
| 90-100 | Team is complete, experienced, and has shipped before. Founder has been through this. Commitment is clear. Likely to execute well. |
| 75-89 | Team has most skills and adjacent experience. Founder is capable. Commitment is strong. Execution is likely. |
| 60-74 | Team has foundational skills. Founder is learning. Commitment is solid. Execution is plausible with support. |
| 45-59 | Team has gaps. Founder is early-stage. Commitment is uncertain. Execution risk is moderate to high. |
| 0-44 | Team is incomplete or inexperienced. Founder is unproven. Commitment is unclear. Execution is at serious risk. |

---

#### 5. Competitive Positioning & Defensibility (Weight: 16%)
Can the company defend its market position over time?

| Score | Criteria |
|-------|----------|
| 90-100 | Clear moat (IP, network effects, switching costs, brand). Competitors are weak or slow. 3+ year defensibility window. |
| 75-89 | Moat is present (first-mover, data, distribution). Competitors exist but are fragmented. 2-3 year defensibility. |
| 60-74 | Moat is emerging (brand, customer loyalty). Competitors are moderate. 1-2 year defensibility. Differentiation must deepen. |
| 45-59 | Moat is weak or unclear. Competitors are strong or well-funded. <1 year defensibility. Risk of copying or obsolescence. |
| 0-44 | No moat. Competitors dominate. Easily copied. Zero defensibility. |

---

#### 6. Launch Readiness & GTM Plan (Weight: 17%)
Is the launch plan credible? Can you execute the GTM?

| Score | Criteria |
|-------|----------|
| 90-100 | Launch plan is detailed with timeline and milestones. Multi-channel GTM is credible (PH, HN, Twitter, partnerships). Team owns GTM. |
| 75-89 | Launch plan is solid with clear timeline. GTM touches 2-3 channels effectively. Team has GTM experience. |
| 60-74 | Launch plan exists but lacks detail. GTM is primary-channel focused. GTM execution is plausible. |
| 45-59 | Launch plan is vague or one-dimensional. GTM lacks clarity. Execution risk is moderate. |
| 0-44 | No launch plan or GTM strategy. Founder is unsure how to reach customers. Launch will likely fail. |

---

### Final Verdict Scoring Logic

**Step 1: Calculate weighted average.**

```
Score = (Market_Opportunity * 0.18)
       + (PMF_Potential * 0.18)
       + (Business_Viability * 0.18)
       + (Execution_Readiness * 0.17)
       + (Competitive_Position * 0.16)
       + (Launch_Readiness * 0.17)
```

**Step 2: Route based on score:**

| Score | Action | Next Step |
|-------|--------|-----------|
| ≥ 70 | **PASS** | Assemble and deliver complete package |
| 50-69 | **CONDITIONAL PASS** | Loop to weakest phase with improvement directives (max 1 loop) |
| < 50 | **FAIL** | STOP with honest feedback |

**Step 3: Loop logic**

- **Conditional Pass (50-69):** Identify the weakest phase (which artifact has lowest overall quality?). Send back with specific directives. One re-evaluation allowed.
- **Hard Fail (<50):** Stop. Explain clearly why the package isn't market-ready yet and what would need to change.

**Max Loop Retries: 1**

---

## Artifact Dependency Chain

Each phase consumes output from prior phases and produces output for the next:

```
REFINED-IDEA.md
  ↓ input to
MARKET-INTEL.md (uses refined problem + solution to scope research)
  ↓ input to
CHECKPOINT 1 (scores refined idea against market)
  ↓ if pass, optimized REFINED-IDEA.md
  ↓ input to
BUSINESS-MODEL.md (builds on refined idea + market intelligence)
  ↓ input to
PRODUCT-BLUEPRINT.md (defines product around refined idea + revenue model)
  ↓ input to
CHECKPOINT 2 (scores business model + blueprint for coherence)
  ↓ if pass, optimized BUSINESS-MODEL.md + PRODUCT-BLUEPRINT.md
  ↓ input to
LAUNCH-PACKAGE.md (builds GTM around product + business model)
  ↓ input to
FINAL VERDICT (scores complete package for market readiness)
  ↓ if pass, assemble all 6 artifacts
  ↓
COMPLETE DELIVERABLE PACKAGE
```

**Key rule:** Never skip upstream documents. Each phase must read and reference upstream artifacts.

---

## Optimization Patterns

Checkpoints don't just score—they **improve the idea**. Here's how:

### Checkpoint 1 Optimization (post-PASS)
- Validate problem statement with market intel evidence
- Tighten solution focus (cut features that don't solve core problem)
- Quantify market opportunity
- Document and prioritize risks
- Clarify differentiation based on competitive analysis

### Checkpoint 2 Optimization (post-PASS)
- Eliminate features that don't drive revenue
- Adjust pricing/packaging to match product
- Trim MVP scope by 20-30%
- Refine team assignments and hiring timeline
- Adjust Phase 0/1/2 roadmap based on business priorities

### Final Verdict Optimization (if conditional pass)
- Tighten launch timeline with specific GTM milestones
- Sharpen pitch deck narrative based on market insights
- Adjust financial projections with realistic assumptions
- Document top 3 risks and mitigation tactics
- Create "week 1 actions" checklist post-launch

---

## Loop-Back Logic Summary

**Checkpoint 1 (Viability Gate):**
- Threshold: ≥ 55
- Failure action: Back to Phase 1 with directives
- Max loops: 2
- Hard fail outcome: Reject or pause

**Checkpoint 2 (Blueprint Gate):**
- Threshold: ≥ 60
- Failure action: Back to Phase 3 with directives
- Max loops: 2
- Hard fail outcome: Reject or pause

**Final Verdict (Market Ready):**
- Threshold: ≥ 70
- Conditional (50-69): Loop to weakest phase, max 1 retry
- Hard fail (<50): Stop

**Key principle:** Loop-backs always come with **specific improvement directives**, not vague feedback. The goal is to improve the idea, not just reject it.

---

## Final Package Assembly

When FINAL VERDICT passes (score ≥ 70), assemble all 6 artifacts in a single deliverable:

1. **REFINED-IDEA.md** — Problem, solution, key assumptions, differentiation, market fit hypothesis
2. **MARKET-INTEL.md** — Competitive landscape, market sizing, graveyard analysis, pricing precedents, insights
3. **BUSINESS-MODEL.md** — Lean canvas, unit economics, revenue projections, runway, scaling path
4. **PRODUCT-BLUEPRINT.md** — MVP spec, feature roadmap, tech stack, design system, architecture
5. **LAUNCH-PACKAGE.md** — Timeline, checklists, content outlines, pitch deck structure, investor summary
6. **MARKET-READINESS-REPORT.md** — Final score breakdown, strengths (top 3), risks (top 3), next steps, recommendation

Plus:
7. **ACCELERATOR-STATE.md** — Complete execution history, loop count, timestamps, all artifact paths

Present as a cohesive "market-ready package" with navigation guide.

---

## Reference for Orchestrator: Key Decisions

When the orchestrator needs to route or score, consult this:

| Question | Answer | Reference |
|----------|--------|-----------|
| What's the PASS threshold for Checkpoint 1? | ≥ 55 (weighted average) | Line 140 |
| What dimensions are scored at Checkpoint 1? | 6: Problem, Solution, Market, Competition, Team, Timeline | Lines 146-285 |
| If Checkpoint 1 fails, what happens? | Send back to Phase 1 with specific directives targeting lowest 2-3 dimensions | Line 290-310 |
| Max loops at Checkpoint 1? | 2 | Line 314 |
| What's the PASS threshold for Checkpoint 2? | ≥ 60 (weighted average) | Line 350 |
| What dimensions are scored at Checkpoint 2? | 6: B-P Fit, Tech Stack, Economics, Timeline/Scope, Team, Risk | Lines 356-515 |
| If Checkpoint 2 fails, what happens? | Send back to Phase 3 with directives | Line 520-530 |
| Max loops at Checkpoint 2? | 2 | Line 534 |
| Final Verdict PASS threshold? | ≥ 70 | Line 585 |
| Conditional pass range? | 50-69 (loop to weakest phase, max 1 retry) | Line 586 |
| How many artifacts in final package? | 6 + state file | Line 743-760 |

---

**This is the source of truth for all scoring, routing, and optimization decisions in the Z-Accelerator pipeline.**
