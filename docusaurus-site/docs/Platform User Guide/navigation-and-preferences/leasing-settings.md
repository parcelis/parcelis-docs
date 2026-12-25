---
title: Leasing Settings
slug: /leasing-settings
---

Open **Settings → Leasing → General** at `/o/<organization-slug>/settings/leasing/general`.
Settings and recipients are scoped to the active organization.

## Partial invoice payments

Use **Allow partial invoice payments** to control whether leases may allow partial payments. This switch
saves immediately. Disabling it requires new payments to cover the full balance; staff can still record
receipts received outside Parcelis. Only organization owners and administrators can change this setting.

## Lease admin reminders

Under **Lease admin reminders**, organization owners and administrators can configure advance email notifications sent to active
organization owners and administrators:

- **Lease start reminder**: Enable or disable advance notices for scheduled leases and set how many days before
  the start date (`1–365`, default `7`) to send the reminder.
- **Lease expiration reminder**: Enable or disable advance notices for fixed-term scheduled, active, or notice leases and
  set how many days before the end date (`1–365`, default `30`) to send the reminder. Leases set to continue
  month-to-month after the end date, month-to-month leases, and leases that already have a renewal do not
  trigger expiration reminders.

Reminder schedules follow the organization's timezone in **Settings → Organization → General**. Members without administrator access
see the configured reminder intervals as read-only text. Select **Save reminders** to apply changed intervals;
the button is disabled when nothing has changed. Enter whole numbers from 1 to 365, or disable a reminder.

Changing a reminder interval or timezone reschedules pending reminders. Saving unrelated organization
information or partial-payment preferences leaves reminder settings you have not edited unchanged. The email worker checks the current
lease, reminder schedule, administrator membership, and active account again before sending. If an eligible
administrator changes their account email while a reminder is queued, delivery uses the current verified
account address and retains the same delivery record to prevent a duplicate.

After downtime, a reminder may be delivered on its scheduled local date or the following local date,
but never on or after the lease's start or expiration date. Older reminders are suppressed. If you restore
an archived lease or reenable the same reminder within that window, eligible unsent reminders resume
on the next worker recovery pass, normally within about a minute. Already sent reminders are not sent again.

