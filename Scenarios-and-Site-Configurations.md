## ArcGIS Site deployment patterns
1. Single Machine ArcGIS Enterprise  
	This consists of all ArcGIS Enterprise components (Server, Portal, Data Store (relational), Web Adaptor) hosted on a single machine.
2. Multi-Machine ArcGIS Enterprise  
	This consists of all ArcGIS Enterprise components (Server, Portal, Data Store, Web Adaptor) hosted on different machines.
3. Single to Multi Machine ArcGIS Server   
	This consists of an N machine (N >= 1) ArcGIS Server site with optional federation to a base enterprise deployment and optionally an enterprise geodatabase in SQL Server that is registered with the ArcGIS Server site.
4. Upgrade Enterprise
	This will allow you to upgrade an Enterprise deployment to the latest release.
5. Uninstall Enterprise
	This will allow you to uninstall all components of an ArcGIS Enterprise deployment.

## Sample JSON Configurations
1. Installs and Configures
	* Base Deployment
		- Single Machine
                - Dual Machine
		- Three Machine
		- Many Machines		
	* GIS Server and Federated Servers
		- General Purpose
		- Geo Analytics
		- Geo Event
		- Raster Analytics with its own File Share 
2. Uninstalls – Uses the same Configuration File used to Install the Site.
3. Upgrades Base Deployments and Federated Sites – Edit the original JSON Configuration File to replace the old Setup and License Paths with that of the latest version. Add an 'OldVersion' Parameter with the value of the Present Version of the Site in Use and update the ‘Version’ Parameter Value in to reflect the version to which the site is being upgraded to. 

**Note 1** - SSL Certificates Usage is demonstrated in (BaseDeployment-ThreeMachine-10.6-ssl.json). The extra SSLcertificate block can be added to any of the server or portal blocks in the given sample JSON Configuration Files.

**Note 2** - If you are deploying a multimachine site or highly available ArcGIS Server, the Server Administration URL must be a URL that the portal can use to communicate with all servers in the site, even when one of them is unavailable. If you use a Web Adaptor, ensure that you have enabled administrative access to the server through the Web Adaptor. 

## Variables Configuration Parameters JSON File Accepted Values and Description

When you edit the appropriate JSON file from our SampleConfigs folder for use in your PowerShell DSC for ArcGIS module, you replace the placeholder variables with information and parameters of your own. Refer to this list for a full guide to each variable found.


* **AllNodes** - This contains all the nodes on which the components of ArcGIS Enterprise will be installed.
	* **NodeName** -  Each node is represented by a node name, which can be a machine name or an IP address.  
	* **Role** - The software component role of the node; this can accept one or multiple values as a comma-separated list. Enter in the order you want to execute the roles on the node. Accepted values  are 'Server', 'Portal', 'DataStore', 'ServerWebAdaptor', 'PortalWebAdaptor', 'LoadBalancer', and 'RasterDataStoreItem'.
	* **DataStoreType** -  This is a valid parameter when the node role is 'DataStore'. Valid values are 'Relational | SpatioTemporal | TileCache'.
	* **SslCertifcate** - (Optional) SSL Certificate specific to the node. This block will override global SSL Certificate values defined in the "ConfigData" block.
		* **Path** - The file path of your SSL Certificate. A local or network share address.
		* **Password** - The password of the SSL certificate to be installed.
		* **Alias** - The alias with which the certificate will be used.
	* **PortalLicenseFilePath** - (Optional) License File Path to be used with the given Portal installed on the Node. Overrides the file path given in "ConfigData" block.
	* **PortalLicensePassword** - (Optional) License Password associated with the Portal License File.
	* **ServerLicenseFilePath** - (Optional) License File Path to be used with the given Server installed on the Node. Overrides the file path given in "ConfigData" block.
	* **ServerLicensePassword** - (Optional) License Password associated with the Server License File.
* **Config Data** - Each node requires this data. It contains some universal variables, as well as configuration variables specific to the roles specified above. 
	* **Version** - The software version of the different components that will be installed or upgraded to. All components of your deployment should be at the same software version.
	* **OldVersion** - To be provided for upgrades only; this is the present version of the different components that will be upgraded.
	* **FileShareLocalPath** - The local path of the file share on your remote file share machine, if you're using one.
	* **FileShareName** - The name of the file share on the remote machine.
	* **ServerContext** - The context of the Server's Web Adaptor.
	* **PortalContext** - The context of the Portal's Web Adaptor.
	* **ServerRole** - The role value for a specialized GIS Server. Accepted values are 'GeneralPurposeServer', 'GeoAnalytics', 'GeoEvent', and 'RasterAnalytics'.
	* **Credentials**
		* **ServiceAccount** - The Windows user account that will be used to install and run the different services of the components. Set the 'IsDomainAccount' Parameter to 'true' if the ServiceAccount is a domain account.
		* **PrimarySiteAdmin** - A primary administrator user for the different components of ArcGIS Enterprise.
	* **SslRootOrIntermediate** - (Optional) - Can have multiple blocks of Root and Intermediate CA Certificates
		* **Alias** - Root and Intermediate CA Certificate Alias
		* **Path** -  Root and Intermediate CA Certificate Path
	* **Server**
		* **Installer**
			* **Path** - The path to the server Installer file you downloaded from My Esri.  
			* **InstallDir** - The path where the Server component will be installed. 
			* **InstallDirPython** - The path where the Python directory required by Server will be installed.
			* **PatchesDir** -  (Optional)
		* **LicenseFilePath**- The path where your [.pvrc] or [.ecp] license file from My Esri resides. (`ImageServer`, `GeoEvent`, `GeoAnalytics`, `GeneralPurposeServer`)
		* **LicensePassword** - (Optional) License Password associated with the License File.
		* **ConfigStoreLocation** - If you're installing on a single machine, provide a local path; otherwise, provide a Network File Share path.
		* **ServerDirectoriesRootLocation** - If you're installing on a single machine, provide a local path; otherwise, provide a Network File Share path.
		* **RegisteredDirectories** - (Optional) An array of Local Data Directory blocks to be registered with server.
			* **Name** - Name of the Local Data Directories
			* **PhysicalPath** - Physical path of the Data Directory. Can be a Local Path or Network Share Path
			* **DirectoryType** - Type of Directory. Example - CACHE | JOBS | OUTPUT
		* **SslCertifcate**
			* **Path** - The file path of your SSL Certificate. A local or network share address of the certificate that needs to be installed on the server's Web Adaptor.
			* **Password** - The password of the SSL certificate to be installed.
			* **Alias** - The alias with which the certificate will be used.
	* **Portal**
		* **Installer**
			* **Path** - The path to the portal Installer file you downloaded from My Esri. 
			* **InstallDir** - The path where the Portal component will be installed. 
			* **ContentDir** - The Path where the initial site will be configured.
			* **PatchesDir** - (Optional)
		* **LicenseFilePath** - The Path where your [.pvrc] or [.ecp] license file from My Esri resides.
		* **LicensePassword** - (Optional) License Password associated with the License File.
		* **ContentDirectoryLocation** - The path where content of your new site will be initialized. Generally, it is the `ContentDir` mentioned above, followed by `\arcgisportal\content`, but it can be a completely independent path as well.
		* **SslCertifcate**
			* **Path** - The file path of your SSL Certificate. A local or network share address of the certificate that needs to be installed on the portal's Web Adaptor.
			* **Password** - The password of the SSL certificate to be installed.
			* **Alias** - The alias with which the certificate will be used.
	* **DataStore**
		* **Installer**
			* **Path** - The path to the data store Installer file you downloaded from My Esri. 
			* **InstallDir** - The path where the component will be installed. 
			* **PatchesDir** -  (Optional)
		* **ContentDirectoryLocation** - The directory where the data store will be initialized.
		* **ServerHostName** - The Server hostname with which the installed Data Store will be configured.
	* **DataStoreItems** - Only `RasterStore` is being tested and supported as of now. We will support `Folder`, `CloudStore` and `BigDataFileShare` in future releases.  
		* **RasterStore**  
			* **FileShareName** - The name of the raster file share
			* **FileShareLocalPath** - The local path of the raster file share on a specified machine
	* **WebAdaptor**
		* **Installer**
			* **Path** - The path to the web adaptor's Installer file that should be installed. 
		* **AdminAccessEnabled** - (Optional) This enables access to ArcGIS Server Manager and the ArcGIS Server Admin Directory. The default value is `false`. 
	* **LoadBalancer** - Load Balancer requires IIS URL Rewrite Module 2 and Microsoft Application Request Routing 3.0
		* **InstallerPath** - Array of two blocks giving details of the modules that need to be installed to make Load Balancer work 
			* **FilePath** - File Path of Module. 
			* **Name** - Name of the Module. 
			* **ProductId** - Product Id of the Module. 
	* **Federation**
		* **PortalHostName** - (Optional) The hostname of the portal with which you're federating the server. Required when federating a specialized server with a remote portal. (Needs to be a Fully Qualified Domain Name)
		* **PortalPort** - (Optional) The port number of the portal with which you're federating the server. Required when federating a specialized server with a remote portal.
		* **PortalContext** - (Optional) The context of the portal with which you're federating the server. Required when federating a specialized server with a remote portal.
		* **PrimarySiteAdmin** - A primary admin user for the portal with which the GIS Server site will be federated.

## Appendix A - Prereqs.bat

Use the given batch script to copy the ArcGIS module from Orchestrating Machine to the PSModulePath. (Edit DSC_RESOURCE path)

``` batch
@echo off

if "%1"=="-h" (
  echo The script installs ArcGIS W=Enterprise on the machine using ArcGIS Setups from Fileshare
  echo Usage: Prereqs.bat [build #] 
  echo With no parameters the script uses the latest setups from Fileshare.
  exit /b
)

set DSC_RESOURCE="[... Module FileShare Path ...]"
set DSC_RESOURCE_TARGET="C:\Program Files\WindowsPowerShell\Modules\ArcGIS"


if not exist %DSC_RESOURCE_TARGET% (
  echo Target path not found.
  md %DSC_RESOURCE_TARGET% 
)

xcopy %DSC_RESOURCE% %DSC_RESOURCE_TARGET% /E /Y

PowerShell.exe -Command "& Set-ExecutionPolicy RemoteSigned -Force;winrm quickconfig -quiet; "
```

## Appendix B - Install-PreReqs.ps1

Use the given PowerShell script to Push the ArcGIS module from Orchestrating Machine to the Remote Machine. (Pass in Comma Separated List of Remote Machines in the Deployment and ModuleSourcePath on the Orchestrating Machine. If Necessary edit the Version of the Module in the script.)
```powershell
Install-Prereqs.ps1 -ServerMachines [Comma separated list of all target machines of the configuration] -ModuleSourcePath [module network address or local path]
```

``` powershell
Param(
    [System.Array]
    $ServerMachines,

    [System.String]
    $ModuleSourcePath
)

$Version = "0.8.2"
$OchestratingOS = (Get-WmiObject -Computer $env:computername -Class Win32_OperatingSystem).caption

if($OchestratingOS -match 'Windows Server 2012'){
    $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS"
}elseif($OchestratingOS -match 'Windows Server 2016'){
    $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS\$Version"
}

if(Test-Path "$($env:SystemDrive)\$DSC_TARGET"){
    Remove-Item "$($env:SystemDrive)\$DSC_TARGET" -Force -ErrorAction Ignore -Recurse
}
Copy-Item -Recurse -Path $ModuleSourcePath -Destination "$($env:SystemDrive)\$DSC_TARGET" -Force

foreach($machineName in $ServerMachines) {
    if(-not($machineName -ieq $env:computername)){
        Write-Host "Copying Module to $machineName"
        $RD = (Get-WMIObject -class Win32_OperatingSystem -Computername $machineName).SystemDrive
        $RemoteMachineOS = (Get-WmiObject -Computer $machineName -Class Win32_OperatingSystem).caption
        if($RemoteMachineOS -match 'Windows Server 2012'){
            $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS"
        }elseif($RemoteMachineOS -match 'Windows Server 2016'){
            $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS\$Version"
        }

        $RemoteSystemDrive = $RD.Substring(0,$RD.Length-1)
        if(Test-Path "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET"){
            Remove-Item "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET" -Force -ErrorAction Ignore -Recurse
        }
        Copy-Item $ModuleSourcePath -Destination "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET" -Recurse -Force
    }
}

```