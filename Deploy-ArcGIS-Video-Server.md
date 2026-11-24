# Deploying and Configuring ArcGIS Video Server with PowerShell DSC

## Overview

This guide walks through deploying a single-machine [ArcGIS Video Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125) site with the ArcGIS PowerShell DSC module. The workflow automates installation, authorization, site configuration, Web Adaptor setup, and federation with an existing ArcGIS Enterprise portal. It follows the repository's [v5.2.x Video Server sample configuration](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-VideoServer.json).

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by the target ArcGIS Enterprise release. Review Esri's [ArcGIS Video Server deployment documentation](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125).
- **ArcGIS Enterprise Software:** Video Server and Web Adaptor installers for the same release, plus the Video Server authorization file. Video Server setup may include multiple installer volumes.
- **Existing Portal:** A reachable Portal for ArcGIS deployment with administrator credentials available for federation.
- **PowerShell DSC:** Windows PowerShell 5.1 with DSC enabled.
- **PowerShell DSC ArcGIS Module:** The same supported module version installed on the orchestration computer and target machine.
- **Service Account:** A Windows account with permissions to install and run ArcGIS components.
- **Configuration File:** A copy of the v5.2.x `SingleMachine-VideoServer.json` sample, customized for your environment.
- **Network and Firewall:** Required communication between Video Server, Portal, and the Web Adaptor is allowed. If using live streaming, plan the gateway host and required streaming ports.

> **Tip:** Make installers and configuration files available on accessible local or network paths. Use secure methods to handle credentials and license files.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](ArcGIS-DSC-Environment-Variables) only when machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the site, federation, Web Adaptor, and any live-streaming configuration in a non-production environment before production.
- **Monitor Logs:** Review deployment and ArcGIS logs for errors and warnings.
- **Stay Updated:** Keep ArcGIS software and the DSC module on supported releases. See [Upgrade the ArcGIS DSC Module](Upgrade-ArcGIS-DSC-Module) and [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches).

---

Following this guide helps make Video Server deployments repeatable. For product-specific requirements, also consult Esri's [ArcGIS Video Server deployment documentation](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125).

## Deployment Steps

Follow these steps to deploy ArcGIS Video Server:

### 1. Prepare the Environment

- Confirm that the prerequisites above are met.
- Download the Video Server and Web Adaptor installers and Video Server authorization file for the target release from [My Esri](https://my.esri.com).
- Make all installer volumes, the authorization file, and the customized JSON configuration available to the orchestration computer and target machine.
- Confirm that the target machine can reach the existing Portal and has the required network access.
- If live streaming is required, plan the gateway host and validate firewall access for the configured streaming ports.

### 2. Install the PowerShell DSC ArcGIS Module

Install the same module version on the orchestration computer and target machine. Choose one of the methods in [Getting Started, Option 1 (GitHub artifacts)](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) or [Getting Started, Option 2 (PowerShell Gallery)](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery).

> **Note:** For remote deployments, the module must also be available on each target node.

### 3. Configure the JSON File and Run the Deployment

Copy `SingleMachine-VideoServer.json` from the [v5.2.x GIS Server samples](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers) and replace its placeholders with your machine name, ArcGIS version, installer and license paths, service account, administrator credentials, and Portal federation details. The sample includes installer `VolumePaths` and `LiveStreamPorts`; update them to match your installer media and environment. See the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for field descriptions.

Run `Invoke-ArcGISConfiguration` from an elevated Windows PowerShell session:

```powershell
$configFile = "C:\Path\To\SingleMachine-VideoServer.json"
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile $configFile `
    -Mode InstallLicenseConfigure `
    -DebugSwitch
```

For remote operations that require a specific Windows account, provide it with `-Credential`. This is the account used to access target computers, not the ArcGIS service account configured in JSON. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for command options.

### 4. Monitor Progress

Review the command output while deployment runs. Detailed logs are written under `Logs/<node>/` for each target node and configuration phase.

### 5. Post-Deployment

- Validate the Video Server site, Web Adaptor, and Portal federation (see below).
- If live streaming is configured, validate the gateway and connectivity on the configured ports.
- Complete any product-specific setup required for your organization using Esri's [Video Server deployment documentation](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125).

## Configuration File Structure

The sample assigns the target machine the `Server` and `WebAdaptor` node roles. Its `ConfigData` section defines the Video Server role, license, installer, directories, administrator, Web Adaptor, and Portal federation settings. The following excerpt shows the main settings; use the sample for the complete structure:

```json
{
  "AllNodes": [
    {
      "NodeName": "<Video Server machine>",
      "Role": ["Server", "WebAdaptor"],
      "WebAdaptorConfig": [{ "Role": "Server" }]
    }
  ],
  "ConfigData": {
    "Version": "<ArcGIS Enterprise version>",
    "ServerRole": "VideoServer",
    "ServerContext": "video",
    "Credentials": {
      "ServiceAccount": {
        "UserName": "<service account>",
        "Password": "<use supported secure credential handling>"
      }
    },
    "Server": {
      "LicenseFilePath": "<Video Server authorization file>",
      "Installer": {
        "Path": "<first Video Server installer volume>",
        "VolumePaths": ["<additional installer volume>"],
        "InstallDir": "<installation directory>"
      },
      "ConfigStoreLocation": "<config-store path>",
      "ServerDirectoriesRootLocation": "<directories path>",
      "ServerLogsLocation": "<logs path>",
      "PrimarySiteAdmin": {
        "UserName": "<primary site administrator>",
        "Password": "<use supported secure credential handling>"
      },
      "LiveStreamGatewayHostName": "<optional gateway host>",
      "LiveStreamPorts": {
        "RTMPPort": 1935,
        "RTSPTCPPort": 554,
        "SRTPort": 9710,
        "RTSPUDPPortRangeMin": 50100,
        "RTSPUDPPortRangeMax": 50200
      }
    },
    "WebAdaptor": { "Installer": { "Path": "<Web Adaptor installer>" } },
    "Federation": {
      "PortalHostName": "<Portal host name>",
      "PortalPort": "<Portal port>",
      "PortalContext": "<Portal context>"
    }
  }
}
```

**Key Fields:**

- `AllNodes`: Target machine and its `Server` and `WebAdaptor` roles.
- `ConfigData.Version`: ArcGIS Enterprise release used by the deployment.
- `ConfigData.ServerRole`: Must be `VideoServer`.
- `ConfigData.ServerContext`: Video Server context, `video` in the sample.
- `ConfigData.Server.Installer.VolumePaths`: Additional installer volumes when setup media is split across files.
- `ConfigData.Server.LiveStreamGatewayHostName` and `LiveStreamPorts`: Optional live-streaming gateway and port configuration.
- `ConfigData.Server`: Video Server installer, license, directories, and primary site administrator settings.
- `ConfigData.WebAdaptor`: Web Adaptor installer and configuration.
- `ConfigData.Federation`: Existing Portal connection and administrator settings.

> **Note:** This excerpt omits fields and shows placeholders. Use the complete sample and do not store real passwords in configuration files. Configure only the live-streaming settings needed for your deployment.

## Validation and Troubleshooting

### Validating the Deployment

After deployment, verify the following:

- **Video Server Site:** Confirm the site is accessible through its administrative endpoint.
- **Portal Federation:** Confirm the Video Server site is federated with the intended Portal.
- **Web Adaptor:** Confirm the Web Adaptor endpoint is accessible and routes requests to the site.
- **Live Streaming:** If configured, confirm the gateway is reachable and the configured streaming ports are available.
- **Logs:** Review command output and logs under `Logs/<node>/` for errors or warnings.

### Troubleshooting Tips

- **Deployment Fails:** Check PowerShell output and deployment logs. Verify all installer volumes, authorization paths, configuration values, and account permissions.
- **Federation Issues:** Check Portal host name, port, context, credentials, and network connectivity; review Portal logs for federation errors.
- **Web Adaptor Problems:** Verify the installer path, IIS site, and Web Adaptor configuration.
- **Live Streaming Issues:** Confirm the gateway host name, configured TCP/UDP ports, and firewall rules match the deployment requirements.

For further assistance, consult Esri's [ArcGIS Video Server deployment documentation](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125) and the module logs.
