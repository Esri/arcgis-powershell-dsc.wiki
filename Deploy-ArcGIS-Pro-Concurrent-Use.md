# Deploying and Configuring ArcGIS Pro with Concurrent-Use Licensing

> **Version limitation:** This workflow applies to ArcGIS Pro 3.6 and earlier. Concurrent-Use licensing is not supported starting with ArcGIS Pro 3.7.

## Overview

This guide walks through installing ArcGIS Pro with concurrent-use licensing using the PowerShell DSC ArcGIS Module. The v5.2.x sample configures ArcGIS Pro clients to use an ArcGIS License Manager.

The sample deployment includes:

- ArcGIS Pro installed on the configured client machines
- ArcGIS License Manager installed and licensed on a machine that serves the concurrent-use licenses

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** An operating system supported by the ArcGIS Pro and License Manager releases you plan to deploy.
- **ArcGIS Software:** ArcGIS Pro and ArcGIS License Manager installers, plus the License Manager authorization file (`.prvs`).
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on each target machine.
- **Configuration File:** The v5.2.x `ConcurrentUse.json` sample configuration, edited for your environment. The sample only supports ArcGIS Pro 3.6 and earlier.
- **Network and Firewall:** License Manager ports must be reachable from each ArcGIS Pro client.
- **Runtime Prerequisites:** Make the supported Microsoft .NET Desktop Runtime and Edge WebView2 Runtime available as required by your ArcGIS Pro release. The sample includes fields for runtime installer paths and download URLs.

> **Tip:** Use secure methods to handle license files, credentials, and other sensitive configuration values.

## Best Practices and Summary

- **Protect License Manager Access:** Restrict network access to the License Manager to authorized ArcGIS Pro clients.
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the deployment and license checkout in a non-production environment.
- **Monitor Logs:** Review deployment logs and License Manager status for errors.
- **Stay Updated:** Keep ArcGIS Pro, License Manager, and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)

---

By following this guide, you can deploy ArcGIS Pro clients that use concurrent-use licenses served by ArcGIS License Manager.

## Deployment Steps

### 1. Prepare the Environment

- Identify the ArcGIS Pro client machines and the machine that will host License Manager.
- Ensure the client machines can reach License Manager over the required ports.
- Download the ArcGIS Pro and License Manager installers and License Manager authorization file from [My Esri](https://my.esri.com/).
- Make the required installers and license file available to the deployment.
- Make any required .NET Desktop Runtime and Edge WebView2 Runtime installers available.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Pro/ConcurrentUse.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Pro/ConcurrentUse.json).
2. Replace the placeholder values with the ArcGIS Pro and License Manager versions, machine names, installer paths, install directories, license file path, license host, and software class for your environment.
3. Ensure ArcGIS Pro client entries use concurrent-use authorization and reference the machine running License Manager.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file:

```powershell
$configFile = "C:\Path\To\ConcurrentUse.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicense -DebugSwitch
```

`-Mode`, `-Credential`, and `-DebugSwitch` are optional parameters. Available modes for Pro deployments include `Install`, `InstallLicense`, and `Uninstall`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs. Check License Manager status after its installation and authorization.

### 6. Validate the Deployment

After deployment, verify that:

- ArcGIS Pro is installed on the intended machines.
- License Manager is installed, authorized, and reachable from the Pro clients.
- ArcGIS Pro clients can obtain the intended concurrent-use licenses.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `ConcurrentUse.json` configuration file. Its `AllNodes` section assigns the `Pro` role to client machines and the `LicenseManager` role to the license host. `ConfigData.Pro` sets concurrent-use authorization and the License Manager host; `ConfigData.LicenseManager` contains the License Manager installer and authorization settings. Update all placeholders before running the deployment.

## Troubleshooting

- **ArcGIS Pro Cannot Obtain a License:** Confirm the License Manager service is running, authorized, reachable, and named correctly in the Pro configuration.
- **License Manager Authorization Fails:** Verify the `.prvs` path and License Manager version.
- **Deployment Fails:** Check the PowerShell output and deployment logs for invalid paths, versions, or configuration values.

For further assistance, consult the [ArcGIS Pro documentation](https://pro.arcgis.com/) and the module's logs.
