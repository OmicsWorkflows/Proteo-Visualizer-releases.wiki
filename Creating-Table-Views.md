# WIKI page still to be updated to the current Proteo-Visualizer version

# Creating Table Views

You can create a Table View from the current state of a Table.

## Create a new view

1. Open the relevant Table.
2. Select a Table View that is a useful starting point.
3. Optionally make some of the changes you want to preserve.
4. Click **Save as...**.
5. Enter a clear Table View name and, if available, a description.
6. Confirm the new view.

The newly created Table View becomes active immediately in the 2.10.x workflow.

## Good naming practice

Use names that describe the biological or analytical purpose rather than the sequence in which the view was created. For example:

```text
Treatment vs Control - significant up
Treatment vs Control - significant down
Treatment vs Control - |log2FC| > 1, adj. P < 0.05
Quantification overview
Protein annotation
```

Descriptions are useful for explaining filters or assumptions that are not obvious from the name.

## Typical modifications

After creating a Table View you can:

- [show or hide columns and apply Visual Formats](Columns-and-Visual-Formats);
- [filter and sort rows](Filtering-and-Sorting);
- [hide, show, or reorder samples and ratios](Samples-and-Ratios).

When finished, save the changes as described in [Saving and managing Table Views](Saving-and-Managing-Table-Views).

<!-- TODO screenshot: Save as... button and current naming dialog -->
