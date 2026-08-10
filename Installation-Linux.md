# Installation - Linux

> **Version note:** Linux sandbox behavior is particularly version- and distribution-dependent. The commands below document the 2.10.x Electron package and should be retested for current releases.

## Download and extract the archive

Download the Linux archive from the [current GitHub release](https://github.com/OmicsWorkflows/Proteo-Visualizer-releases/releases/latest).

The Linux archive has the following naming pattern:

```text
Proteo-Visualizer-X.Y.Z-Linux-x64.zip
```

where `X.Y.Z` is the application version.

Extract the archive into its separate folder based on the archive name ideally:

```text
Proteo-Visualizer-X.Y.Z-Linux-x64
```

## Start Proteo-Visualizer

Start the `proteo-visualizer` executable from the extracted directory. The file permissions may need to set to enable its execution as program.

### Proteo-Visualizer start troubleshooting

#### Run the Proteo-Visualizer from the terminal

In case of the application not starting right away, you may benefit from running the application from the terminal to be able to see the application start attempt log.

Open the terminal and navigate to the extracted archive folder (you may be able to open the commandline directly from the opened folder in your File Manager application using right-mouse click button menu where "Open Terminal Here" shortcut may be present). Run the following command to attempt to start the Proteo-Visualizer application:

```bash
./proteo-visualizer
```

Inspect the returned log and use the general search engine or LLM model to aid you during the troubleshooting.

#### Electron sandbox permissions

It is often required to adjust the bundled `chrome-sandbox` helper since it does not have sufficient rights to be run on your system - you may see something similar in your terminal output when trying to start the Proteo-Visualizer:

```
The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now. You need to make sure that .../Proteo-Visualizer-3.6.2-Linux-x64/chrome-sandbox is owned by root and has mode 4755.
```

On most system, disabling only the setuid sandbox helper on kernels/distributions that support unprivileged user namespaces works. Try to run the application this way:
```bash
./proteo-visualizer --disable-setuid-sandbox
```

Completely disabling the Electron sandbox (`--no-sandbox`) is less secure and is not recommended as a routine solution.

We will address the issue systematically in one of the following releases.

## Workspace selection

Upon the first application start, [Workspace](Workspaces) selection dialog is shown:
![Application Workspace selection dialog (Linux OS version)](images/application-workspace-selection-dialog-linux-os-version.png)

The Workspace can be the default location within your user .config folder proposed by the application or another directory to which you have reliable read/write access. The same Workspace can be and will be by default used by later Proteo-Visualizer versions. Folder on local SSD drive is preferred due to relatively high write/read speed requirements, especially when working with big projects. Workspace folder can be changed anytime later in the appliation, under the Projects tab, Charge workspace button:
![Change workspace button](images/application-workspace-change-button.png)

## Updating the application

There is no autoupdate feature for the linux build. To use newer version of the application on the linux system, you need to download and extract the archive from the github repository and run it as mentioned above.

## Next step

If you have received a `.pvproj` project file, continue with [Importing projects](Importing-Projects).