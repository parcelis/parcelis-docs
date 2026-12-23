---
title: Tenant Re-rental Status
slug: /tenant-re-rental-status
---

Re-rental status records whether staff would rent to a tenant again. It does not
identify a returning tenant or automatically approve, deny, or terminate a lease.
This contract is available through the authenticated staff tRPC API. Tenant UI
controls and move-out integration are separate work.

## Read an assessment

`tenants.list` and `tenants.byId` return the following fields with the tenant record.
Both procedures require **Tenants → View** in the active organization.

| Field | Meaning |
| --- | --- |
| `rentAgain` | `YES`, `NO`, `REVIEW`, or `null` when no assessment is recorded. |
| `rentAgainReason` | Saved reason, or `null`. A reason is required for `REVIEW`. |
| `rentAgainChangedAt` | Server timestamp of the last assessment or reason change, or `null`. |
| `rentAgainChangedById` | Staff user ID, or `null` if no change was recorded or the user was deleted. |
| `rentAgainChangedByName` | Staff name captured at the last change, retained if the user is deleted. |

New tenants and tenants created before this feature start with all five fields
unset. `REVIEW` is an explicit assessment, distinct from `null`.

## Update an assessment

Call `tenants.update` with the existing required contact and account fields, plus
`rentAgain` and, when needed, `rentAgainReason`. The procedure requires
**Tenants → Edit** and only updates tenants in the active organization. For example:

```json
{
  "id": 42,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane@example.test",
  "accountStatus": "invitation_pending",
  "insuranceStatus": "not_on_file",
  "rentAgain": "REVIEW",
  "rentAgainReason": "Check references from the previous tenancy."
}
```

Reasons are trimmed and limited to 2,000 characters. A PostgreSQL database check
also requires a nonblank reason for `REVIEW`, including writes outside the API. `REVIEW` with a missing,
null, or whitespace-only reason returns `BAD_REQUEST`. When changing only the
reason, send the decision with it. `YES` and `NO` may include a reason; omitting
it when supplying a decision clears the previous reason.

Omit both assessment fields to preserve the decision, reason, and audit details
during unrelated edits. To clear an assessment, send `rentAgain: null` without a
nonempty reason. Clearing a previously saved assessment records who cleared it
and when. Sending the same normalized decision and reason preserves the previous
audit details.

The server takes the author from the signed-in session and the timestamp from
server time. Client-supplied audit fields cannot override them. A concurrent
update can return `CONFLICT`; refresh the tenant before retrying.

These procedures use the existing staff tRPC API. This feature does not introduce
REST tenant read or update endpoints or grant API tokens access to these procedures.


Tenant image completion and deletion return only `id` and `imageObjectKey` (null
after deletion), including when called with an API token. They do not return
re-rental assessments, reasons, or author details. Read those through the staff
tenant procedures described above.
