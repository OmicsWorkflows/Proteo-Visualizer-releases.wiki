# WIKI page still to be updated to the current Proteo-Visualizer version

# Samples and Ratios in a Table View

Proteomics data often contain repeated columns for samples, replicates, and statistical contrasts. Proteo-Visualizer uses **Sample/Ratio Names** to recognize these repeated columns and allows a Table View to control which of them are displayed.

## Table-View-specific sample/ratio layout

Use the **Samples/Ratios** control in Table View to:

- hide sample or ratio names that are not relevant to the current view;
- show previously hidden names;
- change their order.

For example, you may prefer biological replicates grouped by condition rather than interleaved by replicate number.

Similarly, if statistical output contains both `A-B` and `B-A` contrasts but the report only needs one direction, the unused ratio name can be hidden from a particular Table View.

## Local versus global ordering

The order set in a Table View applies to that Table View. The Project-level **Sample/Ratio Names** settings define the global list and order used by the Project.

For Project-level configuration, see [Sample and Ratio Names](Sample-and-Ratio-Names).

## Multiple headers

The reason Proteo-Visualizer can hide or reorder many related physical columns together is that it combines Sample/Ratio Names with [Multiple Headers](Multiple-Headers), which describe the fixed prefix and suffix around the sample/ratio part of a column name.

<!-- TODO screenshot: current Samples/Ratios dialog -->
