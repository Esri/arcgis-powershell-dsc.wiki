# Troubleshooting ArcGIS DSC

Use this guide to investigate common deployment problems and find answers to frequently asked questions about the ArcGIS PowerShell DSC module.

## Before troubleshooting

1. Reproduce the issue, then note the command, selected mode, time, and target node where it occurred.
2. Check the console output and the `Logs` directory created in the working directory from which you ran `Invoke-ArcGISConfiguration`. Review the verbose and error logs for the affected node and configuration phase.
3. Confirm that the orchestration computer and target nodes use the same compatible ArcGIS module version. `Get-Module` shows a version loaded in the current PowerShell session; `Get-Module -ListAvailable` shows installed versions. Run both on each participating computer:

   ```powershell
   Get-Module -Name ArcGIS |
       Select-Object Name, Version, ModuleBase

   Get-Module -ListAvailable -Name ArcGIS |
       Select-Object Name, Version, ModuleBase
   ```

4. Verify that installers, authorization files, certificates, shared paths, and credentials are available to the account or service that needs them.
5. Validate JSON locally before retrying. Do not upload deployment configurations to public online validators; they may contain host names, paths, or credentials.

   ```powershell
   Get-Content -LiteralPath "C:\Configs\Enterprise.json" -Raw |
       ConvertFrom-Json |
       Out-Null
   ```

   This checks JSON syntax only. It does not validate ArcGIS schema, property names, or whether the values are appropriate for the deployment. Compare the file with the matching [JSON Configuration Reference](v5.2-JSON-Configuration-Reference).

Many module resources are designed to be idempotent, so after correcting the cause, rerunning the configuration may continue successfully. Check the logs and current system state first; do not assume every failed operation can be safely repeated without review.

### Correlate deployment and product logs

For a more complete picture of a failure, compare the DSC logs with Windows and ArcGIS product logs from the affected node:

- **DSC logs:** Review the files under the working directory's `Logs/<node>/` folder. Use the verbose log to follow resource activity and the error log to locate failures.
- **Windows Application log:** On the affected computer, open Event Viewer and review **Windows Logs > Application** around the time of the failure. Look for events from the relevant installer, service, or system component.
- **ArcGIS component logs:** Review the product logs on the machine hosting the component, such as Portal for ArcGIS or ArcGIS Server logs. For other server roles, check the corresponding component's logs. Log locations can vary by installation and configuration.
- **MSI setup logs:** For installer failures, run `Invoke-ArcGISConfiguration` with `-EnableMSILogging` (module v3.2.0 and later). The verbose output reports the MSI log path. Logs are written to the Windows temporary directory (`$env:TEMP`) on the computer where the installer runs, typically the target node for remote deployments. Names follow `<product>_install.log`; Web Adaptor logs include the context, for example `<product>_<context>_install.log`.
- **Match timestamps:** Compare timestamps across the DSC, Event Viewer, and ArcGIS component logs. Use the same time zone and account for any clock differences between the orchestration computer and target nodes. This can show whether a DSC resource failure was preceded by an installer, service, or product-level error.

When more DSC and ArcGIS product detail is needed, run the configuration with `-DebugSwitch`:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure `
    -DebugSwitch
```

`-DebugSwitch` enables more DSC diagnostic output and sets Portal and ArcGIS Server log levels to `DEBUG`. Once troubleshooting is complete, run the configuration again without `-DebugSwitch` to return those product log levels to `WARNING`. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference#debugswitch).

To collect verbose Windows Installer logs as well, add `-EnableMSILogging`:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure `
    -DebugSwitch `
    -EnableMSILogging
```

`-EnableMSILogging` is available from module v3.2.0. Use the reported MSI log path to retrieve the log from the machine where the setup ran, then compare its timestamp with the DSC and component logs.

When requesting help through [GitHub Issues](https://github.com/Esri/arcgis-powershell-dsc/issues) or [Esri Technical Support](https://support.esri.com/en/contact-tech-support), include the ArcGIS module and product versions, the command and mode, the affected configuration section, relevant error text, and logs for the affected node and phase. **Remove or mask passwords, tokens, private keys, license contents, and other sensitive information** from configurations and logs before sharing them.

## Common problems

### JSON parsing error

An error such as `ConvertFromJSON: Invalid JSON primitive` usually indicates malformed JSON.

- Validate the file locally with the PowerShell command above.
- Check the reported location for missing or extra commas, unescaped backslashes, mismatched braces, comments, or trailing commas.
- After syntax validation, confirm property names and value types against the JSON reference for your module release.

### PowerShell 7 or `ContainerParentJob` errors

The ArcGIS PowerShell DSC module requires **Windows PowerShell 5.1**. It does not support PowerShell 7 (`pwsh`). An error such as the following can occur if the command is run in PowerShell 7:

```text
Trace-DSCJob: Cannot process argument transformation on parameter 'Job'.
Cannot convert the "System.Management.Automation.ContainerParentJob" value ...
```

Open Windows PowerShell 5.1 (`powershell.exe`) and run the command there. Confirm the session version with:

```powershell
$PSVersionTable.PSVersion
```

### WinRM connection or access denied

For remote deployments:

- Confirm WinRM is configured and reachable on every target, and that the firewall allows the selected port.
- By default, the module uses WinRM HTTP on TCP port 5985. For WinRM HTTPS on TCP port 5986, configure trusted HTTPS listeners and certificates, then use `-UseSSL` with `-Credential`. See [Deploying the ArcGIS Module over WinRM HTTPS](Use-WinRM-HTTPS).
- Confirm the account supplied with `-Credential` has the required access to target computers. This is the Windows remoting credential, not the ArcGIS service account in the JSON file.
- For network shares, confirm the account that accesses the share has permissions. DSC operations on targets may run as Local System, which does not automatically have the same access as your interactive user.
- If certificate name or trust errors occur over HTTPS, verify the certificate subject, validity period, trust chain, and that the name matches the name used to connect.

### Download or PowerShell Gallery connection fails

An error such as `The underlying connection was closed: An unexpected error occurred on a receive` can indicate TLS, proxy, firewall, or endpoint connectivity issues during a Gallery install, installer download, or patch download.

- Confirm the machine can reach the PowerShell Gallery, My Esri, or the configured download endpoint and that any proxy permits the connection.
- Check the Windows/.NET Framework TLS configuration and security baseline with your system administrator. Do not apply a registry change copied from an issue without confirming its scope and impact for your operating system and application architecture.
- If automatic download is not available, stage installers and patches manually as described in [Download ArcGIS Installers](Download-ArcGIS-Installers) and [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches).

See the related [GitHub issue](https://github.com/Esri/arcgis-powershell-dsc/issues/450) for an example of this error.

### IIS certificate creation fails with HRESULT `0x80041033`

This error has been reported when the module attempts to create a self-signed SSL certificate for IIS:

```text
The WS-Management service cannot process the request. The WMI service or the WMI provider returned an unknown error: HRESULT 0x80041033
```

- Check the target's Windows and .NET Framework prerequisites and apply supported updates.
- If your deployment requires a trusted certificate, configure the appropriate certificate in the JSON file instead of relying on a generated self-signed certificate. See the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for the `SslCertificates` structure.
- Verify that the certificate file is accessible and that its password is supplied using an approved protected method. Do not put a real certificate password in a configuration file or shared example.

### Changes to the JSON configuration do not appear to take effect

- Confirm that the command references the file you edited and that the file is saved on the orchestration computer.
- Check the logs to confirm which target and configuration phase ran. Make sure the affected component is included in the configuration and the selected mode applies the setting you changed.
- Confirm that the ArcGIS module version loaded on the orchestration computer and target nodes is the one you expect.
- If a previous DSC operation is still running or pending, allow it to finish or resolve it before starting another operation.

Clearing DSC configuration documents is a last resort, not a routine cache refresh. `Remove-DscConfigurationDocument` removes the current, pending, and previous documents on the computer where it runs. Use it only after confirming that no DSC operation is active and understanding the impact; run it locally on each affected node only when necessary:

```powershell
Remove-DscConfigurationDocument -Stage Current, Pending, Previous -Verbose
```

Review the command output and node state before rerunning a deployment.

## Frequently asked questions

### Where can I find sample configuration files?

Browse the [ArcGIS PowerShell DSC sample configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs). Select samples for the module release and topology you plan to use. Samples are starting points; you may need to combine settings from multiple examples and validate them for your environment.

### Where can I find configuration attributes and definitions?

Use the JSON reference that matches your module version:

- [v5.2.x JSON Configuration Reference](v5.2-JSON-Configuration-Reference)
- [v5.1.x JSON Configuration Reference](v5.1-JSON-Configuration-Reference)
- [v5.0.x JSON Configuration Reference](v5.0-JSON-Configuration-Reference)
- [v4.5.0 JSON Configuration Reference](v4.5.0-JSON-Configuration-Reference)

For support by module and ArcGIS product version, see [Supported ArcGIS Versions](Supported-ArcGIS-Versions).

### What command-line options does `Invoke-ArcGISConfiguration` support?

See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for parameters, modes, and examples.

### What is the Local Configuration Manager (LCM)?

The LCM is the Windows DSC engine on a target node. It processes DSC configuration documents sent to that node. See Microsoft's documentation for [configuring the Local Configuration Manager](https://learn.microsoft.com/en-us/powershell/dsc/managing-nodes/metaconfig).

The LCM settings `ConfigurationMode = ApplyOnly` and `ActionAfterReboot = StopConfiguration` are commonly recommended for ArcGIS DSC deployments. Review the implications and applicable DSC version for your environment before changing LCM settings.

### Is WinRM HTTPS supported?

Yes. ArcGIS module v3.3.0 and later supports WinRM HTTPS with `-UseSSL`; `-Credential` is also required. See [Deploying the ArcGIS Module over WinRM HTTPS](Use-WinRM-HTTPS).

### How do I find the SQL Server ODBC driver's product code?

See [Find the SQL Server ODBC Driver Product Code](Find-SQL-ODBC-Product-Code).

### Are encrypted MOF files and password files supported?

Yes. Encrypted MOF files and password files are supported starting with ArcGIS module v3.0.0. See [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs). Machine-scoped environment variables are also supported for designated passwords in module v4.3.0 and later, but they are not encrypted secret storage; see [ArcGIS DSC Environment Variables](ArcGIS-DSC-Environment-Variables).

### Can I use the module to upgrade ArcGIS Enterprise?

The recommended DSC upgrade workflow is for deployments that were originally deployed with the ArcGIS PowerShell DSC module. See [Upgrade ArcGIS Enterprise](Upgrade-ArcGIS-Enterprise). For deployments created by another method, use the applicable Esri upgrade documentation rather than attempting an in-place DSC upgrade with a reconstructed configuration.

### Can I use IP addresses instead of host names for `NodeName`?

Yes. Follow [Use IP Addresses in ArcGIS DSC](Use-IP-Addresses-in-ArcGIS-DSC) and verify that the addresses and certificates (if using WinRM HTTPS) match your network configuration.

### Can I run `Invoke-ArcGISConfiguration` inside another DSC configuration?

No. Do not invoke this command from within another DSC configuration. If both tools are needed, run the other configuration as a separate step, confirm it completed, and then run `Invoke-ArcGISConfiguration` from a PowerShell script or session. See the related [GitHub issue](https://github.com/Esri/arcgis-powershell-dsc/issues/442).
