# Uninstall an ArcGIS Enterprise Deployment

Use `Invoke-ArcGISConfiguration` with `-Mode Uninstall` to uninstall the ArcGIS software specified in a deployment configuration. The same mode can be used for configured ArcGIS Pro or ArcGIS Desktop deployments.

Uninstalling is not required to upgrade ArcGIS Enterprise. Use the [upgrade workflow](Upgrade-ArcGIS-Enterprise) for an in-place upgrade.

## Before you uninstall

- Use the same JSON configuration file that was used to install the deployment. Do not modify it for the uninstall.
- Uninstall removes the configured ArcGIS software and can make the deployment unavailable. Confirm that you intend to remove the configured components and have any required backups before proceeding.
- The `Uninstall` mode accepts one configuration file. Unlike `Upgrade`, it does not accept a comma-separated list of files.

## Run the uninstall

Run the command from a PowerShell session with the ArcGIS PowerShell DSC module installed:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Path\To\Configuration.json" `
    -Mode Uninstall
```

If remote operations require a specific Windows account, pass it with `-Credential`. If omitted, the account running PowerShell is used. Add `-DebugSwitch` when troubleshooting:

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Path\To\Configuration.json" `
    -Mode Uninstall `
    -Credential $credential `
    -DebugSwitch
```