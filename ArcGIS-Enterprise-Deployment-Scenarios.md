# ArcGIS Enterprise Deployment Scenarios

The ArcGIS PowerShell DSC module supports base ArcGIS Enterprise deployments, additional ArcGIS Server sites, and lifecycle operations. Use the sample configuration closest to your intended topology as a starting point, then customize and validate it for your environment. Samples are templates, not ready-to-run deployments.

## Base ArcGIS Enterprise deployments

A base deployment includes a Portal for ArcGIS organization, a hosting ArcGIS Server site, ArcGIS Data Store, and Web Adaptors. These components can be placed on one machine or distributed across several machines.

- **One machine:** Suitable for smaller or evaluation deployments where all core components can share a host. See [Deploy ArcGIS Enterprise on one machine](Deploy-ArcGIS-Enterprise-on-one-machine) and the [SingleMachine.json sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine.json).
- **Three machines:** Separates the Portal, Server, and Data Store roles across dedicated nodes. See [Deploy ArcGIS Enterprise on three machines](Deploy-ArcGIS-Enterprise-on-three-machines) and the [ThreeMachine.json sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/ThreeMachine.json).
- **Distributed or highly available:** Adds Portal and Server pairs, dedicated Web Adaptors, Data Store nodes, shared storage, and optionally load balancers. Plan DNS, certificates, network access, and shared paths for the full topology. See [Deploy ArcGIS Enterprise on many machines](Deploy-ArcGIS-Enterprise-on-many-machines) and the [NineMachine.json sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/NineMachine.json).
- **Portal and Server pairs:** For a specific three-machine layout with two Portal/Server nodes and a separate Data Store, see [Three-machine ArcGIS Enterprise with Portal and Server pairs](Deploy-ArcGIS-Enterprise-with-Portal-and-Server-pairs) and its [sample configuration](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/ThreeMachine-PortalAndServerPairs.json).

The sample catalog also includes variations for Java Web Adaptors, multiple Web Adaptor contexts, per-node certificates, graph store, object store, cloud storage, and other deployment options. Browse the [v5.2.x sample catalog](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x) to select the relevant example.

## Additional ArcGIS Server sites

An ArcGIS Server site can be deployed independently, optionally federated with an existing Portal, or configured for a specialized server role. The v5.2.x samples include general-purpose, GeoEvent, GeoEnrichment, Data Pipelines, Notebook, Video, Mission, Workflow Manager, Knowledge, Velocity, and Reality Server scenarios.

- For a general-purpose site with a registered database, see [Register an Enterprise Geodatabase with ArcGIS Server](Register-Enterprise-Geodatabase) and the [database sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-GeneralPurpose-Database.json).
- For role-specific deployment guides and samples, see the [v5.2.x GIS Server sample catalog](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x/Gis%20Servers).

If you federate an additional site, confirm that Portal can reach its configured Server administration URL. For a multi-machine or highly available site, use an administration URL that remains reachable if an individual machine is unavailable.

## Upgrade and uninstall

- **Upgrade:** Use the upgrade workflow for the installed ArcGIS Enterprise deployment. Select configuration files for the components being upgraded, provide the current and target software versions as required, and follow the documented upgrade sequence. See [Upgrade ArcGIS Enterprise](Upgrade-ArcGIS-Enterprise).
- **Uninstall:** Use the configuration for the deployment and select the `Uninstall` mode. Review [Uninstall an ArcGIS Enterprise deployment](Uninstall-ArcGIS-Enterprise) before removing components.

## Before deploying

1. Choose a sample matching the topology and module release you plan to use.
2. Replace placeholders with actual machine names, component versions, installer and license paths, credentials, and storage locations. Remove optional configuration blocks that do not apply.
3. Verify that DNS, certificates, firewalls, shared paths, and service-account permissions are ready for all nodes.
4. Review the [JSON configuration reference](v5.2-JSON-Configuration-Reference), validate the customized file, and test the deployment in a non-production environment.

For general deployment instructions, see the applicable topology guide and the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference).
