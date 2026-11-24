# Quick Start Guide

## Overview

The ArcGIS PowerShell DSC module automates the installation, authorization, configuration, upgrade, and removal of supported ArcGIS software on Windows computers. This guide takes you from selecting a sample configuration to running and validating a deployment.

Before you begin, confirm that the module supports the ArcGIS products and versions you plan to use. See [Supported ArcGIS Versions](Supported-ArcGIS-Versions).

## Choose a deployment sample

Start with a sample that matches your intended topology and module release. The public repository currently provides v5.1.x samples; use the configuration and reference that match the module release you select. If you use a later release that is not yet represented in the public sample catalog, use the matching samples distributed with that release. Samples are templates, not ready-to-run deployments; review and customize them for your environment.

- For a base deployment on one machine, start with the [`BaseDeployment-SingleMachine.json` sample](https://github.com/Esri/arcgis-powershell-dsc/blob/main/SampleConfigs/v5/v5.1.x/Base%20Deployment/BaseDeployment-SingleMachine.json) and the [single-machine deployment guide](Deploy-ArcGIS-Enterprise-on-one-machine).
- For distributed base deployments and additional server sites, browse the [v5.1.x sample configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs/v5/v5.1.x) and follow the guide for the topology or component you are deploying.
- Use the [v5.1.x JSON Configuration Reference](v5.1-JSON-Configuration-Reference) for v5.1.x samples. For other module releases, use the matching reference.

## Requirements

### Operating system and PowerShell

- **Target computers:** Check the system requirements for each ArcGIS product and release in Esri's product documentation. Requirements can differ among Portal, Server roles, Data Store, and desktop products; do not rely on a single static Windows version list.
- **Orchestration computer:** Use a supported Windows computer with Windows PowerShell 5.1 and the ArcGIS PowerShell DSC module installed.
- **Windows PowerShell/DSC:** Ensure the required components are available on each target, based on its operating system and ArcGIS product release.
- **Permissions:** Run with an account that has administrative access required to install and configure the selected products.

### Remoting and network access

For remote deployments, configure and test WinRM connectivity between the orchestration computer and every target node. The module uses WinRM HTTP on TCP port 5985 by default. ArcGIS module v3.3.0 and later can use WinRM HTTPS on TCP port 5986 with `-UseSSL`; this requires `-Credential` and a correctly configured HTTPS listener and certificate. Review the [WinRM HTTPS prerequisites](Use-WinRM-HTTPS#prerequisites) and follow your organization's transport security requirements.

Also ensure that target nodes can access required installers, licenses, certificates, shared paths, and ArcGIS component endpoints. The Local System account on a target may need access to network shares used by DSC resources.

## Obtain installers, patches, and licenses

Download the installers, patches, and authorization files for the exact ArcGIS versions you intend to deploy. Obtain software and licenses from [My Esri](https://my.esri.com) and patches from [Esri Support](https://support.esri.com/en-us/patches-updates).

Choose how to stage installation files:

1. **Stage files yourself:** Copy installers, patches, authorization files, and required certificates to each target or to a share that the target computers can access.
2. **Use module download options:** Configure the JSON file to [download ArcGIS installers](Download-ArcGIS-Installers) and/or [manage ArcGIS Enterprise patches](Manage-ArcGIS-Enterprise-Patches). This requires the necessary internet access and credentials described in those guides.

## Install the ArcGIS PowerShell DSC module

Choose a module release supported for your target software. Install that **same version** on the orchestration computer and all target nodes before deployment.

### PowerShell Gallery

In an elevated Windows PowerShell 5.1 session on each participating computer, install the selected version. The public PowerShell Gallery currently provides ArcGIS module version `5.1.2`; replace it below with the exact version you selected if different:

```powershell
Install-Module -Name ArcGIS -RequiredVersion "5.1.2" -Scope AllUsers
```

### GitHub repository

Clone or download the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc) at the release or branch containing the selected module version, then install the `Modules/ArcGIS` module on each participating computer. For multi-node deployments, see [Deploy the ArcGIS DSC Module to Nodes](Deploy-ArcGIS-Module-to-Nodes).

Check the available module versions and paths on each computer:

```powershell
Get-Module -ListAvailable -Name ArcGIS |
    Select-Object Name, Version, ModuleBase
```

Confirm that the version PowerShell will load is the intended one and matches across machines. See [Upgrade the ArcGIS DSC Module](Upgrade-ArcGIS-DSC-Module) for module replacement and version-management guidance.

## Prepare the configuration file

1. Make a copy of the sample that matches your topology and module version.
2. Set the target node names and roles. Update software versions, installer and license paths, service accounts, administrator credentials, storage locations, and other environment-specific values.
3. Remove optional configuration blocks that do not apply, and review the JSON Configuration Reference matching the module version (for example, [v5.1.x](v5.1-JSON-Configuration-Reference)).
4. Protect secrets. Do not commit plain-text passwords to source control. Use the supported password-file or credential options; environment variables are machine-scoped values, not encrypted secret storage. See [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs) and [ArcGIS DSC Environment Variables](ArcGIS-DSC-Environment-Variables).
5. Save the customized JSON file on the orchestration computer. Keep a protected copy of the configuration used for the deployment.

## Run the deployment

Open an elevated Windows PowerShell session on the orchestration computer. Run the initial installation with `InstallLicenseConfigure`:

```powershell
$configurationFile = "C:\Configs\SingleMachine.json"
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile $configurationFile `
    -Mode InstallLicenseConfigure
```

If remote operations require a specific Windows account, provide it with `-Credential`:

```powershell
$credential = Get-Credential
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile $configurationFile `
    -Mode InstallLicenseConfigure `
    -Credential $credential
```

`-Credential` is the Windows credential used for remote operations. It is not the ArcGIS service account or product administrator account; configure those separately in the JSON file. When `-Credential` is omitted, the command uses the account running PowerShell.

For WinRM HTTPS, add `-UseSSL` and supply `-Credential` after completing the [HTTPS setup](Use-WinRM-HTTPS). See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for all modes and options. Other workflows include `Install`, `InstallLicense`, `Upgrade`, `Uninstall`, and WebGISDR export/import.

## Monitor and validate

Review the command output and generated logs under `Logs/<node>/` for each target. Before considering a deployment complete, verify that:

- The deployment completed without unresolved errors.
- The expected ArcGIS services are running and their sites are accessible.
- Web Adaptors, federation, hosting server, and Data Store relationships are configured as intended for your topology.
- Required patches and licenses were applied.

For help diagnosing errors, see [Troubleshooting ArcGIS DSC](Troubleshooting-ArcGIS-DSC). For an existing deployment, see the relevant guides for [upgrading ArcGIS Enterprise](Upgrade-ArcGIS-Enterprise), [managing patches](Manage-ArcGIS-Enterprise-Patches), or [uninstalling ArcGIS Enterprise](Uninstall-ArcGIS-Enterprise).
