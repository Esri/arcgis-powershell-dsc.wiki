# Upgrade ArcGIS Pro Single Use

Use this workflow to update a single-use ArcGIS Pro deployment managed by the ArcGIS PowerShell DSC module. Update the existing configuration with the target version's installer and authorization file, then run `InstallLicense`.

## Prerequisites

- Run Windows PowerShell 5.1 with administrative rights on the target machine, or use an account with the required remote access when targeting it remotely.
- Install a compatible release of the ArcGIS PowerShell DSC module.
- Obtain the target ArcGIS Pro installer and single-use authorization file from My Esri.
- Keep the JSON configuration used for the existing deployment.

See the [v5.2.x single-use sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Pro/SingleUse.json) for the current configuration structure. Check the target ArcGIS Pro release's system requirements and update any required runtimes before running the deployment.

## Update the configuration

In the existing JSON configuration, update the target `ProVersion`, `ConfigData.Pro.LicenseFilePath`, and `ConfigData.Pro.Installer.Path`. For example:

```json
{
  "ConfigData": {
    "ProVersion": "3.8",
    "Pro": {
      "LicenseFilePath": "C:\\authorization_files\\pro_single_use.prvc",
      "Installer": {
        "Path": "C:\\setup_files\\ArcGISPro_Setup.exe"
      }
    }
  }
}
```

This is a partial example. Retain the rest of the configuration, including `AllNodes`, `AuthorizationType`, and any extensions or other settings used by your deployment. Set the version and paths to match the target release.

## Run the update

Run the installation and authorization workflow with the updated configuration:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Pro-SingleUse.json" `
    -Mode InstallLicense
```

If remote operations require a specific Windows account, provide it with `-Credential`. If omitted, the account running PowerShell is used.