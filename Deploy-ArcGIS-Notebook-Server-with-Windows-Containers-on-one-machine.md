# Deploying and Configuring ArcGIS Notebook Server with Windows Containers on One Machine

## Overview

ArcGIS Notebook Server is an ArcGIS Server role that hosts ArcGIS Notebooks in containerized environments. This guide walks through deploying a single-machine Notebook Server site with Windows containers using the PowerShell DSC ArcGIS Module.

Windows container support for ArcGIS Notebook Server was introduced as a beta in ArcGIS Enterprise 11.0 and fully adopted beginning with ArcGIS Enterprise 11.1.

The completed deployment includes:

- One ArcGIS Notebook Server site configured with Windows container images
- One Server Web Adaptor
- Federation with an existing ArcGIS Enterprise portal

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** Windows Server 2022, as required for ArcGIS Notebook Server with Windows containers.
- **Existing ArcGIS Enterprise:** A Portal for ArcGIS deployment at a compatible release, available for federation.
- **Container Runtime:** Install and configure the supported Mirantis Container Runtime and required Windows features by following Esri's [Mirantis installation instructions](https://enterprise.arcgis.com/en/notebook/latest/install/windows/install-mirantis-container-runtime-for-arcgis-notebook-server.htm).
- **Notebook Server Software:** ArcGIS Notebook Server installer, authorization file, and compatible Windows container images.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the Notebook Server machine.
- **Configuration File:** The v5.2.x `SingleMachine-NotebookServer.json` sample configuration, edited for your environment.
- **Network and Firewall:** Required ports open between Notebook Server, Portal, and the Web Adaptor.

> **Tip:** Confirm that the Windows container images match the Notebook Server release. If the Mirantis installation script requests a reboot, reboot before continuing.

## Best Practices and Summary

- **Follow Platform Requirements:** Use Windows Server 2022 and the container runtime and features supported by the target ArcGIS Enterprise release.
- **Protect Container Images:** Store images in a controlled location and validate release compatibility.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate runtime health, image loading, federation, and Web Adaptor access before production.
- **Monitor Logs:** Review deployment and Notebook Server logs for errors and warnings.
- **Stay Updated:** Keep ArcGIS software, Windows container images, runtime, and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy a single-machine ArcGIS Notebook Server site using Windows containers and federate it with an existing ArcGIS Enterprise portal.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Notebook Server. Use an account with administrative authority.
- Confirm the existing Portal for ArcGIS is reachable and compatible with the Notebook Server release.
- Install and configure Mirantis Container Runtime and required Windows features using the [ArcGIS Notebook Server instructions](https://enterprise.arcgis.com/en/notebook/latest/install/windows/install-mirantis-container-runtime-for-arcgis-notebook-server.htm).
- Download the Notebook Server installer, authorization file, and compatible Windows container images from [My Esri](https://my.esri.com/).
- Make the installer, license, and container images available on the deployment machine.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Gis Servers/SingleMachine-NotebookServer.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-NotebookServer.json).
2. Replace the placeholder values with the machine name, ArcGIS version, installer and license paths, service account, Notebook Server administrator credentials, and deployment settings.
3. Set `ContainerImagePaths` to compatible Windows container images and configure the Portal federation settings.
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
- The Mirantis runtime is healthy and Notebook Server can create containers from the configured images.
- The site is federated with the intended Portal.
- The Server Web Adaptor is available.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine-NotebookServer.json` configuration file. Its `AllNodes` section assigns Server and WebAdaptor roles to the target machine. `ConfigData.Server` defines the Notebook Server role, license, installer, directories, and `ContainerImagePaths`; `ConfigData.Federation` connects the site to an existing Portal. Use Windows container images compatible with the selected release and update all environment-specific values.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm installer paths, license paths, and configuration values.
- **Container Runtime Is Unavailable:** Verify Mirantis Container Runtime installation, required Windows features, and any pending reboot.
- **Container Images Fail to Load:** Confirm the images are Windows container images compatible with the Notebook Server release and are accessible at the configured paths.
- **Federation Fails:** Verify Portal connection settings, administrator credentials, and network connectivity.
- **Web Adaptor Is Unavailable:** Confirm it is installed and configured for the Notebook Server site.

For further assistance, consult the [ArcGIS Notebook Server documentation](https://enterprise.arcgis.com/en/notebook/) and the module's logs.
