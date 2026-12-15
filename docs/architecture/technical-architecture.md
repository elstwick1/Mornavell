# Technical Architecture — MORNAVELL

**Status:** Proposed architecture only. No app, database, bucket, domain or production environment is created by this document.

## 1. Principle
The business is service-first. Operate the initial workflow with simple tools and controlled documents. Build software only when a repeated paid workflow makes maintenance worthwhile.

## 2. Phase 0 — no custom application
Use GitHub for versioned non-sensitive docs/templates; local CSV or an existing free spreadsheet for tracking; customer-approved messaging; customer-approved file exchange; manual payment route selected by the customer. Never store customer files, personal information, credentials or private business notes in this public repository.

## 3. Phase 1 — public information site, if justified
Preferred direction: Cloudflare Pages or Workers Static Assets, subject to current guidance and account terms.
- TypeScript only where logic is needed.
- Astro or lightweight static HTML/CSS for content-first pages.
- Semantic, accessible components.
- Manual deploy from workstation/dashboard.
- No GitHub Actions by default.

Pages: home, offer, process, examples, FAQ, contact, privacy and terms.

## 4. Phase 2 — minimal server functions
Only if inquiry volume or abuse justifies:
- Cloudflare Worker with TypeScript for validation and server handling;
- Turnstile for public form abuse mitigation, with server-side token verification;
- D1 for small structured records after data classification and backup policy approval;
- R2 for customer assets only after access control, retention and cost controls;
- email notification through an approved provider or manual review.

## 5. Phase 3 — internal operations app
Only if repeated manual work creates a measurable bottleneck.
Potential modules: lead qualification, project intake, listing/fact inventory, approvals, task status, deliverable index and metrics.

Suggested stack: Workers + TypeScript API; static frontend; D1 relational workflow data; private R2 objects; Turnstile for public forms; optional auth only when a multi-user portal is required.

## 6. Phase 4 — customer portal
Only after repeated customer demand. Requires authenticated workspace, project-scoped authorization, secure upload/download, review/approval, audit log, export/deletion, support and incident workflow. Threat model, privacy review, backup/restore tests and access-control tests required before launch.

## 7. Reference flows
Public: static page → inquiry form → Worker validates → Turnstile token verified server-side → minimal inquiry record → operator review → human reply.
Future customer workspace: authenticated session → server authorization → project-scoped API → D1 metadata/private R2 object → audit event.

## 8. Environments
Local: synthetic data. Preview: synthetic or approved test data. Production: real customer data, restricted access. Secrets in environment secret store, never committed. Separate dev/prod databases and buckets. No production migration without backup and explicit approval.

## 9. Reliability
Structured logs without customer content/secrets; request IDs; basic error tracking where free and approved; manual incident log; documented backup/restore. Add alerting only with an approved no-cost route.

## 10. Defer
Microservices, Kubernetes, queues, vector database, agent orchestration, multi-tenant SaaS, paid analytics, complex CMS and native mobile apps.

## 11. Official platform references
Workers pricing/limits: https://developers.cloudflare.com/workers/platform/pricing/ and https://developers.cloudflare.com/workers/platform/limits/  
D1 pricing/limits/migrations: https://developers.cloudflare.com/d1/platform/pricing/ ; https://developers.cloudflare.com/d1/platform/limits/ ; https://developers.cloudflare.com/d1/reference/migrations/  
R2 pricing/getting started: https://developers.cloudflare.com/r2/pricing/ ; https://developers.cloudflare.com/r2/get-started/  
Turnstile plans/server verification: https://developers.cloudflare.com/turnstile/plans/ ; https://developers.cloudflare.com/turnstile/get-started/  
Workers AI pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/

Check current terms and account billing before enabling any service. Free allowances do not guarantee zero cost if usage exceeds limits or a paid subscription is activated.

## 12. No-spend rule
Do not create paid subscriptions, add payment methods, enable paid usage, buy a domain, purchase credits or deploy paid services without explicit approval. Do not assume a free tier means no billing setup or no charge risk.
