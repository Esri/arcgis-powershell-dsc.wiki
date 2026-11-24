# Deploying and Configuring ArcGIS Pro with Named-User Licensing

## Overview

This guide walks through installing ArcGIS Pro with named-user licensing using the PowerShell DSC ArcGIS Module. The v5.2.x sample installs ArcGIS Pro and configures its authorization type for named-user licensing.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** An operating system supported by the ArcGIS Pro release you plan to deploy.
- **ArcGIS Pro Software:** Installer for the ArcGIS Pro release you plan to deploy.
- **Named-User Entitlement:** A named-user account and ArcGIS organization or Portal configured to provide the appropriate ArcGIS Pro entitlement.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on each target machine.
- **Configuration File:** The v5.2.x `NamedUser.json` sample configuration, edited for your environment.
- **Runtime Prerequisites:** Make the supported Microsoft .NET Desktop Runtime and Edge WebView2 Runtime available as required by your ArcGIS Pro release. The sample includes fields for runtime installer paths and download URLs.

> **Tip:** Use secure methods to handle credentials and other sensitive configuration values.

## Best Practices and Summary

- **Protect Named-User Accounts:** Follow your organization's identity and access policies when assigning ArcGIS Pro entitlements.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate installation and named-user authorization before broad deployment.
- **Monitor Logs:** Review deployment logs and confirm that users can sign in to ArcGIS Pro.
- **Stay Updated:** Keep ArcGIS Pro and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy ArcGIS Pro configured for named-user licensing.

## Deployment Steps

### 1. Prepare the Environment

- Confirm that users have the required ArcGIS Pro named-user entitlement.
- Confirm the ArcGIS organization or Portal is configured for the users who will run ArcGIS Pro.
- Download the ArcGIS Pro installer from [My Esri](https://my.esri.com/) and make it available to the deployment.
- Make any required .NET Desktop Runtime and Edge WebView2 Runtime installers available.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Pro/NamedUser.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Pro/NamedUser.json).
2. Replace the placeholder values with the machine name, ArcGIS Pro version, installer path, install directory, software class, and other environment-specific settings.
3. Confirm the sample retains named-user authorization and configure the Portal list as appropriate for your users.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file:

```powershell
$configFile = "C:\Path\To\NamedUser.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode Install -DebugSwitch
```

`-Mode`, `-Credential`, and `-DebugSwitch` are optional parameters. Available modes for Pro deployments include `Install`, `InstallLicense`, and `Uninstall`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs. Resolve any installation or prerequisite errors before signing in to ArcGIS Pro.

### 6. Validate the Deployment

After deployment, verify that:

- ArcGIS Pro is installed on the intended machine.
- A user with the assigned named-user entitlement can sign in and use ArcGIS Pro.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `NamedUser.json` configuration file. Its `AllNodes` section assigns the `Pro` role to the target machine. `ConfigData.Pro` sets named-user authorization, software class, Portal settings, and installer details. Update the version, installer path, install directory, and any relevant Portal settings before running the deployment.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm the installer path, version, and configuration values.
- **User Cannot Sign In or Authorize:** Confirm the user has a named-user entitlement in the configured ArcGIS organization or Portal and can reach it.
- **Pro Opens with the Wrong License Type:** Confirm `AuthorizationType` is set to `NAMED_USER` in the configuration.

For further assistance, consult the [ArcGIS Pro documentation](https://pro.arcgis.com/) and the module's logs.
