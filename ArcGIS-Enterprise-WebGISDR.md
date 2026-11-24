# ArcGIS Enterprise Backup and Restore with WebGISDR

The ArcGIS PowerShell DSC module can run the ArcGIS Enterprise Web GIS Disaster Recovery (WebGISDR) utility to export a backup or import a backup to a disaster recovery site. These modes are available in module v4.3.0 and later. See Esri's documentation for [what an ArcGIS Enterprise backup includes](https://enterprise.arcgis.com/en/portal/latest/administer/windows/overview-backup-restore-web-gis.htm).

## Prerequisites

- Prepare a WebGISDR properties file. See Esri's instructions to [populate the WebGISDR properties file](https://enterprise.arcgis.com/en/portal/latest/administer/windows/populate-webgisdr-tool-properties-file.htm).
- Place the properties file on the Portal machine and ensure the configured WebGISDR run-as account can access it.
- Ensure all ArcGIS Enterprise components can read and write to the `SHARED_LOCATION` configured in the properties file.
- Use a JSON configuration for the existing Enterprise deployment that includes a Portal node, the Enterprise version, Portal installation directory, and `ConfigData.Portal.WebGISDR` settings.
- The WebGISDR run-as account cannot be a managed service account (MSA).

The [v5.2.x WebGISDR sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/WebGISDR.json) shows a Portal-only configuration for this operation. Protect the run-as account password using the supported password-file or environment-variable options rather than storing it in plain text.

## Configure WebGISDR

Set `ConfigData.Portal.Installer.InstallDir` to the existing Portal installation directory and configure `ConfigData.Portal.WebGISDR` in the same JSON file. For example:

```json
{
  "AllNodes": [
    {
      "NodeName": "portal.example.com",
      "Role": ["Portal"]
    }
  ],
  "ConfigData": {
    "Version": "<installed ArcGIS Enterprise version>",
    "Portal": {
      "Installer": {
        "InstallDir": "C:\\Program Files\\ArcGIS\\Portal"
      },
      "WebGISDR": {
        "PropertiesFilePath": "C:\\ArcGIS\\webgisdr\\webgisdr.properties",
        "TimeoutInMinutes": 3600,
        "RunAsAccount": {
          "UserName": "DOMAIN\\webgisdr",
          "PasswordEnvironmentVariableName": "ARCGIS_WEBGISDR_PASSWORD"
        }
      }
    }
  }
}
```

This is an example of the fields and structure required for WebGISDR. Use the actual Portal node name, installed Enterprise version, installation path, properties-file path, and run-as account for your environment. The password environment variable must be available to the configuration process.

## Export a backup

Run `WebGISDRExport` with the configuration file:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\WebGISDR.json" `
    -Mode WebGISDRExport
```

## Import a backup

Run `WebGISDRImport` with the configuration file prepared for the target Portal:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\WebGISDR.json" `
    -Mode WebGISDRImport
```

Both modes take a single configuration file. `-Credential`, if needed, is the Windows credential used for remote operations; it is separate from `ConfigData.Portal.WebGISDR.RunAsAccount`. If omitted, the account running PowerShell is used. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for command options.