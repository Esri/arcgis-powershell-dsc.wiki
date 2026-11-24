# Upgrade the ArcGIS DSC Module

Upgrade the ArcGIS PowerShell DSC module when you need a release with a fix, feature, or support for your target ArcGIS software version. A module upgrade does not itself upgrade ArcGIS software. Check the [supported ArcGIS versions](Supported-ArcGIS-Versions) before choosing a module release.

Install the same module version on every machine involved in the deployment, including the orchestration machine and all target nodes. Update all machines before running a deployment.

## Find the installed module

Run this command on each machine to see the installed version and module path:

```powershell
Get-Module -ListAvailable -Name ArcGIS |
    Select-Object Name, Version, ModuleBase
```

Close PowerShell sessions that have the module loaded before replacing or uninstalling it.

## Install from the PowerShell Gallery

Use an elevated Windows PowerShell 5.1 session. Remove the existing Gallery-installed versions, then install the same selected version on each machine:

```powershell
Uninstall-Module -Name ArcGIS -AllVersions
Install-Module -Name ArcGIS -RequiredVersion "x.y.z" -Scope AllUsers
```

Replace `"x.y.z"` with the module version you selected. `Uninstall-Module` applies to versions installed through PowerShellGet; for a manually installed copy, use the repository procedure below.

## Install from the GitHub repository

1. Clone or download the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc) at the release or branch containing the selected module version.
2. Locate the existing module directory using `ModuleBase` from the command above.
3. Replace that ArcGIS module directory with the repository's `Modules/ArcGIS` contents. Back up the existing directory first, and confirm the path is the ArcGIS module directory before replacing it.
4. Repeat on the orchestration machine and every target node.

For multi-node deployments, see [Deploy the ArcGIS DSC Module to Nodes](Deploy-ArcGIS-Module-to-Nodes).

## Verify the upgrade

Run this command on every machine and confirm the intended version is available:

```powershell
Get-Module -ListAvailable -Name ArcGIS |
    Select-Object Name, Version, ModuleBase
```

If more than one version is listed, confirm the version that PowerShell will load is the intended one. For a deployment, all participating machines must use the same module version.