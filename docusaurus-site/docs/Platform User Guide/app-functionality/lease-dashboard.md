---
title: Lease Dashboard
slug: /lease-dashboard
---
Use **Leases** in the sidebar to review lease records across the portfolio.

The dashboard summarizes all leases, active leases, leases expiring in the next 90 days, and leases in notice. Search
by property, unit, or resident, and use **Filters** to narrow the list by status. Select a lease to open its details,
including its term, monthly rent, rent due day, property, unit, and associated residents.

Archived leases are excluded from the default directory. Archiving preserves lease history and contractual status,
so it does not change occupancy or operating metrics. Restoring a lease returns it to the directory.

## Add a Lease

1. Select **Lease** in the page header.
2. Choose an available property unit. Parcelis immediately creates a draft lease, which is also visible on the
   Lease dashboard with a **Draft** status.
3. Add residents, monthly rent, the security deposit amount, and billing responsibility. In **Lease terms**,
   set the term dates and rent invoice item. Enter a due date for each deposit. Joint billing creates one
   shared deposit for all residents. Individual billing creates a deposit for each resident with a positive share.
   Select **Already collected** to record the payer, amount, payment date, and method. Recording a payment
   requires Invoices Edit permission. If **Settings → Leasing → General** allows partial invoice payments, you
   can set **Partial payments** for this lease in the **Residents** step. If the draft lease allows partial payments,
   you can still finalize it with a recorded partial deposit receipt after the organization turns partial payments
   off. The receipt reduces the deposit invoice balance by the amount collected.
   Changes save automatically while you work.
4. Leaving the wizard preserves the draft. **Lease** always opens a fresh property/unit selection screen.
   To continue saved work, select **Resume draft** under **Unfinished leases** on the dashboard. Drafts show their
   property, unit, and last update, even before residents have been added. **Discard** permanently deletes a draft
   after confirmation.
   Selecting a unit with an unfinished lease offers **Resume draft**, **Discard and start new**, or
   **Choose another unit**. Discarding requires permission to delete leases.
5. Review the planned rent and deposit invoices, including each deposit due date and amount collected.
   Select **Finalize lease**.

New leases require an unarchived property, unit, and all selected residents. If a selection was archived
after you saved the draft, unarchive it or go back and replace it before finalizing. Renewal drafts carry
forward eligible residents. Adding a resident through an amendment also requires an unarchived tenant.

A lease starting on or before the current date in the organization's timezone becomes **Active**. A later start date becomes **Scheduled**
and does not count as current occupancy until activation. Parcelis checks the unit's lease dates before completing
the draft. Completing it creates the full rent invoice schedule for a fixed term spanning at most 120 calendar months,
or the first 12 calendar months for a month-to-month lease. A fixed term spanning more than 120 months cannot be
finalized. Scheduled leases receive their invoices at finalization; activation does not create another schedule.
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

## Currency

Rent, deposits, and amount allocations show their currency code and preserve fractions.
Enter major units, such as `1200.25` for USD rent of $1,200.25. Percentage allocations are
percentages of the saved rent or deposit and do not change currency. The review step and
lease details use the saved lease currency, including when resuming a monetary draft.

Lease rent, deposits, and resident allocations use the organization's currency, currently US dollars (USD).
Saving an entered amount binds the draft to that currency and permanently locks the organization's currency.
A zero deposit or zero resident allocation also counts. A draft with no entered amounts keeps its currency unset;
adding residents or saving blank amounts does not bind it.

Clearing amounts, changing billing responsibility, or discarding a draft does not remove an existing organization
currency lock. Rent invoices inherit the saved lease currency when the lease is completed. Failed saves roll back
the affected lease, allocation, and invoice changes together with any new currency lock.
