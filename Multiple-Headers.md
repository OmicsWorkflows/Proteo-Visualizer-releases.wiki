# WIKI page still to be updated to the current Proteo-Visualizer version

# Multiple Headers

**Multiple Headers** are Proteo-Visualizer's way of describing families of physical data columns that differ only by sample or ratio name.

## Basic model

A Multiple Header is defined by a fixed prefix and suffix. The complete column name is conceptually:

```text
prefix + sample_or_ratio_name + suffix
```

No extra separator is implied; separators such as `_`, `+`, or `.` are part of the prefix/suffix or the sample name itself.

## Example

Suppose the imported Table contains:

```text
PG.MaxLFQ+Control_1_log2
PG.MaxLFQ+Control_2_log2
PG.MaxLFQ+Treatment_1_log2
```

The family can be represented by:

```text
prefix = PG.MaxLFQ+
suffix = _log2
```

with the Sample/Ratio Names `Control_1`, `Control_2`, and `Treatment_1`.

## Multiple Headers are Table-aware

The same-looking physical column name can have a different meaning in a different Table. Therefore Multiple Header definitions are associated with the relevant Table context, not only with a text pattern.

## Match count

Proteo-Visualizer checks the combination of Multiple Headers and Sample/Ratio Names against imported columns. The 2.10.x interface displayed a **Count** showing how many matching columns were found.

A zero count is an important diagnostic signal. Common reasons include:

- a changed pipeline naming convention;
- wrong Sample/Ratio Names;
- changed prefix;
- changed suffix;
- the Multiple Header is associated with the wrong Table.

## Auto-guess

The 2.10.x **Auto-guess** function used known Sample/Ratio Names to search for repeated prefix/suffix patterns in imported column names.

Review proposed headers before accepting them; not every repeated pattern necessarily represents a meaningful column family.

## Editing an existing definition versus creating a new one

If the biological/analytical meaning is unchanged and only the pipeline naming convention changed, editing the existing Multiple Header can be preferable. This preserves its configured display name, description, and use in Table Views.

For example, if a workflow changes from a non-imputed quantitative prefix to an imputed-data prefix but the output should occupy the same semantic role in the report, updating the prefix may reconnect the existing views with minimal reconfiguration.

## Re-check dependent objects

After changing Multiple Headers, verify:

- recognized columns and match counts;
- Table Views;
- Chart source columns;
- export behavior;
- sequence-coverage and other Visual Formats that depend on those columns.

<!-- TODO screenshot: current Multiple Headers table with Count column -->
<!-- TODO screenshot: current Auto-guess dialog -->
