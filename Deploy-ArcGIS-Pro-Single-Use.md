# Deploying and Configuring ArcGIS Pro with Single-Use Licensing

## Overview

This guide walks through installing ArcGIS Pro with single-use licensing using the PowerShell DSC ArcGIS Module. The v5.2.x sample configures ArcGIS Pro with single-use authorization and includes an optional Data Interoperability extension installer example.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** An operating system supported by the ArcGIS Pro release you plan to deploy.
- **ArcGIS Pro Software:** Installer and authorization file for the ArcGIS Pro release you plan to deploy.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on each target machine.
- **Configuration File:** The v5.2.x `SingleUse.json` sample configuration, edited for your environment.
- **Runtime Prerequisites:** Make the supported Microsoft .NET Desktop Runtime and Edge WebView2 Runtime available as required by your ArcGIS Pro release. The sample includes fields for runtime installer paths and download URLs.

> **Tip:** Use secure methods to handle license files, license passwords, and other sensitive configuration values.

## Best Practices and Summary

- **Protect Authorization Files:** Restrict access to authorization files and passwords, and remove temporary copies when no longer needed.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate installation and single-use authorization before broad deployment.
- **Monitor Logs:** Review deployment logs and confirm ArcGIS Pro reports the intended license status.
- **Stay Updated:** Keep ArcGIS Pro and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy ArcGIS Pro configured for single-use licensing.

## Deployment Steps

### 1. Prepare the Environment

- Download the ArcGIS Pro installer and authorization file from [My Esri](https://my.esri.com/).
- Make the installer and license file available to the deployment.
- Make any required .NET Desktop Runtime and Edge WebView2 Runtime installers available.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Pro/SingleUse.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Pro/SingleUse.json).
2. Replace the placeholder values with the machine name, ArcGIS Pro version, installer and authorization paths, install directory, software class, and other environment-specific settings.
3. If you are deploying the Data Interoperability extension, configure its installer path in the sample.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. Use `InstallLicense` to install and authorize ArcGIS Pro:

```powershell
$configFile = "C:\Path\To\SingleUse.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicense -DebugSwitch
```

`-Mode`, `-Credential`, and `-DebugSwitch` are optional parameters. Available modes for Pro deployments include `Install`, `InstallLicense`, and `Uninstall`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs. Resolve any installation or authorization errors before validating the license.

### 6. Validate the Deployment

After deployment, verify that:

- ArcGIS Pro is installed on the intended machine.
- ArcGIS Pro reports the intended single-use license status.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleUse.json` configuration file. Its `AllNodes` section assigns the `Pro` role to the target machine and can include a license file path and password. `ConfigData.Pro` sets single-use authorization, installer details, software class, and optional extension settings. Update all paths and environment-specific values before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm the installer path, version, and configuration values.
- **Authorization Fails:** Verify the authorization file path and password, and confirm the file matches the ArcGIS Pro version and licensing terms.
- **Extension Is Not Installed:** Confirm the Data Interoperability installer path is configured and the extension is included in the applicable authorization.

For further assistance, consult the [ArcGIS Pro documentation](https://pro.arcgis.com/) and the module's logs.
