# Downloading and Installing ArcGIS Enterprise Patches

## Overview

The PowerShell DSC ArcGIS Module can download and install patches for configured ArcGIS Enterprise components. You can have the module retrieve patches from Esri, or provide patch files yourself and let the module install them.

The patch workflow uses the component's `Installer.PatchesDir` and, optionally, `Installer.PatchInstallOrder` settings. It is available in supported `Install`, `InstallLicense`, `InstallLicenseConfigure`, and `Upgrade` runs.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **PowerShell DSC ArcGIS Module:** Version 4.0.0 or later.
- **Configuration File:** A configuration for the ArcGIS Enterprise components you intend to patch, with a `PatchesDir` set for each component.
- **Network Access:** If using automatic downloads, target machines running the patch download step must be able to access Esri's patch download endpoints.
- **Patch Compatibility:** Patches must match the installed product and version. Review each patch's prerequisites and installation guidance before applying it.
- **Install Permissions:** The deployment account and DSC Local Configuration Manager must be able to access the patch folders and install the patches.

> **Important:** Test patches in a non-production environment first. Follow Esri's patch prerequisites and sequencing guidance for your product and release.

## When patches are applied during deployment

The same component-level sequence applies during initial deployment and upgrades: the module runs the component installer or upgrade installer, then processes that component's patch resource. If `DownloadPatches` is `true`, the patch resource downloads the applicable patches to `PatchesDir` and installs them; otherwise, it installs the patch files already staged there. Subsequent dependent steps run after the patch resource succeeds. During `InstallLicenseConfigure`, authorization and site/component configuration follow the install and patch steps. During `Upgrade`, patches are applied as part of the component's upgrade workflow, before its dependent post-upgrade configuration steps.

This ordering applies to Portal for ArcGIS, ArcGIS Server, and ArcGIS Data Store, as well as other supported components with patch settings. For example, ArcGIS Data Store patches are installed after the Data Store installer or upgrade installer but **before the module configures/registers the Data Store site**. This matters for patches whose instructions require installation before Data Store configuration. Set `ConfigData.DataStore.Installer.PatchesDir`, enable automatic downloads or stage the patch file(s) there, and specify `PatchInstallOrder` when the patch must be applied in a particular order. Do not set `ConfigData.SkipPatchInstalls` to `true` for that run.

For highly available Portal and Server deployments, DSC can process patch resources on multiple member nodes in parallel; do not assume the module performs a rolling, one-node-at-a-time patch operation. Data Store upgrades use a separate orchestration sequence and process their nodes sequentially. Follow Esri's upgrade guidance for the product release and topology, and review the logs for each node. If an installer or patch fails, the module stops the dependent steps for that workflow; review the logs before retrying.

- `Install` installs the component software and configured patches; it does not authorize or configure the site.
- `InstallLicenseConfigure` installs the software and patches, then authorizes and configures the site.
- `Upgrade` upgrades the installed software, applies configured patches, then runs the required post-upgrade configuration steps.

## Best Practices and Summary

- **Use an Explicit Order When Needed:** Specify patch filenames in `PatchInstallOrder` when patches have dependencies or Esri prescribes an installation order.
- **Keep Components Separate:** Use a patch directory appropriate to each component, such as Portal, Server, Data Store, or Web Adaptor.
- **Use Reliable Storage:** Ensure each target node can access its patch directory. If patches are on a network share, grant access to the `NT AUTHORITY\SYSTEM` account on each target node (the Local System account under which the DSC Local Configuration Manager runs). For a domain share, this typically means granting the target computer accounts access to the share and its underlying folder.
- **Retain Patch Records:** Record the patch names and deployment results for operational traceability.
- **Avoid Unintended Reapplication:** Use `SkipPatchInstalls` when a deployment should not download or install patches, even if patch directories remain in the configuration.

---

## Deployment Steps

### 1. Choose a Patch Workflow

Choose one of the following approaches for each component.

#### Download patches automatically

1. Set `ConfigData.DownloadPatches` to `true`.
2. Set the component's `Installer.PatchesDir` to a local folder or network share.
3. Optionally set `Installer.PatchInstallOrder` to an array of patch filenames (`.msp`) to download and install only those patches in the listed order.
4. If `PatchInstallOrder` is omitted or empty, the module processes the available patches for the configured product and version.

For example, merge these settings into the existing `ConfigData` object in your configuration file:

```json
{
  "ConfigData": {
    "DownloadPatches": true,
    "Server": {
      "Installer": {
        "PatchesDir": "C:\\Software\\Patches\\Server",
        "PatchInstallOrder": []
      }
    }
  }
}
```

An empty order requests the available patches for that component and version. To select a subset or control sequencing, list the exact patch filenames in `PatchInstallOrder`.

#### Install patches you downloaded yourself

1. Leave `ConfigData.DownloadPatches` unset or set it to `false`.
2. Download the required `.msp` files and place them in the component's `Installer.PatchesDir`.
3. Set `Installer.PatchInstallOrder` to the patch filenames in the required order.

If `PatchInstallOrder` is empty, the module orders files by creation time. Do not rely on that ordering when patches have dependencies; provide an explicit order instead.

### 2. Configure Patch Settings for Each Component

Set patch properties under the component's installer object. Common paths include:

- Portal for ArcGIS: `ConfigData.Portal.Installer.PatchesDir` and `PatchInstallOrder`
- ArcGIS Server: `ConfigData.Server.Installer.PatchesDir` and `PatchInstallOrder`
- ArcGIS Data Store: `ConfigData.DataStore.Installer.PatchesDir` and `PatchInstallOrder`
- IIS or Java ArcGIS Web Adaptor: `ConfigData.WebAdaptor.Installer.PatchesDir` and `PatchInstallOrder`
- GeoEvent Server: `ConfigData.GeoEventServer.Installer.PatchesDir` and `PatchInstallOrder`
- Workflow Manager Server: `ConfigData.WorkflowManagerServer.Installer.PatchesDir` and `PatchInstallOrder`
- Other supported components and specialized Server roles: use the installer properties documented in the configuration reference and sample for your module version.

For a local `PatchesDir`, the module creates the directory when automatic downloads are enabled and the directory does not exist. Create manual-download directories before running the deployment. Ensure network shares are accessible to the target node's Local Configuration Manager.

### 3. Optionally Skip Patch Downloads and Installation

Set `ConfigData.SkipPatchInstalls` to `true` to skip patch downloads and installations for the run, even when component patch directories are configured. This is useful when reusing a configuration that includes patch settings for runs where patching is not wanted. The default is `false`.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` with a supported mode. For example:

```powershell
$configFile = "C:\Path\To\EnterpriseDeployment.json"
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile $configFile `
    -Mode InstallLicenseConfigure `
    -DebugSwitch
```

Other supported modes include `Install`, `InstallLicense`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output and deployment logs for each target node. Confirm that each configured patch directory is accessible and that patches complete successfully before proceeding with additional deployment steps.

### 6. Validate the Deployment

After the run, verify that:

- The expected patches are installed on each component.
- Patch sequencing followed the configured order where one was specified.
- The ArcGIS component services are running and operational.
- The deployment logs do not report unresolved patch or installation errors.

## Configuration File Reference

The current [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) describes `DownloadPatches`, `SkipPatchInstalls`, `PatchesDir`, and `PatchInstallOrder`. Use the reference that matches your module version because supported component properties can vary by release.

## Troubleshooting

- **No Patches Are Downloaded:** Confirm `DownloadPatches` is `true`, `PatchesDir` is set for the component, and the target environment can reach the Esri patch download endpoints.
- **A Listed Patch Is Not Applied:** Confirm the filename matches the patch available for the configured product and version, and review the deployment logs.
- **Manual Patches Install in an Unexpected Order:** Provide `PatchInstallOrder` explicitly instead of relying on file creation times.
- **Patch Directory Access Fails:** Confirm the path exists when using manually downloaded patches and that the Local Configuration Manager account has access.
- **Patching Is Skipped:** Check whether `ConfigData.SkipPatchInstalls` is set to `true`.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's deployment logs.
