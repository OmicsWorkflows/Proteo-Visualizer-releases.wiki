# WIKI page still to be updated to the current Proteo-Visualizer version

# Installation - Linux

> **Version note:** Linux sandbox behavior is particularly version- and distribution-dependent. The commands below document the 2.10.x Electron package and should be retested for current releases.

## Download

Download the Linux archive from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

The 2.10.x package used a name similar to:

```text
Proteo-Visualizer X.Y.Z-linux-x64-X.Y.Z.zip
```

Extract the archive and start the Proteo-Visualizer executable from the extracted directory.

## Electron sandbox permissions

The workshop version sometimes required adjustment of the bundled `chrome-sandbox` helper:

```bash
sudo chown root:root chrome-sandbox
sudo chmod 4755 chrome-sandbox
```

Use these commands only if they are still required by the current build and you understand their effect. They set the sandbox helper to root ownership and enable the setuid bit expected by some Electron distributions.

On systems where root access is unavailable, the 2.10.x documentation suggested disabling only the setuid sandbox helper on kernels/distributions that support unprivileged user namespaces:

```bash
./Proteo-Visualizer\ X.Y.Z --disable-setuid-sandbox
```

Completely disabling the Electron sandbox is less secure and is not recommended as a routine solution.

## Workspace

At first startup, select a [Workspace](Workspaces). Earlier Linux versions proposed a location under the user's home/configuration area, but you can select another writable location.

<!-- TODO: verify whether current Linux releases still need manual chrome-sandbox handling -->
<!-- TODO screenshot: current Linux archive content -->
<!-- TODO screenshot: current Workspace selection dialog on Linux -->

## Next step

Continue with [Importing projects](Importing-Projects).
