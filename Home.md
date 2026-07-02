
# Deployment Automation with PowerShell DSC ArcGIS Module

Welcome to the **ArcGIS Automation using Windows PowerShell DSC** project!  

This repository offers a robust PowerShell DSC module and resources to automate the installation, configuration, upgrade, and patching of:

- [ArcGIS Enterprise](https://enterprise.arcgis.com/en/documentation/install/):
    - Base Deployment:
        - [Portal for ArcGIS](https://enterprise.arcgis.com/en/portal/latest/install/windows/welcome-to-the-portal-for-arcgis-installation-guide.htm)
        - [ArcGIS Server](https://enterprise.arcgis.com/en/server/latest/install/windows/welcome-to-the-arcgis-for-server-install-guide.htm)
        - [ArcGIS Data Store](https://enterprise.arcgis.com/en/data-store/latest/install/windows/welcome-to-arcgis-data-store-installation-guide.htm)
        - [ArcGIS Web Adaptor](https://enterprise.arcgis.com/en/web-adaptor/latest/install/iis/welcome-arcgis-web-adaptor-install-guide.htm)
    - Roles:
        - [ArcGIS GIS Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#582)
        - [ArcGIS Data Pipelines Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#BA6)
        - [ArcGIS GeoEnrichment Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#9F4)
        - [ArcGIS GeoEvent Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#859)
        - [ArcGIS Image Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#962)
        - [ArcGIS Knowledge Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#AEE)
        - [ArcGIS Mission Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#A45)
        - [ArcGIS Notebook Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#49A)
        - [ArcGIS Video Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#125)
        - [ArcGIS Workflow Manager Server](https://doc.esri.com/en/arcgis-enterprise/latest/plan/additional-server-deployment.html?pivots=os-windows#7D4)
    - Extensions:
        - [ArcGIS Maritime](https://enterprise.arcgis.com/en/documentation/install/maritime/latest/windows/welcome-to-the-maritime-server-installation-guide.htm)
        - [ArcGIS Data Interoperability](https://enterprise.arcgis.com/en/documentation/install/data-interoperability/latest/arcgis-data-interoperability-server-extension-installation-steps.htm)
- [ArcGIS Pro](https://pro.arcgis.com/en/):
    - Extensions:
        - [ArcGIS Data Interoperability](https://www.esri.com/en-us/arcgis/products/arcgis-data-interoperability/overview)
        - [ArcGIS Deep Learning Libraries](https://pro.arcgis.com/en/pro-app/latest/help/analysis/deep-learning/deep-learning-in-arcgis-pro.htm)
- [ArcGIS License Manager](https://desktop.arcgis.com/en/license-manager/latest/arcgis-license-manager.htm)
    

The ArcGIS Module supports a wide range of deployment patterns and ArcGIS versions across your infrastructure.

---

## Overview

This project enables IT administrators and GIS professionals to:

- Rapidly deploy and configure ArcGIS software in a repeatable, automated manner
- Manage new deployments, patches, upgrades and ssl certificates with minimal manual intervention
- Support both single-machine and multi-machine enterprise deployments
- Leverage sample configuration files and scripts for common scenarios

**Supported ArcGIS Versions:**  
For comprehensive information on supported ArcGIS product versions for each version of the ArcGIS Module, please refer to the [Supported Versions](Supported-ArcGIS-Versions) documentation.

---

## Getting Started

To get started with automating your ArcGIS deployments, we recommend reviewing the [Quick Start Guide](Quick-Start-Guide). This resource provides step-by-step instructions on setting up your environment, preparing configuration files, and running your first deployment. Whether you are new to PowerShell DSC or experienced with ArcGIS automation, the guide offers practical examples and best practices to help you achieve a smooth and reliable deployment process.

### 1. Explore Sample Workflows

Choose a workflow that matches your deployment scenario:

#### ArcGIS Enterprise Deployments

- [Single machine base deployment](Create-a-base-ArcGIS-Enterprise-deployment-on-one-machine)
- [Two machine base deployment](Create-a-base-ArcGIS-Enterprise-deployment-on-two-machines)
- [Three machine base deployment](Create-a-base-ArcGIS-Enterprise-deployment-on-three-machines)
- [Multi-machine base deployment](Create-a-base-ArcGIS-Enterprise-deployment-on-many-machines)

#### Additional ArcGIS Server Roles

- [ArcGIS Data Pipelines Server](Deploy-ArcGIS-Data-Pipelines-Server)
- [ArcGIS GeoEnrichment Server](Deploy-ArcGIS-GeoEnrichment-Server)
- [Notebook Server with Linux Containers (single machine)](Deploy-an-ArcGIS-Notebook-Server-site-on-one-machine-that-uses-Linux-Containers)
- [Notebook Server with Linux Containers (multi machine)](Deploy-an-ArcGIS-Notebook-Server-site-on-many-machines-that-uses-Linux-Containers)  
- [Notebook Server with Windows Containers (single machine)](Deploy-an-ArcGIS-Notebook-Server-site-on-one-machine-that-uses-windows-containers)
- [GeoEvent Server (single machine)](Deploy-an-ArcGIS-GeoEvent-Server-site-on-one-machine)
- [GIS Server (single machine)](Deploy-an-ArcGIS-GIS-Server-site-on-one-machine)
- [Image Server (single machine)](Deploy-an-ArcGIS-Image-Server-site-on-one-machine)

#### ArcGIS Pro

- [Pro Single-Use License](Deploy-an-ArcGIS-Pro-Single-Use)
- [Pro Concurrent Use License](Deploy-an-ArcGIS-Pro-Concurrent-Use)
- [Pro Named User License](Deploy-an-ArcGIS-Pro-Named-User)

> **Note:** All workflows require editing a JSON configuration file. Some samples can found in the [SampleConfigs](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs) folder.

---

### 2. Reference Variable Documentation

Each ArcGIS Module version has its own variable reference for configuration files:

- [v5.1.1](v5.1.0-Variables-reference-page-for-JSON-configuration-files)
- [v5.1.0](v5.1.0-Variables-reference-page-for-JSON-configuration-files)
- [v5.0.1](v5.0.1-Variables-reference-page-for-JSON-configuration-files)
- [v5.0.0](v5.0.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.5.0](v4.5.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.4.0](v4.4.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.3.0](v4.3.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.2.0](v4.2.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.1.0](v4.1.0-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.2](v4.0.2-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.1](v4.0.1-Variables-reference-page-for-JSON-configuration-files)
- [v4.0.0](v4.0.0-Variables-reference-page-for-JSON-configuration-files)

---

### 3. Additional Resources

- [Scripts to push the ArcGIS Module](Scripts-to-push-the-ArcGIS-Module): Automate deployment of the PowerShell module to remote machines or the PSModulePath.
- [Command Line Parameters](PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters): Detailed documentation of all supported command line options for module execution.
- [Use Encrypted Password Files and MOFs](Password-Files-and-Encrypted-Deployments): Learn how to securely manage credentials using encrypted password files and MOF documents.
- [Use System Environment Variables to Store Passwords](Use-System-Environment-Variables-to-store-Passwords): Store sensitive information such as passwords in environment variables for enhanced security.
- [Download ArcGIS Installation Setups](Downloading-ArcGIS-Installation-Setups): Automate the retrieval of ArcGIS software installers directly from My Esri.
- [Download and Install ArcGIS Patches](Download-and-Install-patches-for-ArcGIS-Enterprise): Streamline the process of downloading and applying the latest ArcGIS patches.
- [Use IP Addresses Instead of Hostnames](Using-Internet-Protocol-(IP)-address-instead-of-Fully-Qualified-Domain-Names-(FQDN)): Configure deployments to use machine IP addresses rather than fully qualified domain names.
---

## Support & Community

- For issues, or feature requests, please use the repository’s [Issues](https://github.com/Esri/arcgis-powershell-dsc/issues) page or contact [Esri Technical Support](https://support.esri.com/en-us/contact).
- For questions, please use the repository's [Discussons](https://github.com/Esri/arcgis-powershell-dsc/discussions) page.


---

## About Esri

[Esri](http://www.esri.com) is the global leader in GIS technology, providing powerful mapping and spatial analytics solutions for organizations worldwide.

---