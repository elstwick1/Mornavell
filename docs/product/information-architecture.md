# Information Architecture & Content Model

**Status:** Blueprint for the initial service and possible future lightweight site.

## Public information architecture
- Home
- Service / Product Page Improvement Sprint
- Process
- Examples
- About MORNAVELL
- FAQ
- Contact
- Privacy
- Terms

Keep navigation short. A multi-product catalog is not needed at launch.

## Internal workspaces
Leads/discovery; accepted scopes; client intake; product listing inventory; source facts/approvals; work assets; QA/revisions; final handover; feedback/case-study permission.

Use a simple folder structure or spreadsheet first. Do not build a custom CMS for a handful of projects.

## Content model
**Lead:** lead_id, business_name, public_url, segment, public_contact_route, status, last_verified_at, consent/opt-out, source notes.  
**Customer:** customer_id, business_name, authorized_contact, agreed_contact_method, privacy/retention notes.  
**Project:** project_id, customer_id, scope_version, channel, listing_limit, price, payment_status, start/due date, status.  
**Listing:** listing_id, project_id, public_url, product_id if supplied, name, variant, seller-confirmed facts, unresolved questions.  
**Asset:** asset_id, project_id, filename, type, rights confirmation, source version, approval status.  
**Approval:** approval_id, project_id, item type/id, approver, decision, timestamp.  
**Delivery:** delivery_id, project_id, package location, change log, handover date, acceptance status.

## Data classification
Public: business pages and public listings.  
Internal: templates and workflow notes.  
Confidential: customer contacts, unpublished assets, product source facts, agreements and invoices.  
Do not collect: credentials, OTPs, identity documents without a justified future legal need, or payment credentials.

## Naming conventions
Project: MV-YYYY-NNN.  
Listing: MV-YYYY-NNN-P01.  
Asset: MV-YYYY-NNN-P01-v01.  
Approved final: append APPROVED.  
Date: ISO 8601 YYYY-MM-DD.

## Lifecycle
Lead research → public facts verified → official-channel contact → discovery → intake → production → approval → handover → retention/deletion review.

Remove stale prospects and unnecessary personal data. Never put customer-confidential files in public GitHub.
