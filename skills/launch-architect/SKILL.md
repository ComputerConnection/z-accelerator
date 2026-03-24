---
name: launch-architect
description: >
  Build the complete launch package - timeline, checklists, content, pitch deck,
  and investor summary. Everything needed to go to market. Triggers - launch plan,
  launch architecture, get ready to launch, prepare for launch
---

# PHASE 5: LAUNCH ARCHITECTURE

You've passed both checkpoints. Your idea is viable. Your business model and product fit together. Now build everything needed to actually go to market.

---

## READ UPSTREAM ARTIFACTS

Read ALL previous artifacts before proceeding:
- `REFINED-IDEA.md` — Your problem and solution
- `MARKET-INTEL.md` — Competitive landscape and customer research
- `BUSINESS-MODEL.md` — Revenue model and customer acquisition strategy
- `PRODUCT-BLUEPRINT.md` — MVP features, timeline, technical architecture
- `CHECKPOINT-1-REPORT.md` — Viability assessment and optimizations applied
- `CHECKPOINT-2-REPORT.md` — Blueprint assessment and scope lock

This phase synthesizes ALL previous work into one comprehensive launch package.

---

## DELIVERABLE: LAUNCH-PACKAGE.md

Create one comprehensive markdown file with all sections below. This is your complete launch playbook.

---

## SECTION 1: LAUNCH STRATEGY

### Timeline: Week by Week

Create a 2-4 week countdown to launch. Be specific about dates and activities.

**Example structure:**
```
LAUNCH TIMELINE

Week 1: Soft Launch Infrastructure
- Monday: Deploy to production environment
- Tuesday: Enable error tracking and monitoring dashboards
- Wednesday: Soft launch to early user list (target: 50-100 people)
- Thursday: Monitor for bugs, collect feedback
- Friday: Ship critical bug fixes

Week 2: Channel Warm-Up
- Monday: Reach out to Product Hunt contacts
- Tuesday: Draft and queue Twitter/X launch thread
- Wednesday: Email outreach to beta users for testimonials
- Thursday: Record demo video for social media
- Friday: Prepare press list

Week 3: Hard Launch
- Monday: Launch on Product Hunt at 12:01 AM PT
- Tuesday: Publish "Show HN" on Hacker News
- Wednesday: Post launch Twitter thread and LinkedIn post
- Thursday: Email announcement to full subscriber list
- Friday: Monitor metrics, respond to feedback

Week 4: Post-Launch Momentum
- Focus on high-intent user onboarding
- Respond to every comment/question same-day
- Gather testimonials and case studies
- Plan v1.1 improvements based on feedback
```

### Soft Launch vs. Hard Launch

**Soft Launch** (Recommended for most startups):
- Launch to early users (50-500 people) first
- **Goal:** Validate the core product works, gather testimonials, find major bugs
- **Timeline:** 1-2 weeks before hard launch
- **Channels:** Direct email, community forums, Slack groups, direct outreach
- **Metric:** 50+ users, 10+ testimonials, <5 critical bugs
- **Why:** You fix bugs and get social proof before launching broadly

**Hard Launch**:
- Launch simultaneously to all channels at once
- **When to choose:** You've had months of beta users and are very confident
- **Why:** Creates FOMO, press coverage, community excitement
- **Risk:** More visibility = more people see bugs

**Recommendation:** Start with soft launch. If you have 50+ happy users by day 5, go hard in week 2.

### Launch Channel Ranking

Rank your launch channels by expected ROI. Template:

```
LAUNCH CHANNELS (Ranked by Expected ROI)

1. Product Hunt
   Expected traffic: 2,000-5,000 visitors
   Conversion rate estimate: 5-10%
   Outcome: 100-500 signups, possible #1 ranking
   Effort: High (need upvotes, engagement)
   When: Week 3, Thursday/Friday for best visibility

2. Hacker News
   Expected traffic: 1,000-3,000 visitors
   Conversion rate estimate: 3-8%
   Outcome: 30-240 signups, quality audience
   Effort: Medium (need good "Show HN" post)
   When: Week 3, Tuesday 9-11 AM PT

3. Twitter/X
   Expected traffic: Direct + retweets
   Conversion rate estimate: 1-3%
   Outcome: 20-100 signups, viral potential
   Effort: Medium (need strong thread)
   When: Week 3, synchronized with PH/HN

4. Targeted Email Outreach
   Expected traffic: 100-300 clicks
   Conversion rate estimate: 10-30%
   Outcome: 10-90 signups, high quality
   Effort: High (personal touches)
   When: Week 2-3, staggered

5. LinkedIn (for B2B)
   Expected traffic: 200-800 visitors
   Conversion rate estimate: 3-5%
   Outcome: 6-40 signups
   Effort: Low
   When: Week 3, same day as PH

6. Direct Communities
   Expected traffic: Depends on communities
   Conversion rate estimate: 5-15%
   Outcome: 20-100 signups, engaged users
   Effort: High (must be genuine member)
   When: Week 2, before hard launch
```

### Pre-Launch Audience Building

**2 weeks before launch:**
- Email your existing list: "Something's coming"
- Post in relevant subreddits, forums, Discord communities (authentically, not spam)
- Tag 10-20 influencers or potential champions (ask for feedback, not coverage yet)
- Share behind-the-scenes progress with audience

**1 week before launch:**
- Announce soft launch to early audience
- Ask for testimonials from beta users
- Record 30-60 second demo video
- Draft all launch copy (no publishing yet)

**Launch week:**
- Publish everything simultaneously (or staggered if launching soft → hard)
- Respond to every comment within 2 hours
- Share launch in relevant communities (authentically)
- Monitor social media and launch platforms constantly

---

## SECTION 2: LAUNCH CHECKLIST

Use this checklist to verify every aspect of your launch is ready. Mark each as **GREEN** (ready), **YELLOW** (partial), or **RED** (missing).

### Infrastructure & Technical

```
[ ] Domain
    - Domain registered and pointing to app
    - SSL certificate installed (HTTPS everywhere)
    - Status: GREEN / YELLOW / RED

[ ] Monitoring & Error Tracking
    - Error tracking service configured (Sentry, Rollbar, etc.)
    - Performance monitoring set up
    - Uptime monitoring configured (UptimeRobot, etc.)
    - Status: GREEN / YELLOW / RED

[ ] Backups & Disaster Recovery
    - Daily automated backups enabled
    - Backup tested and restorable
    - Disaster recovery plan documented
    - Status: GREEN / YELLOW / RED

[ ] CDN & Performance
    - Assets served via CDN
    - Images optimized
    - Page load time < 3 seconds (test at webpagetest.org)
    - Status: GREEN / YELLOW / RED

[ ] API Rate Limiting & DDoS Protection
    - Rate limits on API endpoints
    - DDoS protection enabled (Cloudflare, AWS Shield, etc.)
    - Status: GREEN / YELLOW / RED
```

### Analytics & Tracking

```
[ ] Core Analytics
    - Google Analytics 4 configured
    - Key events tracked: signup, activation, payment, upgrade
    - Funnels configured
    - Status: GREEN / YELLOW / RED

[ ] Conversion Funnels
    - Landing page → signup
    - Signup → activation
    - Activation → retention
    - All tracked and dashboard built
    - Status: GREEN / YELLOW / RED

[ ] Product Analytics
    - Feature usage tracked
    - User journeys mapped
    - Retention metrics defined
    - Status: GREEN / YELLOW / RED

[ ] Dashboards
    - Real-time dashboard built (for launch day)
    - Daily/weekly reporting dashboard configured
    - Status: GREEN / YELLOW / RED
```

### Legal & Compliance

```
[ ] Privacy Policy
    - Written and published
    - Covers data collection and storage
    - Links from footer on every page
    - Status: GREEN / YELLOW / RED

[ ] Terms of Service
    - Written and published
    - Covers liability and usage limits
    - Links from footer on every page
    - Status: GREEN / YELLOW / RED

[ ] Cookie Consent
    - Compliant with GDPR/CCPA
    - Banner configured
    - Only essential cookies before consent
    - Status: GREEN / YELLOW / RED

[ ] Accessibility
    - Alt text on all images
    - Color contrast meets WCAG AA
    - Keyboard navigation works
    - Status: GREEN / YELLOW / RED

[ ] Legal Entity
    - Business registered in correct jurisdiction
    - Tax documentation ready
    - Insurance configured (if needed)
    - Status: GREEN / YELLOW / RED
```

### SEO & Discovery

```
[ ] Page Titles & Meta Descriptions
    - Homepage title: < 60 characters, includes keyword
    - Meta description: < 160 characters, compelling
    - All key pages have unique titles/descriptions
    - Status: GREEN / YELLOW / RED

[ ] Open Graph Images
    - og:image on homepage (1200x630px)
    - og:title and og:description set
    - Twitter card configured
    - Status: GREEN / YELLOW / RED

[ ] Sitemap & Robots.txt
    - XML sitemap generated and submitted to Google
    - robots.txt configured
    - Submitted to Google Search Console
    - Status: GREEN / YELLOW / RED

[ ] Structured Data
    - Schema.org markup for product/organization
    - JSON-LD format
    - Status: GREEN / YELLOW / RED

[ ] Page Performance
    - Core Web Vitals (LCP, FID, CLS) optimized
    - Mobile responsive tested
    - Load time < 3 seconds on slow 4G
    - Status: GREEN / YELLOW / RED
```

### Email & Notifications

```
[ ] Transactional Emails
    - Welcome email on signup
    - Password reset email working
    - Confirmation emails (if applicable)
    - Email templates tested in all clients
    - Status: GREEN / YELLOW / RED

[ ] Email Deliverability
    - Email service configured (SendGrid, Mailgun, etc.)
    - SPF/DKIM/DMARC records set
    - Tested email delivery and spam filtering
    - Status: GREEN / YELLOW / RED

[ ] In-App Notifications
    - Confirmation messages on actions
    - Error messages clear and helpful
    - Status: GREEN / YELLOW / RED

[ ] Launch Announcement Email
    - Template drafted
    - Recipient list built
    - Ready to send (but not sent yet)
    - Status: GREEN / YELLOW / RED
```

### Payments (if applicable)

```
[ ] Payment Processing
    - Stripe/Paddle/payment processor integrated
    - Test transactions working
    - Invoice generation working
    - Status: GREEN / YELLOW / RED

[ ] Billing & Invoicing
    - Subscription billing configured
    - Invoices generated and emailed
    - Receipt visible to user
    - Status: GREEN / YELLOW / RED

[ ] Refund Policy
    - Written and published
    - Refund process documented
    - Status: GREEN / YELLOW / RED

[ ] Fraud Prevention
    - PCI compliance verified
    - 3D Secure enabled
    - Rate limiting on payment endpoints
    - Status: GREEN / YELLOW / RED
```

### Support & Resources

```
[ ] Contact Form
    - Contact form on website
    - Emails go to monitored inbox
    - Auto-response sent to user
    - Status: GREEN / YELLOW / RED

[ ] FAQ Page
    - Top 10-15 questions answered
    - Clear and helpful
    - Searchable (if possible)
    - Status: GREEN / YELLOW / RED

[ ] Documentation
    - Getting started guide written
    - Key features documented
    - Screenshots/videos included
    - Status: GREEN / YELLOW / RED

[ ] Support Response Time
    - Target response time set (e.g., 2 hours during launch)
    - Team briefed on escalation process
    - Status: GREEN / YELLOW / RED

[ ] Community Space (if applicable)
    - Discord / Slack / Forum configured
    - Moderators briefed
    - Pinned resources visible
    - Status: GREEN / YELLOW / RED
```

### Pre-Launch Verification

```
[ ] Full User Flow Test
    - Sign up as new user
    - Complete onboarding
    - Activate and use core features
    - Test all key user journeys
    - Status: GREEN / YELLOW / RED

[ ] Mobile Testing
    - Responsive design verified
    - App works on iPhone and Android
    - Touch interactions work smoothly
    - Status: GREEN / YELLOW / RED

[ ] Browser Testing
    - Works in Chrome, Firefox, Safari, Edge
    - No console errors
    - Status: GREEN / YELLOW / RED

[ ] Performance Testing
    - Load testing done (simulate launch traffic)
    - Database queries optimized
    - No N+1 queries
    - Status: GREEN / YELLOW / RED

[ ] Security Testing
    - No obvious SQL injection vulnerabilities
    - CSRF tokens present on forms
    - Sensitive data encrypted
    - Status: GREEN / YELLOW / RED
```

---

## SECTION 3: LAUNCH CONTENT PACKAGE

### Product Hunt

**Title** (60 characters max):
```
[Your product name] - [One-sentence value proposition]

Example: "Notchmeister - Screenshot annotation tool for product managers"
```

**Tagline** (60 characters max):
```
[Most compelling benefit or outcome]

Example: "Annotate screenshots 10x faster"
```

**Product Description** (500-1000 characters):
```
Write this as if explaining to a friend who's never heard of your product:
- What problem does it solve?
- Who uses it?
- What's special about it?
- Call to action: what do you want people to do?

Keep it conversational, not corporate. Use "you" not "users."
```

**Maker's First Comment** (this is critical for PH success):
```
Template:
Hey Product Hunt! I'm [Name], [brief bio]. We built [Product] because [problem statement].

For the past [timeframe], we've been [doing the hard work]. Now we're opening it up.

Key features:
• [Feature 1] - [why it matters]
• [Feature 2] - [why it matters]
• [Feature 3] - [why it matters]

[Early customer quote or metric]

We're here to answer questions all day. Ask us anything!

[Optional: discount code for PH community]
```

### Hacker News "Show HN" Post

**Title:**
```
Show HN: [Product name] – [Specific benefit or technical angle]

Examples:
- "Show HN: We built a screenshot annotation tool 10x faster than competitors"
- "Show HN: Using GPT-3 to generate product documentation automatically"
```

**Post Text:**
```
Hi HN!

We built [Product] to solve [specific problem]. The key insight was [what makes your approach different].

[Technical details or architecture if relevant - HN loves this]

We're live at [URL]. Try it and let us know what you think!

[Optional: GitHub repo link if open source]

We're the founders [names] and we're here to answer questions.
```

**What HN Likes:**
- Technical depth
- Honest about why you built it
- Not overly sales-y
- Willing to discuss tradeoffs
- Building in public

### Twitter/X Launch Thread

**Template:**
```
Tweet 1:
🚀 Shipping [Product Name] today.

We spent the last [timeframe] building [what it does].

The problem: [problem in 1 sentence]

The solution: [your solution in 1 sentence]

We'd love for you to try it 👇

[link to product]

---

Tweet 2:
For [target user], the current solution is:
• [pain point 1]
• [pain point 2]
• [pain point 3]

So we built something different.

---

Tweet 3:
[Product] lets you [key benefit] in [time it saves].

What would you do with all that extra time?

[screenshot or feature highlight]

---

Tweet 4:
Early users have [specific outcome/metric]:
• [metric 1]
• [metric 2]

Feedback from beta: [testimonial quote]

---

Tweet 5:
We're pricing it at [price] / [billing period].

[pricing explanation if needed - why this price, what's included]

[comparison to alternatives if helpful]

---

Tweet 6:
Huge thanks to [name advisors/supporters/early users] for feedback.

The journey from idea → launch took [timeframe].

Here's what we learned: [1-2 key insights]

---

Tweet 7:
If you're interested:
→ Try it free at [URL]
→ Read the docs at [URL]
→ Join our community at [URL]

We're here all day answering questions. AMA!
```

**Posting Strategy:**
- Draft all tweets in advance
- Schedule to post 1 tweet every 1-2 hours over launch day
- Pin the first tweet
- Monitor replies and respond quickly
- Retweet positive reviews/testimonials

### LinkedIn Post (for B2B)

```
Our launch today: [Product Name]

Spent the last [timeframe] talking to [target customer] about [problem].

The feedback was consistent:
"We waste [X] hours per week on [task]."
"We've tried [alternative], but it's [limitation]."

So we built [Product].

[2-3 sentence description of what it does and why it's different]

Result: Early customers are [metric/testimonial].

We're live today at [URL]. If you work in [industry/function], I'd love your feedback.

[Optional: Here's what we learned building this...]

---

Why LinkedIn for B2B:
- Your customers actually live on LinkedIn
- More professional tone
- Longer attention spans than Twitter
- Great for building credibility with enterprise buyers
```

### Email to Early Users

**Subject:** "We shipped. You get early access."

**Body:**
```
Hi [Name],

Remember when we talked about [problem statement]? We shipped a solution today.

[Product Name] is live. You get the first month free.

Try it here: [exclusive early access link]

What we built:
[3-5 bullet points of key features]

You helped shape this (your feedback about [specific thing] made us rethink [feature]). So this launch is partly yours.

We'd love to know what you think. Reply to this email.

—[Your name]

P.S. If you know anyone else struggling with [problem], forward this. Let's help them too.
```

**Key principles:**
- Personal, not corporate
- References specific feedback they gave
- Direct call to action (reply)
- Doesn't feel spammy

### 30-Second Elevator Pitch

**Script:**
```
"We built [Product Name]. It [core benefit in one sentence].

The problem: [Problem in simple language].

We're different because [One specific differentiator].

Try it at [URL]."

Practice until it feels natural. Not robotic.
```

### 60-Second Demo Script

**What to show and say:**

```
Intro (10 seconds):
"This is [Product]. In 60 seconds, I'm going to show you how it saves [job title] 10 hours a week."

Demo Part 1 (20 seconds):
"First, you [action 1]. Then, you [action 2]. That's it. You just [key outcome]."
[Show the core workflow on screen]

Demo Part 2 (20 seconds):
"Most tools require [pain point of competitors]. We did it differently."
[Show your differentiator]

Demo Part 3 (10 seconds):
"You can start for free today at [URL]. No credit card required."

Outro (5 seconds):
"Questions? Come find me."
```

**Recording tips:**
- Use a clean desktop (hide clutter)
- Zoom in so text is readable
- Speak clearly and slowly
- No background music (it dates quickly)
- One take is fine (authenticity beats polish)
- Max 90 seconds total

---

## SECTION 4: PITCH DECK OUTLINE

Create a 10-12 slide narrative arc. This is for investors, partners, or anyone who needs to understand your entire vision.

### Slide 1: Title Slide
- Company name / product name
- Tagline / one-sentence value prop
- Your name and title
- Date
- "We're hiring" (if true)

### Slide 2: The Problem
- Show the problem, not the solution yet
- Data: "X% of [target customer] report [problem]"
- Quote from a real customer about the pain
- Make it emotionally resonant

### Slide 3: Problem Evidence
- Real data from your market research
- Customer quotes
- Show that people actively care about this
- Alternative solutions they're using (proving the market exists)

### Slide 4: Your Solution
- One clear sentence: "We built X to solve Y"
- Show a screenshot of your product
- Highlight the key differentiator
- Keep it simple

### Slide 5: Why Now / Timing Thesis
- What changed that makes this solvable NOW?
- Technology matured? Market ready? Regulation shifted?
- Why not 2 years ago? Why not in 2 years?
- Show the timing catalyst

### Slide 6: How It's Different / Competitive Positioning
- Compare 3-5 alternatives
- Show your differentiator clearly
- Why can't incumbents do this?
- Why you win

### Slide 7: Business Model
- How do you make money?
- Customer segments and pricing
- Unit economics snapshot (LTV, CAC, payback)
- Revenue projections (12-month)

### Slide 8: Market Opportunity
- Total addressable market (TAM)
- Serviceable addressable market (SAM)
- Your Year 1-3 target market share
- Why this is a $100M+ opportunity

### Slide 9: Traction & Social Proof
- Beta users/signups (if you have them)
- Customer testimonials
- Revenue or growth metrics
- Press mentions or community validation

### Slide 10: The Team
- Founder bios: experience, why you?
- Why are you uniquely capable of building this?
- Advisors / key hires
- What you're still hiring for

### Slide 11: The Ask
- How much money are you raising?
- What's it for? (engineering, sales, product, etc.)
- How long will it last?
- What's the next milestone?

### Slide 12: Vision / 10-Year Goal
- Where is this headed?
- What does the future look like if you win?
- Make it inspiring
- Close with a call to action

**Key principles:**
- One idea per slide
- Use visuals, not bullet points
- Tell a story (problem → evidence → solution → why now → why you)
- Make numbers visible
- Practice the narrative until it flows naturally

---

## SECTION 5: INVESTOR-READY SUMMARY

### One-Page Executive Summary

**Format: 1 page, 10-point font, 1-inch margins**

```
Company: [Name]
Founded: [Month, Year]
Founders: [Names and titles]
Location: [City, State]

ONE-SENTENCE PITCH:
[Your tagline / value proposition]

THE PROBLEM:
[Problem statement in 2-3 sentences with data]

THE SOLUTION:
[What you built, how it's different, in 2-3 sentences]

THE MARKET:
[TAM, SAM, why it matters, with 1-2 data points]

THE BUSINESS MODEL:
[How you make money, pricing, unit economics]

TRACTION:
[Users, revenue, testimonials, or validation evidence]

THE TEAM:
[Brief bio of each founder - experience, why they're uniquely capable]

THE ASK:
[Funding amount, use of funds, timeline]

NEXT MILESTONE:
[What you'll accomplish with this funding]

www.yourcompany.com | [email] | [phone]
```

### Key Metrics for Investors

```
UNIT ECONOMICS:
- Customer Acquisition Cost (CAC): $[X]
- Customer Lifetime Value (LTV): $[X]
- LTV:CAC Ratio: [X]:1
- Payback Period: [X] months
- Gross Margin: [X]%

TRACTION METRICS:
- Users/Customers: [X]
- Monthly Active Users: [X]
- Retention Rate (Day 30): [X]%
- Month-over-Month Growth: [X]%
- Revenue/ARR: $[X]

FINANCIAL RUNWAY:
- Current Runway: [X] months
- Monthly Burn Rate: $[X]
- Break-Even Timeline: [X] months
```

### Competitive Positioning Statement

**Template:**
```
[Your Company] is the only [category] that [unique approach] for [target customer].

Unlike [Competitor 1], we [key difference 1].
Unlike [Competitor 2], we [key difference 2].

We win because [defensible advantage].

Examples:
- "Notchmeister is the only screenshot annotation tool that uses AI to auto-fill metadata, making annotations 10x faster for product managers."
- "Acmecorp is the only B2B SaaS compliance platform built by engineers who've worked inside regulators, so we understand what they actually need."
```

### Investor FAQ: Top 10 Questions & Answers

Prepare answers for these likely questions:

```
1. Why now? Why is this solvable today and not 2 years ago?
   Answer: [Your timing thesis with data]

2. Who's your customer and how many are there?
   Answer: [Specific customer segment, total addressable market]

3. How do you make money?
   Answer: [Pricing, unit economics, path to profitability]

4. Who are your competitors and why do you win?
   Answer: [Top 3 competitors, your specific differentiators]

5. What's your customer acquisition strategy?
   Answer: [Specific channels, expected CAC, proof of concept]

6. What's your go-to-market plan?
   Answer: [Launch strategy, first 6 months roadmap]

7. What's your team's relevant experience?
   Answer: [Why each founder is uniquely capable]

8. What's the biggest risk you face?
   Answer: [Be honest, show how you mitigate it]

9. What's the minimum revenue/milestone you need to hit to be successful?
   Answer: [Specific number + timeline]

10. How is this venture-scale (large exit potential)?
    Answer: [Path to $100M+ opportunity, what success looks like]
```

---

## SECTION 6: ORCHESTRATOR CHECKLIST

Before declaring launch readiness, verify:

```
☐ All upstream artifacts read and synthesized
☐ Launch timeline created (week-by-week)
☐ Soft vs. hard launch decision made
☐ All launch channels ranked
☐ All checklist items rated (GREEN/YELLOW/RED)
☐ Critical RED items have remediation plan
☐ Launch copy written for all channels
☐ Pitch deck completed
☐ Investor-ready summary completed
☐ Investor FAQ completed
☐ Founder prepared to ship
```

---

## FINAL NOTES

**Launch is the beginning, not the end.** Your job now:

1. **Ship cleanly.** No major bugs on day 1.
2. **Be available.** Respond to every comment and message personally.
3. **Gather data.** Track metrics obsessively. What's working? What's not?
4. **Listen.** Your first 100 users will tell you everything you need to know about what to build next.
5. **Ship v1.1 in week 2.** Don't try to fix everything at once, but fix the top 3 issues immediately.

**You're ready. Go ship.**
