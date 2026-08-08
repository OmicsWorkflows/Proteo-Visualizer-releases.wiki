# WIKI page still to be updated to the current Proteo-Visualizer version

# Columns and Visual Formats

Table Views control both **which columns are shown** and **how those columns look**.

## Show, hide, and reorder columns

Use the **Columns** control in Table View to open the column configuration dialog.

The 2.10.x interface separates columns into shown and hidden groups and provides controls to move selected columns between the groups and to change their order.

Column groups marked `(MULTIPLE)` represent sets of related columns, typically repeated across sample or ratio names.

After applying a column-layout change, remember that it is a Table View change and must be saved if you want it to persist.

## Column metadata and formatting

The column menu can expose settings for:

- left separator display;
- header background;
- displayed column name and shorter name;
- column description/help text;
- text styling;
- cell background;
- numerical rounding;
- scientific notation;
- Visual Format;
- duplication or hiding of a column.

> **Important:** In the workshop version, editing a column's name or description was a **Project-global** change rather than a Table-View-specific change. Verify this behavior in the current release before editing shared metadata.

## Visual Formats

The 2.10.x manual documents the following Visual Formats. The current release may contain additional formats or changed settings.

### Default

Displays the value using the base format stored in the Project database, subject to normal column formatting.

### Hyperlink

Builds a clickable URL from a pattern containing the current cell value or another column value.

A typical use is linking a protein accession to an external database. The URL can include:

- a common prefix;
- a row-specific value placeholder;
- a common suffix;
- a delimiter when one cell contains multiple values that should create multiple links.

When a protein-group identifier contains semicolon-separated protein accessions, make sure the delimiter has the biological meaning you expect before turning each item into a separate link.

### Progress bar

Uses a cell background bar whose length reflects the numerical value relative to a selected maximum. This can give a quick visual impression of values such as protein length or coverage.

### Popup - Sequence

Can show a protein sequence in a popup and highlight sequence regions using peptide-level data from another Table.

A sequence-coverage configuration can require:

- the protein sequence source;
- the protein identifier used to link Tables;
- the peptide sequence column;
- a correctly configured link between the protein and peptide Tables.

The 2025 manual notes that the sequence popup used rows in the source peptide Table and did not automatically inherit arbitrary row filtering from an active peptide Table View. Re-test this in current versions.

### Heatmap background

Applies a background gradient to numerical values. This is useful for highlighting, for example, adjusted P values or quantitative ranges.

For statistical significance, one possible design is to make values above a significance threshold visually neutral and increasingly emphasize smaller adjusted P values. The colors and thresholds are presentation choices; use conventions appropriate for your report.

## Duplicating a column

A duplicated column can be useful when the same underlying value should be displayed in two different ways, for example once as a number and once with a graphical Visual Format.

<!-- TODO screenshot: Columns dialog -->
<!-- TODO screenshot: current column formatting menu -->
<!-- TODO screenshots: one current example for each supported Visual Format -->
