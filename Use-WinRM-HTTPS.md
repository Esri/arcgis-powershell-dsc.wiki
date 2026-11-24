# Deploying the ArcGIS Module over WinRM HTTPS

## Overview

The ArcGIS PowerShell DSC module connects to target machines through Windows Remote Management (WinRM). By default, WinRM uses HTTP on port 5985. You can configure the module to use WinRM over HTTPS on port 5986 by enabling HTTPS listeners on the orchestration machine and every target machine, then running `Invoke-ArcGISConfiguration` with `-UseSSL`.

WinRM HTTPS uses TLS to protect the remote management connection. The `-Credential` parameter is required when using `-UseSSL`.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Module Version:** ArcGIS PowerShell DSC module v3.3.0 or later.
- **WinRM HTTPS:** An HTTPS listener is enabled and functioning on the orchestration machine and every target machine.
- **Certificates:** Each HTTPS listener has a valid server authentication certificate with a subject name matching the machine name used to connect. The certificate must be trusted by the orchestration machine.
- **Network and Firewall:** TCP port 5986 is allowed between the orchestration machine and each target machine.
- **Credentials:** A credential with permission to access the orchestration and target machines. For local accounts, use matching usernames and passwords on all machines.
- **PowerShell DSC:** Windows PowerShell with DSC enabled on the target machines. WMF 5.x is recommended.

For instructions on configuring WinRM HTTPS listeners and certificates, see Microsoft's guide to [configuring WinRM for HTTPS](https://learn.microsoft.com/en-us/troubleshoot/windows-client/system-management-components/configure-winrm-for-https).

> **Tip:** Use a domain account where possible and follow your organization's certificate and credential management policies.

## Best Practices and Summary

- **Use Trusted Certificates:** Use certificates issued by a certificate authority trusted by the orchestration machine.
- **Restrict Network Access:** Allow TCP 5986 only from authorized orchestration hosts.
- **Use Least Privilege:** Provide an account with only the permissions required to deploy the configured ArcGIS components.
- **Protect Credentials:** Avoid storing passwords in configuration files; use a secure credential prompt or your organization's approved secret-management method.
- **Verify All Nodes:** Configure and test HTTPS connectivity to every target node before starting a deployment.

---

## Deployment Steps

### 1. Prepare the Environment

- Configure a WinRM HTTPS listener on the orchestration machine and each target machine.
- Confirm each listener uses a suitable trusted certificate and that its certificate name matches the name used in the configuration.
- Open TCP port 5986 between the orchestration machine and target machines.
- Verify that the deployment account can access each machine.

If mutual authentication cannot be established, such as in some workgroup environments, you may need to configure `TrustedHosts` on the orchestration machine. Restrict the list to the specific target machines and follow Microsoft's [WinRM TrustedHosts guidance](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management#trustedhosts).

### 2. Install the PowerShell DSC ArcGIS Module

Install the module on the orchestration machine using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module.

Ensure the module version is 3.3.0 or later.

### 3. Prepare the Configuration File

Use the configuration sample that matches your deployment topology. For example, the v5.2.x [SingleMachine.json](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine.json) sample can be customized for a single-machine deployment. Update the machine names, component settings, installer and license paths, and other environment-specific values.

For configuration details, see the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference).

### 4. Run the Deployment Command

In Windows PowerShell, provide the configuration file, select `-UseSSL`, and supply credentials:

```powershell
$credential = Get-Credential
$configFile = "C:\Path\To\SingleMachine.json"
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile $configFile `
    -Mode InstallLicenseConfigure `
    -UseSSL `
    -Credential $credential `
    -DebugSwitch
```

`-UseSSL` selects WinRM HTTPS. Both `-UseSSL` and `-Credential` are required for this connection mode. Other modes include `Install`, `InstallLicense`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs. If a connection fails, confirm that the target's HTTPS listener, certificate trust and name, firewall rule, and credentials are correct.

### 6. Validate the Deployment

Before considering the deployment complete, verify that:

- The command connected to each target machine using WinRM HTTPS.
- The deployment completed without unresolved errors in the output or logs.
- The ArcGIS components and Web Adaptors are running and accessible as expected.

## Troubleshooting

- **Cannot Connect on Port 5986:** Confirm the HTTPS listener is enabled, the firewall allows TCP 5986, and the target is reachable.
- **Certificate Error:** Confirm the certificate is valid, trusted by the orchestration machine, and contains a subject name matching the target name in the configuration.
- **Access Denied:** Confirm the supplied credential has the necessary access. For local accounts, ensure the account exists with matching credentials on all required machines.
- **Workgroup Authentication Fails:** Review whether restricted `TrustedHosts` configuration is required, and avoid using broad host wildcards.

For further assistance, consult Microsoft's WinRM documentation and the ArcGIS module deployment logs.
