# Upgrade ArcGIS Enterprise

Use the ArcGIS PowerShell DSC module to perform an in-place upgrade of an existing ArcGIS Enterprise deployment. You do not need to uninstall the configured components first.

> **Recommendation:** Use this DSC upgrade workflow only for ArcGIS Enterprise deployments that were originally deployed with the ArcGIS PowerShell DSC module. For deployments created using another method, follow the applicable Esri upgrade documentation.

## Before you upgrade

- Confirm that the module release supports both your current and target ArcGIS versions. See [Supported ArcGIS Versions](Supported-ArcGIS-Versions).
- Install the same module version on the orchestration computer and every target node. See [Upgrade the ArcGIS DSC Module](Upgrade-ArcGIS-DSC-Module).
- Keep the JSON configuration files used for the deployment and review the applicable ArcGIS Enterprise upgrade requirements.
- Obtain the target-version installers and authorization files from [My Esri](https://my.esri.com), or use the download options supported by your configuration.

## Create a backup before upgrading

Create and verify an ArcGIS Enterprise backup with WebGISDR before starting the upgrade. Prepare the WebGISDR properties file and DSC configuration as described in [ArcGIS Enterprise Backup and Restore with WebGISDR](ArcGIS-Enterprise-WebGISDR), then run an export against the current deployment:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\WebGISDR.json" `
    -Mode WebGISDRExport
```

Confirm that the export completed successfully and that the backup is available in the configured shared location before proceeding. The WebGISDR configuration used for the export is separate from the upgrade configuration files.

## Update the configuration

For each JSON configuration file participating in the upgrade:

1. Set `ConfigData.Version` to the target ArcGIS Enterprise version.
2. Set `ConfigData.OldVersion` to the currently installed version.
3. Update installer and authorization-file paths for the target version as needed.
4. Keep each file's existing node and component configuration, changing only values needed for the upgrade.

For example, the version fields in a configuration may look like this:

```json
{
  "ConfigData": {
    "Version": "<target version>",
    "OldVersion": "<currently installed version>"
  }
}
```

This is a partial example. Apply the version and path updates to every configuration file used in the upgrade. For deployments originally installed with module v3.0.0 or earlier and upgraded with v3.0.1 or later, also update the [ArcGIS Enterprise administrator account variables](ArcGIS-Enterprise-Administrator-Accounts).

## Run the upgrade

Run `Invoke-ArcGISConfiguration` with `-Mode Upgrade`. Pass one configuration file for a single-file deployment, or an array of files in the required upgrade order when the deployment spans multiple configurations:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile @(
        "C:\Configs\Enterprise.json",
        "C:\Configs\AdditionalServer.json"
    ) `
    -Mode Upgrade
```

For remote operations that require a specific Windows account, pass it with `-Credential`. Add `-DebugSwitch` when troubleshooting. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for upgrade ordering and command options.