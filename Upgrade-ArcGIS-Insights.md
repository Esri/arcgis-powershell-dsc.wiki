# Upgrade ArcGIS Insights

Use the ArcGIS PowerShell DSC module to update ArcGIS Insights either with an ArcGIS Enterprise upgrade or separately while keeping Enterprise at its current version. The required command mode and configuration fields differ between these workflows.

## Prerequisites

- Use a module release that supports your target ArcGIS Enterprise and Insights versions. Check [Supported ArcGIS Versions](Supported-ArcGIS-Versions).
- Keep the JSON configuration file or files used for the existing deployment.
- Obtain the target installers and any required authorization files from [My Esri](https://my.esri.com), or configure the module's supported setup-download options. See [Download ArcGIS Installers](Download-ArcGIS-Installers).
- Run Windows PowerShell 5.1 with administrative rights on the target machines, or use an account with the required remote access when targeting them remotely.

The [v5.0.x Insights sample configuration](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.0.x/Base%20Deployment/BaseDeployment-SingleMachine-Insights.json) shows the `InsightsVersion` and `Insights.Installer` fields. Confirm that the sample matches the module release you plan to use.

## Upgrade ArcGIS Enterprise and Insights together

Use this workflow when upgrading both products. Update each configuration used by the Enterprise deployment:

1. Set `ConfigData.Version` to the target Enterprise version and `ConfigData.OldVersion` to the currently installed version.
2. Set `ConfigData.InsightsVersion` to the target Insights version and `ConfigData.OldInsightsVersion` to the currently installed version.
3. Update installer and authorization-file paths as required for the target releases, including `ConfigData.Insights.Installer.Path`.

For example, the relevant fields in one configuration may look like this:

```json
{
  "ConfigData": {
    "Version": "<target Enterprise version>",
    "OldVersion": "<current Enterprise version>",
    "InsightsVersion": "<target Insights version>",
    "OldInsightsVersion": "<current Insights version>",
    "Insights": {
      "Installer": {
        "Path": "C:\\setup_files\\Insights_Setup.exe"
      }
    }
  }
}
```

This is a partial example. Keep the rest of the deployment configuration and update the corresponding fields in every configuration that participates in the upgrade.

Run the upgrade with `-Mode Upgrade`. This mode accepts one or more configuration files; when the deployment spans files, provide them in the required upgrade order:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile @(
        "C:\Configs\Enterprise.json",
        "C:\Configs\AdditionalServer.json"
    ) `
    -Mode Upgrade
```

See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for upgrade ordering and command options.

## Upgrade only ArcGIS Insights

Use this workflow when Enterprise will remain at its current version. In the existing deployment configuration:

1. Set `ConfigData.InsightsVersion` to the target Insights version.
2. Set `ConfigData.Insights.Installer.Path` to the target installer.
3. Leave the Enterprise version and other settings unchanged.

Run `Install` with the single configuration file:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode Install
```

Unlike `Upgrade`, `Install` takes one configuration file, not a comma-separated list. It applies the configuration's installation settings, so use the same complete deployment configuration and change only the Insights values needed for this update.

For remote operations that require a specific Windows account, pass it with `-Credential`. If omitted, the account running PowerShell is used. Add `-DebugSwitch` when troubleshooting.
