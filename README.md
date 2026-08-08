# Proteo-Visualizer GitHub Wiki initial migration

This directory is designed to be pushed to the Git repository backing the GitHub Wiki for:

`OmicsWorkflows/Proteo-Visualizer-releases`

It is an initial migration from the 2025 workshop PDF and deliberately contains version-review TODOs rather than pretending that the 2.10.x UI is current.

## Suggested first import

GitHub Wikis have their own Git repository. Once the Wiki has been initialized on GitHub, clone it and copy these files into the clone. The Wiki URL normally ends in `.wiki.git`.

Example structure after copying:

```text
Home.md
_Sidebar.md
_Footer.md
Getting-Started.md
...
images/
```

Then review the diff, commit, and push.

## Maintainer notes

`Maintainer-Migration-Notes.md` contains the main items that should be checked against the current Proteo-Visualizer release. It is intentionally omitted from `_Sidebar.md`.

The `images/` directory contains only guidance. Current screenshots should be added gradually using stable descriptive filenames rather than figure numbers.
