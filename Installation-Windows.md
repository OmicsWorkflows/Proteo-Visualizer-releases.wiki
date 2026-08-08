# WIKI page still to be updated to the current Proteo-Visualizer version

# Installation - Windows

## Download the executable

Download the Windows executable from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

The Windows executable has the following naming pattern:

```text
Proteo-Visualizer-Setup-X.Y.Z-Win-x64.exe
```

where `X.Y.Z` is the application version.

## Install the aplication

Proteo-Visualizer can be installed directly from the downloaded executable file without any other application needed. Non admin user can install the aplication without the need of the system admin rights.

A local disk for the installation is recommended. Earlier versions showed problems when the complete application folder itself was placed on a network drive.

## Start Proteo-Visualizer

Run the Proteo-Visualizer using the shortcut in the Start menu. Desktop shortcut is created automatically as well.

## Workspace selection

Upen the first application start, [Workspace](Workspaces) selection dialog is shown:
![Application Workspace selection dialog (Windows OS version)](images/application-workspace-selection-dialog-windows-os-version.png)

The Workspace can be the default location proposed by the application or another directory to which you have reliable read/write access. The same Workspace can be and will be by default used by later Proteo-Visualizer versions unless a release note says otherwise. Workspace folder can be changed in the appliation

## Windows security prompts

Because the application is distributed outside the Microsoft Store, Windows may display a security warning for a downloaded executable. Check that the file came from the official Proteo-Visualizer release repository before allowing it to run.

<!-- TODO screenshot: Windows application folder in the current release -->
<!-- TODO screenshot: current Workspace selection dialog on Windows -->

## Next step

If you have received a `.pvproj` project file, continue with [Importing projects](Importing-Projects).
