# WIKI page still to be updated to the current Proteo-Visualizer version

# Creating Table Views for a Project

After importing new data and correcting the Project's Sample/Ratio Names and Multiple Headers, inherited Table Views may still refer to old samples, ratios, or filters.

## Review inherited views

For each Table View inherited from a Project config:

1. open it;
2. verify that all expected columns exist;
3. verify that sample/ratio columns refer to current names;
4. inspect filters and sorting;
5. inspect Visual Formats;
6. decide whether the view should be updated, replaced, or removed.

## Create result-oriented views

A useful Project normally has a small set of intentionally designed Table Views rather than many accidental variants.

Examples:

```text
Protein Groups - overview
Treatment vs Control - significant
Treatment vs Control - up
Treatment vs Control - down
Quantitative data
Peptide evidence
```

## Protect prepared views

When a Project will be distributed to end users, consider locking the prepared Table Views after they have been tested. Users can then create personal variants with **Save as...** without unintentionally overwriting the curated report.

## Test as a recipient

Before exporting the Project, use each Table View as a recipient would:

- switch between Tables;
- open linked rows;
- expand/collapse multi-columns;
- apply/reload views;
- check descriptions and formatting;
- confirm that filters yield the intended biological subset.

See the general [Table View overview](Table-View-Overview) for detailed operations.
