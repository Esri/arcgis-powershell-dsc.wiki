This workflow guides you through the first-time installation of an ArcGIS GIS Server site on a single machine. 

ArcGIS GIS Server provides fundamental mapping, analytics, and data management capabilities to your ArcGIS Enterprise deployment. You use ArcGIS GIS Server to publish services, to host layers, and to provide Living Atlas of the World content to either connected or disconnected deployments. ArcGIS GIS Server supports OGC web services and custom geoprocessing models. It's also the role used by your hosting server, but this workflow is intended to install an _additional_ GIS Server site to be federated with the portal in your existing base ArcGIS Enterprise deployment.

When the PowerShell DSC for ArcGIS module is finished, your machine will have the ArcGIS Server software installed, configured and licensed as a GIS Server, and federated with the ArcGIS Enterprise portal you specify.

![GIS Server deployment](https://user-images.githubusercontent.com/31675357/42062205-b33edd3a-7ae1-11e8-89ea-6f4e8649b50e.png)

# Prepare your deployment

Before you run the command to the module in PowerShell DSC, you’ll need to obtain the necessary files and resources and add them to your local machine.

> **Note:** We recommend you use WMF 5.x for the best experience.

Log in to the machine on which you'll be installing ArcGIS Server. You should have PowerShell DSC and administrative authority on each machine. 

You can prepare the files either through GitHub or using the PowerShell Gallery:

## Option 1: Prepare your deployment using GitHub

1.	[Clone this repository](https://github.com/Esri/arcgis-powershell-dsc) to your local machine.
2.	Add the "ArcGIS" modules folder to your `PsModulePath`, or copy the modules into the default PowerShell Modules folder (e.g. `C:\Program Files\WindowsPowerShell\Modules`).
3.	Log in to [My Esri](my.esri.com). Download your ArcGIS Server software installation file and license to the machine.

## Option 2: Prepare your deployment using the PowerShell Gallery

1.	Log in to my.esri.com. Download your ArcGIS Server software installation file and license.
2.	Install the ArcGIS module using the command `Install-Module ArcGIS`.
3.	Download the `SampleConfigs` files from the GitHub repository.

# Edit the configuration file

1.	Open the **GISServer-GeneralPurpose.json** file from the `SampleConfigs` folder of the `arcgis-powershell-dsc` repository on your local machine.
2.	Replace the placeholder variables in brackets with your deployment properties and parameters. Refer to the Variables reference page for a full list.

# Install your deployment

In PowerShell DSC, run the `Invoke-ArcGISConfiguration` cmdlet and provide the path to the configuration file as an input parameter. `Mode`, `Credential`, `DebugSwitch` and `MappedDriveOverrideFlag` are optional arguments.
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile [[Path to Configuration JSON File]] -Mode [Install | InstallLicense | InstallLicenseConfigure | Uninstall | Upgrade] -Credential [Config RunAs - Optional] -MappedDriveOverrideFlag [$True | $False] -DebugSwitch
```
or
```powershell
Invoke-ArcGISConfiguration [[Path to Configuration json File]] [Install | InstallLicense | InstallLicenseConfigure | Uninstall | Upgrade] -Credential [Config RunAs - Optional] -MappedDriveOverrideFlag [$True | $False] -DebugSwitch
```