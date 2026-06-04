> **Note:** This repository contains Anthropic's implementation of skills for Claude. For information about the Agent Skills standard, see [agentskills.io](http://agentskills.io).

# Skills
Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks. Skills teach Claude how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

For more information, check out:
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Equipping agents for the real world with Agent Skills](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

# About This Repository

This repository contains skills that demonstrate what's possible with Claude's skills system. These skills range from creative applications (art, music, design) to technical tasks (testing web apps, MCP server generation) to enterprise workflows (communications, branding, etc.).

Each skill is self-contained in its own folder with a `SKILL.md` file containing the instructions and metadata that Claude uses. Browse through these skills to get inspiration for your own skills or to understand different patterns and approaches.

Many skills in this repo are open source (Apache 2.0). We've also included the document creation & editing skills that power [Claude's document capabilities](https://www.anthropic.com/news/create-files) under the hood in the [`skills/docx`](./skills/docx), [`skills/pdf`](./skills/pdf), [`skills/pptx`](./skills/pptx), and [`skills/xlsx`](./skills/xlsx) subfolders. These are source-available, not open source, but we wanted to share these with developers as a reference for more complex skills that are actively used in a production AI application.

## Disclaimer

**These skills are provided for demonstration and educational purposes only.** While some of these capabilities may be available in Claude, the implementations and behaviors you receive from Claude may differ from what is shown in these skills. These skills are meant to illustrate patterns and possibilities. Always test skills thoroughly in your own environment before relying on them for critical tasks.

# Skill Sets
- [./skills](./skills): Skill examples for Creative & Design, Development & Technical, Enterprise & Communication, and Document Skills
- [./spec](./spec): The Agent Skills specification
- [./template](./template): Skill template

# Try in Claude Code, Claude.ai, and the API

## Claude Code
You can register this repository as a Claude Code Plugin marketplace by running the following command in Claude Code:
```
/plugin marketplace add anthropics/skills
```

Then, to install a specific set of skills:
1. Select `Browse and install plugins`
2. Select `anthropic-agent-skills`
3. Select `document-skills` or `example-skills`
4. Select `Install now`

Alternatively, directly install either Plugin via:
```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

After installing the plugin, you can use the skill by just mentioning it. For instance, if you install the `document-skills` plugin from the marketplace, you can ask Claude Code to do something like: "Use the PDF skill to extract the form fields from `path/to/some-file.pdf`"

## Claude.ai

These example skills are all already available to paid plans in Claude.ai. 

To use any skill from this repository or upload custom skills, follow the instructions in [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b).

## Claude API

You can use Anthropic's pre-built skills, and upload custom skills, via the Claude API. See the [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) for more.

# Creating a Basic Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions. You can use the **template-skill** in this repository as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

The frontmatter requires only two fields:
- `name` - A unique identifier for your skill (lowercase, hyphens for spaces)
- `description` - A complete description of what the skill does and when to use it

The markdown content below contains the instructions, examples, and guidelines that Claude will follow. For more details, see [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills).

# Partner Skills

Skills are a great way to teach Claude how to get better at using specific pieces of software. As we see awesome example skills from partners, we may highlight some of them here:

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)
meUus
Connecting Everything
MASTER FOUNDATION DOCUMENT
Complete Architecture, Vision, Product & Build Specifications

Founder	Md. Mahady Hasan (Ruju)
Organization	meUus & aLive Bangladesh
Location	House-234, Barek Molla Road, Mirpur-2, Dhaka-1216, Bangladesh
Launch Date	July 21, 2026
Domain	meuus.org
Version	Final Unified — May 2026
Status	Active Development — Founding Phase Open

"Consistent, Honest Action Over Perfection. Always."

Alhamdulillah. InShaAllah.
 
━━━  SECTION 1 — WHAT meUus IS  ━━━

1. What meUus Is
1.1 The One-Line Truth
"meUus is not a website, app, course platform, social network, or chatbot. It is a complete Human Operating System for future generations."
1.2 The Problem meUus Solves
Most systems in Bangladesh address one slice of a problem that is actually a whole:

What Exists Today
•	Education — teaches knowledge, ignores application
•	Therapy — addresses emotions, ignores economics
•	Career platforms — focus on jobs, ignore human readiness
•	Legal aid — addresses rights, ignores root causes
•	Social media — connects people, provides no guidance
•	Productivity apps — task management without life context	What meUus Does
•	Understands the whole person, not the visible symptom
•	Connects knowledge, action, support, and opportunity
•	Provides structured assessment before guidance
•	Tracks real-life execution, not just intentions
•	Builds economic infrastructure around human development
•	Operates permanently — not as a project but an institution

1.3 Core Philosophy
"Every human being has value. But many struggle because they lack understanding of themselves, structure, guidance, support, and opportunity. meUus attempts to connect everything."
The name meUus encodes the entire philosophy:
•	me — the individual. The starting point. The person with their specific history, pain, and potential.
•	Us — the collective. The destination. A healed society is made of healed individuals. There is no other way.

1.4 Non-Negotiable Principles
These principles govern every decision meUus makes:
1.	Radical transparency — document successes and failures openly rather than polishing over them
2.	Honest assessment over false reassurance — never tell people what they want to hear
3.	Whole-human understanding — emotional, practical, spiritual, legal, and social realities are all connected
4.	Permanent institution — structured as Waqf, cannot be sold, designed to outlast its founder
5.	Islamic values as foundation — dignity (karamah), responsibility (amanah), truth (haqq)
6.	Consistent action over perfection — build, document, improve, repeat
 
━━━  SECTION 2 — WHY meUus EXISTS NOW  ━━━

2. Bangladesh's Reality — Why meUus Exists Now
2.1 The Four National Crises
Bangladesh in 2026 faces four simultaneous crises, each feeding the others. meUus was designed to address all four — not one at a time, but as the interconnected system they actually are.

Drug Crisis	Yaba and other substances have devastated entire communities. Official estimates suggest 7+ million regular users. Punitive-only responses have failed comprehensively. Recovery-based, community-embedded approaches are the only evidence-based solution. Drug Buster pillar addresses this.
Family Breakdown	Divorce rates rising. Domestic violence underreported. The family unit — Bangladesh's primary social safety net — is fracturing under economic and social pressure. Family Harmony pillar addresses this.
Youth Unemployment	~4 million graduates per year; the formal economy cannot absorb them. A generation of educated, frustrated young people who have been promised a future the system cannot deliver. Unemployment Buster pillar addresses this.
Spiritual Emptiness	The least discussed but most pervasive crisis. Existing institutions — traditional religious education, imported movements, secular NGOs — all inadequate. meUus honors spiritual reality in everything it does without becoming a religious organization.

2.2 The Historical Window
The 2024 student uprising swept Sheikh Hasina from power after 15 years. This was the most significant political event in Bangladesh since 1971. It created a window for genuine institutional alternatives.
Bangladesh in 2026 is at an inflection point. The old political arrangements have been disrupted. A new generation will not accept the inherited order. Technology has lowered barriers to organizing and serving at scale. This convergence of conditions will not last forever.
meUus is designed to walk through this window before it closes.

2.3 The Root Problem
Every crisis in Bangladesh shares a common root: the absence of institutions that put human beings first. Not votes. Not profit. Not ideology. Human beings.
What Bangladesh has rarely had is leadership that begins with the question: what does this specific person need to live a dignified life? That question is the meUus question.
 
━━━  SECTION 3 — SYSTEM ARCHITECTURE  ━━━

3. System Architecture — The Five Layers
3.1 The Grand Structure
meUus operates as two major worlds connected by a shared intelligence layer:

meUus Soul — Knowledge World
•	Learning and structured education
•	Seerah and faith studies
•	Emotional intelligence development
•	Professional skills (IT, sales, law, language)
•	Free, publicly accessible, no login required
•	8 pillars of wisdom content	meUus Ecosystem — Action World
•	Real-life problem solving and interventions
•	9 service pillars (legal, employment, mental health...)
•	Case management and follow-through
•	Community and economic empowerment
•	DLAS-powered personalized guidance
•	meYoo Life Intelligence Companion

3.2 The Five Core Layers
Layer 1 — Identity Layer
Foundation of the ecosystem. Establishes who the person is before any guidance is provided.
•	Authentication (Supabase Auth — Email OTP, Magic Links, OAuth)
•	User profiles with life state tracking
•	Role system (user, admin, case manager, pillar lead)
•	Membership status (free, founding member, premium)
•	Life journey tracking over time

Layer 2 — Intelligence Layer (DLAS Core)
The brain of the ecosystem. The Deep Life Assessment System sits at the center.
•	Multi-level assessment engine (Zero through Pro)
•	Multi-agent AI scoring and analysis
•	Behavioral prediction and pattern detection
•	Risk monitoring across 4 dimensions
•	Output: personalized insights, structured guidance, life plan

Layer 3 — Action Layer
Understanding alone changes nothing. This layer converts insight into implementation.
•	Personalized task generation from DLAS scores
•	Weekly plans with habit-building structure
•	Progress monitoring and milestone system
•	Accountability frameworks and check-ins
•	meYoo companion driving execution

Layer 4 — Ecosystem Layer
No person grows alone. This layer connects people to real-world support systems.
•	9 service pillars (legal, business, employment, mental health, drug recovery, family, environment, ideas, community)
•	Case management system
•	Partner and referral network
•	Professional service delivery

Layer 5 — Economic Layer
A sustainable ecosystem requires economic infrastructure.
•	21raWHox — flagship premium knowledge product
•	Service marketplace
•	Digital product library
•	Partner network and affiliate systems
•	Community funding models

3.3 Complete App Route Structure
The full application route map:

/app structure:
/welcome — Entry point and brand introduction
/home — Knowledge Hub (meUus Soul)
/services — Services Hub overview
/dashboard/overview — Personalized user dashboard
/dashboard/assessment — DLAS interface
/dashboard/tasks — Action plan management
/dashboard/progress — Life metrics tracking
/dashboard/ai-guide — meYoo companion interface
/dashboard/profile — User profile management
/dashboard/ecosystem — Connected service access
/pillars/[slug] — Individual pillar pages (x9)
/21raWHox — Premium knowledge product
/join — Pre-founding application
/admin/users — User management
/admin/scores — DLAS score review
/admin/analytics — Impact metrics
/admin/ai-control — AI system management
/api/auth — Authentication endpoints
/api/assessment — DLAS data endpoints
/api/ai — meYoo and AI endpoints
/api/tasks — Task management endpoints
/api/purchase — 21raWHox purchase endpoints
 
━━━  SECTION 4 — DEEP LIFE ASSESSMENT SYSTEM (DLAS)  ━━━

4. Deep Life Assessment System (DLAS)
4.1 What DLAS Is
DLAS is the intelligence core of meUus. It is not a diagnostic tool. It is not a questionnaire. It is a structured, progressive system for understanding who a person genuinely is — so that guidance can be genuinely useful.
Most assessment systems categorize people quickly. They ask what problem you have and direct you to the nearest available solution. DLAS asks who you are first, and builds the picture of what you need from there.
"Its purpose is not diagnosis. Its purpose is understanding."

4.2 The Four Assessment Levels
Level	Questions	Purpose
Zero	21	Entry Truth — Initial contact, primary presenting need, basic profile
Basic	50	Current Life — Daily circumstances, recent history, key relationships, immediate challenges
Advanced	75	Deep Patterns — History, beliefs, emotional landscape, root causes behind presenting problems
Pro	100	Full Human Mapping — Complete biographical, psychological, spiritual, and systemic analysis

4.3 Five-Dimensional Human Mapping
DLAS understands every person across five dimensions:

Past	What shaped the person — family of origin, formative experiences, traumas, significant relationships, the story they carry about who they are
Present	Current reality — where they live, how they work, who they are with, what they are managing day to day, what is working and what is not
Future	Where they are headed — stated goals, unstated hopes, fears about what comes next, vision of a good life
Emotional	What they feel — emotional patterns, triggers, capacity for connection, relationship with their own inner life
Spiritual	What they believe — values, sense of meaning and purpose, relationship with faith, what they consider sacred

4.4 Four-Layer Analysis Framework
For every significant life event or challenge a person presents, DLAS applies four analysis layers:

Facts	What objectively happened. Stripped of interpretation. Events, circumstances, documented realities.
Feelings	What the person emotionally experienced in relation to those facts. Pain, joy, fear, shame, anger.
Meaning	What the person concluded about themselves, others, or the world as a result. This is the layer most interventions miss.
Impact	How those conclusions are shaping current behavior, relationships, and choices. Change the meaning, and behavior changes naturally.

4.5 Eight Scoring Dimensions
The AI system evaluates these dimensions from DLAS responses to generate scores and guidance:

Dimension	What It Measures
Mental Stability	Anxiety levels, cognitive clarity, trauma indicators, crisis risk
Direction Clarity	Goal definition, decision-making confidence, life purpose orientation
Financial Condition	Income stability, debt load, economic pressure, survival stress
Emotional Health	Self-awareness, emotional regulation, grief processing, relational capacity
Discipline & Execution	Habit consistency, follow-through rate, self-management
Spiritual State	Faith alignment, value coherence, meaning and purpose grounding
Risk Level	Addiction, legal, violence, self-harm, and environmental risk indicators
Execution Power	Energy, resourcefulness, initiative, and resilience

4.6 Sample Score Output
EXAMPLE DLAS OUTPUT
DLAS Score: 42/100 — Risk Level: HIGH
Current State: Confused | Emotionally unstable | No direction
Plan: 7-day reset → 30-day structure → 90-day transformation
Next actions generated and assigned to dashboard

4.7 Risk Monitoring
DLAS includes continuous risk monitoring across four dimensions, with flags that trigger escalation protocols:
•	Mental health risk — depression, anxiety, trauma response, suicidal ideation, psychosis indicators
•	Addiction risk — current substance use, patterns, triggers, relapse indicators
•	Financial risk — debt, instability, economic abuse, poverty traps
•	Social risk — isolation, abusive relationships, community breakdown, legal exposure
 
━━━  SECTION 5 — meYoo: LIFE INTELLIGENCE COMPANION  ━━━

5. meYoo — Life Intelligence Companion
5.1 What meYoo Is
meYoo is not a chatbot. It is not an assistant. It is a Life Intelligence Companion — a system that continuously learns from DLAS results, progress tracking, and behavioral patterns to generate contextual, personalized guidance.
"meYoo exists to understand, not to respond. It guides, not entertains."

5.2 How meYoo Thinks — Multi-Agent Architecture
meYoo's reasoning is structured as five specialized intelligence agents working together:

Agent	Function
Emotional Analyst	Understands emotional states, stress patterns, and psychological load. Ensures guidance doesn't overwhelm.
Strategic Planner	Creates realistic, sequenced plans based on the person's actual capacity and resources. No fantasy plans.
Risk Monitor	Continuously scans for warning signs across mental, financial, addiction, and social risk dimensions.
Ethical Compass	Ensures all guidance aligns with Islamic values, human dignity, and cultural context. Never compromises on integrity.
Execution Coach	Focuses entirely on action and accountability. Converts plans into specific, measurable, time-bound next steps.

5.3 meYoo Input Sources
•	DLAS assessment responses and scores (all levels completed)
•	Task completion rates and behavioral patterns
•	Progress tracking data over time
•	User-initiated conversations (open questions, check-ins)
•	Ecosystem service records (cases opened, outcomes tracked)

5.4 meYoo Output Format
meYoo generates unified recommendations that combine insight with action:
SAMPLE OUTPUT FORMAT
YOU ARE STUCK BECAUSE:
→ No clear direction
→ Emotional pressure building without outlet
→ Environment creating friction, not support
YOUR NEXT 7 DAYS:
1. Wake at 7:00 AM — no exceptions
2. Walk 20 minutes every morning — minimum
3. Call one trusted person this week
4. Apply to 3 jobs before Friday
5. Read 15 minutes of Quran before sleeping


5.5 meYoo UI Behavior
•	Global launcher — fixed bottom-right corner, always visible on dashboard
•	Opens as a side panel, not a full-page interrupt
•	No AI during early Phase 1 — placeholder panel with manual check-in form
•	Phase 2 activation — OpenAI + Claude API integration with full multi-agent logic
•	Conversation history stored in ai_logs table for continuity
 
━━━  SECTION 6 — THE NINE SERVICE PILLARS  ━━━

6. The Nine Service Pillars
6.1 Overview
The nine pillars are the real-world execution engine of meUus. They are not nine separate organizations — they are nine expressions of one underlying commitment: to see and serve the whole person.
Each pillar ultimately operates as an independent system while remaining connected to the larger ecosystem through shared DLAS data, case management, and meYoo integration.

#	Pillar	Lead	Status	Core Services
01	Legal Hub	Md. Alim Hossen (ITP)	Active	Legal access, business registration, compliance, document preparation
02	Business Hub	Core Team	Building	Business planning, market research, financial guidance, operational mentorship
03	Unemployment Buster	Md. Shamsul Islam Shawon	Active	Job placement, skills training, CV prep, interview coaching
04	Mind Beautifier	TBD	Building	Mental health assessment, counseling, group therapy, crisis support
05	Drug Buster	TBD	Building	Addiction assessment, recovery planning, family counseling, relapse prevention
06	Family Harmony	TBD	Building	Marriage counseling, parenting guidance, mediation, elder care
07	Green Solutions	Md. Assib	Active	Sustainable agriculture, greenhouse farming, agri-tech, environmental education
08	Idea Lab	TBD	Building	Idea validation, business model dev, prototype support, gate reviews
09	aLive Bangladesh	Ruju & Core Team	Active	Community outreach, public advocacy, partner network, impact documentation

6.2 Pillar Detail — Legal Hub (01)
ACTIVE | LEAD: MD. ALIM HOSSEN (CERTIFIED ITP)
The Legal Hub provides accessible legal services, business registration guidance, compliance support, and structural planning for individuals and micro-enterprises.
Bangladesh's legal system is built on a colonial foundation designed to control a subject population, not serve a free one. Most Bangladeshis never seek legal redress because the system is physically, linguistically, financially, and culturally inaccessible. Legal Hub begins the decolonization — not by rewriting legislation, but by building the human infrastructure that allows ordinary people to understand and use the law.
Services:
•	Business registration & formation — RJSC filing, company structure, incorporation
•	Compliance & documentation — tax returns, labor compliance, contract drafting
•	Legal consultation — contracts, agreements, intellectual property, business structure
•	Document preparation — service agreements, employment contracts, NDAs
Pricing:
•	Business Registration: BDT 5,000–15,000
•	Compliance Support: BDT 2,000–5,000/month
•	Legal Consultation: BDT 1,000/hour

6.3 Pillar Detail — Unemployment Buster (03)
ACTIVE | LEAD: MD. SHAMSUL ISLAM SHAWON (DOMINANT INTERNATIONAL)
Bangladesh produces approximately 4 million graduates per year. The formal economy absorbs a fraction of them. Unemployment Buster addresses the deficit of mentorship, skills-matching, market access, and organizational support that turns potential into productivity.
Services:
•	Job placement and employer network connections
•	Skills gap assessment and targeted training programs
•	CV preparation and professional profile development
•	Interview coaching and employer relationship building
•	Overseas placement support (ethical, vetted opportunities)

6.4 Pillar Detail — Green Solutions (07)
ACTIVE | LEAD: MD. ASSIB
Operating greenhouse farming currently. Sustainable agriculture, agri-tech innovation, and environmental education for Bangladesh's rural and semi-urban communities.
Services:
•	Greenhouse setup and agricultural innovation
•	Sustainable farming techniques and training
•	Agri-tech education and implementation support
•	Environmental sustainability programs

6.5 Pillar Detail — Mind Beautifier (04)
BUILDING | LEAD: TBD
Mental health assessment, counseling, group therapy, and crisis support. Bangladesh's mental health system is severely under-resourced. Mind Beautifier uses DLAS risk monitoring to identify those who need support before crisis occurs.

6.6 Pillar Detail — Drug Buster (05)
BUILDING | LEAD: TBD
Recovery-based, community-embedded, dignity-preserving addiction support. The punitive approach has failed. Addiction assessment, recovery planning, family counseling, and relapse prevention built on evidence-based practice.

6.7 Pillar Detail — Family Harmony (06)
BUILDING | LEAD: TBD
Marriage counseling, parenting guidance, family mediation, and elder care support. The Bangladeshi family — historically the primary social safety net — is under severe stress. Family Harmony addresses the deficit of relational competence: the ability to communicate, negotiate, repair, and sustain.

6.8 Pillar Detail — Business Hub (02)
BUILDING | LEAD: CORE TEAM
Entrepreneurship and enterprise development. Business model design, market research, financial planning, operational strategy, and sales and growth guidance. Turns ideas into sustainable businesses.

6.9 Pillar Detail — Idea Lab (08)
BUILDING | LEAD: TBD
Idea validation, business model development, prototype support, and gate reviews. For creative entrepreneurs, students, and tech innovators who need structured support turning ideas into viable ventures.

6.10 Pillar Detail — aLive Bangladesh (09)
ACTIVE | LEAD: RUJU & CORE TEAM
The national-level social transformation arm and public-facing community mission. aLive Bangladesh bridges the gap between meUus services and grassroots community impact. Community outreach, public advocacy, partner network building, transparent impact documentation.
 
━━━  SECTION 7 — TECHNOLOGY FOUNDATION  ━━━

7. Technology Foundation
7.1 Complete Tech Stack
Layer	Technology	Purpose
Frontend	React 18 + TypeScript	Component UI framework
Styling	Tailwind CSS	Utility-first CSS
Routing	React Router v6	Client-side navigation
Backend	Supabase (PostgreSQL)	Database + auth + real-time
Authentication	Email OTP, Magic Links, OAuth	Supabase Auth
AI Layer	OpenAI API + Claude API	DLAS reports, meYoo
Hosting	Vercel	Frontend deployment
DNS/CDN	Cloudflare	meuus.org domain + DDoS protection
Version Control	GitHub	Repository + CI/CD
Security	Row Level Security, Role-Based Access	Supabase RLS

7.2 System Architecture Diagram
DATA FLOW
User Visits meuus.org → Cloudflare DNS → Vercel Hosting → React Frontend → Supabase Backend → PostgreSQL Database → AI Layer (OpenAI + Claude)

User Action Flow:
Signup → Profile Created → DLAS Started → AI Analysis → Dashboard Activated → Tasks Generated → Progress Tracked → meYoo Active

7.3 Complete Database Schema
Table	Key Fields	Purpose
applications	id, name, email, phone, role, message, status, created_at	Pre-founding role applications
users	id (auth.uid), email, created_at	Supabase auth users
profiles	id, user_id, name, phone, role, membership_status, life_state, created_at	User identity & state
assessments	id, client_id, level (0–3), responses (JSONB), scores (JSONB), risk_flags (JSONB), completed_at	DLAS assessment results
tasks	id, profile_id, title, description, due_date, status, category, created_at	Action plan tasks
progress	id, profile_id, dimension, score, date, notes	Progress tracking over time
cases	id, client_id, pillar_id, status, case_manager_id, notes, created_at	Service pillar case management
actions	id, case_id, title, description, due_date, status, assigned_to	Case-level weekly tasks
ai_logs	id, profile_id, session_type, input_summary, output_summary, created_at	meYoo interaction log
team_members	id, name, role, pillar_id, email, phone, status	Internal team registry
purchases	id, profile_id, product_id, amount, currency, status, created_at	21raWHox & marketplace

7.4 Security Architecture
•	Row Level Security (RLS) — users can only access their own data
•	Role-Based Access Control — user, admin, case_manager, pillar_lead
•	Audit Logging — all sensitive data access logged
•	Consent Tracking — explicit consent recorded before assessment data stored
•	Encrypted Storage — sensitive fields encrypted at rest
•	HTTPS enforced — Cloudflare SSL termination

7.5 Built Components Inventory
The following components have been built and are ready to deploy:

App.tsx	Main application entry point — routing for all 9 pages, dark theme wrapper
Navigation.tsx	Sticky header — desktop menu, mobile hamburger, live countdown chip, Join button
CountdownTimer.tsx	Live countdown to July 21, 2026 — updates every second
Home.tsx	Complete homepage — hero, 3 vision hubs, 8 roles, manifesto section
Join.tsx	Application form — role selection, Supabase-ready form, submission confirmation
data/pillars.ts	All 9 pillars — name, slug, description, leader, services, status, colors
data/roles.ts	All 8 founding roles — urgency, responsibilities, benefits, timeline
PillarDetail.jsx	Full pillar detail page — hero, overview, services, process steps, pricing, CTA
meUus_PROLOGUE.html	Book prologue HTML — standalone page for The Book meUus
meUus_Soul.html	Soul landing page — Knowledge Hub, 8 pillars of wisdom
meUus_Global_Ultimate.html	Global interactive app — AI chat per pillar, curriculum generator, full knowledge hub
 
━━━  SECTION 8 — DEPLOYMENT GUIDE  ━━━

8. Deployment Guide
8.1 One-Time Account Setup (Free)
7.	GitHub — github.com (version control and CI/CD)
8.	Supabase — supabase.com (backend, database, auth)
9.	Vercel — vercel.com (frontend hosting)
10.	Cloudflare — cloudflare.com (DNS for meuus.org — already configured)
11.	OpenAI — platform.openai.com (AI for DLAS reports and meYoo)

8.2 Local Development Setup
TERMINAL COMMANDS
npm create vite@latest meuus -- --template react-ts
cd meuus && npm install
npm install react-router-dom @supabase/supabase-js
npm run dev   # Opens at http://localhost:5173

8.3 Supabase Setup
12.	Create project named 'meUus-Founding', Region: Singapore
13.	Run the full database schema from Section 7.3
14.	Enable Row Level Security on all tables
15.	Copy API keys: SUPABASE_URL and SUPABASE_ANON_KEY
16.	Create .env file with these variables

8.4 Vercel Deployment
COMMANDS
npm run build
vercel --prod   # OR connect GitHub repo in Vercel dashboard

After deployment: Add meuus.org in Vercel → Update Cloudflare DNS CNAME to cname.vercel-dns.com → Wait 24 hours for propagation → SSL automatic.

8.5 4-Week Launch Timeline

Week 1	Local setup — create accounts, scaffold React project, copy all files, run npm dev locally
Week 2	Backend — create Supabase tables, connect Join form, test submissions, push to GitHub
Week 3	Deployment — Vercel deploy, connect domain, DNS propagation, SSL verification
Week 4	Final polish — DLAS Zero integration, dashboard basics, team onboarding, launch readiness check
July 21	PUBLIC LAUNCH — meuus.org goes live, founding member applications open
 
━━━  SECTION 9 — FOUNDING ROLES & TEAM  ━━━

9. Founding Roles & Current Team
9.1 The 8 Pre-Founding Roles (Open Until July 21, 2026)
Role	Urgency	Commitment	What You Bring
Co-Founder	MOST URGENT	Full-time, long-term	Co-founder equity & title, shape strategy and culture, lead a major pillar
Execution Partner	URGENT	Part-time or full-time	Drive weekly delivery, coordinate between pillars, equity or honorarium
Investor	OPEN	Pre-seed commitment	$10,000–50,000 USD, board observer seat, quarterly reporting, network access
Founding Member	OPEN	Light, self-paced	Among first 500, permanent badge, direct product input, lifetime access
Core Team	OPEN	10–20 hrs/week+	Engineers, designers, writers, counselors, operators — founding team status
Advisor	ROLLING	1–2 hrs/month	Domain experts (law, finance, tech, health), symbolic equity, impact multiplier
Volunteer	ROLLING	Flexible	Events, translation, outreach, documentation — certificate & recognition
Campus Ambassador	OPEN	1 semester minimum	University students, campus chapters, monthly workshops, stipend ৳5,000–10,000

9.2 Current Team
Founder	Md. Mahady Hasan (Ruju) — Visionary, integrator, architect of meUus
Legal Hub Lead	Md. Alim Hossen — Certified ITP, 10+ years legal experience
Unemployment Lead	Md. Shamsul Islam Shawon — Dominant International, placement expert
Green Solutions Lead	Md. Assib — Greenhouse operations, agricultural innovation
Collaborators	Md. Tanzil Hossain, Md. Mushfiqur Rahim, and 50+ advisors

9.3 To Recruit Before Launch
•	Co-founder(s) — 1–2 people minimum
•	Execution partner — 1 person minimum
•	Core team members — 15+ across engineering, design, writing, counseling, operations
•	Remaining pillar leads — 5 positions (Mind, Drug, Family, Business, Idea Lab)
•	Campus ambassadors — start with 5 universities in Dhaka
•	100+ founding members by July 21
 
━━━  SECTION 10 — FINANCIAL OVERVIEW  ━━━

10. Financial Overview
10.1 Asset Base
Family Property	৳3 Crore+ — permanent backing, locked for development, cannot be sold
Institutional Structure	Waqf (Islamic charitable trust) — permanent, outlasts founder
Legal Hub Revenue	~৳50,000–100,000/month (currently operational)
Green Solutions Revenue	~৳30,000–50,000/month (greenhouse producing)
Grocery Shop Revenue	~৳20,000–40,000/month (ready to launch)
Total Operating Revenue	~৳100,000–190,000/month — fully covers platform costs

10.2 Platform Startup Costs (Until July 21)
Domain (meuus.org)	$15 — already paid (Cloudflare)
Supabase	FREE tier — sufficient for launch phase
Vercel	FREE tier — sufficient for launch traffic
OpenAI API	~$20–50/month depending on DLAS usage
Total Monthly Burn	~$50–100 — fully covered by operating revenue

10.3 Fundraising Target
Pre-seed round: $10,000–50,000 USD from angel investors and mission-aligned funds.
Use of funds: team salaries (first hires), expanded tech infrastructure, marketing and outreach, legal formalization (Waqf registration), first year operational costs.

10.4 Revenue Model
Pillar Services	Legal, employment, counseling — fee-for-service, sliding scale based on ability to pay
21raWHox	Tiered premium knowledge product — first flagship revenue stream
Founding Members	One-time or recurring membership contribution
Service Marketplace	Platform fees on professional services (Phase 4)
Partner Programs	Institutional partnerships — NGOs, corporate, government (Phase 3+)
 
━━━  SECTION 11 — PHASED DEVELOPMENT PLAN  ━━━

11. Phased Development Plan
11.1 The Five Phases
Phase	Timeline	Deliverables
Phase 1	Foundation (Now – July 21, 2026)	Authentication & profiles, DLAS Zero Level (21 questions), Basic dashboard, Join form connected to Supabase
Phase 2	Intelligence (Aug – Sep 2026)	Full AI analysis engine (DLAS Basic + Advanced), meYoo companion foundation, Task generation, Progress tracking
Phase 3	Execution (Oct – Dec 2026)	Services Hub live, First active pillar (Unemployment Buster), Founding Member system, Case management
Phase 4	Expansion (2027)	All 9 pillars operational, Mobile app (React Native), Marketplace, Community systems, 21raWHox launch
Phase 5	Global Ecosystem (2028+)	Full AI layer, International expansion, Advanced human development infrastructure, Waqf formalization

11.2 What to Build First — The Non-Negotiable Phase 1 List
Before July 21, build ONLY these four things. Nothing else.

Phase 1 Priority: Authentication + Profile + DLAS Zero + Dashboard Basics

17.	Authentication — Supabase email OTP, magic link, basic OAuth. User can sign up, sign in, sign out.
18.	Profile — Name, phone, role, basic life state fields. Created on first login.
19.	DLAS Zero Level — 21 questions, response storage, basic score output. This is the core differentiator.
20.	Dashboard — Score display, task placeholder, meYoo placeholder, basic navigation. Functional but minimal.

11.3 What Needs to Exist Before Code (Four Pre-Build Documents)
These four documents must be completed before Phase 1 build. They are the source of truth that code implements:

Document	Why It Must Exist Before Code
21 DLAS Zero Questions	The actual question list with response types (multiple choice, scale, open text). Without this, you cannot build the assessment engine, scoring logic, or AI output format.
Scoring Rubric	Score ranges per dimension and what they mean. Without this, the AI output is arbitrary.
AI Output Schema	The exact JSON structure meYoo returns. Fix this once — or rebuild the integration three times.
Final DB Schema	Tables with field types, relationships, and RLS rules. Concept maps are not schemas.

11.4 Success Metrics
By July 21 (Launch)	50+ applications received, 5+ co-founders confirmed, 100+ founding members, platform fully functional
Aug–Dec 2026 (Phase 1 live)	500+ users assessed via DLAS, 100+ active cases across pillars, 3 businesses fully integrated
2027 (Phase 3)	5,000+ clients assessed, 50+ team members, 2 new cities, $500,000+ annual revenue
2028+ (Phase 5)	International expansion started, Waqf fully formalized, full AI layer operational
 
━━━  SECTION 12 — 21raWHox  ━━━

12. 21raWHox — Flagship Knowledge Product
12.1 What It Is
21raWHox is not simply a book. It is a knowledge framework, a reflection system, a transformation guide, and a gateway into deeper engagement with the meUus ecosystem.
It serves as the first flagship product in the Economic Layer — the mechanism through which meUus generates its first meaningful revenue while delivering genuine intellectual and transformational value.
12.2 Structure
Access is structured through tiered models with corresponding permissions, content depth, and legal consent requirements:
•	Tier 1 — Entry access: core framework, reflection prompts, basic transformation guide
•	Tier 2 — Full access: complete knowledge framework, advanced reflection system, ecosystem integration
•	Tier 3 — Community access: direct feedback channel, co-creation opportunities, founding contributor status
12.3 Technical Integration
•	Purchases managed through the /api/purchase endpoint
•	Access rights stored in purchases table with product_id, status, and permission levels
•	Legal consent recorded at point of purchase
•	Content gated by membership status and purchase record
 
━━━  SECTION 13 — DESIGN SYSTEM  ━━━

13. Design System
13.1 Brand Colors (Locked)

Color	Hex	Use
Brand Green	#27AE60	Primary brand color — CTAs, highlights, active states
Navy Dark	#1B3864	Trust and authority — backgrounds, headings
Accent Gold	#D4AF37	Excellence marker — premium content, special callouts
Soft Gray	#F5F5F5	Secondary backgrounds
Success Green	#2ECC71	Positive states, completion
Danger Red	#E74C3C	Risk indicators, urgent alerts

13.2 Typography
Headlines / Titles	Cormorant Garamond — serif, weights 400/600/700 — for brand identity and emotional impact
Body Text	Plus Jakarta Sans — sans-serif, weights 400/500/600/700 — for readability
Code / Mono	Courier New — for technical content, code examples, DLAS output

13.3 Component Specifications
Primary Buttons	Green gradient (#27AE60 → #1e8449), hover scale 1.05, rounded-full, white text
Cards	Dark gradient background, green border (30% opacity), hover scale and shadow effects
Input Fields	Dark background, subtle border, focus ring in green, white text, gray placeholders
Badges/Tags	Color-coded by urgency — red (MOST URGENT), amber (URGENT), green (OPEN), blue (ROLLING)
Spacing Scale	4px, 8px, 16px, 24px, 32px, 48px, 96px
 
━━━  SECTION 14 — IMMEDIATE ACTION CHECKLIST  ━━━

14. Immediate Action Checklist
14.1 Pre-Build (Before Any Code)
Complete these four documents first. Do not skip.

21.	Write the 21 DLAS Zero questions with response type for each
22.	Define scoring rubric — what score ranges mean per dimension
23.	Define AI output JSON schema for meYoo responses
24.	Finalize DB schema — field types, relationships, RLS rules

14.2 Phase 1 Build (7–14 Days)
25.	Create GitHub repo — commit all existing files
26.	Create Supabase project — region Singapore
27.	Run full DB schema SQL
28.	Scaffold Vite + React + TypeScript project
29.	Copy all built component files into src/
30.	Connect Join form to Supabase applications table
31.	Build DLAS Zero UI (21 questions, response capture)
32.	Build basic dashboard (score display, task placeholder)
33.	Deploy to Vercel, connect meuus.org

14.3 Launch Week Checklist (July 14–21)
34.	Final UI review — all pages functional and consistent
35.	Test all forms end-to-end
36.	Verify Supabase RLS policies
37.	Test DLAS flow start to finish
38.	Onboard pillar leads (Alim, Shawon, Assib) to admin
39.	Prepare social media announcement
40.	Prepare team briefing materials
41.	July 21, 12:00 AM — Go live
 
━━━  CLOSING STATEMENT  ━━━

What you have built is not normal.
It is a system that can actually change lives — if executed correctly.
"Vision without execution is self-destruction. This document exists to prevent that. Build it. Ship it. Measure it. Improve it. Never stop."

meUus is not a startup. It is a permanent institution built on family property, Islamic principles, and real operations. It will outlast its founder, outlast political cycles, and outlast trends — because it is built on the only foundation that lasts: genuine service to human beings.

From Bangladesh — to every soul, across every border. One person. One opportunity. One country at a time.

InShaAllah. July 21, 2026. meUus launches.

— Md. Mahady Hasan (Ruju)
Mirpur-2, Dhaka, Bangladesh
