# WIKI page still to be updated to the current Proteo-Visualizer version

# Filtering and Sorting

Table Views can store row filters and sorting rules. This makes them useful for representing analytical questions rather than merely formatting columns.

## Apply a filter

1. Locate the column you want to filter.
2. Open its filter control, historically represented by a funnel icon.
3. Choose an operator.
4. Enter the comparison value.
5. Apply the filter.

For example, to keep rows with an adjusted P value below `0.05`, use a numerical filter equivalent to:

```text
adjusted P value < 0.05
```

## Multiple criteria on one column

A column can contain multiple filter criteria. The 2.10.x interface allowed them to be combined with **AND** or **OR**.

For example, to retain large positive or negative log2 fold changes:

```text
log2FC > 1 OR log2FC < -1
```

This corresponds to fold changes above 2 or below 0.5.

## Filters on different columns

The workshop version combined filters placed on different columns using **AND**. Thus a view containing:

```text
(log2FC > 1 OR log2FC < -1)
AND
adjusted P value < 0.05
```

shows rows that satisfy the fold-change criterion **and** the statistical-significance criterion.

If you need more complex Boolean logic across columns, verify whether the current release supports it directly or whether another mechanism such as precomputed checkbox/flag columns is more suitable.

## Sorting

Sorting is also part of the Table View. A results-oriented view might, for example, be filtered for significant proteins and sorted by decreasing absolute effect size.

## Filters affect row counts

When filters are active, the Table navigation area distinguishes the filtered row count from the total row count.

## Save the view

Filtering and sorting changes are not useful as reusable documentation unless you save the Table View afterward.

→ [Saving and managing Table Views](Saving-and-Managing-Table-Views)

<!-- TODO screenshot: current filter dialog -->
<!-- TODO screenshot: active filter and sorting indicators in column headers -->
