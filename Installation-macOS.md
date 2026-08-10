# Installation - macOS

## Download the application

Download the macOS application from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

Choose the build matching your Mac:

- `arm64` for Macs with Apple silicon
- `x64` for Macs with an Intel processor

Each build is available as either a `.dmg` disk image or a `.zip` archive containing the `.app` application bundle.

The macOS installation files follow this naming pattern:

```text
Proteo-Visualizer-X.Y.Z-Mac-[arm64/x64].[dmg/zip]
```

where `X.Y.Z` is the application version.

## Install the application

- **DMG:** Open the downloaded `.dmg` file and drag Proteo-Visualizer to the Applications folder.
- **ZIP:** Extract the archive and move `Proteo-Visualizer.app` to the Applications folder.

## macOS security prompt

Proteo-Visualizer is signed and notarized, but is distributed outside the App Store. On the first launch, macOS therefore warns that the application was downloaded from the internet. Check that it came from the official Proteo-Visualizer release repository, then confirm that you want to open it.

## Workspace selection

On the first launch, the [Workspace](Workspaces) selection dialog is shown:
![Application Workspace selection dialog (MacOS version)](images/application-workspace-selection-dialog-mac-os-version.png)

The default location is:
```text
~/Library/Application Support/proteo-visualizer-workspace
```

This corresponds to `/Users/<username>/Library/Application Support/proteo-visualizer-workspace`. You can instead select another directory with reliable read/write access. A folder on a local SSD is recommended, especially for large projects. The same Workspace is used by later Proteo-Visualizer versions by default.

The Workspace can be changed later under the Projects tab using the Change workspace button:
![Change workspace button](images/application-workspace-change-button.png)

## Updating the application

Recent Proteo-Visualizer versions support automatic updates. Update options are available in the application settings:
![Application Update Settings](images/application-update-settings.png)

Proteo-Visualizer checks for a new version at startup and periodically while running. When an update is available, a dialog lets you download and install it. You can also check for updates manually in the Update settings.

## Next step

Continue with [Importing projects](Importing-Projects) or [Creating a new project](Creating-a-New-Project).
