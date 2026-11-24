# Deploy ArcGIS DSC in a DMZ

Deploying ArcGIS software to machines in a demilitarized zone (DMZ) requires remote management connectivity from the orchestration machine to each target. Coordinate firewall rules, name resolution, certificates, and credentials with your network and security teams before deployment.

## Prerequisites

- The orchestration machine can resolve and reach every target using the same machine names configured in the deployment JSON.
- Windows Remote Management (WinRM) is configured on the orchestration machine and targets.
- Required WinRM traffic is allowed only between the orchestration machine and approved targets. Prefer WinRM over HTTPS on TCP port 5986; see [Deploying the ArcGIS Module over WinRM HTTPS](Use-WinRM-HTTPS).
- For remote WinRM access, the account passed to `Invoke-ArcGISConfiguration` with `-Credential` must be authorized on every target. If `-Credential` is omitted, the module uses the account running `Invoke-ArcGISConfiguration`, which must have the same access. This is separate from any ArcGIS service account in the configuration; do not store plaintext passwords in the configuration file.

## Configure and test connectivity

1. Prefer DNS for machine-name resolution. If DNS is unavailable, coordinate consistent entries in the hosts file on the orchestration machine and targets.
2. Configure and validate WinRM on the targets according to your organization's security requirements. For HTTPS, install trusted server-authentication certificates and allow TCP 5986 through the relevant firewalls.
3. If machines are in a workgroup and the chosen WinRM authentication requires `TrustedHosts`, add only the specific target names to the orchestration machine's list. Avoid wildcards and broad host lists. Review Microsoft's [WinRM installation and configuration guidance](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management).
4. From the orchestration machine, test each target before deployment. For HTTPS:

   ```powershell
   Test-WSMan -ComputerName "target.example.com" -UseSSL
   ```

   Resolve any name, certificate, firewall, or authentication errors before continuing.

## Run the deployment

Use the configuration file for your deployment topology, with target names that resolve from the orchestration machine. For WinRM HTTPS, provide a credential and use `-UseSSL`:

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Path\To\Deployment.json" `
    -Mode InstallLicenseConfigure `
    -UseSSL `
    -Credential $credential `
    -DebugSwitch
```

Choose the deployment mode appropriate for your operation. For available modes and connection parameters, see [PowerShell DSC ArcGIS Module Command Line Parameters](ArcGIS-DSC-Command-Reference).

## Troubleshooting

- **Name resolution fails:** Verify DNS, or check that any approved hosts-file entries are consistent.
- **Connection times out:** Confirm routing and the required WinRM firewall rule from the orchestration machine to the target.
- **HTTPS certificate errors:** Check certificate trust, validity, and that its subject name matches the target name used to connect.
- **Authentication fails:** Verify the credential is authorized on the target and that the configured WinRM authentication method supports the environment. For workgroup scenarios, review whether narrowly scoped `TrustedHosts` configuration is required.

Review the command output and deployment logs for additional errors. Do not weaken authentication or certificate validation to work around connectivity problems; resolve the underlying network or trust configuration instead.
