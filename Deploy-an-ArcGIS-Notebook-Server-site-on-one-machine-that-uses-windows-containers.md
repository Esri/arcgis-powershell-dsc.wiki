## Overview

[ArcGIS Notebook Server](https://enterprise.arcgis.com/en/notebook/latest/install/windows/welcome-to-the-arcgis-notebook-server-install-guide.htm) is an ArcGIS Server role that is licensed and configured for the purpose of hosting notebooks. The server role uses containers to host and run ArcGIS Notebooks and provides a separate and secure environment for the notebooks without interfering with the host operating system.

ArcGIS Notebook Server on Windows Containers was introduced as a beta release at ArcGIS Enterprise 11.0 and was fully adopted by ArcGIS Enterprise beginning with version 11.1.

This workflow guides you through the first-time installation of ArcGIS Notebook Server using Windows Containers on a single machine.

When the PowerShell DSC for ArcGIS module is finished, your machine will have the following components installed and configured:

- One ArcGIS Notebook Server instance federated with an ArcGIS Enterprise portal that you specify
- One ArcGIS Web Adaptor registered with the ArcGIS Notebook Server

---

Below are the main steps for deploying ArcGIS Notebook Server on Windows Containers using the PowerShell DSC Module for ArcGIS, to help your organization manage ArcGIS Notebook Server using code:

1. Deploy ArcGIS Enterprise.
    - ArcGIS Notebook Server works by federating with ArcGIS Enterprise. For this reason, it's required to have an ArcGIS Enterprise deployed at the desired version of ArcGIS Notebook Server.

2. Ensure all infrastructure that will participate in the PowerShell DSC deployment is provisioned (For example: virtual machines, load balancers, storage accounts, S3 buckets, etc.)

3. Ensure all [hardware](https://enterprise.arcgis.com/en/system-requirements/latest/windows/arcgis-notebook-server-system-requirements.htm#ESRI_SECTION1_5B693BADD9FD4A03BBCFC416C73598FD) and [operating system requirements](https://enterprise.arcgis.com/en/system-requirements/latest/windows/arcgis-notebook-server-system-requirements.htm#ESRI_SECTION1_5B693BADD9FD4A03BBCFC416C73598FD) are met for the nodes ArcGIS Notebook server will be deployed.
    - [Install and configure  the Mirantis Runtime](https://enterprise.arcgis.com/en/notebook/latest/install/windows/install-mirantis-container-runtime-for-arcgis-notebook-server.htm) on all of the nodes that will ArcGIS Notebook Server will be installed.

        > **Note:**
        > If you plan to use the [install.ps1](https://get.mirantis.com/install.ps1) script from the Mirantis web site, after the script completes, it is required to reboot the machine that Mirantis was installed. See the [Mirantis help documentation](https://docs.mirantis.com/mcr/20.10/install/mcr-windows.html?rsource=https://links.esri.com/mcr-win-install-guide) for additional information.

4. Ensure [PowerShell DSC Module for ArcGIS system requirements](V4.-Getting-Started) are met.

5. Obtain all SSL certificates, if necessary.

6. Download installation, patches, license files, and docker container images from [My Esri](my.esri.com). If the machines that will be participating in the deployment have internet access, the JSON configuration parameters file can be configured to automatically [download the ArcGIS Software setups](Downloading-ArcGIS-Installation-Setups) and [download ArcGIS Software patches](Download-and-Install-patches-for-ArcGIS-Enterprise) using an ArcGIS Online credential.

7. Install the PowerShell DSC for ArcGIS Module on all nodes participating in the deployment (including the machine that will be used to run the `Invoke-ArcGISConfiguration` command-let)

8. Create JSON configuration parameters file. To get started, visit the [SampleConfigs](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v4) page. There are resource here to help construct JSON Configuration Parameters files for ArcGIS Enterprise Base Deployment, ArcGIS Desktop/Pro, Additional ArcGIS Server Roles, etc. 

9. Run `Invoke-ArcGISConfiguration` command-let to `Install`, `InstallLicnese`, `InstallLicenseConfigure`, `Upgrade`, or `Uninstall` ArcGIS Software on the nodes defined in the JSON configuration file created above. Visit the [PowerShell DSC for ArcGIS Module command line parameters page](PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters) for a list of supported parameters.

## Prerequisites
### System Requirements
> **Important:**
> Windows Server 2022 is the only operating system that is supported for ArcGIS Notebook Server and Windows containers.

- Ensure the machine(s) that will be used for the deployment of [ArcGIS Notebook Server meet the minimum system requirements](https://enterprise.arcgis.com/en/system-requirements/latest/windows/arcgis-notebook-server-system-requirements.htm) for the desired version.
    - Hardware requirements
    - Firewall settings
    - Operating system requirements

- ArcGIS Notebook Server on Windows containers requires [Mirantis Container Runtime](https://enterprise.arcgis.com/en/notebook/latest/install/windows/mirantis-container-runtime-and-arcgis-notebook-server.htm) to be installed. See [Install Mirantis Container Runtime for ArcGIS Notebook Server (Windows containers)](https://enterprise.arcgis.com/en/notebook/latest/install/windows/install-mirantis-container-runtime-for-arcgis-notebook-server.htm) for more information.

- ArcGIS Notebook Server may require the Hyper-V role to already be installed on Windows Server and Windows 10. Refer to the Microsoft documentation on how to install the Hyper-V role for [Windows Server](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-the-hyper-v-role-on-windows-server) and for [Windows 10](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v).

### PowerShell DSC Module For ArcGIS Pre-requisites

- Ensure the same version of the PowerShell DSC Module for ArcGIS is installed on all nodes participating in the deployment (including the orchestration node).
- Visit the [Getting Started Page](V4.-Getting-Started#install-powershell-dsc-module-for-arcgis) for options on how to install the PowerShell DSC Module for ArcGIS.
    - If the PowerShell DSC Module for ArcGIS requires an upgrade to a newer version, visit the [Upgrade PowerShell DSC Module for ArcGIS page](Upgrade-PowerShell-DSC-Module-for-ArcGIS) for details.

### Download ArcGIS Software and Additional Setup Files

Before you run the command to the module in PowerShell DSC, you’ll need to obtain the necessary files and resources for the installation, licensing, and configuration of ArcGIS Notebook Server using Windows Containers.

These may include, but may not be limited to:
- ArcGIS Notebook Server installation media
- ArcGIS Notebook Server patch files (if necessary)
- ArcGIS Notebook Server Sample Data installation media
- ArcGIS Notebook Server Windows Container (in `.tar.gz` file format)
- ArcGIS Notebook Server license file
- ArcGIS Web Adaptor (for Java or IIS)
- SSL Certificate file(s)

Visit the [Getting Started Page](V4.-Getting-Started#download-arcgis-software-and-additional-setup-files) for options on how to obtain the ArcGIS software and patches for the deployment. 


## Deploy ArcGIS Notebook Server using Windows Containers
### Edit the JSON configuration parameters file

1. Download the [**GISServer-Notebook.json**](https://github.com/Esri/arcgis-powershell-dsc/blob/main/SampleConfigs/v4/v4.3.0/Gis%20Servers/GISServer-Notebook.json) or the [**GISServer-Notebook-MultiMachine.json**](https://github.com/Esri/arcgis-powershell-dsc/blob/main/SampleConfigs/v4/v4.3.0/Gis%20Servers/GISServer-Notebook-MultiMachine.json) sample configuration file from the GitHub repository, depending on the requirements of the ArcGIS Notebook Server site deployment.

2. Modify the desired JSON configuration file for the parameters of the intended deployment. Visit the [variables reference page](v4.3.0-Variables-reference-page-for-JSON-configuration-files) for available attributes and their definitions to help populate the JSON configuration files 

3. Save this JSON configuration file on the node that will be used to run `Invoke-ArcGISConfiguration` command-let (orchestration node)

### Run Invoke-ArcGISConfiguration Command-let
- On the `orchestration node`, open a PowerShell window as an Administrator
- Change directories to a desired location for output log files. While the PowerShell DSC for ArcGIS Module is running, log files will be generated for each participating node in the deployment.
  - For example, change to a directory called deploy:
    
    ```powershell
    Set-Location -Path "C:\deploy"
    ```

- Run the `Invoke-ArcGISConfiguration` command-let and provide the path to the configuration file as an input parameter. `-Mode` and `-Credential` are optional arguments. When `-Mode` isn't specified it will default to `InstallLicenseConfigure`. Visit the [Additional PowerShell DSC for ArcGIS command line parameters](https://github.com/Esri/arcgis-powershell-dsc/wiki/PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters) page for a full list of command line parameters.
  ```powershell
  Invoke-ArcGISConfiguration -ConfigurationParametersFile [[Path to Configuration json File]] -Mode [Install | InstallLicense | InstallLicenseConfigure | Uninstall | Upgrade] -Credential [Config RunAs - Optional] 
  ```