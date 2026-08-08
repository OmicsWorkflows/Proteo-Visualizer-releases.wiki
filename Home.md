# WIKI page still to be updated to the current Proteo-Visualizer version

# Proteo-Visualizer User Manual

> **Documentation status**  
> This Wiki is an initial migration of the Proteo-Visualizer workshop manual dated **29 May 2025**, updated **7 June 2025**. The source manual describes the 2.10.x generation of the application. LLM tools were used during the migration process and the verification process is taking place currently. The concepts remain useful, but controls, labels, available formats, and platform-specific startup instructions should be checked against the current release before the updated wiki pages will be available.

Proteo-Visualizer is a desktop application for creating, exploring, and sharing proteomics mass-spectrometry reports. It combines tabular data, reusable views of those data, interactive charts, and portable project exports.

## Start here

- **New user:** [Getting started](Getting-Started)
- **Install the application:** [Windows](Installation-Windows) · [macOS](Installation-macOS) · [Linux](Installation-Linux)
- **Received a `.pvproj` file:** [Importing projects](Importing-Projects)
- **Learn the central Table View concept:** [Table View overview](Table-View-Overview)
- **Create your own project:** [Creating a new project](Creating-a-New-Project)
- **Something went wrong:** [Troubleshooting](Troubleshooting)

## Downloads and support

- [Latest Proteo-Visualizer release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest)
- [All releases](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases)
- [Issue tracker](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/issues)

The binary release repository states that Proteo-Visualizer is distributed under the **GNU General Public License v3.0 (GPLv3)**.

## Main concepts

A **Project** contains one or more data Tables together with configuration describing how those Tables should be interpreted and displayed.

A **Table** is the underlying imported dataset. A single Table can be displayed in several different **Table Views**. A Table View does not create a second copy of the data; it stores a viewing perspective such as visible columns, column order, formatting, filtering, sorting, and which sample/ratio columns are shown.

A **Chart** uses data from a Table and is associated with a Table View. This makes it possible to move between graphical and tabular inspection of the same results.

For terminology used throughout this Wiki, see the [Glossary](Glossary).

## Documentation philosophy

The Wiki is organized by tasks rather than by workshop chronology. Pages describe one concept or operation so that users can navigate directly to the information they need.

Screenshots from the 2025 workshop PDF have intentionally not been copied into this initial migration. This avoids filling the Wiki with UI images that may already be outdated. Each page contains screenshot TODO markers that can be replaced with images from the current application.
