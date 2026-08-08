# WIKI page still to be updated to the current Proteo-Visualizer version

# Exporting Data

Use Table View's **Export** function when you need to continue working with Proteo-Visualizer data in Excel, R, Python, KNIME, or another analysis environment.

## Export from the active Table View

1. Open the relevant Table.
2. Select the Table View that represents the subset/layout you want.
3. Click **Export**.
4. Choose the desired file format and export options.
5. Run the export.

## Filtering and column options

The 2.10.x export dialog allowed control over whether to include:

- rows filtered out by the active Table View;
- columns that are not currently set/shown;
- additional column annotations/descriptions, depending on output format.

The exact option names and current set of export formats should be verified in the latest application.

## Export location

Earlier versions wrote exported data below the selected Workspace, under an exports/data-style directory, and showed the final location after the export completed.

Use the location reported by the current application rather than assuming a fixed path.

## Preserve provenance

For reproducible downstream analysis, record:

- Project name/version;
- active Table;
- active Table View;
- whether filtered-out rows were included;
- whether hidden/unset columns were included;
- export date;
- Proteo-Visualizer version.

<!-- TODO screenshot: current Export button -->
<!-- TODO screenshot: current Export data dialog -->
