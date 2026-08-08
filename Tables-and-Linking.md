# WIKI page still to be updated to the current Proteo-Visualizer version

# Tables and Linking

A Proteo-Visualizer Project can contain several Tables. For proteomics reports, common examples are:

- protein-level results;
- all identified peptides/precursors;
- filtered peptide/precursor quantitative results;
- modification-specific tables;
- other project-specific datasets.

Each Table has its own Table Views.

## Manage Tables

The Table management dialog can be used to perform actions such as:

- rename Tables;
- change Table order;
- define or remove links between Tables;
- remove Tables.

The exact controls should be checked against the current release.

## Why link Tables?

Links let a row in one Table expose related rows from another Table. A typical example is opening a protein-group row and showing the peptide rows assigned to that protein group.

## Define a link carefully

A link connects exactly two Tables using compatible identifiers.

Before creating a link, understand:

- which identifier column exists in each Table;
- whether the values are truly equivalent;
- whether one cell can contain several identifiers;
- what delimiter is used;
- whether the delimiter separates independent identifiers or is part of one compound biological identifier.

For example, a semicolon-separated list of UniProt accessions can represent **one protein group identifier** rather than several independent keys. Splitting it blindly would change the meaning of the link.

## One Table can have several links

If a protein Table should connect both to an all-peptides Table and to a filtered-peptides Table, define separate links.

## Linked-table display

The 2.10.x interface displayed linked rows through an expandable control beside a source row. When several links were available, each linked Table appeared on its own tab.

The linked Table was displayed using one of its Table Views; in the workshop version, the last active Table View for that linked Table affected the presentation.

## Sequence coverage

Correct Table linking is particularly important for sequence-coverage Visual Formats, where protein rows are related to peptide sequences in another Table.

<!-- TODO screenshot: current Manage tables dialog -->
<!-- TODO screenshot: current linked-row expansion -->
