# Cybersecurity and Fairness Audit — Hackathon Shortlisting Software

**Assessment:** preliminary threat review; not a penetration test or fairness certification.

## Assets

Submission files, personal/team information, evaluator identity, rubric definitions, scores, event rankings, OAuth credentials, exports and audit history.

## Threat scenarios

- Participant accesses another team's submission or evaluation.
- Judge modifies scores after the event is locked or views an unassigned submission.
- Client submits an admin/judge role through metadata.
- Duplicate queue execution changes a score or produces conflicting final results.
- Malicious PDF/document exploits extraction or injects instructions into an AI evaluator.
- AI ranking is manipulated by prompt injection, biased criteria or untraceable model changes.
- Google OAuth refresh tokens or spreadsheet export permissions are exposed.
- Organiser silently changes rubric or score after judging.

## Required controls

- Event-level RLS and explicit evaluator assignment checks.
- Immutable rubric and score versions; append-only audit history.
- File type/size limits, malware scanning and isolated parsers.
- AI model/version/prompt provenance, evidence citations, abstention and human approval.
- Idempotent scoring jobs and durable queue failure handling.
- OAuth least-privilege, encrypted server-side token storage and revocation.
- Conflict-of-interest declarations, appeals and bias/inter-rater analysis.

No exploit, test or fairness benchmark was executed in this audit.