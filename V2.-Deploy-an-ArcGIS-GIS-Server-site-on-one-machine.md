This workflow guides you through the first-time installation of an ArcGIS GIS Server site on a single machine. 

ArcGIS GIS Server provides fundamental mapping, analytics, and data management capabilities to your ArcGIS Enterprise deployment. You use ArcGIS GIS Server to publish services, to host layers, and to provide Living Atlas of the World content to either connected or disconnected deployments. ArcGIS GIS Server supports OGC web services and custom geoprocessing models. It's also the role used by your hosting server, but this workflow is intended to install an _additional_ GIS Server site to be federated with the portal in your existing base ArcGIS Enterprise deployment.

When the PowerShell DSC for ArcGIS module is finished, your machine will have the ArcGIS Server software installed, configured and licensed as a GIS Server, and federated with the ArcGIS Enterprise portal you specify.

![GIS Server deployment](https://user-images.githubusercontent.com/31675357/42062205-b33edd3a-7ae1-11e8-89ea-6f4e8649b50e.png)

# Prepare your deployment

Before you run the command to the module in PowerShell DSC, you’ll need to obtain the necessary files and resources and add them to your local machine.

> **Note:** We recommend you use WMF 5.x for the best experience.

Log in to the machine on which you'll be installing ArcGIS Server. You should have PowerShell DSC, [7-Zip](https://www.7-zip.org/), and administrative authority on each machine. 

> **Caution:** The PowerShell DSC for ArcGIS module uses 7-Zip; if the tool is not already installed on the machine, the module will attempt to download and install it. This may be blocked by your firewall, so it's best to have the tool already installed on the machine before you begin. 

You can prepare the files either through GitHub or using the PowerShell gallery:

## Option 1: Prepare your deployment using GitHub

1.	[Clone this repository](https://services.github.com/on-demand/github-cli/clone-repo-cli) to your local machine.
2.	Add the "ArcGIS" modules folder to your `PsModulePath`, or copy the modules into the default PowerShell Modules folder (e.g. `C:\Program Files\WindowsPowerShell\Modules`).
3.	Log in to [My Esri](my.esri.com). Download your ArcGIS Server software installation file and license to the machine.

## Option 2: Prepare your deployment using the PowerShell Gallery

1.	Log in to my.esri.com. Download your ArcGIS Server software installation file and license.
2.	Install the ArcGIS module using the command Install-Module arcgis.
3.	Download the `SampleConfigs` files from the GitHub repository.

# Edit the configuration file

1.	Open the **GISServer-GeneralPurpose.json** file from the `SampleConfigs` folder of the `arcgis-powershell-dsc` repository on your local machine.
2.	Replace the placeholder variables in brackets with your deployment properties and parameters. Refer to the Variables reference page for a full list.

# Install your deployment

In PowerShell DSC, run the `Configure-ArcGIS` cmdlet and provide the path to the configuration file as an input parameter. `Mode` and `Credential` are optional arguments.

     Configure-ArcGIS -ConfigurationParametersFile [[Path to Configuration json File]] -Mode [Install | InstallLicense | InstallLicenseConfigure | Uninstall | Upgrade] -Credential [Config RunAs - Optional]

or

    Configure-ArcGIS [[Path to Configuration json File]] [Install | InstallLicense | InstallLicenseConfigure | Uninstall | Upgrade] -Credential [Config RunAs - Optional]
