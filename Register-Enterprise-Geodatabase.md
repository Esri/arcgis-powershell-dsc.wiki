# Register an Enterprise Geodatabase with ArcGIS Server

Use the ArcGIS PowerShell DSC module to install and configure an ArcGIS Server site, enable and register an enterprise geodatabase, and optionally federate the site with an existing ArcGIS Enterprise portal. The database server and portal are prerequisites; this workflow does not install SQL Server or create the portal.

## Prerequisites

- An existing ArcGIS Enterprise portal and its administrator credentials if you plan to federate the Server site.
- A supported enterprise database server and database, with the required database accounts and permissions for enabling a geodatabase and registering it with ArcGIS Server.
- The ArcGIS Server installer and license file.
- The SQL Server ODBC driver MSI if using SQL Server. Install the driver on each ArcGIS Server machine that needs to connect to the database.

Review the database requirements for your ArcGIS Enterprise release, and confirm network connectivity and database permissions before deployment.

## Choose and prepare a configuration

Start with the v5.2.x [SingleMachine-GeneralPurpose-Database.json sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-GeneralPurpose-Database.json). It includes ArcGIS Server, SQL Server client installation, database configuration, and optional federation settings. Adapt it to your topology and database provider; do not assume the sample's placeholder values or example driver details match your environment.

Update the configuration with:

- Target node names and roles.
- ArcGIS Enterprise version, Server installer path, license file, and install locations.
- The database host, database name, database type, and the required administrator, SDE, and database user credentials.
- SQL Server ODBC driver installer details under `ConfigData.SQLServerClient` when applicable. The `ProductId` must match the MSI package's ProductCode; see [Find the SQL Server ODBC Driver Product Code](Find-SQL-ODBC-Product-Code).
- Portal connection and administrator settings in `ConfigData.Federation` if you want to federate the ArcGIS Server site.

Use password-file or environment-variable settings instead of plaintext passwords where supported. See [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).

For configuration properties, see the [v5.2.x JSON Configuration Reference](v5.2-JSON-Configuration-Reference).

## Run the deployment

Run the configuration from an elevated Windows PowerShell session on the orchestration machine. Choose the mode that matches the operation; `InstallLicenseConfigure` installs, licenses, and applies the configured database and federation settings:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\SingleMachine-GeneralPurpose-Database.json" `
    -Mode InstallLicenseConfigure `
    -DebugSwitch
```

`-DebugSwitch` is optional and enables additional diagnostic output. For remote deployments, supply a `-Credential` with access to the target machines; use `-UseSSL` when connecting through WinRM HTTPS. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for command parameters and modes.

## Validate the deployment

- Confirm ArcGIS Server is installed, licensed, and the site is functioning.
- In ArcGIS Server Manager or the administrative directory, verify the enterprise geodatabase is registered as a data store.
- If federation was configured, verify the Server site is federated with the intended portal.
- Review command output and DSC logs for database connection, geodatabase enablement, or registration errors.
