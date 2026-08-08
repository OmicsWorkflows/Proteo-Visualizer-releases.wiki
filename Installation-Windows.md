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

## Windows security prompts

Because the application is distributed outside the Microsoft Store, Windows may display a security warning during its installation. Check that the file came from the official Proteo-Visualizer release repository before allowing it to run.

## Start Proteo-Visualizer

Run the Proteo-Visualizer using the shortcut in the Start menu or Desktop shortcut created automatically.

## Workspace selection

Upon the first application start, [Workspace](Workspaces) selection dialog is shown:
![Application Workspace selection dialog (Windows OS version)](images/application-workspace-selection-dialog-windows-os-version.png)

The Workspace can be the default location within your Windows AppData folder (accessible via %APPDATA% shortcut) proposed by the application or another directory to which you have reliable read/write access. The same Workspace can be and will be by default used by later Proteo-Visualizer versions. Folder on local SSD drive is preferred due to relatively high write/read speed requirements, especially when working with big projects. Workspace folder can be changed anytime later in the appliation, under the Projects tab, Charge workspace button:
![Change workspace button](images/application-workspace-change-button.png)

## Updating the application

Recent Proteo-Visualizer versions enable automatic application updates. The settings related to the update procedure is located under the application settings:
![Application Update Settings](images/application-update-settings.png)

New version is checked upon the application start and in case of new version presence, pop up window allowing you to download and install update is displayed. New version is checked periodically by the running Proteo-Visualizer application as well. Newer version check can be manually initiated from the Update settings menu.

## Next step

If you have received a `.pvproj` project file, continue with [Importing projects](Importing-Projects).
