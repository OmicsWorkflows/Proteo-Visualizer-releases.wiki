# WIKI page still to be updated to the current Proteo-Visualizer version

# Creating Charts for a Project

Charts are Project objects that point to data in a source Table and are often dependent on current sample/ratio names and statistical-result columns.

## Reusing charts from a Project config

Charts inherited from another Project may fail or show the wrong data if:

- a source column was renamed;
- the statistical contrast name changed;
- Sample/Ratio Names changed;
- a Multiple Header no longer matches;
- the source Table mapping changed.

Review every inherited chart after configuring the new Project.

## Import several chart definitions

The 2.10.x interface allowed chart definitions to be imported from TSV. This is useful for standardized pipelines where several similarly configured charts can be generated programmatically.

For example, a pipeline can generate one volcano-plot definition for each statistical contrast and then import the definitions as a batch.

## Create a chart manually

The workshop version provided an add-chart control in Chart View and supported at least:

- box plot;
- violin plot;
- scatter plot;
- volcano plot.

After adding a chart, configure its source Table, columns, labels, thresholds, annotations, and other chart-specific settings.

## Validate the chart against the Table

A chart should be checked together with its source Table View. Confirm that:

- the axes use the intended columns;
- transformations are correct;
- threshold values have the intended meaning;
- selected Table Views filter/emphasize the expected points;
- hover annotation uses informative identifiers;
- exported SVG/PNG is readable.

## Keep chart names descriptive

Prefer names containing the comparison and analytical level, for example:

```text
Treatment vs Control - protein volcano
Treatment vs Control - phosphopeptide volcano
Protein abundance by condition
```

<!-- TODO screenshot: current Charts management window -->
<!-- TODO screenshot: current add-chart configuration -->
