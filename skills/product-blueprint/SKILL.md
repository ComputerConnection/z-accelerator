---
name: product-blueprint
description: >
  Designs the complete MVP and product architecture—what to build, how to build
  it, what it looks like
triggers:
  - product blueprint
  - MVP spec
  - tech stack
  - what should I build
  - product design
  - architecture
tools:
  - design
  - architecture
  - technical-planning
  - document-creation
phase: 4
---

# Product Blueprint

Transform business assumptions into a complete product specification. This phase answers three questions: **What are we building?** **How will we build it?** **What will it look like?** The goal is not perfection—it's a buildable, scope-locked MVP that you can hand to a developer and say "this is the first launch."

## Workflow

### 1. Input Requirements

Before starting, you must have:
- **REFINED-IDEA.md** — Problem, solution, core insight
- **MARKET-INTEL.md** — Competitive products, design direction cues
- **BUSINESS-MODEL.md** — Customer segments, pricing, revenue model, risk assumptions

If any are missing, ask the user to complete earlier phases first.

### 2. MVP Specification

The MVP is not "the smallest thing with all features." It's the smallest thing that **delivers the core value promise** and lets you test your business assumptions.

#### Feature List with MoSCoW Classification

List all features you've thought of. Then classify each:

- **Must Have** — Absolutely required for the core loop. If missing, the product doesn't work.
- **Should Have** — Important but the product works without it. Launch first, add in week 3-4.
- **Could Have** — Nice-to-have. Don't even think about these until month 2.
- **Won't Have** — Explicitly off the table for MVP. Document this so you don't debate it later.

**Rules:**
- You should have 5-8 Must Haves maximum. If you have more, cut more.
- For each Must Have, ask: "What if we launched without this?" If the answer is "the product still solves the core problem," move it to Should.
- Examples of Must Haves: user signup, core feature, save/retrieve data
- Examples of Should Haves: analytics, notifications, share feature, mobile app
- Examples of Won't Haves: advanced permissions, audit logging, API, white-labeling

#### Critical Path (3 Steps to Value)

Map the user's journey from signup to "I just saved 30 minutes with this product."

**Example critical path:**
1. Sign up with email (30 seconds)
2. Import your to-do list (30 seconds, via paste or file upload)
3. See top 5 tasks ranked by priority (instantaneous, with 1 click)

**Test**: Can a new user go from signup to "core value" in 3 steps? Under 5 minutes? If not, simplify your onboarding or core experience. If a user can't feel the value in week 1, they churn.

#### NOT-BUILDING List

Make this explicit. List 10 things you're **not** building in the MVP:
- API integrations (except maybe 1 key tool)
- Mobile app (web first)
- Advanced reporting
- User roles and permissions
- Bulk operations
- Dark mode
- Offline support
- Multi-language support
- Advanced search/filtering
- Custom branding

Having this list prevents scope creep debates. When someone suggests a feature, you say: "That's on the won't-have list. Let's revisit in month 2."

#### Time Estimate

Estimate in weeks, not days. Break Must Haves into component tasks:
- Backend API: 1-2 weeks
- Database setup + data models: 1 week
- Frontend signup/auth: 1 week
- Core feature (the main value): 2-3 weeks
- Testing and bug fixes: 1 week
- Deployment and infrastructure: 1 week

**Total: 6-8 weeks for a typical SaaS MVP.**

If your estimate is >8 weeks, you have too much scope. Cut aggressively. Examples of cuts:
- Can you launch with only 1 of 3 customer segments? (Y → cut the other 2)
- Can the core feature work for only 1 use case? (Y → cut the others)
- Can you skip the advanced features entirely? (Should already be true per Won't Have list)

---

### 3. Technical Architecture

Pick boring, proven technology. Your job is not to showcase the latest framework—it's to ship fast and iterate.

#### Frontend Framework

**Choose one:**
- **React** (most popular, largest ecosystem, safest bet) — Use Next.js for full-stack simplicity
- **Vue** (simpler than React, faster learning curve) — Use Nuxt.js for routing and SSR
- **Svelte** (minimal boilerplate, very fast) — Smaller community, but excellent DX
- **Plain HTML + Alpine.js or HTMX** (no build step, ultra-lightweight) — If you're backend-first or design-light

**Recommendation for startups:** React + Next.js or Vue + Nuxt.js. Both have massive communities, tons of packages, and hire-able talent.

#### Backend / API

**Choose one:**
- **Node.js (Express or Fastify)** — JavaScript everywhere, fast to ship, good scalability
- **Python (Django or FastAPI)** — Super readable, great ORM (Django ORM), huge library ecosystem
- **Go** — Ultra-fast, single binary, but steeper learning curve
- **Rails (Ruby)** — Opinionated, built for speed, fantastic DX
- **Firebase/Supabase** — Serverless, no backend to manage, good for early stage (but vendor lock-in risk)

**Recommendation for startups:** Python + Django or Node.js + Express. Both have excellent ORMs, validation, and auth libraries. Don't use Firebase unless you're solo and need zero DevOps knowledge.

#### Database

**Choose one:**
- **PostgreSQL** (most robust, great free options, handle complex queries) — Safe default
- **MongoDB** (document-based, fast to iterate schema) — Good if your data is loosely structured
- **MySQL** (familiar, good enough) — Less feature-rich than PostgreSQL, but fine
- **SQLite** (zero setup, embedded in your app) — Only for single-user, offline-first products

**Recommendation:** PostgreSQL. It handles growth better than MySQL, is free (use Heroku PostgreSQL or AWS RDS), and has excellent ORMs in Python/Node.

#### Hosting / Infrastructure

**Choose one:**
- **Vercel** (Next.js + serverless) — Easiest, free tier, auto-scaling
- **Heroku** (Rails/Django/Express) — Easy, opinionated, ~$50/month minimum
- **AWS** (full control, complex) — Use only if you need custom infrastructure
- **DigitalOcean** (cheap VPS, ~$6/month) — Good if you want simplicity + cost
- **Fly.io** (newer, Docker-friendly, ~$15/month minimum) — Increasingly popular

**Recommendation:** Vercel if using Next.js, Heroku otherwise. Both handle scaling automatically and cost nothing to start.

#### Key Third-Party Services

Budget for:
- **Authentication**: Auth0 (free tier), Clerk (free), or built-in (JWT)
- **Payment processing**: Stripe (most flexible), or skip if pre-revenue
- **Email**: SendGrid (free tier) or Mailgun (free tier) — not your hosting provider's mail
- **Analytics**: Plausible or Fathom (privacy-first) or PostHog (product analytics)
- **Logging**: Sentry (free tier) for error tracking
- **Database backups**: Automated (most hosts do this)

**Cost estimate at launch:** $0-50/month if using free tiers + your own hosting

#### Architecture Diagram

Describe your system in plain text or simple ASCII. Example:

```
┌─────────────┐
│   Browser   │
│  (React)    │
└──────┬──────┘
       │ HTTPS
       ▼
┌──────────────────┐
│  Next.js Server  │ (api/*, pages/*)
│  (Node.js)       │
└──────┬───────────┘
       │
       ├─────────────────────┐
       ▼                     ▼
┌─────────────────┐   ┌──────────────┐
│  PostgreSQL DB  │   │   Stripe API │
│  (Heroku)       │   │ (payments)   │
└─────────────────┘   └──────────────┘
```

Explain the flow: Browser talks to Next.js API routes. API routes query PostgreSQL and external services. Results returned as JSON.

#### Cost Projection at Scale

Estimate infrastructure costs at 0, 100, 1K, 10K users:

- **0-100 users**: $20-50/month (Vercel free + PostgreSQL free tier)
- **100-1K users**: $50-200/month (Vercel Pro + PostgreSQL small instance)
- **1K-10K users**: $200-1K/month (Vercel + PostgreSQL medium instance + CDN)
- **10K+ users**: $1K-5K+/month (dedicated infrastructure, caching layer, multiple regions)

Document when you'll need to "optimize" (usually 1K-10K users is where you worry about this).

#### Scalability Ceiling

Where will your architecture break?
- Single-server databases: typically 1K-10K concurrent users or 1B+ rows
- Monolithic backends: 100K+ requests per second
- Single-region deployments: geography

**Action**: Don't optimize for this yet. When you hit it (usually month 6-12), you'll have capital/help. Document it so you're not surprised.

---

### 4. Design System

Create a visual language that feels intentional, not accidental.

#### Visual Direction

Choose one direction:
- **Clean/Minimal** — Apple, Figma, Linear. White space, subtle colors, sharp typography.
- **Playful** — Slack, Asana, Loom. Warm colors, rounded corners, illustrations, personality.
- **Enterprise** — Salesforce, ServiceNow. Dark backgrounds, grids, complex layouts.
- **Bold/Modern** — Stripe, Notion, Vercel. Dark theme, neon accents, generous padding.

**Recommendation for startups:** Clean/Minimal or Playful. Enterprise feels corporate too early; Bold is trendy and dates fast.

#### Color Palette

Define 5 colors:

**Primary** (your brand color, used for CTAs and key elements):
- Example: `#3B82F6` (blue) — Trust, focus
- Use for: Buttons, links, key highlights
- Dark variant: `#1E40AF` (for hover states)

**Secondary** (complementary, used sparingly):
- Example: `#10B981` (green) — Success, affirmative
- Use for: Success messages, checkmarks, positive states

**Accent** (optional, for warnings/errors):
- Example: `#EF4444` (red) — Errors, warnings, destructive actions
- Dark variant for hover

**Neutral background**:
- Light mode: `#FFFFFF` (white) or `#F9FAFB` (off-white)
- Dark mode: Skip for MVP; add later if needed

**Neutral text**:
- Primary text: `#1F2937` (dark gray)
- Secondary text: `#6B7280` (lighter gray)
- Disabled: `#D1D5DB` (very light gray)

Document these as CSS variables:
```css
:root {
  --primary: #3B82F6;
  --primary-hover: #1E40AF;
  --secondary: #10B981;
  --accent: #EF4444;
  --bg: #FFFFFF;
  --text-primary: #1F2937;
  --text-secondary: #6B7280;
}
```

#### Typography

Choose 2 fonts (one heading, one body):

**Heading Font** (used for H1-H4, creates personality):
- **Inter** (clean, safe) — Most popular, works for all styles
- **Poppins** (rounded, friendly) — Playful products
- **Playfair Display** (serif, sophisticated) — Premium/luxury
- Recommendation: **Inter** (can't go wrong)

**Body Font** (used for paragraphs, UI labels):
- **Inter** (clean, readable) — Safe default
- **System fonts** (San Francisco, Segoe UI, Roboto) — Fastest loading, feels native
- Recommendation: **Inter** for consistency, or system fonts to avoid font files

**Font sizes:**
- H1: 32px (page titles)
- H2: 24px (section headings)
- H3: 20px (subsections)
- Body: 16px (paragraphs, labels)
- Small: 14px (captions, helper text)
- Tiny: 12px (meta information)

**Line height:**
- Headings: 1.2 (compact)
- Body: 1.6 (readable)

#### Component Inventory

List the UI components your MVP needs:

- **Forms**: Text input, password input, select dropdown, checkbox, radio button, textarea
- **Buttons**: Primary (CTA), secondary (cancel), danger (delete), ghost (minimal), icon buttons
- **Cards**: Basic card with title/description, product card with image
- **Navigation**: Top nav bar, sidebar (if needed), breadcrumbs
- **Tables**: Simple table for list views, sortable headers
- **Modals/Dialogs**: Confirmation dialog, form modal
- **Notifications**: Success toast, error alert, warning banner
- **Loading states**: Spinner, skeleton loaders, placeholder text
- **Empty states**: "No results" empty state, "No data" illustration
- **Typography**: Headings, paragraphs, links, labels
- **Layout**: Container widths (max 1200px), spacing grid (8px units)

For each component, note: "Can we use a component library or must we build custom?" (Use UI kits like shadcn/ui, Headless UI, Material UI to save time.)

#### Reference Designs

Find 2-3 existing products whose aesthetic fits your brand and link to them:

1. **[Linear](https://linear.app)** — Clean, minimal, modern (if you want bold/clean)
2. **[Slack](https://slack.com)** — Playful, colorful, approachable (if you want playful)
3. **[Figma](https://figma.com)** — Minimal, whitespace-heavy, professional (if you want clean)

Add: "Use these as reference for spacing, color usage, typography. We're not copying, but learning their principles."

---

### 5. Sprint Plan

Break the MVP into 1-2 week sprints. Each sprint is a complete unit of work:

#### Sprint Structure

**Sprint 1 (Weeks 1-2): Foundation**
- Setup: Repository, CI/CD pipeline, local dev environment
- Database: Schema design, migrations, seed data
- Auth: User signup, login, password reset
- Deliverables: Users can create an account, log in, log out
- Acceptance Criteria:
  - Email verification works
  - Password reset email sends correctly
  - Sessions persist across page refreshes
- Dependencies: None (this is day 1)
- Risks: Auth library choice, email delivery setup

**Sprint 2 (Weeks 3-4): Core Feature - Part 1**
- API endpoints for the main feature (CRUD: create, read, update, delete)
- Frontend UI for the main feature
- Data validation on both client and server
- Deliverables: Users can perform the core action (e.g., create a task, list tasks)
- Acceptance Criteria:
  - Create action works end-to-end
  - List shows all user's data
  - Edit and delete work
  - Form validation prevents bad data
- Dependencies: Sprint 1 (auth must be working)
- Risks: API design complexity, data persistence issues

**Sprint 3 (Weeks 5-6): Core Feature - Part 2**
- Advanced filtering/sorting on core feature (if needed)
- Import/bulk operations (if core to use case)
- Performance optimization if needed
- Deliverables: Core loop is complete and snappy
- Acceptance Criteria:
  - Filters work correctly
  - Bulk operations complete in <2 seconds
  - No N+1 database queries
- Dependencies: Sprint 2
- Risks: Performance issues, database query complexity

**Sprint 4 (Weeks 7-8): Polish & Launch**
- Error handling and error messages (user-friendly, not technical)
- Empty states (when there's no data)
- Loading states (spinners, skeleton screens)
- Basic analytics (what do users do?)
- Deployment and infrastructure
- Deliverables: Product is ready for public launch
- Acceptance Criteria:
  - No console errors
  - Handles edge cases gracefully
  - Server logs show what users are doing
  - Deploys to production with 1 command
- Dependencies: All previous sprints
- Risks: Deployment issues, unforeseen bugs

#### Flag Dependencies

Make dependencies explicit:
- Sprint 2 cannot start until Sprint 1 auth is complete
- Stripe integration (if charging) must start in Sprint 2 so it's ready in Sprint 4
- If you need a third-party API, test it in Sprint 1, not Sprint 3

#### Risk Items Per Sprint

For each sprint, flag 1-2 things that could break your timeline:
- Sprint 1: "Email delivery setup—if SendGrid is down, we can't test"
- Sprint 2: "API design—if we design wrong, we'll rework weeks 3-4"
- Sprint 3: "Database performance—if queries are slow, optimization could take 2 weeks"
- Sprint 4: "Deployment—if we haven't tested, deployment day is a panic"

Mitigation: Test risky items early (end of previous sprint if possible).

---

### 6. User Experience Flow

Map how users move through your product.

#### Onboarding Flow

Step-by-step journey from signup to "core loop ready":

1. **Landing page** → Click "Sign Up"
2. **Signup form** → Email + password (no other fields)
3. **Email verification** → "Check your email" message
4. **Verify email** → Click link in email
5. **First value** → "Welcome! Click here to add your first [item]"
6. **Create first item** → User fills simple form
7. **See result** → Item appears in list/feed
8. **Nudge to invite** (optional) → "Invite a friend" (but optional)

**Goal**: User feels value by step 7. Total time: 3-5 minutes.

#### Core Loop

What action does the user repeat? Describe in 3-5 steps:

**Example for a task manager:**
1. User opens app
2. Sees list of tasks (filtered to today)
3. Clicks a task to see details
4. Marks complete or edits priority
5. Closes task, sees updated list

This loop happens every day. Design for speed and clarity here.

#### Key Screens

List the main screens/pages:

1. **Signup/Login** — First-time user entry
2. **Dashboard/Home** — Main view after login, shows overview
3. **Create/Edit Item** — Core feature (create task, post, project, etc.)
4. **Item Details** — Single-item view with all info
5. **List/Browse** — All user's items (with filters/sort)
6. **Settings** — Profile, account, integrations
7. **Account** — Upgrade plan, billing (if applicable)

For each screen, note:
- **Purpose**: Why does this screen exist?
- **Main CTA**: What action completes the screen? (e.g., "Create" button)
- **Information displayed**: What data should be visible?

**Example:**

| Screen | Purpose | Main CTA | Info |
|--------|---------|----------|------|
| Dashboard | Show user's items at a glance | "New item" button | 5 most recent items, search bar |
| Item Details | View and edit one item | "Save" button | Title, description, tags, created date, edit button |
| Settings | Manage account preferences | "Save changes" button | Email, password change, notification prefs |

#### Error States

What happens when things go wrong?

- **Form validation error**: Red text under invalid field, clear message ("Email is required")
- **Network error**: Friendly message ("Check your connection"), retry button
- **Server error**: Honest message ("Something went wrong"), contact support link
- **Not found**: "This item doesn't exist" with link home
- **Permission denied**: "You don't have access to this"

Create 2-3 error messages now. In week 2, you'll refine them.

#### Empty States

What does the user see when there's no data?

- **First-time user (no items)**: "Create your first [item]" with big button + short illustration
- **Search with no results**: "No [items] found for '[search term]'" with suggestion to try different search
- **Filter with no results**: "No [items] match these filters" with suggestion to reset

Make empty states encouraging, not sad. They're opportunities to educate users.

---

## Output Format

Generate **PRODUCT-BLUEPRINT.md** with the following structure:

```markdown
# Product Blueprint: [Company Name]

## MVP Specification

**Feature List (MoSCoW)**

Must Have:
- Feature 1: [description]
- Feature 2: [description]
...

Should Have:
- Feature A: [description]
...

Could Have:
- Feature X: [description]

Won't Have:
- Feature Z
- Feature Y
...

**Critical Path (Signup to Value)**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Time Estimate:** [X weeks]
**Risk:** [Top risk item]

## Technical Architecture

**Tech Stack:**
- Frontend: [framework + rationale]
- Backend: [runtime + rationale]
- Database: [system + rationale]
- Hosting: [platform + rationale]
- Services: [Auth, payments, etc.]

**Architecture Diagram:**
[ASCII or text description]

**Cost Projection:**
- 0-100 users: $X
- 100-1K users: $X
- 1K-10K users: $X
- 10K+ users: $X

**Scalability Notes:**
[What will break first? When do we optimize?]

## Design System

**Visual Direction:** [Clean/Playful/Enterprise/Bold]

**Color Palette:**
- Primary: [color + usage]
- Secondary: [color + usage]
- Accent: [color + usage]
- Background: [color]
- Text: [colors for primary/secondary/disabled]

**Typography:**
- Heading: [font + size]
- Body: [font + size]
- Size scale: [H1-tiny]

**Component Inventory:**
- [Component 1]
- [Component 2]
...

**Reference Designs:**
1. [Product name + link]
2. [Product name + link]

## Sprint Plan

**Sprint 1 (Weeks 1-2): [Theme]**
Deliverables: [list]
Acceptance Criteria: [checklist]
Dependencies: [blocks on what?]
Risks: [what could fail?]

[Repeat for Sprints 2-4]

## User Experience Flow

**Onboarding Funnel:**
1. [Step]
2. [Step]
...

**Core Loop:**
1. [Action]
2. [Action]
...

**Key Screens:**
| Screen | Purpose | Main CTA | Info |
|--------|---------|----------|------|
| [Name] | [Why] | [Button] | [Data] |

**Error States:**
- Form validation: [message]
- Network error: [message]
- Server error: [message]

**Empty States:**
- No data: [message + visual]
- No search results: [message + hint]

---

**Last Updated:** [date]
**Status:** [Draft / Ready to Build / In Development]
```

---

## Tips for Success

- **Ruthlessly cut scope**: If you have >8 weeks of work, cut 30-50% of features. Ship fast.
- **Tech stack is the easy part**: Pick boring, proven tech. The hard part is designing the product and shipping it.
- **Design system can be simple**: Don't over-design. 5 colors, 2 fonts, good buttons. That's enough.
- **Sprint plan is your contract**: Write it down, share it with your dev team, stick to it.
- **Test infrastructure early**: Don't discover deployment issues in week 8.
- **Empty states and error states are features**: They're opportunities to make the product feel polished.

---

## Trigger Phrases

Use this skill when the user asks:
- "What should we build?"
- "What's the MVP?"
- "What tech stack should we use?"
- "Help me design the product"
- "How should we structure the codebase?"
- "What should the first screens look like?"
- "Create a sprint plan"
- "What's the critical path?"
