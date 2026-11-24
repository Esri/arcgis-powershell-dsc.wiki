# Deploying and Configuring ArcGIS Enterprise with Java Web Adaptors

## Overview

This guide walks through deploying a base ArcGIS Enterprise deployment on one machine with Java-based ArcGIS Web Adaptors using the PowerShell DSC ArcGIS Module. The module can configure Apache Tomcat or use an existing Java web server.

The completed deployment includes:

- One ArcGIS Server instance configured as the hosting server
- An ArcGIS Enterprise portal, powered by Portal for ArcGIS
- One ArcGIS Data Store configured to handle relational and object store data
- Java Web Adaptors for the portal and server
- An Apache Tomcat web server, if configured for the module to install and manage

## Prerequisites

Before you begin, ensure the following prerequisites are met:

- **Supported Operating System:** A Windows Server version supported by your ArcGIS Enterprise release.
- **ArcGIS Enterprise Software:** Installers and license files for Portal for ArcGIS, ArcGIS Server, ArcGIS Data Store, and Java ArcGIS Web Adaptor.
- **Java Runtime:** A Java runtime supported by your ArcGIS Enterprise release on the machine hosting the Java Web Adaptors. Check the [ArcGIS Enterprise system requirements](https://enterprise.arcgis.com/) for the supported version.
- **Java Web Server:** Apache Tomcat configured for the module to install and manage, or an existing supported Java web server.
- **Environment Variables:** `JRE_HOME` set to the Java runtime installation directory and `AGSWEBADAPTORHOME` set to the ArcGIS Web Adaptor installation directory.
- **PowerShell DSC:** Windows PowerShell with DSC enabled. WMF 5.x is recommended.
- **PowerShell DSC ArcGIS Module:** The module installed on the deployment machine.
- **Administrator Access:** An account with administrative authority on the machine.
- **Configuration File:** The v5.2.x `SingleMachine-JavaWebAdaptor.json` sample configuration, edited for your environment.
- **Network and Firewall:** Required ports open for communication between the ArcGIS components and Java web server.

> **Tip:** Use secure methods to handle credentials, license files, and other sensitive configuration values.

## Best Practices and Summary

- **Keep passwords out of JSON:** Use [environment variables](ArcGIS-DSC-Environment-Variables) only if machine-scoped variables meet your security requirements; they are not encrypted. For encrypted files, see [encrypted password files](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).
- **Version Control Configurations:** Store configuration files in version control for traceability, excluding secrets.
- **Test in Staging:** Validate the deployment in a non-production environment before deploying to production.
- **Monitor Logs:** Review deployment and ArcGIS logs for errors and warnings.
- **Stay Updated:** Keep ArcGIS software, the Java runtime, the Java web server, and the DSC module up to date with supported releases.
  - [Upgrade the PowerShell DSC ArcGIS Module](Upgrade-ArcGIS-DSC-Module)
  - [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches)

---

By following this guide, you can deploy a base ArcGIS Enterprise environment with Java Web Adaptors. For advanced scenarios or troubleshooting, refer to the module documentation and Esri's official resources.

## Deployment Steps

### 1. Prepare the Environment

- Log in to the machine where you will install ArcGIS Enterprise. Use an account with administrative authority.
- Install a Java runtime supported by your ArcGIS Enterprise release and set `JRE_HOME` to its installation directory.
- Set `AGSWEBADAPTORHOME` to the desired ArcGIS Web Adaptor installation directory. When upgrading, update this variable to the new installation directory before running the deployment.
- If using an existing Java web server, ensure its web application directory is available and record its path.
- Download the ArcGIS Enterprise installers and license files from [My Esri](https://my.esri.com/), and make them available on the deployment machine.
- Obtain SSL certificates if required. A reboot after changing the system environment variables is recommended.

### 2. Install the PowerShell DSC ArcGIS Module

Install the module using one of the following methods:

- **From GitHub Artifacts:** Follow [Getting Started, Option 1](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-1-using-the-artifacts-from-github) to download and import the module.
- **From PowerShell Gallery:** Follow [Getting Started, Option 2](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#option-2-using-the-artifacts-from-powershell-gallery) to install the module with PowerShell Gallery.

> **Note:** Ensure the module is available on the machine where you run the deployment.

### 3. Edit the Configuration File

1. Open `SampleConfigs/v5/v5.2.x/Base Deployment/SingleMachine-JavaWebAdaptor.json` from the [ArcGIS PowerShell DSC repository](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine-JavaWebAdaptor.json).
2. Replace the placeholder values with your machine name, ArcGIS version, installer and license paths, credentials, and deployment settings.
3. Configure `ConfigData.WebAdaptor` for your web server: set `IsJavaWebAdaptor` to `true`, select the supported `JavaWebServerType`, and provide `JavaWebServerWebAppDirectory`.
   - To use an existing Java web server, provide its web application directory.
   - To have the module install and configure Apache Tomcat, configure the `Installer.ApacheTomcat` settings in the sample.
4. Refer to the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for details about configuration variables. Use the reference that matches your module version.

### 4. Run the Deployment Command

Run `Invoke-ArcGISConfiguration` in Windows PowerShell and provide the path to your configuration file. For an initial deployment, use `InstallLicenseConfigure`:

```powershell
$configFile = "C:\Path\To\SingleMachine-JavaWebAdaptor.json"
Invoke-ArcGISConfiguration -ConfigurationParametersFile $configFile -Mode InstallLicenseConfigure -DebugSwitch
```

`-Mode`, `-Credential`, `-MappedDriveOverrideFlag`, and `-DebugSwitch` are optional parameters. Available modes include `Install`, `InstallLicense`, `InstallLicenseConfigure`, `Uninstall`, and `Upgrade`. For details, see the [Command Line Parameters](ArcGIS-DSC-Command-Reference) documentation.

### 5. Monitor Progress

Review the command output while the deployment runs. For additional details, check the deployment logs in the `Logs/<node>/` directory.

### 6. Validate the Deployment

After deployment, verify that:

- The Portal for ArcGIS, ArcGIS Server, and ArcGIS Data Store services are running.
- The Java web server is running and the portal and server Web Adaptors are deployed and accessible.
- The hosting server is configured and associated with the portal.
- The deployment logs do not report unresolved errors.

## Configuration File Structure

Deployment is driven by the v5.2.x `SingleMachine-JavaWebAdaptor.json` configuration file. Start with the sample rather than creating a configuration from scratch. It describes the target machine and settings for Portal for ArcGIS, ArcGIS Server, ArcGIS Data Store, and Java Web Adaptors. Update the sample's installer paths, license paths, credentials, version, Java web server settings, and other environment-specific values before running the deployment.

For an existing Java web server, `JavaWebServerWebAppDirectory` identifies where the Web Adaptor application is deployed. To have the module install and configure Apache Tomcat, configure the `Installer.ApacheTomcat` block. See the [v5.2 JSON Configuration Reference](v5.2-JSON-Configuration-Reference) for the available settings.

## Troubleshooting

- **Deployment Fails:** Check the PowerShell output and deployment logs. Confirm that installer paths, license paths, and configuration values are correct.
- **Java Web Adaptor Is Unavailable:** Confirm that the Java runtime and web server are installed and running, the environment variables are set, and the Web Adaptor is deployed to the configured web application directory.
- **Components Cannot Communicate:** Verify that required ports are open and that the machine can reach the configured endpoints.
- **Upgrade Uses the Wrong Web Adaptor Directory:** Update `AGSWEBADAPTORHOME` to the correct installation directory before running the upgrade.

For further assistance, consult the [ArcGIS Enterprise documentation](https://enterprise.arcgis.com/) and the module's logs.
