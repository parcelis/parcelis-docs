---
title: Unit Archive Lifecycle
slug: /unit-archive-lifecycle
---

Authenticated organization API tokens and browser sessions can archive or restore units.
Browser users need **Units → Archive** permission for both operations. Units are always scoped
to the authenticated organization; foreign or missing IDs return **404**.

| Request | Result |
| --- | --- |
| `POST /api/v1/units/{id}/archive` | Sets `archivedAt` and returns the unit in `data`. |
| `POST /api/v1/units/{id}/reactivate` | Clears `archivedAt` and returns the unit in `data`. |
| `GET /api/v1/units?archived=active` | Lists unarchived units; this is the default. |
| `GET /api/v1/units?archived=archived` | Lists archived units. |
| `GET /api/v1/units?archived=all` | Lists both. |

The list also accepts `propertyId`. `GET /api/v1/units/{id}` can return an archived unit.
Repeated archive or restore requests are idempotent. A concurrent change can return **409**;
reload the unit and retry.

Archive/restore changes only archive state. Active and scheduled leases, invoice balances,
maintenance requests, and notes remain intact. Creating, renewing, saving, or finalizing a new
lease assignment to an archived unit is rejected. Restore the unit before continuing.
Existing leases still run through their normal lifecycle and retain their billing obligations.
A hard delete remains unavailable when the unit has lease, invoice, maintenance, or note history.
