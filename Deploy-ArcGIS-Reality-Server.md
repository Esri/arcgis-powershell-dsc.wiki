# Deploying and Configuring ArcGIS Reality Server with PowerShell DSC ArcGIS Module

## Overview

This guide provides step-by-step instructions for deploying and configuring [ArcGIS Reality Server](https://doc.esri.com/en/arcgis-reality-server/latest/deploy/configure-arcgis-reality.html) using the PowerShell DSC ArcGIS Module. The approach leverages Desired State Configuration (DSC) to automate installation, licensing, and integration with ArcGIS Enterprise environments, ensuring repeatable and reliable deployments.

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** Microsoft Windows Server (see Esri documentation for supported versions).
- **ArcGIS Enterprise Software:** ArcGIS Server, Reality Server, and Web Adaptor installers (and patches, if required).
- **PowerShell DSC:** Windows PowerShell 5.1 or later with DSC enabled.
- **PowerShell DSC ArcGIS Module:** This repository/module, imported on the deployment host.
- **Service Account:** A Windows account (domain or local) with permissions to install and run ArcGIS components.
- **Licenses:** Valid Reality Server license file.
- **Configuration File:** A JSON configuration file describing your deployment (see below for structure).
- **Raster File Share:** To use an existing external share, set `DataStoreItems.RasterStore.ExternalFileSharePath` and ensure the ArcGIS Server service account can access it. To create or manage a share, set `FileShareName` and `FileShareLocalPath` instead; the module creates the share if needed and grants the service account access. It does not create a fallback share if the external path is invalid.
- **Network & Firewall:** Required ports open between all ArcGIS components (see Esri documentation).

> **Tip:** Place all installers and configuration files on accessible local or network paths. Use secure methods for handling credentials and license files.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](https://github.com/Esri/arcgis-powershell-dsc/wiki/ArcGIS-DSC-Environment-Variables) only if machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [encrypted password files](https://github.com/Esri/arcgis-powershell-dsc/wiki/Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store your JSON configuration files in version control for traceability.
- **Test in Staging:** Validate deployments in a non-production environment before rolling out to production.
- **Monitor Logs:** Regularly review deployment and ArcGIS logs for early detection of issues.
- **Stay Updated:** Keep ArcGIS software and the DSC module up to date with the latest patches and releases.
	- [Upgrade PowerShell DSC Module for ArcGIS](https://github.com/Esri/arcgis-powershell-dsc/wiki/Upgrade-ArcGIS-DSC-Module)
	- [Manage ArcGIS Enterprise Patches](https://github.com/Esri/arcgis-powershell-dsc/wiki/Manage-ArcGIS-Enterprise-Patches)

---

By following this guide, you can automate and standardize the deployment of ArcGIS Reality Server using the PowerShell DSC ArcGIS Module, ensuring consistency and reducing manual effort. For advanced scenarios or troubleshooting, refer to the module documentation and Esri’s official resources.

## Deployment Steps

Follow these steps to deploy and configure ArcGIS Reality Server:

### 1. Prepare the Environment

- Ensure all prerequisites are met (see above).
- Place all required installers, license files, and your JSON configuration on the deployment host.
- Configure the raster file share and ensure the ArcGIS Server service account has the required access.

### 2. Install the PowerShell DSC ArcGIS Module

You can install the module using one of the following methods:

- **From GitHub Artifacts:**  
	Follow the instructions in the [Getting Started guide (Option 1)](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module directly from the GitHub repository.

- **From PowerShell Gallery:**  
	Refer to [Getting Started guide (Option 2)](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) for steps to install the module from the PowerShell Gallery.

> **Note:** Ensure the module resides on each target node and orchestrating node.

### 3. Run the Deployment Command

Use the `Invoke-ArcGISConfiguration` command to start the deployment. Example:

```powershell
$configFile = "C:\Path\To\SingleMachine-RealityServer-RasterFileShare.json"
$cred = Get-Credential  # Enter credentials for remote execution
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -Credential $cred -DebugSwitch
```

**Parameters:**
- `-ConfigurationParametersFile`: Path to your JSON configuration file.
- `-Mode`: Use `InstallLicenseConfigure` for initial deployment.
- `-Credential`: Windows Service account credentials (used for remote execution).
- `-DebugSwitch`: Enables verbose logging for troubleshooting.

> **Tip:** For details on available command-line parameters, see the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference).

### 4. Monitor Progress

Verbose output will be shown in the console. Detailed logs are written to the `Logs/<node>/` directory for each node and configuration phase.

### 5. Post-Deployment

- Validate the deployment (see next section).
- If required, complete any additional configuration steps as described in your JSON file or Esri documentation.

## Configuration File Structure

Deployment is driven by a JSON configuration file. Below is a summary of the key sections and fields, based on the provided sample:

```json
{
    "AllNodes": [
        {
            "NodeName": "[Machine Name]",
            "Role": [
                "Server",
                "WebAdaptor",
                "RasterDataStoreItem"
            ],
            "WebAdaptorConfig": [
                {
                    "Role": "Server"
                }
            ]
        }
    ],
    "ConfigData": {
        "Version": "[ArcGIS Version]",
        "ServerRole": "RealityServer",
        "ServerContext": "reality",
        "Credentials": { ... },
        "Server": {
            "LicenseFilePath": "[License File Path]",
            "Installer": {
                "Path": "[Server Installer Path]",
                "VolumePaths": [ ... ],
                "InstallDir": "[Server Install Dir]"
            },
            "ServerDirectoriesRootLocation": "C:\\arcgisserver\\directories",
            "ConfigStoreLocation": "C:\\arcgisserver\\config-store",
            "PrimarySiteAdmin": { ... },
            "Extensions": {
                "DeepLearningLibraries": {
                    "Installer": {
                        "Path": "[Server Deep Learning Libraries Installer Path]"
                    }
                },
                "CoordinateSystemsData": {
                    "Installer": {
                        "Path": "[Coordinate Systems Data Installer Path]"
                    }
                },
                "RasterData": {
                    "Version": "[Raster Data Version]",
                    "Installer": {
                        "Path": "[Raster Data Installer Path]"
                    }
                },
                "DJI": {
                    "Installer": {
                        "Path": "[Server DJI Installer Path]"
                    }
                }
            }
        },
        "RealityServer": {
            "LicenseFilePath": "[Reality License File Path]",
            "Installer": {
                "Path": "[Reality Server Installer Path]"
            }
        },
        "DataStoreItems": {
            "RasterStore": {
                "FileShareLocalPath": "[File Share Local Path]",
                "FileShareName": "[File Share Name]"
            }
        },
        "WebAdaptor": { ... },
        "Federation": { ... }
    }
}
```

**Key Fields:**

- `AllNodes`: List of target machines and their roles.
- `ConfigData.Version`: ArcGIS Enterprise version.
- `ConfigData.ServerRole`: Must be `RealityServer` for this deployment.
- `ConfigData.ServerContext`: Set to `reality` in the sample.
- `ConfigData.Credentials`: Service account credentials.
- `ConfigData.Server`: ArcGIS Server install, license, directories, admin, and extension details.
- `ConfigData.RealityServer`: Reality Server installer and license details.
- `ConfigData.DataStoreItems.RasterStore`: Raster file share path and name.
- `ConfigData.WebAdaptor`: Web Adaptor installer and settings.
- `ConfigData.Federation`: Portal federation details (host, port, context, admin credentials).

> **Note:** See `SampleConfigs/v5/v5.2.x/Gis Servers/SingleMachine-RealityServer-RasterFileShare.json` for a complete example. Replace the sample's placeholders and example credentials, and configure the extension installers and other settings for your environment.

## Validation and Troubleshooting

### Validating the Deployment

After deployment, verify the following:

- **ArcGIS Server Service:** Confirm the Windows service is running.
- **ArcGIS Reality Server Site:** Access the Administrator endpoint (typically `https://<server>:6443/arcgis/admin`) and verify the site and license.
- **Portal Federation:** If federated, check the Portal for ArcGIS to ensure the Reality Server site is registered and available.
- **Raster File Share:** Confirm the raster store is registered and accessible to the ArcGIS Server service account.
- **Web Adaptor:** Confirm the Web Adaptor endpoint is accessible and properly routes requests.
- **Logs:** Review logs in the `Logs/<node>/` directory for errors or warnings.

### Troubleshooting Tips

- **Deployment Fails:**
	- Check PowerShell output and verbose logs for error messages.
	- Ensure all installer paths and credentials are correct in the JSON configuration.
	- Verify required ports are open and firewall rules allow communication between components.
- **Reality Server Not Available:**
	- Confirm the `ServerRole` is set to `RealityServer` and the Reality Server installer and license paths are correct.
- **Federation Issues:**
	- Double-check Portal host, port, and admin credentials in the configuration.
	- Review Portal logs for federation errors.
- **Raster File Share Problems:**
	- Check the file share path, name, and service account permissions.
- **Web Adaptor Problems:**
	- Ensure the Web Adaptor installer path is correct and the IIS site is running.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's internal logs.
