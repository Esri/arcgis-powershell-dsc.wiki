# Deploying and Configuring a Distributed ArcGIS Enterprise Deployment

## Overview

This guide walks through deploying a distributed ArcGIS Enterprise base deployment using the PowerShell DSC ArcGIS Module. The v5.2.x nine-machine sample provides a starting point for a larger deployment; adjust its topology and settings for your environment.

The sample deployment includes:

- One file-share machine
- One ArcGIS Data Store machine configured for relational data
- One ArcGIS Data Store machine configured for object store data
- Two Portal for ArcGIS machines
- Two ArcGIS Server machines in the hosting server site
- Two Web Adaptor machines, each configured for Portal and Server

Use the [v5.2.x sample catalog](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x) to review other supported deployment patterns.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release on each machine.
- **ArcGIS Enterprise Software:** Installers and license files for the ArcGIS Enterprise components included in your topology.
- **PowerShell DSC:** Windows PowerShell with DSC enabled on each target machine. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the orchestration machine and available to target machines as required by your deployment.
- **Administrator Access:** An account with administrative authority on each target machine.
- **Configuration File:** The v5.2.x `NineMachine.json` sample configuration, edited for your environment.
- **Shared Storage:** File-share paths configured in the sample must exist and be accessible to the accounts used by the deployment. Ensure the DSC Local Configuration Manager's LocalSystem account on each relevant machine can access shared installation media and licenses.
- **Network and Firewall:** Required ports open between all ArcGIS components, the file share, and any load balancers.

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

By following this guide, you can deploy a distributed ArcGIS Enterprise environment. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Provision the machines, DNS names, shared storage, certificates, and load balancers required by your topology.
- Confirm each machine meets the operating system and ArcGIS Enterprise system requirements.
- Download the ArcGIS Enterprise installers and license files from [My Esri](https://my.esri.com/).
- Make installation media and license files available to each target machine, either locally or through a share accessible to the DSC LocalSystem account.
- Confirm the file-share paths used for ArcGIS Server directories and Portal content are configured and accessible from their respective nodes.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment and on target machines as required by your configuration.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Base Deployment/NineMachine.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/NineMachine.json).
2. Replace the placeholder values with your machine names, ArcGIS version, installer and license paths, credentials, shared paths, and deployment settings.
3. Confirm that the `AllNodes` entries, component roles, file-share settings, and Data Store types match your topology.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\NineMachine.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs for each node. Confirm that shared paths remain available throughout deployment.

### 6. Validate the Deployment

After deployment, verify that:

- Portal for ArcGIS, ArcGIS Server, and ArcGIS Data Store services are running on their assigned machines.
- The hosting server and Portal are configured, and the hosting server is associated with the Portal.
- Both Portal and Server are accessible through their configured Web Adaptors.
- Shared content, configuration store, and directory paths are accessible to the required components.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `NineMachine.json` configuration file. Its `AllNodes` section assigns roles across nine machines: file share, relational Data Store, object store, two Web Adaptor nodes, two Portal nodes, and two Server nodes. The `ConfigData` section defines component settings and shared paths. Update the sample's installer paths, license paths, credentials, version, file-share settings, and other environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs on the affected node. Confirm installer paths, license paths, and configuration values.
- **Components Cannot Communicate:** Verify DNS resolution, required ports, and network access between all nodes.
- **Shared Paths Are Unavailable:** Confirm the shares exist and that the deployment accounts, including LocalSystem where applicable, have the required permissions.
- **Portal or Server Is Unavailable:** Confirm the component services, load balancer settings, and Web Adaptor configuration.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.
