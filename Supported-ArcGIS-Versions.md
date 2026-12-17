# Supported ArcGIS Versions

This page summarizes the ArcGIS product versions supported by each listed release of the ArcGIS PowerShell DSC module. “Supported” here means the module release supports automating that product version; it does not replace Esri product compatibility, platform requirements, licensing terms, or support lifecycle guidance.

**Last reviewed:** 2026-11-19 against the module 5.2.0 manifest, repository version references, module version history, and sample configurations.

## How to check compatibility

1. Find the module version installed on the orchestration computer. This command reports the newest discoverable version:

   ```powershell
   Get-Module -ListAvailable -Name ArcGIS |
       Sort-Object Version -Descending |
       Select-Object -First 1 Name, Version, ModuleBase
   ```

2. Find that module release in the table and confirm the target product version appears in its column. `Not Supported` means this module release does not list support for automating that product.
3. Check the matching JSON reference and sample configuration before building or changing a deployment:
   - **5.2.x:** [JSON reference](v5.2-JSON-Configuration-Reference) | [samples](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x)
   - **5.1.x:** [JSON reference](v5.1-JSON-Configuration-Reference) | [samples](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.1.x)
   - **5.0.x:** [JSON reference](v5.0-JSON-Configuration-Reference) | [samples](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.0.x)
   - **4.5.0:** [JSON reference](v4.5.0-JSON-Configuration-Reference) | [samples](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v4/v4.5.0)

For product interoperability, operating-system requirements, and product lifecycle details, consult the relevant [Esri product documentation](https://doc.esri.com/).

## ArcGIS Enterprise components

| Component | 5.2.x | 5.1.x | 5.0.x | 4.5.0 |
|---|---|---|---|---|
| Portal for ArcGIS | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| Portal for ArcGIS Web Styles | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Data Store | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Web Adaptor (IIS) | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Web Adaptor (Java) | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |

## ArcGIS Enterprise servers

| Product | 5.2.x | 5.1.x | 5.0.x | 4.5.0 |
|---|---|---|---|---|
| ArcGIS Data Pipelines Server | 12.2, 12.1 | 12.1 | Not Supported | Not Supported |
| ArcGIS GeoEnrichment Server | 12.2, 12.1 | 12.1 | Not Supported | Not Supported |
| ArcGIS Video Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2 | 12.0, 11.5, 11.4, 11.3, 11.2 | 11.5, 11.4, 11.3, 11.2 |
| ArcGIS Notebook Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Mission Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS GIS Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Workflow Manager Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS GeoEvent Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Reality Server | 12.2 | Not Supported | Not Supported | Not Supported |
| ArcGIS Velocity Server | 12.2 | Not Supported | Not Supported | Not Supported |

## ArcGIS GIS Server extensions

| Extension | 5.2.x | 5.1.x | 5.0.x | 4.5.0 |
|---|---|---|---|---|
| Data Interoperability | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| ArcGIS Maritime for Server | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1 | 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 | 11.5, 11.4, 11.3, 11.2, 11.1, 11.0, 10.9.1, 10.8.1 |
| Data Reviewer | 10.9.1 | 10.9.1 | 10.9.1, 10.8.1 | 10.9.1, 10.8.1 |
| Workflow Manager Classic | 10.9.1 | 10.9.1 | 10.9.1, 10.8.1 | 10.9.1, 10.8.1 |
| Location Referencing | Not Supported | Not Supported | 10.8.1 | 10.8.1 |
| Deep Learning Libraries | 12.2, 12.1, 12.0, 11.5, 11.4, 11.3, 11.2, 11.1, 11.0 | Not Supported | Not Supported | Not Supported |
| ArcGIS Raster Data | 1.0.1014 | Not Supported | Not Supported | Not Supported |
| DJI Thermal Camera Support | 12.2 | Not Supported | Not Supported | Not Supported |
| ArcGIS Coordinate System Data | 12.2, 12.1 | Not Supported | Not Supported | Not Supported |

## ArcGIS Pro

| Product or extension | 5.2.x | 5.1.x | 5.0.x | 4.5.0 |
|---|---|---|---|---|
| ArcGIS Pro | 3.8, 3.7, 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.7, 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.5, 3.4, 3.3, 3.2, 3.1 |
| Data Interoperability (Pro) | 3.8, 3.7, 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.7, 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.6, 3.5, 3.4, 3.3, 3.2, 3.1 | 3.5, 3.4, 3.3, 3.2, 3.1 |

## Other ArcGIS products and extensions

| Product or extension | 5.2.x | 5.1.x | 5.0.x | 4.5.0 |
|---|---|---|---|---|
| ArcGIS License Manager | 2025.1.1, 2025.1, 2025.0 | 2025.1, 2025.0 | 2025.1, 2025.0 | 2025.0, 2024.1, 2024.0, 2023.0 |
| ArcGIS Desktop | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Data Interoperability (Desktop) | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Data Reviewer (Desktop) | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Workflow Manager Classic (Desktop) | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Location Referencing (Desktop) | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Mapping & Charting Solutions (Desktop) | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| Background Geoprocessing (64-bit) (Desktop) | Not Supported | Not Supported | 10.8.2, 10.8.1 | 10.8.2, 10.8.1 |
| ArcGIS Insights | Not Supported | Not Supported | 2025.1, 2024.2, 2024.1, 2023.3, 2023.2, 2023.1 | 2024.2, 2024.1, 2023.3, 2023.2, 2023.1 |
