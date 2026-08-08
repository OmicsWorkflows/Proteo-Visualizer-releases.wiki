# WIKI page still to be updated to the current Proteo-Visualizer version

# Troubleshooting

Proteo-Visualizer is based on web/Electron technologies, so some failures resemble a browser page or renderer problem.

## White screen or unresponsive dialog

In the 2.10.x generation, a crash or front-end error could appear as:

- a white/empty application area;
- a dialog that does not close;
- a button that produces no expected action.

### 1. Refresh the application view

Try the application's refresh action. Historically, `F5` reloaded the front end and returned to the Projects page.

Unsaved Table View changes can be lost.

### 2. Restart Proteo-Visualizer

If refreshing does not restore normal behavior, close the application and start it again.

Again, unsaved changes may be lost.

## Developer Tools and Console

The 2025 manual recommends opening Chromium/Electron Developer Tools with `F12` when unexpected behavior occurs and inspecting the **Console**.

When reporting a reproducible problem, useful information includes:

- Proteo-Visualizer version;
- operating system and version;
- action being performed;
- whether the issue occurs in a clean Workspace;
- whether it occurs with more than one Project;
- exact error text from the Console;
- screenshot of the Console and application state;
- minimal Project or input Table that reproduces the problem, when it can be shared.

## Before reporting a data/configuration problem

Check whether the apparent UI problem is actually caused by Project configuration:

- Are Sample/Ratio Names correct?
- Do Multiple Headers have the expected non-zero match counts?
- Are Table links using the correct identifiers?
- Does the active Table View contain unexpected filters?
- Is the Table View showing unsaved edits?
- Does the chart point to a column that changed name?

## Report issues

Use the [Proteo-Visualizer release repository issue tracker](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/issues) if that is the project's current preferred reporting route.

Before creating an issue containing customer or research data, remove sensitive information or create a synthetic reproducer.

<!-- TODO screenshot: current Developer Tools / Console example using synthetic data -->
