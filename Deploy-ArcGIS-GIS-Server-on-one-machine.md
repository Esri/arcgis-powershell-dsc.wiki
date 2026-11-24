# Deploying and Configuring a GIS Server Site on One Machine

## Overview

This guide walks through deploying a single-machine ArcGIS GIS Server site using the PowerShell DSC ArcGIS Module. This is an additional general-purpose Server site to federate with an existing ArcGIS Enterprise deployment, not the hosting server created as part of a base deployment.

ArcGIS GIS Server provides mapping, analytics, data management, and web service capabilities. After deployment, the site is licensed as a general-purpose GIS Server and federated with the Portal for ArcGIS specified in the configuration.

![GIS Server deployment](https://user-images.githubusercontent.com/31675357/42062205-b33edd3a-7ae1-11e8-89ea-6f4e8649b50e.png)

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release.
- **Existing ArcGIS Enterprise:** A Portal for ArcGIS deployment available for federation.
- **ArcGIS Server Software:** Installer and authorization file for the ArcGIS Server release you plan to deploy.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the Server machine.
- **Configuration File:** The v5.2.x `SingleMachine-GeneralPurpose.json` sample configuration, edited for your environment.
- **Network and Firewall:** Required ports open between the new Server site and the existing Portal.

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

By following this guide, you can deploy an additional GIS Server site and federate it with an existing ArcGIS Enterprise portal. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Server. Use an account with administrative authority.
- Confirm the existing Portal for ArcGIS is reachable from the Server machine.
- Download the ArcGIS Server installer and authorization file from [My Esri](https://my.esri.com/).
- Make the installer and license file available on the deployment machine.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Gis Servers/SingleMachine-GeneralPurpose.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-GeneralPurpose.json).
2. Replace the placeholder values with your machine name, ArcGIS version, installer and license paths, service account, Server administrator credentials, and deployment settings.
3. Configure the federation settings with the existing Portal host name, port, context, and administrator credentials.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\SingleMachine-GeneralPurpose.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory.

### 6. Validate the Deployment

After deployment, verify that:

- The ArcGIS Server service is running and the GIS Server site is accessible.
- The site is licensed with the intended general-purpose Server license.
- The site is federated with the intended Portal for ArcGIS deployment.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine-GeneralPurpose.json` configuration file. It defines one Server node, its license, installer, service account, and primary site administrator. The `Federation` section connects the site to an existing Portal. Update installer and license paths, credentials, version, Portal connection details, and other environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm that installer paths, license paths, and configuration values are correct.
- **Federation Fails:** Verify the Portal host name, port, context, administrator credentials, and network connectivity from the Server machine.
- **Server Site Is Unavailable:** Confirm the ArcGIS Server service is running and required ports are open.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.
