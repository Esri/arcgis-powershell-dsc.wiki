This workflow guides you through the first-time installation of ArcGIS Pro software on a single machine. When the PowerShell DSC for the ArcGIS module is finished, your machine will have ArcGIS Pro installed and licensed.

# Prepare your deployment

Before you run the command to the module in PowerShell DSC, you’ll need to obtain the necessary files and resources and add them to your local machine.

> **Note:** We recommend you use WMF 5.x for the best experience.
* [ArcGIS Pro 2.5 and above requires Microsoft .Net Framework 4.8 or later](https://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm#ESRI_SECTION1_B0E8A42B0E51439784E727AD94534B85), which will need to be installed prior to running the module.

Log in to the machine on which you'll be installing ArcGIS Pro. You should have PowerShell DSC and administrative authority on the machine. 

You can prepare the files either through GitHub or using the PowerShell Gallery:

## Option 1: Prepare your deployment using GitHub

1.	[Clone this repository](https://github.com/Esri/arcgis-powershell-dsc) to your local machine.
2.	Add the "ArcGIS" modules folder to your `PsModulePath`, or copy the modules into the default PowerShell Modules folder (e.g. `C:\Program Files\WindowsPowerShell\Modules`).
3.	Log in to [My Esri](my.esri.com). Download your ArcGIS Pro software installation files and licenses to the machine.

## Option 2: Prepare your deployment using the PowerShell Gallery

1.	Log in to my.esri.com. Download your ArcGIS Pro software installation files and licenses.
2.	Install the ArcGIS module using the command `Install-Module ArcGIS`.
3.	Download the `SampleConfigs` files from the GitHub repository.

# Edit the configuration file

1.	Open the **Pro-SingleUse.json** file from the **SampleConfigs** folder on your local machine.
2.	Replace the placeholder variables in brackets with your deployment properties and parameters. Refer to the Variables reference page for a full list.

# Install your deployment

In PowerShell DSC, run the `Configure-ArcGIS` cmdlet and provide the path to the configuration file as an input parameter. `Mode`, `DebugSwitch` and `Credential` are optional arguments.
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile [[Path to Configuration JSON File]] -Mode [Install | InstallLicense | Uninstall ] -Credential [Config RunAs - Optional] -DebugSwitch
```
or
```powershell
Invoke-ArcGISConfiguration [[Path to Configuration json File]] [Install | InstallLicense | Uninstall ] -Credential [Config RunAs - Optional] -DebugSwitch
```