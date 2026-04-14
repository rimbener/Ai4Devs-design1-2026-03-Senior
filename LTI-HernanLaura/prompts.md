Prompt 1:
```
You're an expert in Product, with experience in ATS (Applicant-Tracking System) @/Users/hernanlaura/projects/courses/ai4devs/Ai4Devs-design1-2026-03-Senior/ATS.avif. 
We're going to design a new ATS for the company LTI. 

The key features of the system that will help to:
1. Increase HR department's efficiency
2. Improve real-time collaboration between recruiters and managers
3. Automations
4. AI Assistance

Do some web research on available ATS on the market, and write a short, concise brief on their key features. (Short web search, don't spend time on this)

After that, let's do brainstorming and discovery to define the key features of the new LTI's ATS.

Do as many questions as you need.
```
Response:
```
Here's a quick market brief, followed by my discovery questions.

ATS Market Brief (2026)
The landscape: 79% of orgs now use AI/automation in their ATS. Leaders include Greenhouse, Workable, Lever, Ashby, Pinpoint, and Manatal. Teams with AI-augmented ATS report ~55% faster time-to-hire and ~49% higher recruiter productivity.
Core features across top platforms:

- AI-powered screening — resume parsing, candidate scoring, skills matching (beyond keyword search), bias auditing
- Automation — interview scheduling, email sequences, status updates, job posting distribution to multiple boards
- Collaboration — shared candidate profiles, team scorecards, @mentions, role-based permissions, structured interview kits
- Analytics — real-time pipeline dashboards, time-in-stage, source-of-hire attribution, DEI metrics
- CRM capabilities — talent pools, nurture campaigns, passive candidate engagement (Lever, Leonar)
- Integrations — calendar, email, HRIS, video interview tools, background checks

Pricing range: From $15/user/month (Manatal) to $140K+/year (enterprise). Mid-market average ~$12K/year.
Key gap: Most platforms excel at one dimension (Ashby = analytics, Lever = CRM, Greenhouse = workflows) but few deliver an integrated, AI-native experience across all four of your priorities.

Now, to design LTI's ATS properly, I need to understand the context:
- What does LTI do and how big is the company (employees, hiring volume per year)? Startup (<50 employees)
- Who are the primary users of this ATS? SaaS product for other companies
- What are the biggest pain points with the current hiring process? There is not current hiring process
- What's the technical context for building this? Greenfield 

so LTI is a startup building a SaaS ATS product for other companies. That changes everything: we're designing a product, not an internal tool. A few more critical questions:
- What's LTI's target market for this ATS product? SMBs (10-200 employees)
What should be LTI's key differentiator vs. Greenhouse, Lever, Workable, etc.? AI-native from day one
How important is compliance and DEI tracking for the initial version? Not a priority for MVP

LTI ATS — Product Context Summary:

Startup building a SaaS ATS product
Target: SMBs (10-200 employees) with lean HR teams
Core differentiator: AI-native — AI is the foundation, not a bolt-on
Greenfield tech stack, no constraints
MVP: Focus on core hiring workflow + AI; compliance/DEI can come later

Core Pillars

1. AI-Powered Recruiting Engine — Resume parsing, candidate scoring, job description generation, smart matching, interview question suggestions
2. Real-Time Collaboration — Shared candidate evaluations, live scorecards, @mentions, recruiter-manager chat per candidate, structured feedback loops
3. Automation Workflows — Configurable pipeline stages, auto-scheduling, email sequences, status-triggered actions, bulk operations
4. Smart Dashboard — Pipeline visualization, time-to-hire, source tracking, bottleneck detection (AI-suggested)

MVP vs. Later
MVP: Job posting → AI screening → Pipeline management → Collaboration → Scheduling → Basic analytics
Later: CRM/talent pools, advanced analytics, marketplace integrations, compliance module, API platform
Shall I proceed to document this into a formal product brief, or do you want to adjust the direction first?

Sources:

- Leonar - Best ATS Systems 2026
- SelectSoftware - ATS Comparison 2026
- People Managing People - Best AI ATS 2026
- Frankland Automation - ATS Ranked 2026
```

Prompt 2:
```
Let's focus only on the MVP, give me a short description of the system, the competitive advantages and main value.

```
Response:
```
LTI ATS — MVP Definition
Description: LTI is an AI-native Applicant Tracking System designed for SMBs. Unlike competitors that bolt AI onto legacy workflows, LTI is built from the ground up with AI at its core — making every step of hiring smarter, faster, and more collaborative. It targets companies with 10-200 employees where HR teams are lean and can't afford manual, time-consuming processes.
Competitive Advantages:

AI-native architecture — AI isn't a premium add-on. From day one, every candidate is auto-screened, scored, and matched. Job descriptions are AI-generated. The system learns from each company's hiring patterns to improve recommendations over time.
Real-time recruiter-manager collaboration — Most ATS treat hiring managers as passive reviewers. LTI makes them active participants with live scorecards, contextual chat per candidate, and structured feedback that doesn't require training.
Zero-config simplicity — Competitors like Greenhouse require weeks of setup. LTI targets "first job posted in under 10 minutes" with smart defaults, guided onboarding, and AI-suggested pipeline templates.

Main Value Proposition: Hire the right person in half the time, with half the team effort. LTI eliminates the manual grind of screening, scheduling, and chasing feedback — so small HR teams can recruit like enterprises without the enterprise complexity or cost.
Want me to move on to defining the specific features and user stories for the MVP?
```

Prompt 3:
```
remove the "first job posted in under 10 minutes" and the "half the time, with half the team effort"
```
Response:
```
LTI ATS — MVP Definition
Description: LTI is an AI-native Applicant Tracking System designed for SMBs. Unlike competitors that bolt AI onto legacy workflows, LTI is built from the ground up with AI at its core — making every step of hiring smarter, faster, and more collaborative. It targets companies with 10-200 employees where HR teams are lean and can't afford manual, time-consuming processes.
Competitive Advantages:

AI-native architecture — AI isn't a premium add-on. From day one, every candidate is auto-screened, scored, and matched. Job descriptions are AI-generated. The system learns from each company's hiring patterns to improve recommendations over time.
Real-time recruiter-manager collaboration — Most ATS treat hiring managers as passive reviewers. LTI makes them active participants with live scorecards, contextual chat per candidate, and structured feedback that doesn't require training.
Zero-config simplicity — Competitors like Greenhouse require weeks of setup. LTI targets fast onboarding with smart defaults, guided setup, and AI-suggested pipeline templates.

Main Value Proposition: LTI eliminates the manual grind of screening, scheduling, and chasing feedback — so small HR teams can recruit like enterprises without the enterprise complexity or cost.
```

Prompt 4:
```
Now create a list of the main features

```
Response:
```
LTI ATS — MVP Features
1. AI-Powered Candidate Screening
Automatic resume parsing, skills extraction, and candidate scoring against job requirements. No manual filtering.
2. AI Job Description Generator
Generate optimized job postings from minimal input (role title + a few key requirements). Suggests skills, responsibilities, and salary ranges based on market data.
3. Customizable Hiring Pipeline
Drag-and-drop Kanban board with configurable stages per role. AI-suggested templates by job type (engineering, sales, etc.).
4. Real-Time Collaboration
Per-candidate chat between recruiters and hiring managers, structured scorecards, @mentions, and shared evaluation notes — all in context, no email threads.
5. Automated Interview Scheduling
Calendar integration (Google/Outlook) with availability detection. Candidates self-schedule from proposed slots. Automatic reminders and rescheduling.
6. Multi-Channel Job Posting
Publish to major job boards (LinkedIn, Indeed, etc.) from a single interface. Track source effectiveness per channel.
7. AI Candidate Matching
Proactive suggestions from the existing applicant pool when new positions open. Surfaces candidates who applied previously and match new roles.
8. Automated Communication Workflows
Configurable email sequences triggered by pipeline stage changes: application received, interview scheduled, rejection, offer — all customizable.
9. Analytics Dashboard
Real-time metrics: time-to-hire, pipeline conversion rates, source attribution, bottleneck detection per stage.
10. Smart Candidate Profile
Unified candidate view with parsed resume, AI-generated summary, evaluation history, communication log, and interview feedback in one place.
Want me to move on to user stories and use cases for these features?
```

Prompt 5:
```
Remove point 4,  use Calendly on point 5
```
Response:
```
LTI ATS — MVP Features
1. AI-Powered Candidate Screening
Automatic resume parsing, skills extraction, and candidate scoring against job requirements. No manual filtering.
2. AI Job Description Generator
Generate optimized job postings from minimal input (role title + a few key requirements). Suggests skills, responsibilities, and salary ranges based on market data.
3. Customizable Hiring Pipeline
Drag-and-drop Kanban board with configurable stages per role. AI-suggested templates by job type (engineering, sales, etc.).
4. Automated Interview Scheduling
Calendly integration for self-scheduling. Candidates pick from available slots directly. Automatic reminders and rescheduling.
5. Multi-Channel Job Posting
Publish to major job boards (LinkedIn, Indeed, etc.) from a single interface. Track source effectiveness per channel.
6. AI Candidate Matching
Proactive suggestions from the existing applicant pool when new positions open. Surfaces candidates who applied previously and match new roles.
7. Automated Communication Workflows
Configurable email sequences triggered by pipeline stage changes: application received, interview scheduled, rejection, offer — all customizable.
8. Analytics Dashboard
Real-time metrics: time-to-hire, pipeline conversion rates, source attribution, bottleneck detection per stage.
9. Smart Candidate Profile
Unified candidate view with parsed resume, AI-generated summary, evaluation history, communication log, and interview feedback in one place.
```

Prompt 6:
```
Now use Notion MCP to create a Lean Canvas
```
Response:
```
https://www.notion.so/LTI-ATS-Lean-Canvas-3417e9fdf766818b89aec185ca487376
```

Prompt 7:
```
Give me a list of all the use cases with a really short description (1-2 lines) of each
```
Response:
```
Based on our MVP features, here are the main use cases:
Recruiters:

1. Create job posting with AI — Recruiter inputs role title and basic requirements; AI generates a complete, optimized job description.
2. Publish to multiple job boards — Distribute a job posting to LinkedIn, Indeed, and other boards from a single action.
3. Review AI-screened candidates — View auto-scored and ranked candidate list for a position, with AI-generated summaries explaining each score.
4. Manage hiring pipeline — Move candidates through customizable Kanban stages (applied → screening → interview → offer → hired).
5. Set up automated emails — Configure email sequences triggered by stage changes (acknowledgment, rejection, next steps, offer).
6. Schedule interviews via Calendly — Send candidates a Calendly link so they self-schedule; system syncs the event automatically.
7. View candidate profile — Access a unified view with parsed resume, AI summary, evaluation history, and communication log.
8. Find matching candidates for new roles — AI surfaces past applicants from the existing pool who fit a newly opened position.
9. Track hiring metrics — Monitor time-to-hire, pipeline conversion, source effectiveness, and bottlenecks on the analytics dashboard.

Hiring Managers:
10. Review assigned candidates — See candidates forwarded by the recruiter with AI summaries and evaluation scorecards.
11. Submit structured feedback — Fill in scorecards and leave evaluation notes directly on the candidate profile.
Candidates:
12. Apply to a job — Submit application and resume through a branded job portal.
13. Self-schedule interview — Pick an available interview slot via Calendly integration.
14. Receive automated status updates — Get email notifications at each pipeline stage.
Admin:
15. Configure pipeline templates — Set up and customize hiring stages per role type, with AI-suggested defaults.
16. Manage users and permissions — Add recruiters, hiring managers, and define role-based access.

Want me to expand any of these into detailed user stories?
```

Prompt 8:
```
Remove points 5, 9, 14 and 16. They are not gonna be part of the MVP
```
Response:
```
Recruiters:

1. Create job posting with AI — Recruiter inputs role title and basic requirements; AI generates a complete, optimized job description.
2. Publish to multiple job boards — Distribute a job posting to LinkedIn, Indeed, and other boards from a single action.
3. Review AI-screened candidates — View auto-scored and ranked candidate list for a position, with AI-generated summaries explaining each score.
4. Manage hiring pipeline — Move candidates through customizable Kanban stages (applied → screening → interview → offer → hired).
5. Schedule interviews via Calendly — Send candidates a Calendly link so they self-schedule; system syncs the event automatically.
6. View candidate profile — Access a unified view with parsed resume, AI summary, evaluation history, and communication log.
7. Find matching candidates for new roles — AI surfaces past applicants from the existing pool who fit a newly opened position.
8. Track hiring metrics — Monitor time-to-hire, pipeline conversion, source effectiveness, and bottlenecks on the analytics dashboard.

Hiring Managers:
9. Review assigned candidates — See candidates forwarded by the recruiter with AI summaries and evaluation scorecards.
10. Submit structured feedback — Fill in scorecards and leave evaluation notes directly on the candidate profile.
Candidates:
11. Apply to a job — Submit application and resume through a branded job portal.
12. Self-schedule interview — Pick an available interview slot via Calendly integration.

Admin:
13. Configure pipeline templates — Set up and customize hiring stages per role type, with AI-suggested defaults.
```

Prompt 9:
```
Now give me in more detail the use cases: 1, 3 and 11
```
Response:
```
Use Case 1: Create Job Posting with AI
Actor: Recruiter
Precondition: Recruiter is logged in and has permissions to create jobs.
Main Flow:

Recruiter clicks "New Job" and enters minimal input: job title, department, and 3-5 key requirements.
System's AI generates a complete job description including: role summary, responsibilities, required/preferred skills, and suggested salary range based on market data.
Recruiter reviews, edits if needed, and confirms.
System saves the job posting and makes it ready for publishing.

Alternative Flows:

Recruiter can skip AI and write the description manually.
Recruiter can regenerate the AI description with adjusted parameters (tone, seniority level, remote/on-site).

Postcondition: A complete job posting exists in draft or published state, ready to be distributed to job boards.

Use Case 3: Review AI-Screened Candidates
Actor: Recruiter
Precondition: A job posting has received applications and the AI screening has processed them.
Main Flow:

Recruiter opens a job position and sees the candidate list ranked by AI score (0-100).
For each candidate, the system displays: name, AI score, a short AI-generated summary explaining the match (key strengths, gaps, and fit rationale).
Recruiter can filter/sort by score, skills, experience, or location.
Recruiter selects a candidate to view the full Smart Candidate Profile.
Recruiter decides to advance, reject, or save for later — moving the candidate in the pipeline.

Alternative Flows:

Recruiter disagrees with AI score and manually overrides it. System learns from this feedback to improve future scoring.
Recruiter flags a candidate for hiring manager review.

Postcondition: Candidates are triaged into pipeline stages based on recruiter decisions informed by AI insights.

Use Case 11: Apply to a Job
Actor: Candidate
Precondition: A job posting is published and publicly accessible.
Main Flow:

Candidate finds the job listing via a job board or the company's branded career page.
Candidate clicks "Apply" and is presented with a simple application form: name, email, phone, resume upload, and optional cover letter.
System parses the resume in real time, extracting skills, experience, and education.
Candidate reviews the extracted profile, confirms or corrects, and submits.
System confirms submission and the candidate enters the pipeline at the "Applied" stage.

Alternative Flows:

Candidate applies via LinkedIn (one-click apply) — system pulls profile data automatically.
Candidate uploads a non-standard file format — system notifies and asks for PDF/DOCX.

Postcondition: Candidate application is stored, resume is parsed, AI screening score is generated, and the candidate appears in the recruiter's pipeline.
```

Prompt 10:
```
From now on, we're only focused on those 3 use cases, provide the data model for the 3 in Mermaid format
```
Response:
```
data-model.mermaid
```

Prompt 11:
```
Create 3 Excalidraw json files for the 3 use cases we're focusing
```
Response:
```
The response was 3 wireframes :man-facepalming:
```

Prompt 12:
```
I don't want wireframes, I want the use case diagram
```
Response:
```
uc1-create-job-posting.excalidraw.json
uc3-review-ai-screened-candidates.excalidraw.json
uc11-apply-to-job.excalidraw.json
```

Prompt 13:
```
As an expert software architect, provide a high level design of the system. Both in text and as .mermaid diagram.
Using these technologies:
1. React for a SPA Frontend aplicaction deployed in netifly
2. Nestjs for the Backend rest API deployed in nestjs
3. Prisma for the DB
```
Response:
```
system-architecture.mermaid

LTI ATS — High-Level System Design
Architecture Overview
The system follows a 3-tier architecture with a clear separation between frontend, backend API, and data layer, plus an external AI service layer.
Frontend (React SPA — Netlify)
Single Page Application serving two distinct interfaces: the Recruiter Dashboard (job management, candidate review, pipeline, analytics) and the Candidate Portal (public careers page, application form). Communicates with the backend exclusively via REST API. Authentication via JWT tokens. Deployed as static assets on Netlify with CDN distribution.
Backend (NestJS — REST API)
Modular monolith organized by domain: Jobs, Candidates, Applications, AI, and Auth modules. Each module encapsulates its own controllers, services, and DTOs. The API handles all business logic, orchestrates AI calls, and enforces authorization via guards. Deployed on a cloud provider (AWS/GCP/Railway).
Data Layer (PostgreSQL + Prisma)
PostgreSQL as the primary database, accessed through Prisma ORM. Prisma handles migrations, type-safe queries, and schema management. File storage (resumes, attachments) offloaded to S3-compatible object storage.

External Services
- OpenAI/Anthropic API — Job description generation, resume parsing, candidate scoring
- Calendly API — Interview scheduling
- Job Board APIs — LinkedIn, Indeed posting distribution
- Email Service (SendGrid/SES) — Transactional emails

Key Design Decisions
- Monolith-first — No microservices for MVP. NestJS modules provide clear boundaries for future extraction if needed.
- AI as a service layer — All AI operations go through a dedicated AiModule that abstracts the LLM provider, making it swappable.
- Async processing — Resume parsing and AI scoring run asynchronously via a Bull queue (Redis-backed) to avoid blocking the API.
- Multi-tenant — Each company gets isolated data via a company_id tenant key on all tables.

```

Prompt 14:
```
Create a .dsl C4 diagram for the Use case 1
```
Response:
```
uc1-c4-diagram.dsl
```
