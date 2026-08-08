# WIKI page still to be updated to the current Proteo-Visualizer version

# Creating a New Project

Creating a Project is more advanced than opening a prepared `.pvproj` report. It requires understanding the structure and meaning of the imported data.

## Typical workflow

1. Create an empty Project.
2. Import one or more data Tables.
3. Reuse a Project config when a similar Project already exists.
4. Verify/adjust Table definitions and links.
5. Configure Sample/Ratio Names.
6. Configure Multiple Headers so repeated sample/ratio columns are recognized.
7. Create Table Views that expose the important results.
8. Create Charts.
9. Test the Project as an end user would see it.
10. Export the ready-to-use Project as `.pvproj`.

## Create the empty Project

From the **Projects** page, use **Create new project**, provide a Project name, and confirm creation.

A new Project initially contains no useful data in Table View or Chart View.

## Project settings

The 2.10.x Settings page contained areas comparable to:

- **Upload tables**;
- **Manage tables**;
- **Basic settings**;
- **Variables**;
- **External Data**;
- **App settings**;
- **Superuser page**.

The names and availability of these areas may change. The most important configuration for structured proteomics tables is historically under **Variables**, including Columns, Multiple Headers, Sample/Ratio Names, and the Modifications Codebook.

## Prefer templates/configs for recurring data structures

When Project Tables come from a standardized analysis pipeline, reuse a [Project config](Project-Configs) rather than rebuilding all column definitions and Table Views manually.

## Continue

- [Importing Tables](Importing-Tables)
- [Project configs](Project-Configs)
- [Sample and Ratio Names](Sample-and-Ratio-Names)
- [Multiple Headers](Multiple-Headers)
- [Creating Table Views for a Project](Creating-Table-Views-for-a-Project)
- [Creating Charts for a Project](Creating-Charts-for-a-Project)

<!-- TODO screenshot: Create new project dialog -->
<!-- TODO screenshot: current Settings navigation -->
