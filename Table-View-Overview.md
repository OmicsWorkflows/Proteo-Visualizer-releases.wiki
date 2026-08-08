# WIKI page still to be updated to the current Proteo-Visualizer version

# Table View Overview

**Table Views are a central Proteo-Visualizer concept.** Understanding them makes most of the application much easier to use.

## Table versus Table View

A **Table** is the underlying imported dataset stored in the Project.

A **Table View** is a saved viewing configuration for that Table. Several Table Views can show the same underlying data in very different ways without duplicating the data.

A Table View can define:

- which columns are visible;
- column order;
- whether groups of columns are expanded or collapsed;
- displayed column names and descriptions;
- cell and header formatting;
- numerical rounding;
- Visual Formats;
- row filters;
- row sorting;
- which samples or ratios are visible;
- order of samples or ratios;
- row selections/check states used by some workflows.

## Why use multiple Table Views?

Examples include:

- a compact default protein-results view;
- proteins significantly increased in one comparison;
- proteins significantly decreased in one comparison;
- a view focused on quantitative values;
- a view focused on annotations;
- a view containing rows selected from an interactive chart.

Switching Table View changes the presentation and filtering of the Table, not the raw data stored in the Project.

## Selecting a Table View

The Table View management bar shows the currently active Table View. Click its name to choose another saved view associated with the current Table.

## Changes are not always saved automatically

Edits to an unlocked Table View are temporary until you explicitly **Save** them. You can also use **Save as...** to create another Table View without changing the original.

Read [Creating Table Views](Creating-Table-Views) and [Saving and managing Table Views](Saving-and-Managing-Table-Views) before making extensive changes.

<!-- TODO screenshot: current Table View tab with Table selector and Table View selector labeled -->
