Welcome to the **ArcGIS Automation using Windows PowerShell DSC** wiki!

[Esri](http://www.esri.com) provides a Powershell DSC Module to automate the software installs, configuration, upgrades, and uninstalls of [ArcGIS Enterprise](https://enterprise.arcgis.com) deployments on your own infrastructure. The resources in this repository cover a range of different deployment patterns, supporting ArcGIS Enterprise 10.4.1 and later. The repository contains the module itself and several sample configuration JSON files to run in PowerShell DSC.

Use the following workflows for the fresh installation of a specific ArcGIS Enterprise deployment:

[Create a base ArcGIS Enterprise deployment on one machine](Create-a-base-ArcGIS-Enterprise-deployment-on-one-machine)

[Create a base ArcGIS Enterprise deployment on two machines](Create-a-base-ArcGIS-Enterprise-deployment-on-two-machines)

[Create a base ArcGIS Enterprise deployment on three machines](Create-a-base-ArcGIS-Enterprise-deployment-on-three-machines)

[Create a base ArcGIS Enterprise deployment on many machines](Create-a-base-ArcGIS-Enterprise-deployment-on-many-machines)

The following group of workflows will install and configure a specific ArcGIS Server role on a machine, and federate it with an existing ArcGIS Enterprise portal:

[Deploy an ArcGIS GeoAnalytics Server site on one machine](Deploy-an-ArcGIS-GeoAnalytics-Server-site-on-one-machine)

[Deploy an ArcGIS GeoEvent Server site on one machine](Deploy-an-ArcGIS-GeoEvent-Server-site-on-one-machine)

[Deploy an ArcGIS GIS Server site on one machine](Deploy-an-ArcGIS-GIS-Server-site-on-one-machine)

[Deploy an ArcGIS Image Server site on one machine](Deploy-an-ArcGIS-Image-Server-site-on-one-machine)

All of the above workflows involve editing a JSON file found in the [SampleConfigs](https://devtopia.esri.com/WebGIS/arcgis-automation-dsc/tree/master/SampleConfigs) folder of this repository. For a guide to the variables you'll edit, see the [Variables reference page](Variables-reference-page-for-JSON-configuration-files).

We also provide [two sample scripts to push the ArcGIS Module](Scripts-to-push-the-ArcGIS-Module) from your workstation to a remote machine, or to the PsModule Path.