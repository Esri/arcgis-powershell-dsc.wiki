## Welcome to the **ArcGIS Automation using Windows PowerShell DSC** wiki!

[Esri](http://www.esri.com) provides a Powershell DSC Module to automate the software installs, configuration, upgrades, and uninstalls of [ArcGIS Enterprise](https://enterprise.arcgis.com), [ArcGIS Desktop](http://desktop.arcgis.com/en/) and [ArcGIS Pro](https://pro.arcgis.com/en/) deployments on your own infrastructure. The resources in this repository cover a range of different deployment patterns, supporting ArcGIS Enterprise 10.5.0 and later, ArcGIS Desktop 10.4.0 and later, and ArcGIS Pro 2.0 and later. The repository contains the module itself and several sample configuration JSON files to run in PowerShell DSC.

## Use the following workflows for the fresh installation of a specific ArcGIS Enterprise deployment:

[Create a base ArcGIS Enterprise deployment on one machine](Create-a-base-ArcGIS-Enterprise-deployment-on-one-machine)

[Create a base ArcGIS Enterprise deployment on two machines](Create-a-base-ArcGIS-Enterprise-deployment-on-two-machines)

[Create a base ArcGIS Enterprise deployment on three machines](Create-a-base-ArcGIS-Enterprise-deployment-on-three-machines)

[Create a base ArcGIS Enterprise deployment on many machines](Create-a-base-ArcGIS-Enterprise-deployment-on-many-machines)

## The following group of workflows will install and configure a specific ArcGIS Server role on a machine, and federate it with an existing ArcGIS Enterprise portal:

[Deploy an ArcGIS GeoAnalytics Server site on one machine](Deploy-an-ArcGIS-GeoAnalytics-Server-site-on-one-machine)

[Deploy an ArcGIS Notebook Server site on one machine that uses Linux Containers](Deploy-an-ArcGIS-Notebook-Server-site-on-one-machine-that-uses-Linux-Containers)

[Deploy an ArcGIS Notebook Server site on many machines that uses Linux Containers](Deploy-an-ArcGIS-Notebook-Server-site-on-many-machines-that-use-Linux-Containers)

[Deploy an ArcGIS Notebook Server site on one machine that uses Windows Containers](Deploy-an-ArcGIS-Notebook-Server-site-on-one-machine-that-uses-windows-containers)

[Deploy an ArcGIS GeoEvent Server site on one machine](Deploy-an-ArcGIS-GeoEvent-Server-site-on-one-machine)

[Deploy an ArcGIS GIS Server site on one machine](Deploy-an-ArcGIS-GIS-Server-site-on-one-machine)

[Deploy an ArcGIS Image Server site on one machine](Deploy-an-ArcGIS-Image-Server-site-on-one-machine)

## Use the following workflows for the fresh installation of a specific ArcGIS Desktop deployment:

[Deploy an ArcGIS Desktop Single-Use License](Deploy-an-ArcGIS-Desktop-Single-Use)

[Deploy an ArcGIS Desktop Float Use License](Deploy-an-ArcGIS-Desktop-Float-Use)

## Use the following workflows for the fresh installation of a specific ArcGIS Pro deployment:

[Deploy an ArcGIS Pro Single-Use License](Deploy-an-ArcGIS-Pro-Single-Use)

[Deploy an ArcGIS Pro Concurrent Use License](Deploy-an-ArcGIS-Pro-Concurrent-Use)

[Deploy an ArcGIS Pro Named User License](Deploy-an-ArcGIS-Pro-Named-User)

#### All of the above workflows involve editing a JSON file found in the [SampleConfigs](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs) folder of this repository. 

## For a guide to the variable descriptions, see the Variables reference pages:

- [v4.3.0](v4.3.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.2.0](v4.2.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.1.0](v4.1.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.2](v4.0.2-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.1](v4.0.1-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.0](v4.0.0-Variables-reference-page-for-JSON-configuration-files)
- [v3.3.2](v3.3.2-Variables-reference-page-for-JSON-configuration-files)
- [v3.3.1](v3.3.1-Variables-reference-page-for-JSON-configuration-files)
- [v3.3.0](v3.3.0-Variables-reference-page-for-JSON-configuration-files)
- [v3.2.0](v3.2.0-Variables-reference-page-for-JSON-configuration-files)

We also provide [two sample scripts to push the ArcGIS Module](Scripts-to-push-the-ArcGIS-Module) from your workstation to a remote machine, or to the PsModule Path.