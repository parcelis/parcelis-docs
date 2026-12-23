---
title: Lease Dashboard
slug: /lease-dashboard
---
Use **Leases** in the sidebar to review lease records across the portfolio.

The dashboard summarizes all leases, active leases, leases expiring in the next 90 days, and leases in notice. Search
by property, unit, or resident, and use **Filters** to narrow the list by status. Select a lease to open its details,
including its term, monthly rent, rent due day, property, unit, and associated residents.

Archived leases are excluded from the default directory. Archiving preserves lease history and contractual status,
so it does not change occupancy. Select **Filters → Archive Status → Archived** to find
archived rows, then use **Unarchive** to restore a lease. Archived records are excluded from active and notice metrics.

## Add a Lease

Rent, deposits, and resident allocations show the applicable currency and accept major units.
For USD, enter `1200.50` for USD 1,200.50. Extra nonzero decimal places and amounts above the
supported limit are rejected. A saved lease retains its currency when resumed or reviewed;
an unsaved organization currency selection does not change its amounts. Saving monetary data
permanently locks the organization's currency. No exchange-rate conversion is applied.

1. Select **Lease** in the page header.
2. Choose an available property unit. Parcelis immediately creates a draft lease, which is also visible on the
   Lease dashboard with a **Draft** status.
3. Add residents, monthly rent, the security deposit amount, and billing responsibility. In **Lease terms**,
   set the term dates and rent invoice item. Enter a due date for each deposit. Joint billing creates one
   shared deposit for all residents. Individual billing creates a deposit for each resident with a positive share.
   Select **Already collected** to record the payer, amount, payment date, and method. Recording a payment
   requires Invoices Edit permission. You can enter a smaller amount if the lease allows partial payments.
   Changes save automatically while you work.
4. Leaving the wizard preserves the draft. **Lease** always opens a fresh property/unit selection screen.
   To continue saved work, select **Resume draft** under **Unfinished leases** on the dashboard. Drafts show their
   property, unit, and last update, even before residents have been added. **Discard** permanently deletes a draft
   after confirmation.
   Selecting a unit with an unfinished lease offers **Resume draft**, **Discard and start new**, or
   **Choose another unit**. Discarding requires permission to delete leases.
5. Review the planned rent and deposit invoices, including each deposit due date and amount collected.
   Select **Finalize lease**.

A lease starting on or before the current date in the organization's timezone becomes **Active**. A later start date becomes **Scheduled**
and does not count as current occupancy until activation. Parcelis checks the unit's lease dates before completing
the draft. Completing it creates the full rent invoice schedule for a fixed term spanning at most 120 calendar months,
or the first 12 calendar months for a month-to-month lease. A fixed term spanning more than 120 months cannot be
finalized. Scheduled leases receive their invoices at finalization; activation does not create another schedule.
If you retry finalization after activation and the lease terms and settings are unchanged,
Parcelis returns the existing lease and billing summary. If the lease was edited, reload its details.
Partial first and last months are prorated. The wizard creates separate **Security deposit** invoices.
A deposit with no payment stays outstanding. A recorded payment reduces its balance, and a full payment
marks it paid. These entries record money already received.
The rent item name and default description are copied into each generated invoice. Manage the organization catalog in
**Settings → Invoicing**. Use `{month}` and `{year}` in a charge's default description to include each invoice's
billing period, for example, "Monthly rent for January 2027." Later catalog edits do not change saved invoices.

Creating a completed lease from a resident record uses the same rent schedule. Draft leases have no invoices until
they are completed. Creating a completed lease requires permission to create both leases and invoices.

Units with an active or notice-period lease are unavailable for a new lease. A lease with no end date is displayed as
**Month-to-month**.


## Listing row actions

These workflows are available from each row’s **Actions** menu on the **Leases**
dashboard, in grouped and ungrouped views. The Lease Details header opens the same
workflow drawers and Notes drawer.

Open a lease detail page by selecting its lease number or choosing **Actions → View** on its row in the
**Leases** dashboard. The row menu is available in grouped and ungrouped views and requires Leases View
permission. For an unfinished lease with a saved draft, users with Leases Edit permission can choose
**Resume draft** to continue the existing lease wizard.

The row menu also provides **Archive** or **Unarchive** with Leases Archive permission. Archiving requires
confirmation; unarchiving restores the lease to the default directory. With Leases Delete permission,
eligible draft rows provide **Delete**, with a permanent-deletion confirmation. The server rejects deletion
if the draft has invoices or has already been finalized. Row-menu deletion is unavailable when invoice visibility
is missing, because hidden invoice data cannot establish that a draft is empty. Completed actions refresh the directory and unfinished
lease list. These actions are available in both grouped and ungrouped views.


## Edit lease settings

Choose **Actions → Edit Lease** to change partial-payment and fixed-term
month-to-month continuation settings. This requires **Leases → Edit** and an
unarchived, finalized lease that has not ended. A lease with a termination notice
or linked renewal cannot be changed to continue month to month.

Existing rent, deposit, billing allocations, and contract dates are preserved.
Use **Renew Lease** to review new contract terms, or **Terminate** for an earlier
end date. Unfinished leases use **Resume draft** instead.

## Edit tenants

Choose **Actions → Edit Tenants** from the listing or lease details to open the same
amendment drawer. This requires **Leases → View/Edit**, **Tenants → View**, and
**Invoices → View/Edit** on an unarchived, ongoing lease without a pending amendment.

Choose an effective date from the calendar, update the household and billing allocations,
and enter a reason. Use the calendar's month and year selectors to move between dates. Preview the invoice changes before confirming. A returning resident's prior
occupancy period is preserved. Existing archived residents may remain assigned or be
removed; new archived residents cannot be selected.

Invalid fields are highlighted before a preview request is sent. Select an allowed effective
date, keep at least one resident, and enter a reason. Individual rent and deposit shares
must match the lease totals. Correcting a field clears its error; unchanged submissions
cannot be previewed.

Only eligible future rent invoices are updated from the effective date. Historical
invoices keep their recipients and payments. Protected invoices must be resolved before
the amendment can proceed. At least one resident is required.

## Renew a lease

Choose **Actions → Renew Lease** with **Leases → Create** and **Leases → Edit**.
You can renew an active, notice, ended, or scheduled fixed-term lease. Parcelis blocks
archived leases, drafts, leases without a fixed end date, leases configured to continue
month to month, and leases missing a property or unit. The action explains the next step
when renewal is blocked.

The renewal starts the day after the source lease ends by default and cannot start on or
before the source end date. For a **Notice** lease, confirm that the residents are staying
under a new lease and enter a reason. For an **Ended** lease, confirm the agreed start
date. If the start is later than the day after the source end date, the wizard shows the
vacant period. A renewal from an ended lease can start before the current date in the
organization's time zone; the wizard warns that this creates backdated charges and
requires a separate confirmation at finalization.

Parcelis creates one linked renewal draft and opens the lease wizard with the same property,
unit, eligible residents, rent, rent item, due day, billing responsibility, partial-payment
policy, currency, and proposed start date. The draft copies the predecessor's effective
household at the new start date, excluding former residents. If a renewal already exists,
continue to that record instead. If it is archived, use **Open archived renewal** and
**Unarchive Lease** on its details before resuming; this requires archive permission.
Parcelis does not create another linked draft. If the unit has another unfinished,
unarchived lease draft, renewal creation is blocked. Resume, archive, or delete that draft
before creating the renewal.

By default, the renewal carries over the existing deposit without creating a second deposit
invoice. Choose **Create a new deposit charge** to set new deposit terms; the wizard shows the
source deposit history and warns that this creates a second deposit charge.

Review the new term, rent, deposit, and household allocations before finalizing. The review
step lists the planned new rent invoices, source lease invoices and balances, the deposit
treatment, and any blocking conflicts. Resolve overlapping leases or existing billing on the
unit before finalizing. Parcelis never voids or credits source invoices automatically.
Creating a draft does not create invoices or change occupancy. Finalization links the two
leases and uses the normal invoice and lifecycle process.

Renewal drafts appear under **Unfinished leases** with a **Draft** status. Select
**Resume draft** to continue them. The wizard shows a **Renewing Lease #X** banner that links
back to the source lease, and the source and successor lease details link to each other after
finalization. See [Lease Details](./lease-details.md) for renewal confirmations, permissions,
and finalization behavior.

## Lease notes

Choose **Actions → Notes** to use the shared Notes drawer. Viewing requires both
**Leases → View** and **Lease Notes → View**. Creating, editing, and deleting notes
require the corresponding **Lease Notes** permission. Administrators have these
permissions automatically; configure them explicitly for other roles in Roles &
permissions. Notes are saved to the lease and remain available after archiving.

## Terminate a lease

Choose **Actions → Terminate** with **Leases → Edit**. A pending amendment must take
effect before termination can be recorded. Enter a valid last lease day and a reason, then explicitly confirm the billing policy: the existing final
period charge is retained without additional proration. Only wholly unpaid
invoices for periods beginning after the end date are voided. Payments and
historical invoices are retained. Voiding future invoices also requires
**Invoices → Edit**; without it, termination is rejected without changing the
lease or invoices. This additional permission is not required when no future
invoices need voiding. Parcelis rejects termination if a future invoice
needs a credit, refund, or payment adjustment, or if a linked renewal must first
be resolved. A rejected termination leaves the lease and invoices unchanged. Automatically settled zero-amount invoices
without payment history can be voided; manually settled invoices remain protected.

A future end date places an active lease on notice; the lifecycle worker releases
occupancy after the final day in the organization's timezone. A past end date ends
occupancy immediately. A scheduled lease can be canceled before move-in without
changing occupied-unit counts. The end date cannot extend a fixed lease unless
it is continuing month to month; continued tenancies can end after the original
fixed-term date. Archived
leases must first be unarchived, and ended leases cannot be terminated again.

For a lease that already has a recorded end, see [Correct a Recorded Lease End](./lease-details.md#correct-a-recorded-lease-end).
The source lease must end before a finalized renewal starts. After canceling that renewal before move-in,
you can extend the source lease into the released dates if the unit and billing checks pass.

Lease activity records settings, household changes, renewal creation, and termination
reasons alongside lifecycle transitions. Invoice IDs in termination activity are hidden
from readers without **Invoices → View**; the stored audit record retains them.

A failed background refresh does not discard changes already entered in a lease action drawer. Lease calendar
dates display consistently across browser time zones. Renewal and termination dates
are normalized to UTC calendar days; a renewal must start on a later day than its predecessor ends.
