# MORNAVELL — Technology Stack

**Status:** Recommended by phase; no implementation authorization implied.

## Selection criteria
Free/already available; low operations burden; portable code/data; secure defaults; service-first fit; no prepaid spend; simple manual deployment; low vendor lock-in.

## Current stage: service operations
| Need | Default | Reason |
|---|---|---|
| Source of truth | Markdown in GitHub | Versioned and portable; no customer secrets |
| Tracking | Local CSV / existing free spreadsheet | Avoid premature app |
| Communication | Customer's official chosen channel | No new provider |
| File exchange | Customer-approved existing channel | No new storage until needed |
| Design | Existing/free tools and open formats | No paid seat |
| Payment | Existing customer-preferred transfer/QRIS route | No gateway integration |
| Analytics | Manual funnel sheet | Small sample |

## Future public site
TypeScript where needed; Astro or static HTML/CSS; Cloudflare Pages or Workers Static Assets after checking current product guidance; Worker endpoint only if forms require it; Turnstile server-verified; manual deploy; no CI/CD by default.

## Future internal app (conditional)
| Layer | Preferred option | Notes |
|---|---|---|
| Frontend | Astro + small interactive components; React only if complexity warrants | Small bundle |
| API | Cloudflare Workers / TypeScript | Serverless request handlers |
| Relational data | Cloudflare D1 | Small workflow records |
| Object files | Cloudflare R2 | Private assets and explicit access controls |
| Abuse protection | Turnstile | Public forms only |
| Authentication | Defer; evaluate Clerk or alternative only if required | Verify current terms/free limits/billing |
| AI | Optional Workers AI / BYOK | Human review; never invent facts |
| Search | SQL/indexed search first | Vector search not justified |
| Observability | Structured logs and manual incident log | Avoid paid monitoring initially |

## Database principles
D1 is for modest relational workflow data, not file storage. Use SQL migrations, foreign keys, constraints, indexes and parameterized queries. Never run unreviewed destructive migrations. Back up before production schema/data changes and test restore. Separate customer data from public prospect research.

## AI policy
AI may assist draft copy, summaries, layout ideas and internal QA. It must not invent ingredients, materials, dimensions, certifications, origin, reviews or performance metrics; misrepresent product appearance; or publish without seller approval. Human approval is mandatory.

## Do not adopt yet
LangGraph/multi-agent workflows, paid LLM APIs, vector DBs, microservices, queues, paid email automation, paid CRM, native mobile apps or complex analytics.

## Billing and limits
Cloudflare documents Workers Free request limits, D1 included allocations, R2 included usage, Turnstile Free and Workers AI daily free allocation. Values and eligibility can change. Review live terms before enabling bindings, adding payment details or exceeding free allowances:
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/d1/platform/pricing/
- https://developers.cloudflare.com/r2/pricing/
- https://developers.cloudflare.com/turnstile/plans/
- https://developers.cloudflare.com/workers-ai/platform/pricing/

## Decision status
This is a design proposal. No Cloudflare resource, domain, database, bucket, identity provider or paid feature has been provisioned or approved.
