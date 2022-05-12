This workflow guides you through upgrading an existing installation of ArcGIS Pro software on a single machine that was originally deployed using ArcGIS PowerShell DSC module.

# Prepare your deployment

Before you run the command to the module in PowerShell DSC, you’ll need to obtain the necessary files and resources and add them to your local machine.

> **Note:** We recommend you use WMF 5.x for the best experience.
* [ArcGIS Pro 2.5 and above requires Microsoft .Net Framework 4.8 or later](https://pro.arcgis.com/en/pro-app/get-started/arcgis-pro-system-requirements.htm#ESRI_SECTION1_B0E8A42B0E51439784E727AD94534B85), which will need to be installed prior to running the module.

Log in to the machine on which you'll be upgrading ArcGIS Pro. You should have PowerShell DSC and administrative authority on the machine.

> Note: _**Remove all previous versions of the ArcGIS Module prior to performing the upgrade.**_ 

You can prepare the files either through GitHub or using the PowerShell Gallery:

## Option 1: Prepare your deployment using GitHub

1.	[Clone this repository](https://github.com/Esri/arcgis-powershell-dsc) to your local machine.
2.	Add the "ArcGIS" modules folder to your `PsModulePath`, or copy the modules into the default PowerShell Modules folder (e.g. `C:\Program Files\WindowsPowerShell\Modules`).
3.	Log in to my.esri.com. Download your ArcGIS Pro software installation files and licenses to the machine.

## Option 2: Prepare your deployment using the PowerShell Gallery

1.	Log in to my.esri.com. Download your ArcGIS Pro software installation files and licenses.
2.	Install the ArcGIS module using the command `Install-Module ArcGIS`.

# Edit the configuration file

1.	With a text editor, open the **Pro-SingleUse.json** file that was originally used to deploy ArcGIS Pro.
2.	Update the ProVersion, License File path, and setup installer path to the version you will be upgrading to. For example for **Pro 2.6**, parameter values can be the following:
	* ```"ProVersion": "2.6",```
	* ```"LicenseFilePath": "C:\\authorization_files\\pro_su_2.6.prvc",```
	* ```"Installer": { "Path": "C:\\setup_files\\ArcGISPro_26_175036.exe" }```

# Upgrade your deployment

In PowerShell DSC, run the `Invoke-ArcGISConfiguration` cmdlet and provide the path to the configuration file as an input parameter. `Mode`, `DebugSwitch` and `Credential` are optional arguments.
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile [[Path to Configuration JSON File]] -Mode [Install | InstallLicense] -Credential [Config RunAs - Optional] -DebugSwitch
```
or
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile C:\Users\username\Desktop\Pro-SingleUse.json -Mode InstallLicense
```