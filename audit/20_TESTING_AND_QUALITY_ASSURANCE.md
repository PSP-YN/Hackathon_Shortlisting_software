# Testing and QA — Hackathon Shortlisting Software

## This audit session

Tests executed: 0. No build, migration, API integration, Google OAuth or event simulation was run.

## Required acceptance tests

1. Judge cannot read or score an unassigned submission.
2. Participant cannot access other teams' files/scores.
3. Rubric change after event start creates new version and preserves old scores.
4. Duplicate queue delivery is idempotent.
5. Concurrent judge submissions preserve the chosen scoring policy.
6. AI score is never final without human approval.
7. Prompt-injection content in PDF/URL cannot invoke privileged tools or alter rubric.
8. Export failure/retry does not duplicate or silently overwrite spreadsheet rows.
9. Refresh token expiry/revocation is handled without exposing credentials.
10. Final rankings can be recomputed deterministically and audit log shows every change.
11. Load test peak event submission/scoring concurrency.
12. Accessibility and keyboard-only judge workflow.

AI evaluation requires a held-out, human-labelled set and inter-rater agreement analysis.