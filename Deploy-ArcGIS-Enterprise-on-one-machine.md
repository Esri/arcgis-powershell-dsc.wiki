# Deploying and Configuring a Base ArcGIS Enterprise Deployment on One Machine with PowerShell DSC ArcGIS Module

## Overview

This guide walks through deploying a base ArcGIS Enterprise deployment on one machine using the PowerShell DSC ArcGIS Module. The workflow automates installation and configuration of the core ArcGIS Enterprise components.

The completed deployment includes:

- One ArcGIS Server instance configured as the hosting server
- An ArcGIS Enterprise portal, powered by Portal for ArcGIS
- One ArcGIS Data Store configured to handle relational and object store data
- Two ArcGIS Web Adaptors, one for the server and one for the portal

![Base deployment diagram](https://user-images.githubusercontent.com/31675357/42062272-f1e0ef56-7ae1-11e8-91d2-2e10d3653450.png)

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release.
- **ArcGIS Enterprise Software:** Installers and license files for Portal for ArcGIS, ArcGIS Server, ArcGIS Data Store, and ArcGIS Web Adaptor.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the machine.
- **Configuration File:** The v5.2.x `SingleMachine.json` sample configuration, edited for your environment.
- **Network and Firewall:** Required ports open for communication between the ArcGIS components.

> **Tip:** Use secure methods to handle credentials, license files, and other sensitive configuration values.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](ArcGIS-DSC-Environment-Variables) only if machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [encrypted password files](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the deployment in a non-production environment before deploying to production.
- **Monitor Logs:** Review deployment and ArcGIS logs for errors and warnings.
- **Stay Updated:** Keep ArcGIS software and the DSC module up to date with the latest patches and releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)
  - [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches)

---

By following this guide, you can deploy a base ArcGIS Enterprise environment on one machine. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Enterprise. Use an account with administrative authority.
- Download the ArcGIS Enterprise installers and license files from [My Esri](https://my.esri.com/).
- Make the files available on the deployment machine.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Base Deployment/SingleMachine.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine.json).
2. Replace the placeholder values with your machine name, ArcGIS version, installer and license paths, credentials, and deployment settings.
3. Refer to the [JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\SingleMachine.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory.

### 6. Validate the Deployment

After deployment, verify that:

- The Portal for ArcGIS, ArcGIS Server, and ArcGIS Data Store services are running.
- You can access the portal and server through their configured Web Adaptors.
- The hosting server is configured and associated with the portal.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine.json` configuration file. Start with the sample rather than creating a configuration from scratch. It describes the target machine and the settings for Portal for ArcGIS, ArcGIS Server, ArcGIS Data Store, and both Web Adaptors. Update the sample's installer paths, license paths, credentials, version, and other environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm that installer paths, license paths, and configuration values are correct.
- **Components Cannot Communicate:** Verify that required ports are open and that the machine can reach the configured endpoints.
- **Web Adaptor Is Unavailable:** Confirm that the Web Adaptor was installed and configured for the correct ArcGIS component.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.