# Feature Inventory — Hackathon Shortlisting Software

| Feature | Evidence category | Status | Required proof |
|---|---|---|---|
| Organiser/admin workspace | README and app structure | PARTIALLY IMPLEMENTED | Live event creation and tenant separation. |
| Submission intake | Product positioning | UNVERIFIED | Actual upload/URL intake, validation, duplicate handling and file lifecycle. |
| Rubric definition | README | UNVERIFIED | Versioned criteria, weights, score ranges and immutable snapshots. |
| Evaluator assignment | README | UNVERIFIED | Conflict-of-interest, workload balancing and reassignment audit. |
| Structured human scoring | Product flow | UNVERIFIED END-TO-END | Judge-only access, autosave, locking, calibration and finalisation. |
| AI-assisted scoring | README | UNVERIFIED | Benchmark agreement with human judges, explainability and abstention. |
| Queue processing/idempotency | Architecture claims | PARTIALLY IMPLEMENTED | Duplicate/retry tests and failure recovery. |
| Google Sheets/Drive integration | README | UNVERIFIED | OAuth scopes, token lifecycle, sync direction, conflict resolution and deletion. |
| Results/ranking export | Product direction | UNVERIFIED | Deterministic reproducibility and immutable final score snapshot. |
| RLS/role separation | Supabase SQL presence | UNVERIFIED | Cross-event/cross-tenant access testing. |

## Product constraint

AI may assist triage, summarisation and evidence extraction; final high-impact ranking should remain transparent and human-accountable. The system must preserve evaluator independence and an appeal path.