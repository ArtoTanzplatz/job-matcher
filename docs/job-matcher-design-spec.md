# Job-Matcher — Functional Design Specification

| | |
|---|---|
| **Document** | Functional & Solution Design Specification |
| **Product** | Job-Matcher — agentic job search, matching and application assistant |
| **Version** | 0.2 (Draft for review — tech stack added) |
| **Date** | 17 June 2026 |
| **Status** | Draft |
| **Market** | Australia (Seek, LinkedIn, other major AU job boards) |

---

## 1. Purpose & Vision

Job-Matcher automates the job search and application lifecycle — from understanding who the user is, through discovery and matching, to application, interview scheduling and interview preparation — while keeping the user firmly in control of every outbound action.

The product's core thesis is **quality over volume**: rather than spraying applications, the system builds a rich, evolving "fingerprint" of the user, elicits what *actually* matters to them (including soft factors like commute, flexibility and culture), and surfaces a deliberately small shortlist of high-fit roles. A human-in-the-loop (HITL) gate sits in front of all outbound communication and application finalisation.

### 1.1 Design principles

1. **Fingerprint, not form.** The user profile is a living model of skills, history and attributes, versioned over time — not a static questionnaire.
2. **Few, excellent matches.** The reveal shows a maximum of 3 cards. The UI actively discourages scattergun applications.
3. **Hard criteria are gates; soft criteria are spectrums.** Hard criteria (salary, location, constraints) must be satisfied to shortlist. Soft criteria (culture, commute quality, WFH fit) are scored and visualised along standardised spectrums on each card.
4. **Human in the loop, always.** No application is submitted, no email sent, no calendar invite issued without explicit user approval of the final artefact.
5. **Transparent reasoning.** Every match shows *why* it matched — each card's analytics trace back to the user's own MoSCoW-ranked attributes.

### 1.2 Out of scope (v1)

- Markets outside Australia.
- Salary negotiation automation.
- Post-offer processes (contract review, onboarding).
- Recruiter-side / employer-side features.
- Mobile native apps (responsive web only in v1).

---

## 2. Personas

| Persona | Description | Key needs |
|---|---|---|
| **Active seeker** | Currently looking, has a CV, knows roughly what they want | Speed to shortlist, application automation, interview logistics |
| **Passive explorer** | Open to the right thing, vague on specifics | Guided elicitation ("let's figure it out together"), discovery of latent preferences |
| **First-jobber / returner** | No CV or thin work history (graduate, career break) | Education-based fingerprinting, confidence-building suggestions, gentle follow-ups |

---

## 3. System Overview

The solution comprises six functional modules orchestrated around a central **User Fingerprint** store:

```
┌─────────────────────────────────────────────────────────────┐
│                      ORCHESTRATOR                           │
└─────────────────────────────────────────────────────────────┘
   │            │            │            │            │
   ▼            ▼            ▼            ▼            ▼
┌────────┐ ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐
│ M1     │ │ M2      │ │ M3       │ │ M4       │ │ M5 / M6   │
│Elicit- │ │MoSCoW   │ │Search    │ │Match &   │ │Apply,     │
│ation & │ │Prioriti-│ │Agent     │ │Reveal    │ │Manage &   │
│Finger- │ │sation   │ │(boards)  │ │(cards)   │ │Prepare    │
│print   │ │         │ │          │ │          │ │           │
└────────┘ └─────────┘ └──────────┘ └──────────┘ └───────────┘
      \         |                        |             /
       ▼        ▼                        ▼            ▼
   ┌─────────────────────────────────────────────────────┐
   │  USER FINGERPRINT STORE (versioned profile + prefs) │
   └─────────────────────────────────────────────────────┘
```

| Module | Name | Summary |
|---|---|---|
| M1 | Elicitation & Fingerprint | Conversational intake (typed), CV parsing, attribute extraction, profile versioning |
| M2 | MoSCoW Prioritisation | Interactive 2×2 grid; user refines inferred importance of attributes |
| M3 | Search Agent | Authenticated agentic search across Seek, LinkedIn and other AU boards |
| M4 | Match & Reveal | Hard-criteria gating, soft-criteria scoring, ≤3-card reveal with analytics |
| M5 | Apply & Manage | HITL-gated application submission, comms and calendar management |
| M6 | Interview Prep | Preparation notes, likely questions, company research pack |

---

## 4. Module M1 — Gather User Information (Elicitation & Fingerprint)

### 4.1 Objective

Build a structured, versioned **User Fingerprint** — a formal model of the user's skills, job history and personal attributes — plus a set of **Job Preference Attributes** covering softer traits, location and salary expectations. This informs all downstream search and matching.

### 4.2 Channel

Typed conversational interface (chat-style UI). The backend incrementally constructs the profile as attributes are extracted from each exchange. The user can see the profile building in a side panel ("What we've learned so far") with the ability to correct any extracted attribute inline.

### 4.3 Conversation flow

**Opening (fixed script):**

> **Agent:** "Let's find you something amazing! Do you have an idea of what that looks like?"
>
> - **If Yes →** "What do you have in mind?" *(free-text; agent extracts target role, industry, seniority, any stated constraints)*
> - **If No →** "No worries, let's figure it out together." *(agent shifts to discovery mode with broader prompts)*

**Step 1 — Work history baseline (waterfall):**

1. Prompt the user to upload their CV (PDF/DOCX). Parse and extract: roles, employers, dates, skills, tools, qualifications, industries, regulatory exposure.
2. If no CV → "Tell me about your recent work experience" (free-text narrative; same extraction pipeline).
3. If no work experience → "Tell me about your recent education experience" (courses, projects, placements, skills).

**Step 2 — Guided preference questions.** A handful (target 5–8) of broad, open questions with adaptive follow-ups. The agent offers gentle suggestions if the user is struggling (e.g. empty/short responses, "I don't know"). Example flows:

| Open question | Qualifying follow-ups (adaptive) | Attributes extracted |
|---|---|---|
| "Tell me about how you'd like to get to work" | "Would you consider bicycle or public transport?" / "What's the longest commute you'd accept?" | Commute mode(s), max commute time, parking requirement |
| "How valuable to you is being able to work from home some of the time?" | "How many days a week would be ideal?" / "Is fully remote attractive or isolating?" | WFH days (ideal/min), hybrid preference strength |
| "Do you have a salary in mind?" | "Is that base or package?" / "What's the number where you'd walk away?" | Salary target, salary floor, base vs package |
| "What kind of team or company brings out your best?" | "Big established brand, or smaller and scrappy?" | Company size, culture descriptors |
| "Anything a job absolutely must offer — or must never ask of you?" | "Any days/times you can't work?" / "Comfortable travelling for work?" | Hard constraints (e.g. can't work Wednesdays, no travel, must have parking) |

**Step 3 — Confirmation.** Agent plays back a summary of the fingerprint and elicited attributes; user confirms or amends before moving to MoSCoW.

### 4.4 Fingerprint model (logical)

```
UserFingerprint
├─ identity            (name, contact, location/home suburb)
├─ skills[]            (skill, proficiency, recency, evidence source)
├─ history[]           (role, employer, industry, dates, tools[], regulatory standards[])
├─ education[]         (qualification, institution, dates)
├─ interests[]         (e.g. "fragrance-oriented retail")
├─ preferences[]       (attribute, value, elicited importance signal)
├─ constraints[]       (attribute, value, hardness)
└─ version metadata    (version id, timestamp, change source, diff)
```

**Versioning:** every material change (new CV, edited attribute, MoSCoW re-ranking, post-interview feedback) creates a new fingerprint version. Versions are diffable so the system — and the user — can see how their profile and preferences evolve over time.

### 4.5 Functional requirements — M1

| ID | Requirement | Priority |
|---|---|---|
| M1-01 | Opening script shall follow the fixed Yes/No branch exactly as specified in §4.3 | Must |
| M1-02 | CV upload shall support PDF and DOCX; parsing failures fall back to narrative elicitation | Must |
| M1-03 | The CV → work narrative → education narrative waterfall shall be enforced in that order | Must |
| M1-04 | Each user utterance shall be processed for attribute extraction in near-real-time, visible in a "profile so far" panel | Should |
| M1-05 | The agent shall offer suggestion prompts when the user signals difficulty (short/empty answers, explicit "not sure") | Must |
| M1-06 | All extracted attributes shall be user-editable before progressing | Must |
| M1-07 | Fingerprint shall be versioned with immutable history and diff capability | Must |
| M1-08 | Elicitation shall capture, at minimum: location/commute, WFH preference, salary, constraints, culture preferences | Must |

---

## 5. Module M2 — MoSCoW Prioritisation

### 5.1 Objective

Refine the *importance* of elicited requirements and job attributes via a guided MoSCoW analysis, converting conversational signals into an explicit, user-validated priority model that drives hard/soft criteria classification in matching.

### 5.2 Interaction design

- The agent presents a **2×2 grid**: **Must Have | Should Have | Could Have | Won't Have**.
- Each elicited attribute is rendered as a **draggable card** (e.g. "Salary ≥ $120k base", "Hybrid — 2+ WFH days", "Parking on site", "No Wednesdays").
- **Initial placement is inferred** by the agent from the language used during elicitation (e.g. "absolutely need", "would be nice", "deal-breaker") and a general model of importance. The inference rationale is available on hover/tap ("Placed in Must Have because you said 'I can't do Wednesdays at all'").
- The agent prompts: *"I've taken a first pass at what matters most — drag the cards around so this really reflects you."*
- **Staging area:** 2–3 *additional discovered attributes* (inferred from CV/conversation but never explicitly stated — e.g. "You've used Power BI in your last two roles — is BI tooling a factor?") appear as cards in a staging tray. The user is prompted to allocate each to a quadrant (or discard).
- Grid state is saved continuously; final confirmation locks a MoSCoW version into the fingerprint.

### 5.3 Mapping to matching semantics

| MoSCoW quadrant | Matching semantics |
|---|---|
| Must Have | **Hard criterion** — gate; job excluded if unmet |
| Should Have | High-weight soft criterion (default weight 3) |
| Could Have | Low-weight soft criterion (default weight 1) |
| Won't Have | **Negative hard criterion** — gate; job excluded if present |

### 5.4 Functional requirements — M2

| ID | Requirement | Priority |
|---|---|---|
| M2-01 | All elicited attributes shall be auto-placed on the grid with inferred importance | Must |
| M2-02 | Cards shall be drag-and-drop repositionable across quadrants and staging area | Must |
| M2-03 | At least two agent-discovered attributes shall be surfaced in the staging area where available | Should |
| M2-04 | Inference rationale shall be viewable per card | Should |
| M2-05 | The user shall not proceed to search until staging-area cards are allocated or discarded | Must |
| M2-06 | Final grid state shall be persisted as a versioned artefact in the fingerprint | Must |

---

## 6. Module M3 — Search (The Work)

### 6.1 Objective

Search live jobs across the major Australian job boards and assess them against the user's vetted, triaged attributes — hard criteria as gates, soft criteria as scored signals.

### 6.2 Sources

- **seek.com.au** (primary AU volume)
- **LinkedIn Jobs**
- Other popular AU boards (candidates: Indeed AU, Jora, CareerOne, EthicalJobs, APS Jobs for government roles) — pluggable via a **Board Adapter** interface so sources can be added without core changes.

### 6.3 Agentic access model

The AI agent securely logs in on behalf of the user to one or more boards to access personalised search, saved-search and (later) application capabilities.

- **Credential handling:** the user authorises each board connection explicitly. Credentials/sessions are never stored in plaintext; use a dedicated secrets vault with per-user encryption, and prefer OAuth/official APIs wherever the board offers one. Session tokens are scoped, rotated and revocable by the user at any time ("Disconnect Seek").
- **Board Adapter responsibilities:** authentication/session management, search execution, result normalisation into a canonical `JobPosting` schema, rate-limit compliance, and change detection (new/closed/edited postings).
- **Compliance note (design constraint):** automated login and scraping may breach individual boards' terms of service. The architecture must prefer official APIs/partner programs where available, isolate non-API access behind adapters so it can be replaced, and surface the access method per board in admin configuration. Legal review of each board's ToS is a release gate. *(See Risks, §14.)*

### 6.4 Search execution

1. **Query synthesis.** The orchestrator compiles Must Have criteria into board-native query parameters (keywords, salary bands, location radius, work-type filters) per adapter.
2. **Harvest.** Adapters return normalised `JobPosting` records (title, company, location, salary data, description, posting date, URL, board-specific metadata).
3. **Enrichment.** Each posting is enriched with third-party signals needed for soft scoring:
   - **Commute:** drive time in morning traffic, public transport routes and "leave by" time from the user's home location (mapping/transit APIs, peak-hour profiles).
   - **Culture:** employer review aggregation (e.g. review-site ratings, themes extracted from review text), Glassdoor-style sentiment where accessible.
   - **Company facts:** size, industry, office locations, parking availability where determinable.
4. **Cadence.** Scheduled runs (default daily) plus on-demand "search now". Dedupe across boards (same role posted on multiple boards collapses into one posting with multiple source links).

### 6.5 Functional requirements — M3

| ID | Requirement | Priority |
|---|---|---|
| M3-01 | Board connections shall require explicit per-board user authorisation, revocable at any time | Must |
| M3-02 | Credentials/sessions shall be stored encrypted in a secrets vault; never logged | Must |
| M3-03 | New boards shall be addable via the Board Adapter interface without core changes | Must |
| M3-04 | Postings shall be normalised to a canonical schema and deduplicated cross-board | Must |
| M3-05 | Commute enrichment shall compute peak-hour drive time and PT routes incl. "when to leave to arrive by" the likely start time | Must |
| M3-06 | Culture enrichment shall aggregate employer review signals into a standardised culture score with source attribution | Should |
| M3-07 | Search shall run on a schedule (configurable, default daily) and on demand | Must |
| M3-08 | Adapters shall respect board rate limits and degrade gracefully on access failure | Must |

---

## 7. Module M4 — Matching & Showing Results (The Reveal)

### 7.1 Matching pipeline

```
JobPosting → [Hard-criteria gate] → [Soft-criteria scoring] → [Rank] → [Shortlist ≤3] → [Notify & Reveal]
```

1. **Hard-criteria gate.** Every Must Have must be satisfied; any Won't Have present excludes the job. Examples: salary at/above floor, location within commute envelope, no Wednesday work where excluded. Postings with *unknown* values for a hard criterion are flagged "unverified" rather than silently passed — surfaced only if the shortlist would otherwise be empty, and clearly badged.
2. **Soft-criteria scoring.** Each Should/Could attribute is scored 0–100 against the enriched posting (weight 3 / 1 respectively), producing a composite **Fit Score** plus per-attribute sub-scores. Qualitative signals (culture, team language in the ad) are scored by LLM evaluation with the rubric anchored to the user's own descriptors, and the evidence behind each sub-score is retained for display.
3. **Suitability scoring.** Separately from "do *you* want this job", the engine scores "would *they* want you" — a **Suitability Score** comparing the fingerprint (skills, tools, regulatory standards, industry history) against the posting's stated requirements, with a gap list (e.g. "Asks for AWS; your cloud history is Azure").
4. **Shortlisting.** Rank by Fit × Suitability; present at most **3 cards** per reveal. Jobs below a quality threshold are withheld even if slots are free — an empty or 1-card reveal is acceptable and on-principle.

### 7.2 Notification

User is notified when one or more jobs match (push/email per user settings), linking to the Reveal screen. Notifications batch to at most one per day unless a "rare find" (Fit and Suitability both ≥ 90) triggers an immediate alert.

### 7.3 Card design (The Reveal)

The reveal screen presents up to 3 **digital cards**. Visual focus on a small number of ideal jobs; no infinite scroll, no "see 200 more results". Copy reinforces deliberate applications.

**Card face (standardised layout):**

| Zone | Content |
|---|---|
| Header | Job title, company name + logo, location (suburb) |
| Headline scores | **Fit Score** and **Suitability Score** (0–100 dials) |
| Soft-match spectrums | Standardised horizontal spectrum bars, one per scored soft attribute. Each bar shows where this job sits along a labelled range, e.g.: **Commute** ("12 min ride ▸ 35 min peak drive — leave 8:05 to arrive 8:45"); **WFH** (Office-only ◂──●──▸ Fully remote, marker at "3 days WFH"); **Culture** (review-derived position from "Process-driven" to "Autonomy-first" with star aggregate); **Salary** (range bar with user target marker) |
| Suitability detail | Top 3 matched strengths; gap list ("what they want that you'd need to address") |
| Hard-criteria check | ✓ list of satisfied Must Haves; ⚠ badge for any unverified value |
| Actions | **Apply** (→ M5), **Save**, **Pass** (with optional reason — feeds learning), **Why this match?** (full reasoning trace) |

**Standardisation principle:** every soft criterion is displayed on the *same* visual spectrum component, regardless of underlying data type, so cards are instantly comparable. The underlying insight (drive-time minutes, review themes) is shown as the spectrum's caption.

### 7.4 Shortlist analysis (agent-guided)

On request, the agent walks the user through the shortlist against their own attribute categories:

1. **Location** — job proximity, drive time, PT routes, when to leave to arrive by start time.
2. **Work history** — industry overlap, tool overlap, regulatory standards alignment.
3. **Interests** — alignment with stated interests (e.g. fragrance-oriented retail).
4. **Constraints** — explicit confirmation each constraint is met (no Wednesdays, no travel, parking offered).

"Pass" reasons and card interactions feed back into the fingerprint (new version) to sharpen future matching.

### 7.5 Functional requirements — M4

| ID | Requirement | Priority |
|---|---|---|
| M4-01 | Hard criteria shall act as absolute gates; Won't Haves as exclusions | Must |
| M4-02 | Unknown hard-criterion values shall be flagged, never assumed satisfied | Must |
| M4-03 | Reveal shall display a maximum of 3 cards; below-threshold jobs withheld | Must |
| M4-04 | Each card shall show title, company, location, Fit and Suitability scores | Must |
| M4-05 | Soft criteria shall render as standardised spectrum components with insight captions | Must |
| M4-06 | Every score shall expose its evidence via "Why this match?" | Must |
| M4-07 | User shall be notified on new matches per notification preferences | Must |
| M4-08 | Pass/Save/Apply actions shall be captured as learning signals into the fingerprint | Should |

---

## 8. Module M5 — Applying & Managing the Application

### 8.1 Applying (HITL-gated)

For a user-selected job:

1. **Drafting.** Agent assembles the application package: tailored CV variant (from the fingerprint, emphasising matched strengths), cover letter draft referencing genuine fingerprint evidence, and screening-question answers where the board requires them.
2. **Review gate (mandatory).** The user reviews the *exact* artefacts to be submitted — rendered as they will appear — with inline editing. Nothing is sent without explicit approval. Approval is per-application; it is never generalised.
3. **Submission.** Agent submits via the board adapter (or, where the posting routes to an external ATS, completes the ATS flow), captures confirmation, and records an immutable audit entry (what was sent, where, when, approved by whom).

### 8.2 Managing the application

- **Comms management.** Agent monitors the connected inbox/board messages for recruiter responses, drafts replies, and presents them at the HITL gate before sending. Tone mirrors the user's writing style (learned from elicitation and edits).
- **Calendar management.** On interview invitations, the agent reads the user's connected calendar, proposes times that respect constraints (e.g. no Wednesdays), drafts the reply, and — after approval — sends it and places a hold/event with location, commute "leave by" guidance and prep links.
- **Pipeline view.** Kanban-style application tracker: Drafted → Submitted → Screening → Interview → Offer/Closed, with per-application timeline of all comms and approvals.

### 8.3 Functional requirements — M5

| ID | Requirement | Priority |
|---|---|---|
| M5-01 | No application shall be submitted without explicit user approval of the final artefacts | Must |
| M5-02 | No outbound communication (email, board message, calendar response) shall be sent without explicit per-message user approval | Must |
| M5-03 | All submissions and comms shall be recorded in an immutable audit log | Must |
| M5-04 | Tailored CV/cover letter content shall be traceable to fingerprint evidence (no fabrication) | Must |
| M5-05 | Interview scheduling shall respect fingerprint constraints and calendar availability | Must |
| M5-06 | Application pipeline shall be visible with status and full comms history | Should |

---

## 9. Module M6 — Preparing for Interview

Ahead of each scheduled interview the agent compiles a **Prep Pack**:

- **Company brief:** what they do, recent news, products, culture signals gathered in enrichment.
- **Role brief:** the posting's requirements mapped to the user's matched strengths and gaps, with suggested talking points and STAR-format story prompts drawn from fingerprint history.
- **Likely questions:** generated from the role requirements, industry norms and (where available) interview-experience reviews; includes behavioural, technical and motivation questions with personalised answer scaffolds.
- **Logistics:** interview format, who's attending (if known), location/link, commute plan with "leave by" time.
- **Optional mock interview:** typed Q&A rehearsal with feedback against the answer scaffolds.

Prep Packs are delivered 48h and 2h before the interview (configurable).

| ID | Requirement | Priority |
|---|---|---|
| M6-01 | Prep Pack shall be generated automatically for every scheduled interview | Must |
| M6-02 | Sample questions shall be tailored to the specific role and the user's gap list | Must |
| M6-03 | Answer scaffolds shall draw only on genuine fingerprint evidence | Must |
| M6-04 | Mock interview mode shall be available on demand | Could |

---

## 10. Architecture (Solution View)

| Layer | Components | Notes |
|---|---|---|
| **Experience** | Responsive web app: chat elicitation UI, MoSCoW drag-and-drop grid, Reveal cards, pipeline tracker, prep packs | Card and spectrum components standardised in a design system |
| **Orchestration** | Agent orchestrator (LLM-driven) coordinating elicitation, search scheduling, matching, HITL gates | Deterministic state machine wraps the LLM for gate enforcement — approval gates are code, not prompts |
| **Agents/Services** | Elicitation agent, extraction service (CV/NLP), MoSCoW inference, Board Adapters (Seek, LinkedIn, …), enrichment services (commute, culture), matching engine, comms agent, prep agent | Adapters and enrichers behind stable interfaces |
| **Data** | Fingerprint store (versioned), job posting store, match results, audit log, secrets vault | Event-sourced fingerprint recommended for clean versioning/diffs |
| **Integrations** | Job boards, mapping/transit APIs, employer review sources, email (Gmail/Outlook), calendar (Google/Microsoft) | OAuth-first |

**Key architectural decisions to ratify:**

1. **HITL gates enforced in deterministic code**, not by LLM judgement — the orchestrator's state machine physically cannot reach "send" without a recorded approval event.
2. **Adapter pattern for boards** to absorb ToS/API churn.
3. **Event-sourced fingerprint** so "track its changes over time" is native, not bolted on.
4. **Evidence retention** — every score, claim and drafted sentence links to its source (posting text, review excerpt, fingerprint entry).

---

## 11. Technology Stack

### 11.1 Approach — TypeScript end-to-end

The system is built as a **TypeScript modular monolith** rather than splitting into a separate Python agentic layer. This keeps the codebase in one language while Node.js fluency is still being built, and the TypeScript agent ecosystem (Vercel AI SDK, Anthropic's TS SDK, MCP TypeScript support) is now mature enough that little is given up versus a Python-forward stack. M1–M6 remain separate modules with no cross-imports except through interfaces, so extracting any module to its own service later is a refactor, not a rewrite.

### 11.2 Cross-cutting choices

| Concern | Choice | Rationale |
|---|---|---|
| Database | Postgres as the single spine — relational tables for postings/applications, JSONB for fingerprint flexibility, an append-only events table for fingerprint versioning, `pgvector` reserved for future semantic matching | One engine, fewer moving parts, fewer security surfaces |
| User auth | Managed identity (e.g. Clerk, Auth0 or Supabase Auth); OAuth flows for Gmail/Calendar with minimum scopes | Never roll your own auth |
| Board credentials | Managed secrets vault (e.g. AWS Secrets Manager, HashiCorp Vault), envelope-encrypted per user; never in the application database | Matches the credential handling requirements in §12 |
| Adapter contracts | Board Adapter and enrichment interfaces defined as OpenAPI/JSON Schema from day one | A new board is a new service implementing the contract, not a core code change |
| Agent interoperability | MCP as the interop layer — search, comms and enrichment agents expose capabilities as MCP servers | Decouples LLM provider/orchestration framework choice from integration code |
| Data residency | AU region (Sydney) for hosting and database, and LLM API routing where the provider offers it | Aligns with the AU privacy posture in §12 |

### 11.3 Core implementation choices

| Layer | Choice | Notes |
|---|---|---|
| Frontend | Next.js (React) | Suits the chat elicitation UI, MoSCoW drag-and-drop grid and Reveal cards |
| Backend | Next.js API routes initially; migrate route groups to NestJS once module boundaries need enforcing | Stay in one language/runtime while module seams are still being found |
| ORM / DB access | Drizzle or Prisma on Postgres | — |
| HITL state machine | XState | Approval gates become explicit machine states that cannot transition to "send" without a recorded approval event — directly implements the M5 HITL requirement |
| Background / long-running work | Deliberately deferred — see §11.4 | Search runs, enrichment and multi-step application drafting all run longer than a single request/response cycle |

### 11.4 Deployment & long-running orchestration (decision deferred — by design)

M3 search runs, enrichment and M5's multi-step application drafting/comms handling all need to execute beyond a single synchronous request, surviving retries, rate-limit backoff and partial failure. This is a durable-execution problem, and the tooling for it inside a TypeScript/Next.js stack is young and actively competitive: native options (Vercel Workflows, GA since April 2026) and independent platforms (Inngest, Trigger.dev) are all viable, with different maturity and portability trade-offs.

**Decision for now:** stay inside one cohesive deployment surface (Next.js on Vercel, or equivalent) and use whichever serverless-native durable-execution tool is simplest to wire up for the current workload, rather than introducing a second, separately-hosted backend service before it's actually needed. The specific tool is intentionally not locked in — the integration surface (a function call from M3/M5 code into a durable-step runner) is small, so switching providers later is low-cost.

**Triggers to revisit this decision:**

- A workflow step genuinely needs more execution time than the chosen tool's ceiling allows.
- The application needs a capability only available off-platform (a specific cloud-native service, or full self-hosting for vendor-lock reasons).
- Cost at scale crosses over from a managed/per-seat model to a self-run one.

Until one of those triggers fires, the BullMQ/Redis worker pattern (a persistent process on a platform like Render or Railway) is the known fallback rather than the starting point — it remains a low-effort migration target precisely because the M3/M5 modules already sit behind clean interfaces (§11.1), not because it's the default build-now choice.

---

## 12. Data, Privacy & Security

- **Data classes:** identity and contact data, employment history, salary expectations, calendar and email content, board credentials — much of this is sensitive personal information.
- **Australian Privacy Act / APPs:** collection limited to stated purpose; clear privacy notice at onboarding; user rights to access, correct and delete (delete = full fingerprint and derived-data erasure); breach response per the Notifiable Data Breaches scheme.
- **Credentials:** per-user envelope encryption in a managed secrets vault; OAuth wherever offered; immediate revocation UI per connection.
- **Email/calendar scopes:** minimum necessary (read job-related threads, send only via approval gate); user can scope to a label/folder.
- **Audit:** immutable log of every outbound action with the approving user event.
- **LLM data handling:** no training on user data without opt-in; PII minimisation in prompts to third-party models; regional data residency (AU) preferred.

---

## 13. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Availability | 99.5% for user-facing app; search jobs queue-tolerant |
| Latency | Reveal screen < 2s; elicitation responses < 3s; card analytics precomputed |
| Scale (v1) | 10k registered users; 50k postings/day harvested |
| Accuracy | Hard-criteria gating false-pass rate < 1% on test set; commute estimates within ±15% of mapping provider ground truth |
| Accessibility | WCAG 2.2 AA, incl. keyboard-operable MoSCoW grid alternative |
| Observability | Per-adapter health, harvest success rates, match funnel metrics |

---

## 14. Risks & Open Questions

| # | Risk / Question | Impact | Mitigation / Decision needed |
|---|---|---|---|
| R1 | **Job board ToS:** automated login/scraping of Seek/LinkedIn may breach terms; LinkedIn actively litigates scraping | Source loss, legal exposure | Prefer official APIs/partner programs; legal review per board is a release gate; adapter isolation; user-consent framing does not by itself cure ToS issues |
| R2 | Boards blocking automation (CAPTCHA, bot detection) | Search reliability | API-first; graceful degradation to user-assisted flows |
| R3 | LLM fabrication in applications/CVs | Reputational harm to user | M5-04 evidence-traceability requirement; HITL review of final artefacts |
| R4 | Culture scoring from reviews is noisy/biased | Misleading cards | Show source attribution and review volume; spectrum confidence shading |
| R5 | Salary data often absent from AU postings | Hard gate can't evaluate | "Unverified" badging (M4-02); estimated-range models clearly labelled |
| R6 | Over-restriction → empty reveals frustrate users | Engagement | Agent suggests which Must Have to relax, with preview of unlocked matches |
| Q1 | Monetisation model (subscription vs success fee) | Pricing of API/enrichment costs | Product decision pre-build |
| Q2 | Does v1 include LinkedIn given API constraints, or launch Seek-first? | Scope | Recommend Seek-first, LinkedIn fast-follow |
| Q3 | How many concurrent "active searches" per user? | Cost & UX | Recommend 1 active search profile in v1 |

---

## 15. Release Plan (indicative)

| Phase | Scope |
|---|---|
| **MVP** | M1 elicitation + CV parsing, M2 MoSCoW grid, single-board search (Seek), hard-gate matching, 3-card reveal with commute + salary spectrums, manual apply link-out |
| **R2** | Automated application with HITL gate, comms monitoring, second board, culture enrichment |
| **R3** | Calendar integration and scheduling, prep packs, fingerprint learning loop from pass/apply signals |
| **R4** | Mock interviews, additional boards, multi-search profiles |

---

*End of specification — v0.1 draft for review.*
