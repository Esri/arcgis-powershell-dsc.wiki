# Deploying and Configuring ArcGIS Notebook Server with Linux Containers on Multiple Machines

## Overview

ArcGIS Notebook Server is an ArcGIS Server role that hosts ArcGIS Notebooks in containerized environments. This guide walks through deploying a multi-machine Notebook Server site with Linux containers using the PowerShell DSC ArcGIS Module.

The v5.2.x two-machine sample includes:

- Two ArcGIS Notebook Server machines in one site
- A shared file location for site directories and configuration
- One Server Web Adaptor
- Federation with an existing ArcGIS Enterprise portal

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Notebook Server release and its Linux container runtime on each machine.
- **Existing ArcGIS Enterprise:** A Portal for ArcGIS deployment available for federation.
- **Container Runtime:** Install and configure the supported Docker runtime and required virtualization features on each Notebook Server machine, following the [ArcGIS Notebook Server installation guide](https://enterprise.arcgis.com/en/notebook/latest/install/windows/welcome-to-the-arcgis-notebook-server-install-guide.htm).
- **Notebook Server Software:** ArcGIS Notebook Server installer, authorization file, and compatible Linux container images (Standard or Advanced).
- **PowerShell DSC:** Windows PowerShell with DSC enabled on each target machine. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the orchestration machine and available on target machines as required by the deployment.
- **Administrator Access:** An account with administrative authority on each Notebook Server machine.
- **Configuration File:** The v5.2.x `TwoMachine-NotebookServer.json` sample configuration, edited for your environment.
- **Shared Storage:** A file share and Distributed File System (DFS) replication configured for the directories required by the multi-machine site.
- **Network and Firewall:** Required ports open between Notebook Server machines, the file share, Portal, and the Web Adaptor.

> **Tip:** Confirm that the container images match the Notebook Server release and that all site machines can access the shared paths.

## Best Practices and Summary

- **Follow Runtime Requirements:** Use the container runtime and virtualization configuration supported by your ArcGIS Notebook Server release on every node.
- **Protect Shared Storage:** Configure file-share and DFS permissions for the service account and required deployment identities.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate site health, image loading, shared storage, federation, and Web Adaptor access before production.
- **Monitor Logs:** Review deployment and Notebook Server logs on each node.
- **Stay Updated:** Keep ArcGIS software, container images, runtime, and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy a multi-machine ArcGIS Notebook Server site using Linux containers and federate it with an existing ArcGIS Enterprise portal.

## Deployment Steps

### 1. Prepare the Environment

- Provision the Notebook Server machines and ensure they can communicate with each other, the file share, and the existing Portal.
- Install and configure the supported Linux container runtime and required virtualization features on every Notebook Server machine.
- Configure the file share and DFS replication according to the ArcGIS Notebook Server documentation.
- Download the Notebook Server installer, authorization file, and compatible Linux container images from [My Esri](https://my.esri.com/).
- Make the installer, license, and container images available to every target machine, either locally or through a share accessible to the DSC LocalSystem account.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module version is available on the orchestration machine and target machines as required by your configuration.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Gis Servers/TwoMachine-NotebookServer.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/TwoMachine-NotebookServer.json).
2. Replace the placeholder values with machine names, ArcGIS version, installer and license paths, service account, Notebook Server administrator credentials, and deployment settings.
3. Set `ContainerImagePaths` to the compatible Linux container images. Configure shared directories and the Portal federation settings for your environment.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell on the orchestration machine and provide the configuration file path. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\TwoMachine-NotebookServer.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and logs for each node. Confirm that shared directories and container images remain accessible during deployment.

### 6. Validate the Deployment

After deployment, verify that:

- Both Notebook Server machines are running and members of the same site.
- The site can access its shared directories and configured Linux container images.
- The site is federated with the intended Portal and the Server Web Adaptor is available.
- DFS replication is healthy and the deployment logs contain no unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `TwoMachine-NotebookServer.json` configuration file. Its `AllNodes` section assigns Server and WebAdaptor roles to the first machine and Server and FileShare roles to the second. `ConfigData.Server` defines the Notebook Server role, shared site directories, `ContainerImagePaths`, and administrator settings. `ConfigData.Federation` connects the site to an existing Portal. Customize all paths and node roles before deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and logs for each node. Confirm installer paths, licenses, and configuration values.
- **Site Nodes Cannot Join or Communicate:** Verify DNS, required ports, service-account permissions, and shared paths.
- **Container Images Fail to Load:** Confirm each node has access to compatible images and its runtime is configured correctly.
- **DFS or Shared Directories Are Unavailable:** Check share permissions, DFS replication health, and the paths configured in the JSON file.
- **Federation Fails:** Verify Portal connection settings, administrator credentials, and network connectivity.

For further assistance, consult the [ArcGIS Notebook Server documentation](https://enterprise.arcgis.com/en/notebook/) and the module's logs.
