# Getting Started

This page gives the shortest route from downloading Proteo-Visualizer to exploring a project.

## 1. Download the application

Download the archive for your operating system from the [latest release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

Proteo-Visualizer is distributed as separate archives and or installers for:

- Windows
- macOS
- Linux

The exact file names can change between releases. Always refer to the files attached to the current GitHub release.

## 2. Install or unpack it

Proteo-Visualizer is currently as installer for Windows and macOS system and portable application for Linux systems. Follow the platform-specific page:

- [Windows installation](Installation-Windows)
- [macOS installation](Installation-macOS)
- [Linux installation](Installation-Linux)

## 3. Select a Workspace

At first start, Proteo-Visualizer asks for a [Workspace](Workspaces) directory via the selection dialog (here the Windows version):
![Application Workspace selection dialog (Windows OS version)](images/application-workspace-selection-dialog-windows-os-version.png)

The Workspace can be the default location (within your user system folder) proposed by the application or another directory to which you have reliable read/write access.

See [Workspaces](Workspaces) for more details before choosing a location, particularly if you are considering a network drive.

## 4. Import or create a Project

If somebody has sent you a Proteo-Visualizer project export, import the `.pvproj` file using the **Import project** button as described here:

→ [Importing projects](Importing-Projects)

![Import project button (Windows OS version)](images/import-project-button-windows.png)

If you are preparing a Project from your own tabular data inspect the following page:

→ [Creating a new project](Creating-a-New-Project)

## 5. Explore the results

For an imported project, a good first route through the interface is:

1. Open the Project from the **Projects** page.
2. Inspect the **Info** page if it is present.
3. Open **Table View** and switch between available Tables and Table Views created specifically for the given project.
4. Open **Chart View** and explore the configured charts.
5. Create your own Table views based on your needs during the data mining phase (e.g., Table filtered for alteady known protein candidates to be used for the experiment output validation).
6. Export filtered data if you need to continue analysis outside Proteo-Visualizer.

The most important concept to understand early is the distinction between a Table and a Table View:

→ [Table View overview](Table-View-Overview)
