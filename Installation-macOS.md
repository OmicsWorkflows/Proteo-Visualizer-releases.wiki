# WIKI page still to be updated to the current Proteo-Visualizer version

# Installation - macOS

> **Version note:** This page is adapted from the 2.10.x workshop manual. Check the current release for architecture, signing, and startup details.

## Download

Download the macOS archive from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

The 2.10.x generation used archive names similar to:

```text
Proteo-Visualizer X.Y.Z-darwin-x64-X.Y.Z.zip
```

Current releases may use a different architecture or naming convention.

## Unpack and start

1. Extract the downloaded archive.
2. Start the Proteo-Visualizer application from the extracted content.
3. The first launch can take longer than later starts while the application is prepared for the local system.
4. Select a [Workspace](Workspaces) when prompted.

Earlier versions suggested a default Workspace under the user's application-support area, but any suitable writable local directory can be used.

## macOS security

macOS may restrict applications downloaded outside the App Store or applications that are not notarized in the way expected by the current macOS release. If macOS blocks startup, confirm that the archive was downloaded from the official release repository and follow the security guidance supplied with the current Proteo-Visualizer release.

<!-- TODO screenshot: current macOS application bundle -->
<!-- TODO screenshot: current Workspace selection dialog on macOS -->

## Next step

Continue with [Importing projects](Importing-Projects) or [Creating a new project](Creating-a-New-Project).
