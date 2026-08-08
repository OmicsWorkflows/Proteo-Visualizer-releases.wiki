# WIKI page still to be updated to the current Proteo-Visualizer version

# Saving and Managing Table Views

Table View changes are not automatically permanent.

## Save

Use **Save** to overwrite the current Table View definition with the current state.

Typical saved properties include column visibility, expanded/collapsed state, filters, sorting, visual formats, and sample/ratio layout.

## Save as...

Use **Save as...** when you want to preserve the current Table View and create a new one from the modified state.

This is safer when experimenting with a prepared report.

## Reload

Use **Reload** to discard unsaved changes and return to the last saved state of the active Table View.

## Locked Table Views

Prepared Projects can contain locked Table Views to protect the intended report layout. The management dialog has historically allowed Table Views to be locked or unlocked.

Prefer creating a new Table View rather than unlocking and modifying an original report view unless you intentionally want to change the Project template.

## Manage Table Views

The Table Views management dialog in the 2.10.x version supported:

- **Lock/Unlock** - prevent or allow saving changes;
- **Edit** - rename the Table View or edit its description;
- **Export** - export a Table View definition in JSON format;
- **Remove** - permanently delete a Table View;
- changing Table View order by drag and drop or sorting.

Verify the exact action names in the current release.

## Unsaved changes warning

When leaving a Table with an edited, unlocked Table View, Proteo-Visualizer can warn that changes have not been saved. The workshop version offered actions equivalent to:

- save;
- save as a new view;
- discard;
- cancel navigation.

It also offered an option to stop showing this warning. Use that option carefully: suppressing the dialog can make unsaved changes easier to lose.

The 2025 manual notes that this preference became a global application setting in version 2.10.5 rather than a Project-specific setting.

<!-- TODO screenshot: current Table Views management dialog -->
<!-- TODO screenshot: current unsaved changes warning -->
