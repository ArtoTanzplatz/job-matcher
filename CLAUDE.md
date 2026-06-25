# CLAUDE.md — Job-Matcher

## What this is
Agentic job search, matching and application assistant for the Australian market (Seek, LinkedIn, other AU boards). Full functional spec: `docs/job-matcher-design-spec.md` — read it before working on a module you haven't touched yet.

## Stack
TypeScript end-to-end, modular monolith (not microservices). Next.js (React) frontend + Next.js API routes backend, migrating route groups to NestJS only once module boundaries actually need enforcing. Postgres via Drizzle, with an append-only events table for fingerprint versioning. XState for the HITL approval state machine. MCP for agent/tool interoperability. Deployment stays inside one cohesive surface (Vercel-style) — the specific durable-execution tool for long-running steps (Vercel Workflows / Inngest / Trigger.dev) is intentionally undecided; don't introduce a second backend service to solve this.

## Architecture map
Six modules (M1–M6) orchestrated around a versioned User Fingerprint store, no cross-module imports except through interfaces:
- M1 Elicitation & Fingerprint — conversational intake, CV parsing
- M2 MoSCoW Prioritisation — 2×2 grid
- M3 Search Agent — Board Adapters (Seek, LinkedIn, …)
- M4 Match & Reveal — hard/soft criteria, ≤3 cards
- M5 Apply & Manage — HITL-gated submission, comms, calendar
- M6 Interview Prep — prep packs

## Hard rules — never violate
- No application, message, or calendar action is ever sent without a recorded HITL approval event. This is enforced in code (a state machine transition), never by asking the LLM to "be careful."
- No fabricated CV/cover-letter/answer content. Every claim must trace to genuine fingerprint evidence.
- Unknown hard-criteria values are flagged "unverified," never silently treated as satisfied.
- Board/email/calendar credentials go through the secrets vault only — never logged, never stored in plaintext, never hardcoded.
- Reveal shows a maximum of 3 cards. Don't relax this for "better UX" without flagging it — it's a product principle, not an oversight.
- Board-specific logic stays behind the Adapter interface — don't let Seek/LinkedIn quirks leak into M3's core or into M4 matching.

## Commands
- `npm run dev` — local dev server
- `npm run build` / `npm run lint` — verify before considering a change done
- Test command: add once a test runner is configured — don't assume one exists yet

## Out of scope for v1
Non-AU markets, salary negotiation automation, post-offer processes, employer-side features, native mobile apps. Don't build toward these unless asked.
