# Deploying and Configuring ArcGIS Notebook Server with Linux Containers on One Machine

## Overview

ArcGIS Notebook Server is an ArcGIS Server role that hosts ArcGIS Notebooks in containerized environments. This guide walks through deploying a single-machine Notebook Server site with Linux containers using the PowerShell DSC ArcGIS Module.

The completed deployment includes:

- One ArcGIS Notebook Server site configured with Linux container images
- One Server Web Adaptor
- Federation with an existing ArcGIS Enterprise portal

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Notebook Server release and its Linux container runtime.
- **Existing ArcGIS Enterprise:** A Portal for ArcGIS deployment available for federation.
- **Container Runtime:** Install and configure the supported Docker runtime and any required virtualization features by following the [ArcGIS Notebook Server installation guide](https://enterprise.arcgis.com/en/notebook/latest/install/windows/welcome-to-the-arcgis-notebook-server-install-guide.htm).
- **Notebook Server Software:** ArcGIS Notebook Server installer, authorization file, and compatible Linux container images (Standard or Advanced).
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the Notebook Server machine.
- **Configuration File:** The v5.2.x `SingleMachine-NotebookServer.json` sample configuration, edited for your environment.
- **Network and Firewall:** Required ports open between Notebook Server, Portal, and the Web Adaptor.

> **Tip:** Confirm that the container images match the Notebook Server release. Use secure methods to handle credentials and license files.

## Best Practices and Summary

- **Follow Runtime Requirements:** Use the container runtime and virtualization configuration supported by your ArcGIS Notebook Server release.
- **Protect Container Images:** Store container images in a controlled location and validate that they are compatible with the target release.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate Notebook Server, image loading, federation, and Web Adaptor access before production.
- **Monitor Logs:** Review deployment and Notebook Server logs for errors and warnings.
- **Stay Updated:** Keep ArcGIS software, container images, runtime, and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy a single-machine ArcGIS Notebook Server site using Linux containers and federate it with an existing ArcGIS Enterprise portal.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Notebook Server. Use an account with administrative authority.
- Confirm that the existing Portal for ArcGIS is reachable from the Notebook Server machine.
- Install and configure the supported Linux container runtime and required virtualization features according to the ArcGIS Notebook Server installation guide.
- Download the Notebook Server installer, authorization file, and compatible Linux container images from [My Esri](https://my.esri.com/).
- Make the installer, license, and container images available on the deployment machine.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Gis Servers/SingleMachine-NotebookServer.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-NotebookServer.json).
2. Replace the placeholder values with the machine name, ArcGIS version, installer and license paths, service account, Notebook Server administrator credentials, and deployment settings.
3. Set `ContainerImagePaths` to the compatible Linux container images and configure the Portal federation settings.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\SingleMachine-NotebookServer.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory.

### 6. Validate the Deployment

After deployment, verify that:

- The Notebook Server service is running and the site is accessible.
- The compatible Linux container images are loaded and Notebook Server can create notebook containers.
- The site is federated with the intended Portal.
- The Server Web Adaptor is available.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine-NotebookServer.json` configuration file. Its `AllNodes` section assigns Server and WebAdaptor roles to one machine. `ConfigData.Server` sets the Notebook Server role, license, installer, directories, and `ContainerImagePaths`; `ConfigData.Federation` connects the site to an existing Portal. Update paths, credentials, version, container images, and Portal details before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm installer paths, license paths, and configuration values.
- **Container Images Fail to Load:** Confirm the runtime is configured and the image files are compatible with the Notebook Server version.
- **Federation Fails:** Verify the Portal host name, port, context, administrator credentials, and network connectivity.
- **Web Adaptor Is Unavailable:** Confirm it is installed and configured for the Notebook Server site.

For further assistance, consult the [ArcGIS Notebook Server documentation](https://enterprise.arcgis.com/en/notebook/) and the module's logs.
