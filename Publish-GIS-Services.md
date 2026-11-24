# Publish GIS Services

The ArcGIS PowerShell DSC module can publish GIS services to an existing ArcGIS Server site by using either:

- A service definition file (`.sd`), or
- A JSON service definition compatible with the ArcGIS Server [Create Service](https://developers.arcgis.com/rest/enterprise-administration/server/createservice/) operation.

The publishing workflow does not create an ArcGIS Server site or Portal. Those must already be deployed and reachable.

## Prerequisites

- An existing ArcGIS Server site that is running and accessible from the publishing node.
- A publisher account with permission to publish to the target site. Use ArcGIS Server credentials for a stand-alone site; for a federated site, use an appropriate Portal publisher account.
- A service definition or valid JSON service definition for each service.
- The ArcGIS PowerShell DSC module installed on the machine used to run `Invoke-PublishGISService`.
- For remote publishing, WinRM connectivity from the orchestration machine to `ServerNode`. WinRM HTTPS can be enabled with `-UseSSL`.

## Prepare the configuration

Start with the v5.2.x [PublishGISService.json sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/PublishGISService.json). Replace its placeholders with values for your environment. The publishing configuration is a standalone JSON document, not the regular `AllNodes`/`ConfigData` deployment format.

Configure these values:

- **`ServerNode`**: The machine where the publishing DSC configuration runs. This can differ from the ArcGIS Server host.
- **`ServerHostName`, `ServerPort`, and `ServerContext`**: The ArcGIS Server endpoint used for publishing. Use the appropriate host, port, and Web Adaptor or proxy context for your environment.
- **`PortalHostName`, `PortalPort`, and `PortalContext`**: Required when publishing to a federated Server site using Portal credentials. Omit these when publishing to a stand-alone site with Server credentials.
- **`PublisherAccountCredential`**: The publisher username and password. Use `PasswordFilePath` rather than storing a plaintext password where supported.
- **`GISServices`**: One entry per service, with its `Name`, `Type`, optional `Folder`, `PathToSourceFile`, and optional `PathToItemInfoFile`.

Paths to source and item-info files must be accessible from `ServerNode`. For JSON service definitions, provide the service properties expected by the Server Create Service operation. `Folder` identifies the destination Server folder; use `root` for the root folder.

For encrypted DSC credentials, configure the target encryption certificate settings in the publishing configuration and install the matching private key on `ServerNode`. See [Encrypt ArcGIS DSC Credentials and MOFs](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).

## Publish services

Run the cmdlet from Windows PowerShell, specifying the publishing configuration file:

```powershell
$credential = Get-Credential
Invoke-PublishGISService `
    -ConfigurationParametersFile "C:\Configs\PublishGISService.json" `
    -Credential $credential `
    -DebugSwitch
```

`-Credential` is the Windows credential used to connect to `ServerNode`; it is separate from `PublisherAccountCredential`, which authenticates to ArcGIS Server or Portal. If `ServerNode` is the local machine, the cmdlet may use the current account. Use `-UseSSL` with `-Credential` for WinRM HTTPS. `-DebugSwitch` is optional and enables additional diagnostic output.

## Examples

### Publish a service definition to a federated site

In the configuration file, provide the Portal endpoint and publisher account, and add an entry like:

```json
{
  "Name": "AddressPoints",
  "Type": "MapServer",
  "PathToItemInfoFile": "",
  "PathToSourceFile": "C:\\GIS\\Services\\AddressPoints.sd",
  "Folder": "root"
}
```

### Publish to a stand-alone ArcGIS Server site

For a stand-alone site, omit the Portal endpoint fields and use an ArcGIS Server publisher account. Set `PathToSourceFile` to the `.sd` or JSON service definition, and provide the matching `Name` and `Type`.

## Validate and troubleshoot

- Confirm the publishing node can resolve and reach the configured Server endpoint.
- Verify the publisher account has permission to publish to the site.
- Check that every source and item-info path exists and is accessible from `ServerNode`.
- Ensure the service type and definition are compatible with the ArcGIS Server release.
- Review PowerShell output and DSC logs for authentication, connectivity, or service-definition errors.

For more information, see the ArcGIS Server REST documentation for [service types](https://developers.arcgis.com/rest/enterprise-administration/server/servicetypes/) and [Create Service](https://developers.arcgis.com/rest/enterprise-administration/server/createservice/).
