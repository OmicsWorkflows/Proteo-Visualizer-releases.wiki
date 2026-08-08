# WIKI page still to be updated to the current Proteo-Visualizer version

# Workspaces

A **Workspace** is the directory Proteo-Visualizer uses to store Projects and application-generated files such as exported data.

## Choosing a Workspace

Choose a directory that:

- is writable by your user account;
- is available whenever you use Proteo-Visualizer;
- has enough free space for Projects and exports;
- is included in your normal backup strategy if the Projects are important.

The same Workspace can normally be reused when the application is updated to a newer version.

## Local versus network storage

The 2025 workshop manual noted problems when the **application folder** was located on a network drive. For reliable operation, keep the executable/application bundle on a local disk unless the current release has explicitly been tested for network execution.

A Workspace on mounted network storage may also behave differently depending on file locking, latency, disconnects, and permissions. If you encounter unexplained errors, reproduce the problem with a local Workspace before investigating the Project itself.

## What is stored there?

A Workspace can contain:

- imported and newly created Projects;
- Project database files;
- data exported from Table View;
- exported Project archives;
- other files produced by the application.

The exact directory layout is an implementation detail and may change. Use application functions for importing, exporting, renaming, and deleting Projects rather than manually editing internal database files.

<!-- TODO screenshot: current Workspace selector -->
