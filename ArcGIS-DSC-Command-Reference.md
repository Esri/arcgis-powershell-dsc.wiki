# ArcGIS DSC Command Reference

This page documents the command-line parameters for running ArcGIS deployments with the PowerShell DSC module. For current releases, use `Invoke-ArcGISConfiguration`. The legacy `Configure-ArcGIS` command applies only to module v2.1.1 and earlier.

## Invoke-ArcGISConfiguration (module v3.0.0 and later)

Use this command to install, authorize, configure, upgrade, or uninstall ArcGIS software on local or remote computers.

### Syntax

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile <string[]> `
    [-Mode <Install|InstallLicense|InstallLicenseConfigure|Uninstall|Upgrade|WebGISDRExport|WebGISDRImport>] `
    [-Credential <PSCredential>] `
    [-MappedDriveOverrideFlag <bool>] `
    [-DebugSwitch] `
    [-EnableMSILogging] `
    [-UseSSL]
```

### Parameters

#### `-ConfigurationParametersFile` (required)

Provide a single JSON configuration file for all modes except `Upgrade`. For an upgrade, you can provide a comma-separated array of configuration files in the required upgrade order:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile @(
        "C:\Configs\Enterprise.json",
        "C:\Configs\FederatedServer.json"
    ) `
    -Mode Upgrade
```

#### `-Mode`

Specifies the operation. The default is `InstallLicenseConfigure`.

| Mode | Operation |
|---|---|
| `Install` | Install the software specified in the configuration. |
| `InstallLicense` | Install and authorize the software. |
| `InstallLicenseConfigure` | Install, authorize, and apply the configured site and component settings. |
| `Upgrade` | Upgrade the configured components. Supply multiple configuration files when the upgrade spans configurations. |
| `Uninstall` | Uninstall the configured components. |
| `WebGISDRExport` | Create an ArcGIS Enterprise backup using WebGISDR. Available from module v4.3.0. |
| `WebGISDRImport` | Restore an ArcGIS Enterprise backup using WebGISDR. Available from module v4.3.0. |

#### `-Credential`

Specifies the `PSCredential` used for remote operations. Create one with `Get-Credential`. If omitted, the command uses the account running PowerShell; that account must have the necessary access to the target computers.

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Credential $credential
```

This is the remote deployment credential, not the ArcGIS service account configured in the JSON file.

#### `-MappedDriveOverrideFlag`

Set to `$true` when the deployment uses mapped network drives for locations such as the Portal content directory or ArcGIS Server configuration store and directories. The default is `$false`.

#### `-DebugSwitch`

Enables DSC debug output and changes the Portal and Server log levels from `WARNING` to `DEBUG`. Use it for troubleshooting; run the configuration again without this switch to return those log levels to `WARNING`.

#### `-EnableMSILogging`

Creates MSI log files for ArcGIS Enterprise setup installations. Available from module v3.2.0.

#### `-UseSSL`

Uses WinRM HTTPS (TCP port 5986) instead of WinRM HTTP (TCP port 5985). Available from module v3.3.0. This option requires `-Credential`. See [Deploying the ArcGIS Module over WinRM HTTPS](Use-WinRM-HTTPS).

### Examples

Install, authorize, and configure a deployment using the current Windows account:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure
```

Run an operation with explicit credentials over WinRM HTTPS:

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure `
    -UseSSL `
    -Credential $credential
```

For examples of supported deployment topologies, see the [v5.2.x sample configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x).

## Configure-ArcGIS (module v2.1.1 and earlier)

`Configure-ArcGIS` is the legacy command name. Its supported modes are `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. It does not include the WebGISDR modes.

```powershell
Configure-ArcGIS `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure `
    -Credential (Get-Credential)
```

The legacy command also supports `-MappedDriveOverrideFlag` and `-DebugSwitch`. For new deployments, use a currently supported module release and `Invoke-ArcGISConfiguration`.
