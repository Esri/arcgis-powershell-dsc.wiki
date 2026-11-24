# Deploying and Configuring a Raster Analytics Image Server on One Machine

## Overview

This guide walks through deploying a single-machine ArcGIS Image Server site for raster analytics using the PowerShell DSC ArcGIS Module. Image Server provides distributed raster analysis and image processing for large raster datasets and imagery collections.

The v5.2.x sample installs and licenses a Raster Analytics Server, adds a raster file share as a data store item, configures a Server Web Adaptor, and federates the site with an existing Portal for ArcGIS deployment.

![Image Server diagram](https://user-images.githubusercontent.com/31675357/42062204-b3161daa-7ae1-11e8-8a75-80254b19d15d.png)

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release.
- **Existing ArcGIS Enterprise:** A Portal for ArcGIS deployment with a hosting server available for raster analytics configuration.
- **ArcGIS Server Software:** Installer and authorization file for ArcGIS Server, including the Raster Analytics license.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the Server machine.
- **Configuration File:** The v5.2.x `SingleMachine-RasterAnalytics-RasterFileShare.json` sample configuration, edited for your environment.
- **Raster File Share:** A network share with suitable permissions for the ArcGIS Server account and accessible to the Server machine.
- **Network and Firewall:** Required ports open between the Raster Analytics site, Portal, and hosting server.

> **Tip:** Use secure methods to handle credentials, license files, and other sensitive configuration values.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](ArcGIS-DSC-Environment-Variables) only if machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [encrypted password files](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the deployment in a non-production environment before deploying to production.
- **Monitor Logs:** Review deployment and ArcGIS logs for errors and warnings.
- **Protect Shared Storage:** Use a dedicated raster share and grant access only to the accounts and machines that require it.
- **Stay Updated:** Keep ArcGIS software and the DSC module up to date with the latest patches and releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)
  - [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches)

---

By following this guide, you can deploy a Raster Analytics Image Server site and register a raster file share with an existing ArcGIS Enterprise portal. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Server. Use an account with administrative authority.
- Confirm the existing Portal and hosting server are reachable from the Raster Analytics machine.
- Create or identify a network share for raster analysis data. Ensure the ArcGIS Server account has the required access.
- Download the ArcGIS Server installer and Raster Analytics authorization file from [My Esri](https://my.esri.com/).
- Make the installer and license file available on the deployment machine.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Gis Servers/SingleMachine-RasterAnalytics-RasterFileShare.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-RasterAnalytics-RasterFileShare.json).
2. Replace the placeholder values with your machine name, ArcGIS version, installer and license paths, service account, Server administrator credentials, and deployment settings.
3. Set the raster share's local path and share name, and configure federation with the existing Portal host name, port, context, and administrator credentials.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\SingleMachine-RasterAnalytics-RasterFileShare.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory.

### 6. Validate the Deployment

After deployment, verify that:

- ArcGIS Server is running with the Raster Analytics role and the intended license.
- The raster file share is registered and accessible to the ArcGIS Server account.
- The site is federated with the intended Portal and is configured for raster analytics.
- The Server Web Adaptor is available, if included in the customized configuration.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine-RasterAnalytics-RasterFileShare.json` configuration file. It defines one Server node with the Raster Analytics role, a raster file-share data store item, a Server Web Adaptor, and federation settings for an existing Portal. Update installer and license paths, credentials, version, raster share details, Portal connection settings, and other environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm installer paths, license paths, and configuration values.
- **Federation Fails:** Verify the Portal host name, port, context, administrator credentials, and network connectivity from the Server machine.
- **Raster Share Is Unavailable:** Confirm the path and share name are correct and that the ArcGIS Server account has the required permissions.
- **Raster Analytics Is Unavailable:** Confirm the Server site has the Raster Analytics role, the required license, and access to the hosting server.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.
