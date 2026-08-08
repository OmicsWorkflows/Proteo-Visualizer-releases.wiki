# WIKI page still to be updated to the current Proteo-Visualizer version

# Importing Projects

Proteo-Visualizer Projects can be distributed as portable project archives with the extension:

```text
.pvproj
```

A Project export contains the data and Project configuration needed to reproduce the prepared report in another Proteo-Visualizer installation. Project exports are intended to be portable across the supported operating systems.

## Import a `.pvproj` file

1. Open the **Projects** page.
2. Click **Import project**.
3. Choose the `.pvproj` file from local storage or from an accessible mounted drive.
4. Confirm the import.
5. Wait until the imported Project appears in the Projects list.

You can then open the Project by clicking its name or its **Open** control.

## What gets imported?

A prepared Project can include:

- one or more data Tables;
- Table definitions and links between Tables;
- Table Views;
- column display metadata;
- Sample/Ratio Names;
- Multiple Headers;
- charts;
- Project-specific settings.

The exact content depends on how the Project was prepared.

## Platform portability

The `.pvproj` format is intended to be independent of whether the Project was exported on Windows, macOS, or Linux. This makes it suitable for distributing a finished Proteo-Visualizer report to collaborators.

## After import

Start with [Opening and managing projects](Opening-and-Managing-Projects), then learn how [Table Views](Table-View-Overview) control the way the underlying data are displayed.

<!-- TODO screenshot: Import project button -->
<!-- TODO screenshot: current Import Project dialog -->
