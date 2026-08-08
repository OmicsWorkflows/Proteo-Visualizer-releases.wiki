# WIKI page still to be updated to the current Proteo-Visualizer version

# Workshop 2025 - Legacy Tutorial

> **Archived tutorial**  
> This page preserves the logical sequence of the workshop held on **29 May 2025**. It was prepared for Proteo-Visualizer 2.10.x and should not be treated as the canonical description of the current interface.

The original workshop manual combined a user manual with a guided exercise using prepared demo data. The general concepts have been moved to task-oriented Wiki pages. This page keeps the exercise sequence so the original workshop can still be reconstructed if the corresponding training files are available.

## Workshop sequence

### Part 1 - Install and open Proteo-Visualizer

1. Download the package for Windows, macOS, or Linux.
2. Unpack/start the application.
3. Select a dedicated training Workspace.

Current instructions:

- [Windows](Installation-Windows)
- [macOS](Installation-macOS)
- [Linux](Installation-Linux)
- [Workspaces](Workspaces)

### Part 2 - Import a prepared `.pvproj`

The workshop used a pre-built Project containing three Tables:

- **Protein Groups** - protein-level results;
- **Peptides** - unfiltered peptide/precursor-level data;
- **Peptides filtered** - filtered peptide/precursor-level data used for quantitative interpretation.

The demonstration design contained two sample groups with three biological replicates each and two opposite LIMMA contrasts.

Current instructions: [Importing projects](Importing-Projects).

### Part 3 - Explore Table Views

Exercises covered:

- switching between Tables;
- switching between Table Views;
- creating a new Table View with **Save as...**;
- hiding columns;
- applying Visual Formats;
- filtering and sorting;
- reordering samples/ratios;
- saving and reloading views;
- managing/locking/deleting views;
- handling unsaved changes.

Current documentation:

- [Table View overview](Table-View-Overview)
- [Creating Table Views](Creating-Table-Views)
- [Columns and Visual Formats](Columns-and-Visual-Formats)
- [Filtering and Sorting](Filtering-and-Sorting)
- [Samples and Ratios](Samples-and-Ratios)
- [Saving and managing Table Views](Saving-and-Managing-Table-Views)

### Part 4 - Work with linked Tables

The protein-level Table was linked to peptide-level Tables using protein-group identifiers, allowing peptide evidence to be expanded below the corresponding protein row.

Current documentation: [Tables and linking](Tables-and-Linking).

### Part 5 - Explore Chart View

The workshop used a volcano plot to demonstrate:

- zooming and panning;
- point annotation;
- switching Table Views;
- showing filtered-out data;
- box/lasso point selection;
- transfer of selected rows back to Table View;
- chart export to SVG/PNG.

Current documentation: [Chart View](Chart-View).

### Part 6 - Export data

The selected Table View was exported to a spreadsheet-compatible format while controlling whether hidden/filtered data were included.

Current documentation: [Exporting data](Exporting-Data).

### Part 7 - Build a new Project

The second half of the workshop created a new Project from three TSV Tables. Configuration from the first Project was saved as a Project config and reused.

The new dataset deliberately changed sample/contrast names and some quantitative column naming conventions to demonstrate how Proteo-Visualizer recognizes repeated columns.

Exercises covered:

- creating an empty Project;
- saving a Project config from an existing Project;
- importing Tables with a Project config;
- editing Sample/Ratio Names;
- using Auto-guess and TSV import;
- editing Multiple Headers;
- inspecting Multiple Header match counts;
- rebuilding Table Views;
- importing/creating Charts;
- exporting the finished Project.

Current documentation:

- [Creating a new project](Creating-a-New-Project)
- [Project configs](Project-Configs)
- [Importing Tables](Importing-Tables)
- [Sample and Ratio Names](Sample-and-Ratio-Names)
- [Multiple Headers](Multiple-Headers)
- [Creating Table Views for a Project](Creating-Table-Views-for-a-Project)
- [Creating Charts for a Project](Creating-Charts-for-a-Project)
- [Exporting Projects](Exporting-Projects)

## Original workshop files

The FileSender download links printed in the 2025 PDF were time-limited and have intentionally **not** been copied here. If the training dataset is to remain public, upload it to a durable location and add the link here.

<!-- TODO: link a durable archive of the workshop training data, if it should remain available -->
<!-- TODO: optionally attach/link the original workshop PDF as a historical snapshot -->
