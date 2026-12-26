# Gap Analysis — Hackathon Shortlisting Software

## P0 — Score integrity and access controls

- **HSS-P0-01:** Freeze rubric version and weights at event launch; each score must record rubric version, evaluator, timestamp and submission version.
- **HSS-P0-02:** Verify judge can only access assigned submissions and cannot change event configuration or final rankings.
- **HSS-P0-03:** Prevent duplicate scoring and queue retries from counting the same evaluation more than once.
- **HSS-P0-04:** AI output must never silently replace human scores; preserve evidence, confidence and abstention.
- **HSS-P0-05:** Tenant/event isolation must be enforced at database RLS and every API/worker operation.

## P1 — Fairness and reliable event operations

- Define conflict-of-interest declaration and evaluator recusal.
- Calibrate judges with anchor examples and measure inter-rater agreement.
- Handle rubric changes, score revisions and appeals without rewriting audit history.
- Implement queue retries, idempotency keys, dead-letter handling and operational visibility.
- Make Sheets/Drive sync one-directional or explicitly conflict-resolved; record OAuth scopes and token revocation.
- Add submission version control, file scanning and retention.

## P2 — Commercial and expansion

- Support repeat organisers, multiple event templates, event cloning and organisation billing.
- Add integrations only based on paid organiser demand.
- Prove multi-event and peak-load operation with real evaluator concurrency.