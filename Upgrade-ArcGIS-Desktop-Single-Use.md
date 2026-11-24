# Upgrade ArcGIS Desktop Single Use

This guide covers updating a single-use ArcGIS Desktop installation managed by the ArcGIS PowerShell DSC module. For this workflow, update the deployment JSON with the target version's installer and authorization file, then run `InstallLicense`. Do not use `-Mode Upgrade`; that mode is for ArcGIS Enterprise upgrades.

## Prerequisites

- Run PowerShell with administrative rights on the target machine, or use an account with the required remote access when targeting it remotely.
- Install a compatible version of the ArcGIS PowerShell DSC module. The module requires Windows PowerShell 5.1.
- Obtain the target ArcGIS Desktop installer and single-use authorization file from My Esri.
- Keep the JSON configuration used for the existing deployment and update it for the target release.

For a configuration example, see [Desktop-SingleUse.json](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v4/v4.5.0/DesktopPro/Desktop-SingleUse.json). Confirm the sample and target version are compatible with the module release you use.

## Update the configuration

In the existing JSON configuration, update the target Desktop version and the installer and license file paths. These settings are under `ConfigData`:

```json
{
  "ConfigData": {
    "DesktopVersion": "10.8.1",
    "Desktop": {
      "LicenseFilePath": "C:\\authorization_files\\desktop.prvc",
      "Installer": {
        "Path": "C:\\setup_files\\ArcGIS_Desktop_Setup.exe"
      }
    }
  }
}
```

This snippet shows only the fields to update; retain the rest of the configuration, including the target node and any extensions you deploy. Use the actual version and paths for your target release.

## Run the update

Run the command with the updated configuration file:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Desktop-SingleUse.json" `
    -Mode InstallLicense
```

For a remote target that requires explicit Windows credentials, supply `-Credential`. If omitted, the account running PowerShell is used:

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Desktop-SingleUse.json" `
    -Mode InstallLicense `
    -Credential $credential
```