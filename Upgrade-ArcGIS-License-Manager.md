# Upgrade ArcGIS License Manager

Use this workflow to update a standalone ArcGIS License Manager deployment managed by the ArcGIS PowerShell DSC module. Update the existing configuration with the target version's installer and license file, then run `InstallLicense`.

## Prerequisites

- Run Windows PowerShell 5.1 with administrative rights on the target machine, or use an account with the required remote access when targeting it remotely.
- Install a compatible release of the ArcGIS PowerShell DSC module.
- Obtain the target License Manager installer and license file (`.prvs`) from My Esri.
- Keep the JSON configuration used for the existing deployment.

See the [v5.2.x License Manager sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Pro/LicenseManager.json) for the current configuration structure.

## Update the configuration

In the existing JSON configuration, update `ConfigData.LicenseManagerVersion`, `ConfigData.LicenseManager.LicenseFilePath`, and `ConfigData.LicenseManager.Installer.Path`. For example:

```json
{
  "ConfigData": {
    "LicenseManagerVersion": "2025.1.1",
    "LicenseManager": {
      "LicenseFilePath": "C:\\authorization_files\\license_manager.prvs",
      "Installer": {
        "Path": "C:\\setup_files\\ArcGIS_License_Manager_Setup.exe"
      }
    }
  }
}
```

This is a partial example. Retain the rest of the configuration, including `AllNodes` and any other settings used by your deployment. Set the version and paths to match the target release.

## Run the update

Run the installation and licensing workflow with the updated configuration:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\LicenseManager.json" `
    -Mode InstallLicense
```

If remote operations require a specific Windows account, provide it with `-Credential`. If omitted, the account running PowerShell is used.