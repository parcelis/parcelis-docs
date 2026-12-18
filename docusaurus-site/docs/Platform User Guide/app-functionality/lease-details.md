---
title: Lease Details
slug: /lease-details
---
Open a lease detail page by selecting a lease from the **Leases** dashboard.

On mobile, header actions collapse into the **Actions** menu. On larger screens, primary actions appear beside the menu.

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
show their start date and **Log timestamp unavailable**. If
activation or expiration failed, a user with **Leases → Edit** can choose **Retry activation** or **Retry expiration**
from **Actions** once the start date has arrived or the end date has passed, respectively. Reconciliation also keeps
retrying eligible leases automatically.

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

The Associated Tenants card lists the current residents of the lease. Select a tenant to open their lease record in a drawer.

## Change partial payments

On the **Leases** dashboard, open the lease row’s **Actions** menu and select **Edit Lease**. Select or
clear **Allow partial payments**, then save. To turn it on, first enable the organization’s
**Allow partial invoice payments** setting under **Settings → Leasing → General**. You can clear
a saved lease preference while the organization setting is off. Save the change to keep partial
payments off for that lease if the organization enables them again.

## Amend a Finalized Lease

Choose **Edit Lease** to revise monthly rent, the due day, or the end date of a fixed term. Choose
**Actions → Edit Tenants** to change the resident roster. With **Tenants → View**, you can also change billing
responsibility and tenant shares. The total security deposit stays fixed.

1. Select the lease start date or the first day of a future billing month in the organization's time zone.
2. Enter the changes and the reason, then select **Preview invoices**. Review the affected periods, amounts,
   due dates, and recipients. The preview identifies invoices that will be added, revised, or removed.
3. Select **Apply amendment**. If a payment or another edit changes the preview, review a new preview before applying.

Amendments can change eligible future rent invoices, including zero-amount invoices without payment history.
Existing rent invoices are protected at upgrade because earlier versions did not record PDF downloads. After
the upgrade, downloading a rent invoice PDF marks it as issued and protects it from amendment. Payment
history, manual edits, notes, and due dates also protect invoices from changes.

Lease Details shows the current terms, roster, and tenant shares until the amendment's effective date in the
organization's time zone. Expand **Lease activity** to see the changes, effective date, and reason. Apply any
further amendment after the pending amendment takes effect.

Amendments are available for scheduled, active, and notice leases with an eligible property and unit. They
keep the existing property, unit, lease start date, and term type. Apply requires **Leases → View and Edit**
and **Invoices → View and Edit**. Changing billing responsibility, tenant shares, or the roster also requires
**Tenants → View**.

## Archive or Delete a Lease

Open **Actions → Archive Lease** and confirm to hide a lease from the default lease directory. Archiving preserves its status, tenant assignments, and invoices; it does not terminate the lease or change occupancy. Use the directory's **Archive Status** filter to find archived leases, then **Actions → Unarchive Lease** to restore one.

Use **Actions → Delete Lease** only for a draft without invoices. Deletion requires confirmation and permanently removes the draft and its tenant assignments. Existing tenant records remain available.

Opening a lease detail URL requires **Leases → View**, independently of property viewing permission. If loading your permissions fails, select **Retry** to try again.

Lease actions use lease permissions independently of property permissions. Viewing or editing properties does not grant access to lease records or lifecycle actions.
