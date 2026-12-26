# Technical Architecture — Hackathon Shortlisting Software

## Target architecture

```mermaid
flowchart TD
  Org[Organiser] --> WEB[Web event workspace]
  Judge[Evaluator] --> WEB
  Team[Participant / team] --> WEB
  WEB --> AUTH[Supabase Auth and tenant roles]
  WEB --> API[Event and scoring API]
  API --> DB[(Postgres with RLS)]
  API --> QUEUE[Idempotent evaluation queue]
  QUEUE --> AI[AI-assisted triage / extraction]
  AI --> REVIEW[Human evaluator review]
  REVIEW --> DB
  DB --> AUDIT[Immutable score and rubric audit]
  DB --> EXPORT[Results / Sheets / Drive export]
```

## Design requirements

- Store rubric version, weights and criteria as immutable event configuration.
- Separate AI-generated recommendation from authoritative human score.
- Make each scoring submission idempotent on evaluator + submission + rubric version.
- Enforce row-level event and evaluator assignment scope in database and queue workers.
- Use signed, time-limited submission download URLs and scan uploads before parsing.
- Google OAuth credentials should be server-side, minimal scope, encrypted and revocable; avoid browser-stored refresh tokens.
- Keep final ranking reproducible from immutable score records and declared aggregation rule.
- Retain export logs and allow organisers to reconcile spreadsheet state with platform state.

These are target recommendations, not a verified production architecture.