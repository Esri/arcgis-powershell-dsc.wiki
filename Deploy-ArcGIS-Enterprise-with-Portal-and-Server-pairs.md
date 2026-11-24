# Deploying and Configuring a Base ArcGIS Enterprise Deployment with Portal and Server Pairs

## Overview

This guide walks through deploying a base ArcGIS Enterprise deployment using the PowerShell DSC ArcGIS Module and the current v5.2.x Portal and Server pairs sample. The sample uses three machines: a dedicated Data Store machine and two machines that each host Portal and Server. One Portal/Server machine also hosts the file share, and the other hosts the Web Adaptors.

The sample deployment includes:

- One ArcGIS Data Store machine configured for relational and object store data
- Two machines, each hosting Portal for ArcGIS and an ArcGIS Server node
- A file share on one Portal/Server machine
- Portal and Server Web Adaptors on the other Portal/Server machine

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release on each machine.
- **ArcGIS Enterprise Software:** Installers and license files for Portal for ArcGIS, ArcGIS Server, ArcGIS Data Store, and ArcGIS Web Adaptor.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the orchestration machine and available to target machines as required by your deployment.
- **Administrator Access:** An account with administrative authority on each target machine.
- **Configuration File:** The v5.2.x `ThreeMachine-PortalAndServerPairs.json` sample configuration, edited for your environment.
- **Shared Storage:** Configure the file-share location and permissions so Portal and Server nodes can access required shared paths. Ensure installation media and licenses are accessible to the DSC LocalSystem account on each relevant machine.
- **Network and Firewall:** Required ports open for communication between the Portal, Server, Data Store, file share, and Web Adaptors.

> **Tip:** Use secure methods to handle credentials, license files, and other sensitive configuration values.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](ArcGIS-DSC-Environment-Variables) only if machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [encrypted password files](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the deployment in a non-production environment before deploying to production.
- **Monitor Logs:** Review deployment and ArcGIS logs for errors and warnings on each node.
- **Stay Updated:** Keep ArcGIS software and the DSC module up to date with the latest patches and releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)
  - [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches)

---

By following this guide, you can deploy ArcGIS Enterprise with Portal and Server pairs across three machines. The v5.2.x catalog's current sample for this topology uses three machines, even though this page retains its original two-machine filename. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Provision the three machines and ensure they can communicate over the required ports.
- Confirm each machine meets the operating system and ArcGIS Enterprise system requirements.
- Download the ArcGIS Enterprise installers and license files from [My Esri](https://my.esri.com/).
- Make installation media and license files available on the machines, either locally or through a share accessible to the DSC LocalSystem account.
- Confirm the file-share location and name are available to Portal and Server nodes and have the required permissions.
- Obtain SSL certificates if required by your deployment.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment and on target machines as required by your configuration.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Base Deployment/ThreeMachine-PortalAndServerPairs.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/ThreeMachine-PortalAndServerPairs.json).
2. Replace the placeholder values with your machine names, ArcGIS version, installer and license paths, credentials, shared paths, and deployment settings.
3. Confirm that the `AllNodes` roles, file-share settings, and shared paths match your environment.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\ThreeMachine-PortalAndServerPairs.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory for each machine.

### 6. Validate the Deployment

After deployment, verify that:

- Portal for ArcGIS, ArcGIS Server, and ArcGIS Data Store services are running on their assigned machines.
- Portal and Server are deployed on both paired machines and the hosting Server site is configured.
- The hosting server is associated with the Portal.
- You can access the Portal and Server through their configured Web Adaptors.
- The file share and other shared paths are accessible to the required components.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `ThreeMachine-PortalAndServerPairs.json` configuration file. Its `AllNodes` section assigns Data Store to one machine, Portal, Server, and the file share to a second, and Portal, Server, and the Web Adaptors to a third. The sample configures relational and object store Data Store types. Update installer paths, license paths, credentials, version, file-share settings, and other environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs on the affected machine. Confirm installer paths, license paths, and configuration values.
- **Components Cannot Communicate:** Verify DNS resolution, required ports, and network access between all machines.
- **Shared Paths Are Unavailable:** Confirm the file share exists and that the deployment accounts, including LocalSystem where applicable, have the required permissions.
- **Web Adaptor Is Unavailable:** Confirm the Web Adaptor is installed and configured for the correct ArcGIS component.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.
