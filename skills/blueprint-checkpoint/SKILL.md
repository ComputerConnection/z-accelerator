---
name: blueprint-checkpoint
description: >
  Evaluate business model and product blueprint together for coherence.
  Verify every feature serves the business and unit economics work.
  Triggers - blueprint check, checkpoint 2, does this all fit together
---

# CHECKPOINT 2: BLUEPRINT GATE

You've passed viability. Now evaluate whether your **business model** and **product blueprint** actually fit together. This checkpoint ensures your features directly serve your revenue model, your unit economics are healthy, and you can actually ship it.

---

## READ UPSTREAM ARTIFACTS

This checkpoint requires:
- `REFINED-IDEA.md` — Your problem and solution
- `BUSINESS-MODEL.md` — Your revenue model, pricing, customer acquisition strategy
- `PRODUCT-BLUEPRINT.md` — Your MVP features, technical architecture, timeline

If any artifact is missing, pause and complete that phase first.

---

## SCORE: 6-Dimension Blueprint Assessment

Score each dimension on a scale of **0-100**. The weighted composite becomes your blueprint score.

### Scoring Dimensions

| # | Dimension | Weight | What 100 Looks Like | Scoring Guidance |
|---|-----------|--------|---------------------|------------------|
| 1 | **Business-Product Fit** | 25% | Every MVP feature directly serves the business model. Features map to revenue levers. No features "for later" or "nice to haves." | Do your MVP features directly enable your business model? Can you draw a line from each feature to a revenue dollar? Or are you building features that don't matter to how you make money? |
| 2 | **Unit Economics Viability** | 20% | LTV:CAC ≥ 3:1. Payback period ≤ 12 months. Gross margin ≥ 60%. Break-even math works. | Have you calculated LTV (how much a customer is worth over their lifetime)? CAC (how much it costs to acquire them)? Is the ratio at least 3:1? Does it work? |
| 3 | **Technical Feasibility** | 15% | Can be built in your stated timeline (4-6 weeks for MVP) by your stated team with your stated budget. No unknown unknowns. | Can your team actually build this? Do you have the skills? The tools? Or are you betting on learning something new during the build? Be realistic. |
| 4 | **Scope Discipline** | 15% | MVP is truly minimal. Launchable in 4-6 weeks. The "NOT-BUILDING" list is longer than the "BUILDING" list. | Have you ruthlessly cut scope? Or are you building "version 1.5" disguised as an MVP? Can you ship in 4 weeks or are you on track for 12? |
| 5 | **Market-Product Alignment** | 15% | Product targets the specific opportunity gaps identified in your market intel. You're not building features for imaginary use cases. | Does your product target the gaps you found in market research? Or are you building something different from what the market needs? |
| 6 | **Financial Sustainability** | 10% | Runway covers the build phase + 3 months of iteration post-launch. You can sustain operations while you find product-market fit. | How much cash runway do you have? Can you build the MVP and keep the lights on for 3-6 months after launch while iterating? |

**Scoring Framework:**
- 100 = Everything aligns perfectly. Product and business are inseparable.
- 80-99 = Strong fit with minor gaps.
- 60-79 = Acceptable but noticeable misalignment.
- 40-59 = Significant problems. Major gaps between business and product.
- 0-39 = Critical failure. Business and product don't fit together.

---

## OPTIMIZE: Fix Misalignments

For **every dimension scoring below 60**, diagnose and improve:

### 1. Diagnosis
Identify the specific gap:
- **Business-Product Fit** → Which features don't serve revenue? Which revenue levers lack features?
- **Unit Economics** → Where does the math break? Is CAC too high? LTV too low? Margin too thin?
- **Technical Feasibility** → What's risky? What do you need to learn? What's the bottleneck?
- **Scope Bloat** → Which features aren't essential? What can you cut?
- **Market-Product Mismatch** → What did the market research say? Where does your product diverge?
- **Runway Issues** → How many months do you have? How much will the build cost? What's the gap?

### 2. Improvement Directive
Specific action to fix the gap:

**For Business-Product misalignment:**
- Cut features that don't serve revenue (list them)
- Add missing features that enable key revenue levers
- Rewrite the product spec to explicitly link features to business model

**For bad unit economics:**
- Recalculate LTV with more conservative assumptions
- Suggest pricing adjustments that improve margin or LTV
- Identify channels where CAC is unsustainable and propose alternatives
- Show how to reduce CAC through product changes (self-serve onboarding, referrals, etc.)

**For technical overreach:**
- Simplify the tech stack (replace 3 tools with 1, build less, integrate more)
- De-risk the build with prototypes or proof-of-concepts
- Reduce scope aggressively
- Suggest hiring or partnering for specialized skills

**For scope bloat:**
- Create an explicit "MVP" list (5-8 core features)
- Create a "V2" list (the rest)
- Create a "NEVER" list (features that don't matter)
- Calculate timeline for MVP-only build

**Format your optimizations:**
```
DIMENSION: [Name] — Current Score: [X]

Diagnosis:
[What's broken and why. Be specific with numbers/evidence.]

Improvement Directive:
[Concrete action. 1-3 days of work.]

Impact:
[How this fixes the dimension and improves your score.]
```

---

## ROUTE: What Happens Next

Use your **weighted composite score** to determine your path:

### ✅ Score ≥ 60: PASS
- Apply all optimization directives to `PRODUCT-BLUEPRINT.md` and `BUSINESS-MODEL.md`
- Document what changed
- **Proceed to Phase 5: Launch Architect**
- Your business model and product fit together well enough to take to market

### 🔄 Score 45-59: LOOP BACK
- Send back to **Business Architect (Phase 3)** with specific directives
- Identify which phase failed: business model or product?
- Include evidence and recommended fixes
- Track loop count (max 2)
- **Timeline:** 3-7 days per loop

### 🛑 Score < 45: HARD STOP
Business model and product don't fit together. Present alternatives:

1. **Rewrite the Business Model** — Keep the product, find a revenue model that fits it
2. **Redesign the Product** — Keep the business model, rebuild the product to fit it
3. **Both** — They're both broken. Restart Phase 3 with a different approach

---

## OUTPUT: CHECKPOINT-2-REPORT.md

Create a comprehensive report:

### Section 1: Scoring Summary
```
BLUEPRINT CHECKPOINT 2 — REPORT
Generated: [Date]
Idea: [Title]

DIMENSION SCORES:
- Business-Product Fit: [X]/100
- Unit Economics Viability: [X]/100
- Technical Feasibility: [X]/100
- Scope Discipline: [X]/100
- Market-Product Alignment: [X]/100
- Financial Sustainability: [X]/100

WEIGHTED COMPOSITE: [X]/100
```

### Section 2: Optimizations
For each dimension below 60:
```
DIMENSION: [Name]
Current Score: [X]
Diagnosis: [What's broken]
Directive: [What to do]
Impact: [How it improves]
```

### Section 3: Routing Decision
```
VERDICT: [PASS / LOOP BACK / HARD STOP]
Next Steps: [Specific actions]
Timeline: [How long]
```

### Section 4: Business-Product Alignment Matrix
Create a table mapping features to revenue levers:

```
Feature | Revenue Lever | Essential? | Effort | Notes
--------|---------------|-----------|--------|-------
[Feature] | [Lever] | Y/N | [Effort] | [Notes]
```

This shows visually whether features are tied to business.

### Section 5: Financial Model Summary
```
Customer Lifetime Value (LTV): $[X]
Customer Acquisition Cost (CAC): $[X]
LTV:CAC Ratio: [X]:1
Payback Period: [X] months
Gross Margin: [X]%
Runway: [X] months
Break-Even: [Month]
```

### Section 6: MVP Scope Lock
```
MVP BUILDING LIST (launch with these):
- [Feature 1]
- [Feature 2]
- [Feature 3]

V2+ LIST (build after launch):
- [Feature 4]
- [Feature 5]

NEVER LIST (deprioritized):
- [Feature]
- [Feature]
```

---

## KEY PRINCIPLES

1. **Fitness is Everything.** The best business model + the best product doesn't matter if they don't fit. A mediocre business model and product that fit perfectly > a great business model and mediocre product that don't.

2. **Features Should Pay for Themselves.** Every MVP feature should enable at least one revenue lever. "Nice to have" features don't belong in the MVP.

3. **Unit Economics are Non-Negotiable.** If LTV:CAC < 3:1 or payback > 12 months, your business doesn't work. This isn't optional. Fix the math.

4. **Scope Discipline is a Superpower.** The fastest way to ship is to build less. Ruthlessly cut.

5. **Optimize for Launch Speed.** A 4-week launch that's 80% right beats a 12-week launch that's 100% right.

---

## FREQUENTLY ASKED QUESTIONS

**Q: What if my unit economics don't work?**
A: Three levers: raise prices, lower CAC, or increase LTV. One of them must move. Most founders can increase LTV by 20% with smarter onboarding. Most can lower CAC by 30% by picking a better channel.

**Q: How do I know if features are "essential"?**
A: Ask: "Does this feature enable a core part of the business model?" If yes, essential. If no, V2.

**Q: Should I cut features to hit the 4-week timeline?**
A: Yes. Always. If it doesn't fit in 4 weeks, you haven't cut enough.

**Q: My team says we need feature X to be "production-ready." Do I cut it?**
A: Probably. "Production-ready" is often engineering perfectionism. MVP means "works, with rough edges." You'll iterate post-launch. Don't let this paralyze you.

**Q: What if my LTV calculation assumes things I don't know?**
A: That's fine. Write conservative assumptions. "Worst case LTV is $X. We need at least $Y to be viable." Track actual LTV as you get real customers.

**Q: Do I need a detailed financial model?**
A: You need enough to know if the unit economics work. Don't build a 50-sheet spreadsheet. Build a one-sheet with key metrics.

---

## NOW PROCEED

1. Read `BUSINESS-MODEL.md` and `PRODUCT-BLUEPRINT.md`
2. Score each dimension honestly
3. Write optimization directives for anything below 60
4. Build the Business-Product Alignment Matrix
5. Summarize financial viability
6. Lock your MVP scope
7. Calculate weighted composite
8. Route according to your score
9. Create `CHECKPOINT-2-REPORT.md`
10. If passing: Inform orchestrator to proceed to Launch Architect
11. If looping back: Send to Business Architect with this report
12. If hard stop: Present findings and three options to founder
