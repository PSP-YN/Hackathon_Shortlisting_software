# Risk Register — Hackathon Shortlisting Software

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| HSS-R01 | Cross-event/tenant data leakage | Critical | RLS and evaluator assignment tests for every query/export. |
| HSS-R02 | Rubric or scores silently altered | High | Versioned rubric and append-only score audit. |
| HSS-R03 | AI ranking bias or opacity | High | Human final decisions, benchmark, bias review and evidence provenance. |
| HSS-R04 | Queue retry duplicates scores | High | Idempotency key and concurrency tests. |
| HSS-R05 | Malicious submission file or prompt injection | High | Sandbox parser, file scanning and untrusted content isolation. |
| HSS-R06 | OAuth/Drive/Sheets token exposure | High | Minimal scope, encrypted server storage and revocation. |
| HSS-R07 | Judge conflict of interest | Medium/High | Declaration, recusal and assignment audit. |
| HSS-R08 | Seasonal demand and low renewal | High | Annual organiser product and repeated-use proof. |
| HSS-R09 | Score disputes/appeals | Medium | Transparent rubric, evidence retention and dispute workflow. |

Risk assessment is preliminary; source and runtime validation remains incomplete.