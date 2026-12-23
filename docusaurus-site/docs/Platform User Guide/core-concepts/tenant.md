---
title: Tenant
slug: /tenant
---
A tenant is a person connected to current or past lease records in Parcelis. Tenant records store contact
information, an optional emergency contact and image, account and insurance statuses, internal notes, and lease history.

## Tenant Status

Parcelis derives tenant status from the tenant's lease and archive records:

- **Active**: The tenant has an active lease or a lease in notice.
- **Past**: The tenant has no active lease or lease in notice.
- **Archived**: The tenant record has been archived.

Tenant status is separate from account status and insurance status.


## Re-rental assessment

The staff API can retain whether the organization would rent to a tenant again:
**Yes**, **No**, or **Review**. Review requires a reason. An unset assessment means
staff have not recorded a decision. This is separate from whether the tenant is
currently active, returning, or archived, and it does not automatically block a lease.

The assessment records its last change author and time. Tenant-screen controls
are tracked separately. See the [staff API contract](../../API%20Reference/tenant-re-rental-status.md)
for reading and updating assessments.
