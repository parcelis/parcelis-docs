---
title: Manage a Property
slug: /manage-a-property
---
Each property row includes an overflow actions menu.

On mobile, header actions collapse into the **Actions** menu. On larger screens, primary actions appear beside the menu.

## Edit a Property

Use **Edit Property** to update property details, address, planned unit capacity, type, or contact information. Editing requires Properties Edit, Units View, and Units Edit permissions because the drawer saves unit details with the property. The edit action is disabled when any of these permissions is denied, preserving hidden units and preventing saves that would be rejected.

The property drawer also includes **Unit Details**. Use it to add, edit, or remove unit cards associated with the property. Existing units appear in the edit drawer when they are available.

## Property Image

Use the **Property Image** panel below the property drawer menu to upload, replace, or delete the property image. Parcelis accepts JPG, PNG, and WebP files up to 2 MB. The current image appears in the panel, and the property landing page shows it beneath **Edit property** in the header.

Images are kept in the private MinIO bucket using `properties/{propertyId}/images/{imageId}.{extension}`. Replacing or deleting an image also removes its previous object from MinIO. Parcelis supplies short-lived upload and display URLs, so the storage bucket does not need to be public.

You can also open a unit page from the property's unit list and select **Edit Unit**. This opens the same property drawer with that unit expanded.

## Manage Tags

Use the **Tags** field in the property drawer to assign existing tags or add a custom tag. Tags are optional and can be updated whenever you edit the property.

## Remove a Unit

Use the trash action on a unit card to remove a unit from the property. Parcelis asks for confirmation before removing the unit from the edit form.

## Add Notes

Use **Actions → Add Note** in the property detail header to open the Notes drawer. Add internal property context such as ownership
preferences, access details, renewal reminders, or property-specific instructions. The drawer also includes a
**Files** tab; file attachments are not available yet. Use a note's vertical actions menu to edit or delete it.

Adding, editing, or deleting a property note records an activity event with the property name, acting user,
time, and note ID. Deleting a note keeps its activity history. These events track the operation without
storing copies of the note text. Activity queries refresh automatically after a successful note change.
Changes through the legacy notes fields on the property create, update, and update-notes APIs are also logged.
Saving identical note text does not add an activity event. Members without Properties View permission cannot
retrieve property activity events, including through general or property-filtered activity requests.

## Archive a Property

Archiving and unarchiving require Properties Archive permission. Use **Actions → Archive Property** to hide a property from the default property list without permanently deleting it. Archived properties can be found by filtering for archived records. For archived properties, use **Actions → Unarchive Property** to restore them to the active list.

You can archive a property with scheduled, active, or notice-period leases. Those leases and their
outstanding balances remain in effect. Unarchive the property before creating or finalizing leases for
its units. Each unit retains its own archive status.

## Delete a Property

Deleting requires both Properties Delete and Units Delete permissions. Use **Actions → Delete Property** only when the property should be permanently removed and has no history. Properties with leases, invoices, applications, maintenance, notes, or activity must be archived so their records remain available. Parcelis asks for confirmation before deleting.

## Change Operational Status

Open **Edit Property**, choose **Operational Status**, then select **Next → Save**. Choose Active for normal
operation, Leasing for marketing or lease preparation, or Maintenance for property work. Statuses are manual
and do not automatically follow lease or ticket activity. Use the property directory's **Status** filter to find
properties with the selected status. Archived properties must be unarchived through the existing action first.

For API clients, `status` on property creation and update accepts `active`, `leasing`, or `maintenance`.
Omitting it on creation defaults to Active; omitting it on update preserves the current status. Passing
`archived` is rejected. Attempting an operational status update on an archived property returns a conflict;
use the archive/reactivate endpoints to manage archived records.
