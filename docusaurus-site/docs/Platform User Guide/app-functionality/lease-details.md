---
title: Lease Details
slug: /lease-details
---
Open a lease detail page by selecting a lease from the **Leases** dashboard.

On mobile, header actions collapse into the **Actions** menu. On larger screens, primary actions appear beside the menu.

**Renew Lease**, **Notes**, and **Terminate** open the same drawers as the
[Leases dashboard row actions](./lease-dashboard.md#listing-row-actions).
The desktop Renew Lease button uses the same renewal drawer.

**Edit Lease** retains the detail page's amendment workflow; the listing's Edit Lease
action changes payment and continuation settings. **Edit Tenants** uses the same
amendment drawer from both pages, including an effective date and invoice preview.
Submitted changes refresh the affected lease records.

Actions remain subject to their lease and note permissions. Starting a renewal requires
**Leases → Create** and **Leases → Edit**. Finalizing also requires permission to view
properties, units, and tenants and to create invoices. Recording a collected deposit also
requires **Invoices → Edit**. Renewal is unavailable for month-to-month leases, leases
without an end date, or fixed leases configured to continue month to month, unless a
linked renewal already exists. Notes requires both **Leases → View** and
**Lease Notes → View**. Archive, unarchive, deletion, and lifecycle retry retain their
existing controls. Damage reports are not available.


## Summary

The summary header shows the property, unit, lease term, and current lease status. A lease without an end date is
shown as **Month-to-Month**.

Scheduled leases activate on their start date in the organization's timezone. Fixed-term leases end after their
last day, unless they continue month-to-month. These changes update occupancy without generating invoices.
The worker checks PostgreSQL at startup and periodically, so leases still transition after a missed queue job or
worker downtime.

Expand **Lease activity** at the bottom of the page to view its log. It is collapsed by default.
It lists finalization, successful activations and expirations,
plus transition failures that need attention. **Lease started** shows the effective lease start date, including
leases that become active immediately when created or finalized. The event timestamp records when activation
was logged; it can differ from the start date. Existing active or notice leases without an activation log
show their start date and **Log timestamp unavailable**.

Users with **Leases → Edit** can choose **Actions → Retry activation** for a scheduled lease whose start date
has arrived. If it has already passed its fixed end date, the retry closes it without taking occupancy.
**Retry expiration** is available for active or on-notice fixed-term leases past their last day that are
set to end. The worker also retries eligible transitions automatically.

The metric cards show the monthly rent and the rent due day. If no rent due date is available, Parcelis shows
**Not set**.

## Lease Information

The Lease Information card includes:

- Property
- Unit
- Lease start and end dates
- Monthly rent
- Rent due date

Select the property or unit to open its corresponding detail page.

## Associated Tenants

The Associated Tenants card lists the current residents of the lease. Select a tenant to open their tenant profile, or select **Preview** to open their lease record in a drawer.

For a shared lease, each tenant card also lists the other **Co-tenants**. Select a co-tenant's name to open
their tenant profile. The tenant lease record drawer shows everyone assigned to the selected lease,
including the tenant whose record is open. These lists reflect the lease's saved tenant assignments.
Single-tenant cards do not show a co-tenant list.

## Correct a Recorded Lease End

Before the recorded end passes, open **Actions → Terminate** again and enter the corrected last day and reason.
Review the effect on the unit and invoices before confirming. The unit must be available through the new end date.
Resolve a linked renewal or pending amendment if it blocks the change.

Voiding or restoring rent invoices requires **Invoices → Edit**. Creating missing rent invoices requires
**Invoices → Create**. When restoring a previously voided rent invoice, Parcelis verifies that its saved due date
matches the rent schedule. The original final-period charge stays at its saved amount. Review billing if the
correction adds days to that period.

To record the first end date or cancel before move-in, see [Terminate a lease](./lease-dashboard.md#terminate-a-lease).

## Renew a Lease

Select **Renew Lease** to create or reopen a linked renewal draft for an active, notice,
ended, or scheduled fixed-term lease. Users with **Leases → View** can open the linked draft
from **Lease activity**. Archived leases, drafts, leases without a fixed end date, leases
that continue month to month, and leases missing a property or unit cannot be started.
When renewal is blocked, the action explains the next step. If a renewal already exists,
the action opens or resumes it.

The renewal starts the day after the source lease ends by default and cannot start on or
before the source end date. For a **Notice** lease, confirm that the residents are staying
under a new lease and enter a reason. For an **Ended** lease, confirm the agreed start date.
If the start is later than the day after the source end date, the wizard shows the vacant
period. A renewal from an ended lease can start before the current date in the organization's
time zone; the wizard warns that this creates backdated charges and requires a separate
confirmation at finalization.

The wizard shows a **Renewing Lease #X** banner that links to the source lease. It carries
forward eligible residents, rent, rent item, due day, billing responsibility,
partial-payment policy, currency, and the proposed start date.

By default, the renewal carries over the existing deposit. Parcelis copies the source
deposit amount to the successor for the record, keeps the source deposit invoices and
balances unchanged, and creates no new deposit invoice. Choose **Create a new deposit
charge** to set new deposit terms; the wizard shows the source deposit history and warns
that this creates a second deposit charge. A new deposit charge requires confirmation at
finalization.

The **Review** step lists the planned new rent invoices with their periods, due dates,
amounts, and any past-due status, plus totals and the source lease invoices and balances
when you have **Invoices → View**. It also shows the deposit treatment and any blocking
conflicts. Resolve overlapping leases or existing billing on the unit before you finalize.
Parcelis never voids or credits source invoices automatically.

Finalizing creates only the successor's planned rent invoices and links the two leases. The
source lease shows a link to its renewal or successor, and the successor shows its previous
lease. Future starts become **Scheduled** and activate on the start date; immediate starts
transfer unit occupancy without double counting. The draft and new invoices use the source
lease's currency when it has one. When resuming an older renewal draft saved without a
reason, enter the reason before finalizing.

## Amend a Finalized Lease

Choose **Edit Lease** to revise rent, the due day, or the contractual end date of a fixed term.
Use [Terminate](#correct-a-recorded-lease-end) to correct an end you have already recorded. Choose
**Actions → Edit Tenants** to update the roster. The security deposit total stays fixed.

1. Choose the lease start date or the first day of a future billing month in the organization's time zone.
2. Enter the changes and a reason, then select **Preview invoices**. Review the invoices to add, update, or remove.
3. Select **Apply amendment**. If the preview expires or an invoice changes, review a fresh preview before applying.

![Lease amendment invoice preview with an updated rent amount and due date](/img/lease-amendment-preview.png)

The current rent, end date, and residents remain visible until the amendment takes effect. **Lease activity**
records the reason, effective date, and revised terms. Returning residents keep their earlier occupancy history.

For a month-to-month lease, the preview covers 12 billing months starting on the effective date.
Invoices for periods that start before the effective date and invoices with issuance, payment history, manual
edits, or notes are protected. Invoices already due are also protected. Upgrading protects earlier rent invoices
because prior versions did not track PDF downloads. New rent invoice PDFs are marked issued when downloaded.

Amendments are available on scheduled, active, and notice leases. Preview requires **Leases → View and Edit**
and **Invoices → View**. Apply also requires **Invoices → Edit**, plus **Create** for added invoices or
**Delete** for removed invoices. Changing the roster, billing responsibility, or tenant shares requires
**Tenants → View**. Changing rent on an individually billed lease also requires updating its tenant shares.

## Archive or Delete a Lease

Open **Actions → Archive Lease** and confirm to hide a lease from the default lease directory. Archiving preserves its status, tenant assignments, and invoices; it does not terminate the lease or change occupancy. Use the directory's **Archive Status** filter to find archived leases, then **Actions → Unarchive Lease** to restore one.

Use **Actions → Delete Lease** only for a draft without invoices. Deletion requires confirmation and permanently removes the draft and its tenant assignments. Existing tenant records remain available.

Opening a lease detail URL requires **Leases → View**, independently of property viewing permission. If loading your permissions fails, select **Retry** to try again.

Lease actions use lease permissions independently of property permissions. Viewing or editing properties does not grant access to lease records or lifecycle actions.
