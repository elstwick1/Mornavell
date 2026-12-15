# Engineering Standards & Release Controls

**Status:** Standards for future MORNAVELL software; no code build is authorized.

## Principles
Build the smallest system for an evidenced problem. Prefer a modular monolith. Keep code and deployment reviewable. Use typed interfaces and explicit validation. Keep secrets out of source control. Use synthetic test data. Design graceful failure and human support.

## Future repository structure
- apps/web
- apps/api
- packages/domain
- packages/ui
- packages/validation
- migrations
- tests
- docs

Create only when an application is approved.

## Quality gates
Formatting/linting; type checking; unit tests for domain rules; integration tests for persistence and authorization; end-to-end main journey; accessibility checks; mobile review; security review of inputs, uploads and access controls.

No GitHub Actions required initially. Run checks locally and record results. Add CI only with explicit approval and cost review.

## Data/API rules
Validate inputs server-side; use parameterized SQL; enforce authorization server-side; never trust client-supplied tenant/user IDs; set file limits; use idempotency for retryable operations; return safe errors; do not log customer content.

## Release process
1. Define change and acceptance criteria.
2. Implement in non-production.
3. Run automated and manual tests.
4. Review security, data and billing impact.
5. Back up production data if data/schema change is planned.
6. Obtain explicit approval before production data changes.
7. Deploy manually using an approved path.
8. Smoke-test critical flows.
9. Record version, change, result and rollback.

## Database migrations
One migration per logical change. Never edit an applied production migration. Review SQL; test against disposable data; back up before production; verify migration status; document rollback. Some migrations are not safely reversible.

## Dependencies
Prefer maintained dependencies and clear licenses. Pin versions where useful. Review advisories. Avoid unnecessary transitive packages and AI/orchestration libraries without a concrete need.

## Definition of done
Requirements met; tests pass; docs updated; privacy/security reviewed; errors/recovery considered; deploy/rollback understood; no unapproved paid resource introduced.
