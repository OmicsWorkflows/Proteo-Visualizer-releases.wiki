# WIKI page still to be updated to the current Proteo-Visualizer version

# Chart View

Chart View provides interactive graphical views based on data stored in Project Tables.

## Charts and Tables

Each Chart has a source Table and uses data according to its chart configuration. The Table View selector is also available in Chart View, allowing the same underlying data to be viewed through different saved Table Views.

The selected Table View can therefore influence which rows are emphasized, filtered, or otherwise represented by the chart.

## Chart types

The 2.10.x workshop manual documented these chart types:

- box plot;
- violin plot;
- scatter plot;
- volcano plot.

Check the current release for additional chart types.

## Interactive controls

Charts are interactive. Depending on chart type and current implementation, interactions can include:

- zooming;
- panning/scrolling;
- point selection;
- box selection;
- lasso selection;
- hiding/showing legend categories;
- hover information;
- configurable point annotation.

## Volcano plots

A common volcano-plot configuration uses:

- **x axis:** log2 fold change;
- **y axis:** `-log10` transformed P value or adjusted P value.

For example, an adjusted P value of `0.01` becomes `2` after `-log10` transformation.

Thresholds and annotation fields can be configured in the chart settings.

## Showing filtered-out points

The workshop version could display points filtered out by the active Table View in a different visual state when **Show filtered out data** was enabled. This is useful when you want the full statistical context but still want the active Table View to define the highlighted subset.

## Selecting chart points and returning to Table View

One powerful workflow is:

1. select points in a chart using box or lasso selection;
2. save the modified Table View as a new Table View;
3. switch to Table View;
4. filter the checkbox/selection column for checked rows.

This turns a graphical selection into a reusable tabular subset.

## Export charts

The 2.10.x interface supported downloading charts as:

- SVG - vector graphics;
- PNG - raster graphics.

The exported chart reflects the current interactive/configured state at the time of export.

<!-- TODO screenshot: current Chart View -->
<!-- TODO screenshot: chart toolbar and export controls -->
<!-- TODO screenshot: box/lasso selection transferred to Table View -->
