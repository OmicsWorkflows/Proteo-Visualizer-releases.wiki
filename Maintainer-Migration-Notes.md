# WIKI page still to be updated to the current Proteo-Visualizer version

# Maintainer Migration Notes

This page is intended for maintainers while converting the 2025 workshop manual into current documentation. It is deliberately not linked from the main sidebar.

## Migration source

Initial Wiki text was generated from:

```text
P-V_workshop_2025-05-29_update 2025-06-07.pdf
```

The manual describes mainly Proteo-Visualizer 2.10.2 with several notes about 2.10.3 and 2.10.5.

## Priority checks before calling the Wiki current

### Installation

- Confirm current archive names and supported CPU architectures.
- Confirm Windows startup/security behavior.
- Confirm macOS signing/notarization instructions.
- Confirm whether Linux `chrome-sandbox` ownership/setuid changes are still needed.
- Confirm whether `--disable-setuid-sandbox` remains relevant.

### Project and application settings

- Confirm current Settings section names.
- Check whether Simple View or other main tabs should be documented.
- Confirm global versus Project-specific settings.
- Confirm whether the unsaved-change warning preference remains global.

### Table View

- Verify terminology and button labels.
- Verify all Visual Formats currently available.
- Verify whether column name/description remains Project-global.
- Verify Boolean filtering capabilities across columns.
- Verify behavior of linked Table Views.
- Verify sequence popup behavior relative to filters.

### Charts

- Update complete chart-type list.
- Verify selection transfer between Chart View and Table View.
- Verify export formats.
- Document any new chart-management/import formats.

### Project creation

- Verify supported input formats.
- Verify current Project config save/import workflow.
- Verify Sample/Ratio Names Auto-guess.
- Verify Multiple Header Auto-guess and match-count behavior.
- Verify current chart-definition import format.

### Export

- Confirm current data export formats/options and output location.
- Confirm `.pvproj` structure and raw-input-table option.

## Screenshots

The migration intentionally does not copy the 2025 screenshots. Add current screenshots gradually and keep filenames stable, for example:

```text
images/projects-overview.png
images/workspace-dialog-windows.png
images/table-view-overview.png
images/table-view-filter.png
images/visual-format-hyperlink.png
images/chart-view-volcano.png
images/settings-multiple-headers.png
```

Avoid figure numbers. Place each image directly below the step it illustrates so images can be replaced without renumbering the entire manual.

## Workshop material

The original manual contained expired FileSender URLs. Do not restore them. If the training data should remain available, upload it to a durable repository/archive and link it from [Workshop 2025](Workshop-2025).
