### Getting Started

**Instructions on how to get started using the artifacts from GitHub**
* Clone the repository to your local machine (e.g:- c:\arcgis-automation)
* Add the "ArcGIS" Modules folder to your PsModulePath or Copy the modules into the default PowerShell Modules folder (e.g:- C:\Program Files\WindowsPowerShell\Modules)
* Download software installers and licenses from myesri.com. 
* If there is more than one machine on which ArcGIS Software installations needs to happen -
    * Add the Files to a FileShare. Grant permissions on the FileShare to the Local System Account of the Machines on which Installations needs to happen.
    * Manually copy Files and Licenses to each of the Machines.
* Edit the desired JSON configuration file. (Examples can be found in the SampleConfigs folder)
* Run the Configure-ArcGIS commandlet and provide the path to the configuration file as an input parameter.

**Instructions on how to get started using the artifacts from PowerShell Gallery**
* Download software installers and licenses from myesri.com
* If there is more than one machine on which ArcGIS Software installations needs to happen -
    * Add the Files to a FileShare. Grant permissions on the FileShare to the Local System Account of the Machines on which Installations needs to happen.
    * Manually copy Files and Licenses to each of the Machines.
* Install the ArcGIS module using the command Install-Module arcgis.
* Download sample configuration files from the GitHub repository.
* Edit the desired JSON configuration file. 
* Run the Configure-ArcGIS commandlet and provide the path to the configuration file as an input parameter.



