# WIKI page still to be updated to the current Proteo-Visualizer version

# Exporting Projects

Export a ready-to-use Project when you want to:

- send the report to another person;
- create a portable backup;
- archive a particular prepared state of the Project.

## Export from the Projects page

Use the **Export** action for the Project you want to distribute.

The workshop version allowed the exported Project name to be adjusted and added a timestamp to the exported filename.

## Include raw input data

For the currently open Project, earlier versions offered an option to include the original raw **table files used to build the Project**. In this context, “raw data” means the original imported tabular Project inputs, not necessarily vendor LC-MS raw files.

Use this option according to your data-sharing policy and file-size requirements.

## `.pvproj` format

Proteo-Visualizer exports use the `.pvproj` extension. The workshop manual notes that the format is effectively a ZIP-based archive containing the Project structure.

Although it can be inspected with ordinary archive tools, normal users should import it through Proteo-Visualizer rather than editing the internal files manually.

## Test the exported Project

For important reports, a useful release check is:

1. export the Project;
2. import the `.pvproj` into a clean test Workspace;
3. open every main Table and curated Table View;
4. open the Charts;
5. test links and sequence coverage;
6. confirm that no configuration depended unintentionally on files outside the Project.

<!-- TODO screenshot: current Export Project dialog -->
