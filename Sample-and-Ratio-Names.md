# WIKI page still to be updated to the current Proteo-Visualizer version

# Sample and Ratio Names

**Sample/Ratio Names** tell Proteo-Visualizer which variable parts of repeated column names correspond to biological samples, technical samples, replicates, or statistical contrasts.

## Example

Imagine a Project with samples:

```text
Control_1
Control_2
Control_3
Treatment_1
Treatment_2
Treatment_3
```

and statistical contrasts:

```text
Treatment-Control
Control-Treatment
```

These names can occur inside many physical column headers. Proteo-Visualizer combines them with [Multiple Headers](Multiple-Headers) to recognize those column families.

## Inspect actual column names first

Before editing Sample/Ratio Names, understand the real imported Tables. The Variables/Columns area has historically shown information such as:

- original column name/accession;
- source Table;
- displayed name;
- internal header ID.

Do not configure Sample/Ratio Names from memory when the input table can be inspected directly.

## Ways to populate the names

The 2.10.x interface supported:

- manual editing;
- **Auto-guess**;
- importing a TSV containing the names.

### Auto-guess

Auto-guess searches imported column names using the Multiple Header definitions and proposes variable name fragments.

Review the results. Partial prefix/suffix overlaps can generate false candidates, such as a true sample name followed by an analytical suffix.

### Import from TSV

For standardized pipelines it can be easier and more reproducible to generate the list externally and import it.

## Ordering

After the correct names are present, arrange them in a biologically meaningful order, for example all Control replicates followed by all Treatment replicates, then statistical contrasts.

The global order becomes a useful default for Table Views, although individual Table Views can override the shown/hidden state and order.

<!-- TODO screenshot: current Sample/Ratio Names table -->
<!-- TODO screenshot: current Auto-guess result -->
