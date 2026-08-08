# WIKI page still to be updated to the current Proteo-Visualizer version

# Importing Tables into a Project

Tables are the underlying data sources of a Proteo-Visualizer Project.

## Upload Tables

Open the Project settings and locate the **Upload tables** area. Add the input tabular files supported by the current release, historically by drag and drop or file selection.

The workshop used TSV files, including separate protein-level and peptide-level Tables.

## Map each Table correctly

If you selected a [Project config](Project-Configs), map every incoming file to the Table role expected by that config.

Typical roles can include:

- **Protein Groups** - protein-level results;
- **Peptides** - all peptide/precursor rows, often used for qualitative information and sequence coverage;
- **Peptides filtered** - peptide/precursor rows retained for quantitative processing.

Do not infer Table roles only from similar filenames. Inspect the actual columns and processing provenance.

## Submit and verify

After all required mappings are complete, start the import. Once the application reports successful upload:

1. inspect the list of imported Tables;
2. inspect recognized columns;
3. update Sample/Ratio Names;
4. inspect Multiple Header match counts;
5. test existing Table Views and Charts inherited from the config.

## Column recognition

When a Project config is reused, some columns may be recognized immediately because their names match previous definitions. Others may remain unmatched because sample names, statistical contrast names, prefixes, or suffixes differ.

That is expected and is handled through [Sample and Ratio Names](Sample-and-Ratio-Names) and [Multiple Headers](Multiple-Headers).

<!-- TODO screenshot: current Upload tables area -->
<!-- TODO screenshot: successful import result -->
