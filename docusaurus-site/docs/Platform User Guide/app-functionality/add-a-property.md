---
title: Add a Property
slug: /add-a-property
---
Use the property drawer when onboarding a new property.

## Required Fields

- Property address.
- Property name.
- Property type.
- Planned unit capacity.
- A unit name, market rate, and unit type for each unit you add.

## Optional Fields

- Address line 2.
- Property contact name.
- Property contact email.
- Property contact phone.
- Property contact address.
- Tags.
- Operational status (Active by default).
- A property image in JPG, PNG, or WebP format up to 2 MB.

## Steps

1. Select **Property** or **Add property**.
2. Enter the property address.
3. Enter the property name.
4. Choose the property type.
5. Enter the **Planned Unit Capacity**.
6. Select existing tags or add a custom tag to organize the property.
7. Expand **Property Contact Info** if contact details should be stored with the property.
8. In the **Property Image** panel, to the left of the details form, select an image to upload. This is optional.
9. Select **Next** to open **Unit Details**.
10. Complete the unit cards for the spaces you want to track. You can remove the blank card to save a property with zero units.
11. Select **Create Property** to save the property and upload the selected image.

On a phone, open **Actions** in the drawer footer to select **Cancel**. On the **Unit Details** step,
the menu also offers **Back**. The primary action stays visible.

## Notes

- State fields are stored as two-letter uppercase regions.
- Planned capacity is editable. The portfolio and property views count saved, unarchived units for occupancy.
- Unit utilities and amenities come from Parcelis unit option records.
- If you close the drawer after making changes, Parcelis asks you to confirm before discarding unsaved work.
- Uploaded images are stored in MinIO under `properties/{propertyId}/images/{imageId}.{extension}`. Each property can have one current image; uploading a replacement updates the image used throughout Parcelis.

## Operational Status

Choose **Operational Status** in Property Details when creating or editing a property:

- **Active**: the property is in normal operation.
- **Leasing**: the property is being marketed or prepared for new leases.
- **Maintenance**: the property is undergoing work that affects its operation.

These statuses are managed manually. Lease occupancy and maintenance tickets do not change them automatically.
The selected status appears in the property directory and can be used in its Status filter. The portfolio's actively
leasing count includes properties marked Leasing.

**Archived** remains a separate action. Unarchive a property before changing its operational status; saving other
property details does not unarchive it.
