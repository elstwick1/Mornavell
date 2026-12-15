# Data Security & Privacy Requirements

**Status:** Minimum operating policy for manual service; expand before software launch.

## Data minimization
Collect only business name/public store URL, official business contact route, product facts/variants, authorized product images, approval and project status.

Do not collect passwords, OTPs, recovery codes, bank/payment credentials, buyer lists or unrelated personal information.

## Classification
- Public: business website and public product listings.
- Internal: templates, workflow notes and non-sensitive metrics.
- Confidential: client contacts, unpublished assets, product source facts, contracts and invoices.
- Prohibited for this service: account credentials, OTPs and payment account access.

## Access control
Restrict customer files to delivery personnel. Never place customer files in public GitHub. Use narrow file permissions and revoke access when no longer needed. If software is built, enforce project-level authorization server-side on every request.

## File handling
Confirm rights to images/logos. Preserve originals. Separate working copies and approved finals. Use predictable versioned names. Do not expose public object URLs for confidential files. Future app downloads should be authenticated or short-lived.

## Retention and deletion
Tell clients what is retained and for how long. Keep only final deliverables and necessary agreement/invoice records, minimal approval evidence and limited operational metrics. Set retention period before accepting work. Delete working copies/backups at expiry except records legally required.

## Incident response
1. Stop further sharing.
2. Revoke exposed links/access.
3. Preserve necessary evidence without copying sensitive content unnecessarily.
4. Assess affected data and people.
5. Notify customer promptly where appropriate.
6. Document cause, impact and corrective action.
7. Never conceal or overstate an incident.

## Future app controls
Threat model; authentication and authorization; tenant isolation tests; secret management; rate limiting; file size/type checks; encryption in transit/provider storage controls; audit events; backup/restore drill; export/deletion; dependency review.

## Legal review
This is an operational baseline, not legal advice or a compliance statement. Before public launch, review applicable Indonesian personal data protection, electronic systems, consumer protection, tax, advertising and marketplace rules with qualified counsel or official sources.
