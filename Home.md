
# ArcGIS PowerShell DSC

The ArcGIS PowerShell Desired State Configuration (DSC) module automates installation, authorization, configuration, patching, and supported upgrade workflows for ArcGIS software on Windows.

The module supports a range of ArcGIS Enterprise topologies, server components, and other ArcGIS products. Product and operating-system requirements vary by release; check [Supported ArcGIS Versions](Supported-ArcGIS-Versions) and the applicable Esri product documentation before deploying.

## Start here

1. Follow the [Quick Start Guide](Quick-Start-Guide) to prepare your environment, install the module, and run a deployment.
2. Check [Supported ArcGIS Versions](Supported-ArcGIS-Versions) to select a compatible module and product version.
3. Choose a starting point from the [sample configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs). Samples are templates and must be customized for your environment. The public sample catalog may not yet include every module release; use the sample and reference that ship with your selected release when needed.

## Getting Started

Use the deployment guide closest to your topology or component, then adapt and validate its sample configuration for your environment.

### ArcGIS Enterprise deployments

- [Single machine base deployment](Deploy-ArcGIS-Enterprise-on-one-machine)
- [Three-machine Portal and Server pairs base deployment](Deploy-ArcGIS-Enterprise-with-Portal-and-Server-pairs)
- [Three-machine base deployment](Deploy-ArcGIS-Enterprise-on-three-machines)
- [Multi-machine base deployment](Deploy-ArcGIS-Enterprise-on-many-machines)

### Additional ArcGIS Enterprise servers

- [ArcGIS Data Pipelines Server](Deploy-ArcGIS-Data-Pipelines-Server)
- [ArcGIS GeoEnrichment Server](Deploy-ArcGIS-GeoEnrichment-Server)
- [ArcGIS Mission Server](Deploy-ArcGIS-Mission-Server)
- [Notebook Server with Linux Containers (single machine)](Deploy-ArcGIS-Notebook-Server-with-Linux-Containers-on-one-machine)
- [Notebook Server with Linux Containers (multi machine)](Deploy-ArcGIS-Notebook-Server-with-Linux-Containers-on-many-machines)
- [Notebook Server with Windows Containers (single machine)](Deploy-ArcGIS-Notebook-Server-with-Windows-Containers-on-one-machine)
- [ArcGIS GeoEvent Server (single machine)](Deploy-ArcGIS-GeoEvent-Server-on-one-machine)
- [ArcGIS GIS Server (single machine)](Deploy-ArcGIS-GIS-Server-on-one-machine)
- [ArcGIS Image Server (single machine)](Deploy-ArcGIS-Image-Server-on-one-machine)
- [ArcGIS Video Server](Deploy-ArcGIS-Video-Server)
- [ArcGIS Velocity Server](Deploy-ArcGIS-Velocity-Server)
- [ArcGIS Reality Server](Deploy-ArcGIS-Reality-Server)

### ArcGIS Pro

- [ArcGIS Pro with Single-Use licensing](Deploy-ArcGIS-Pro-Single-Use)
- [ArcGIS Pro with Concurrent-Use licensing](Deploy-ArcGIS-Pro-Concurrent-Use)
- [ArcGIS Pro with Named-User licensing](Deploy-ArcGIS-Pro-Named-User)

These guides cover selected scenarios, not every supported component. Browse the sample catalog and check the version reference for other configurations.

## Module and Configuration References

Use the JSON Configuration Reference that matches the ArcGIS DSC module version in use:

- [v5.2.x](v5.2-JSON-Configuration-Reference)

<details>
<summary>Previous module versions</summary>

- [v5.1.x](v5.1-JSON-Configuration-Reference)
- [v5.0.x](v5.0-JSON-Configuration-Reference)
- [v4.5.0](v4.5.0-JSON-Configuration-Reference)
- [v4.4.0](v4.4.0-JSON-Configuration-Reference)
- [v4.3.0](v4.3.0-JSON-Configuration-Reference)
- [v4.2.0](v4.2.0-JSON-Configuration-Reference)
- [v4.1.0](v4.1.0-JSON-Configuration-Reference)
- [v4.0.2](v4.0.2-JSON-Configuration-Reference)
- [v4.0.1](v4.0.1-JSON-Configuration-Reference)
- [v4.0.0](v4.0.0-JSON-Configuration-Reference)

</details>

<br>

For version compatibility and release notes, see [Supported ArcGIS Versions](Supported-ArcGIS-Versions) and [ArcGIS DSC Module Version Changes](ArcGIS-DSC-Module-Version-Changes).

## Operations and troubleshooting

- [Deploy the ArcGIS DSC Module to Nodes](Deploy-ArcGIS-Module-to-Nodes): Stage the same module release on remote deployment nodes.
- [Upgrade the ArcGIS DSC Module](Upgrade-ArcGIS-DSC-Module): Install or update the module consistently across machines.
- [Upgrade ArcGIS Enterprise](Upgrade-ArcGIS-Enterprise): Upgrade a deployment originally deployed with the DSC module.
- [Manage ArcGIS Enterprise Patches](Manage-ArcGIS-Enterprise-Patches): Download and apply ArcGIS Enterprise patches.
- [Troubleshooting ArcGIS DSC](Troubleshooting-ArcGIS-DSC): Diagnose deployment errors and correlate DSC, Windows, and ArcGIS product logs.

## Configuration and security

- [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference): Supported commands, modes, and command-line options.
- [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs): Learn how to protect passwords and sensitive values in DSC MOF files.
- [Use Environment Variables for ArcGIS DSC Credentials](ArcGIS-DSC-Environment-Variables): Keep supported credential values out of JSON; machine-scoped environment variables are not encrypted secret storage.
- [Use IP Addresses in ArcGIS DSC](Use-IP-Addresses-in-ArcGIS-DSC): Configure node names as IP addresses and plan authentication, certificates, and endpoint URLs.

## Downloads

- [Download ArcGIS Installers](Download-ArcGIS-Installers): Configure the module to retrieve supported ArcGIS software installers from My Esri.

## Related ArcGIS Product Documentation

<details>
<summary>Base ArcGIS Enterprise components</summary>

- [Portal for ArcGIS](https://enterprise.arcgis.com/en/portal/latest/install/windows/welcome-to-the-portal-for-arcgis-installation-guide.htm)
- [ArcGIS Server](https://enterprise.arcgis.com/en/server/latest/install/windows/welcome-to-the-arcgis-for-server-install-guide.htm)
- [ArcGIS Data Store](https://enterprise.arcgis.com/en/data-store/latest/install/windows/welcome-to-arcgis-data-store-installation-guide.htm)
- [ArcGIS Web Adaptor](https://enterprise.arcgis.com/en/web-adaptor/latest/install/iis/welcome-arcgis-web-adaptor-install-guide.htm)

</details>

<details>
<summary>ArcGIS Enterprise servers</summary>

- [ArcGIS GIS Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#582)
- [ArcGIS Data Pipelines Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#BA6)
- [ArcGIS GeoEnrichment Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#9F4)
- [ArcGIS GeoEvent Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#859)
- [ArcGIS Image Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#962)
- [ArcGIS Knowledge Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#AEE)
- [ArcGIS Mission Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#A45)
- [ArcGIS Notebook Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#49A)
- [ArcGIS Reality Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#47C)
- [ArcGIS Velocity Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#57A)
- [ArcGIS Video Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125)
- [ArcGIS Workflow Manager Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#7D4)

</details>

<details>
<summary>Extensions and other ArcGIS products</summary>

- [ArcGIS GIS Server capabilities and extensions](https://doc.esri.com/en/arcgis-enterprise/latest/plan/server-extensions.html?pivots=os-windows)
- [ArcGIS Maritime](https://enterprise.arcgis.com/en/documentation/install/maritime/latest/windows/welcome-to-the-maritime-server-installation-guide.htm)
- [ArcGIS Data Interoperability for Server](https://enterprise.arcgis.com/en/documentation/install/data-interoperability/latest/arcgis-data-interoperability-server-extension-installation-steps.htm)
- [ArcGIS Pro](https://pro.arcgis.com/en/)
- [ArcGIS Pro extensions](https://doc.esri.com/en/arcgis-pro/latest/get-started/overview-of-extensions-in-arcgis-pro.html)
- [ArcGIS Data Interoperability for ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-data-interoperability/overview)
- [ArcGIS Deep Learning Libraries](https://pro.arcgis.com/en/pro-app/latest/help/analysis/deep-learning/deep-learning-in-arcgis-pro.htm)
- [ArcGIS License Manager](https://desktop.arcgis.com/en/license-manager/latest/arcgis-license-manager.htm)

</details>

## Support & Community

- For bugs or feature requests, use the repository's [Issues](https://github.com/Esri/arcgis-powershell-dsc/issues) page or contact [Esri Technical Support](https://support.esri.com/en-us/contact).
- For questions and community discussion, visit [GitHub Discussions](https://github.com/Esri/arcgis-powershell-dsc/discussions).

## About Esri

[Esri](https://www.esri.com) is the global leader in GIS technology, providing mapping and spatial analytics solutions for organizations worldwide.