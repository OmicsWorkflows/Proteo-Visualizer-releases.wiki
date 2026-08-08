# WIKI page still to be updated to the current Proteo-Visualizer version

# Installation - Windows

> **Version note:** This page is adapted from the 2.10.x workshop manual. Verify executable names and Windows security behavior against the current release.

## Download

Download the Windows archive from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

Historically, the Windows package used a name similar to:

```text
Proteo-Visualizer X.Y.Z-win32-x64-X.Y.Z.zip
```

where `X.Y.Z` is the application version.

## Unpack the archive

Extract the archive to a local directory. Proteo-Visualizer can be run from the extracted application folder.

A local disk is recommended. Earlier versions showed problems when the complete application folder itself was placed on a network drive.

## Start Proteo-Visualizer

Run the Proteo-Visualizer `.exe` file in the extracted directory. The executable name normally contains the application version.

On first start, select a [Workspace](Workspaces).

The Workspace can be the default location or another directory to which you have reliable read/write access. The same Workspace can be reused by later Proteo-Visualizer versions unless a release note says otherwise.

## Windows security prompts

Because the application is distributed outside the Microsoft Store, Windows may display a security warning for a downloaded executable. Check that the file came from the official Proteo-Visualizer release repository before allowing it to run.

<!-- TODO screenshot: Windows application folder in the current release -->
<!-- TODO screenshot: current Workspace selection dialog on Windows -->

## Next step

If you have received a `.pvproj` project file, continue with [Importing projects](Importing-Projects).
