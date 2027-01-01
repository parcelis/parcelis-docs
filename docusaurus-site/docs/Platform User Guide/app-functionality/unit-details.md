---
title: Unit Details
slug: /unit-details
---
Unit market rates use the active organization's currency. Enter major units of the displayed
currency, such as `950.25` for USD 950.25. Saving a market rate locks the organization's currency.
Switching organizations refreshes the applicable currency; rates are not converted between currencies.

Use the **Unit Details** step in the property drawer to review, add, edit, or remove units for a property. Select a unit from its property's unit list to open its dedicated unit page.

## Unit Page

The unit page shows the unit's occupancy, type, market rent, bedroom and bathroom counts, square footage, and property address.

Use **All Units** in the page header to switch to another unit at the same property or return to the property page, including on mobile.

The page also provides these operational summaries when data is available:

- Current lease dates and status.
- Tenant contact information.
- Monthly rent, collected amount, and outstanding balance.
- Upcoming invoice amounts and due dates.
- Included utilities and amenities.
- Open maintenance requests, including their status, priority, and due date. Select a request to open its maintenance
  detail page.

When a unit has an unfinished lease draft, its page shows a **Pending lease draft** warning with **Continue draft**.
The warning does not mark the unit occupied or reserve it; multiple drafts are shown as separate resume actions.

On larger screens, the header groups **Edit Unit**, **All Units**, and **Actions**. On mobile, Edit Unit moves into Actions.

## View All Unit Invoices

**Upcoming Invoices** lists outstanding invoices due in the future, earliest due date first.
Paid, voided, and already-due invoices are excluded.

Select **View All** on the **Upcoming Invoices** card to open the Income dashboard filtered to the current unit.
The unit filter is included in the URL, so it remains selected after reloading or sharing the link.
Use the Income dashboard's filters to change or clear the unit selection.
**View All** is available only when you have both Invoices View and Leases View permissions.

## Edit a Unit

On a unit page, select **Edit Unit**. Parcelis opens the property drawer directly on the selected unit's expanded **Unit Details** card. Update the unit fields, then select **Save** to apply the changes.

## Notes

Select **Actions → Add Notes** in the page header to open the Notes drawer. Add internal unit context such as access
instructions, condition details, or renewal reminders. Use a note's vertical actions menu to edit or delete it.
The **Files** tab is reserved for future attachments.

## Create Maintenance

Select **Actions → Create Maintenance** to create a request for this unit. If a photo upload fails, the ticket and
successfully attached photos are saved. The error lists the failed photos and includes **View ticket**; open the
ticket and use **Edit Maintenance** to attach those photos again. Editing requires maintenance edit permission.

## Unit Cards

Each unit appears as a card with these primary fields:

- Unit name.
- Market rate.
- Unit type: Residential or Commercial.

The card header also shows bedroom, bathroom, and square-foot summary chips. Empty values display as `0`.

## Expanded Details

Select **Unit Details** in a unit card to expand additional fields:

- Bedrooms.
- Bathrooms.
- Square feet.
- Included utilities.
- Amenities.

Utilities and amenities are loaded from Parcelis unit option records.

## Add a Unit

Use **Add Unit** to add another unit card to the property. New units must have a unit name, market rate, and unit type before the property can be saved.

## Remove a Unit

Use the trash action on a unit card to remove it from the property. Parcelis asks for confirmation before removing the unit from the edit form.

## Archive or Restore a Unit

With **Units → Archive** permission, select **Actions → Archive Unit** and confirm.
The unit leaves the default property unit list and new lease selectors. On the property page,
use **Unit archive status → Archived units** or **All units** to find it again.
Open the unit and select **Actions → Unarchive Unit**, then confirm to restore it.

Archiving does not terminate active or scheduled leases, cancel invoices, remove debt,
or delete maintenance requests or notes. Existing obligations continue, and the unit detail
page remains available. New leases and renewals cannot be assigned to an archived unit.
A lease draft whose unit was archived cannot be saved or finalized until the unit is restored.
Restoring a unit does not change its leases or bypass existing lease overlap checks.

Operational unit counts and occupancy exclude archived units. Planned property capacity,
lease history, rent, and receivables remain intact. The **All Units** menu shows active units
and retains the current unit when viewing an archived record.

## Delete a Unit

With **Units → Delete** permission, select **Actions → Delete Unit** and confirm.
Deletion is allowed only when the unit has no lease, invoice, maintenance, or note history.
Archive a unit with history instead of deleting it.
