# ArcGIS DSC Module Version Changes

## Overview

This guide summarizes configuration changes introduced in ArcGIS PowerShell DSC module releases, including new variables, accepted values, and deprecated settings. Use it to identify when a configuration option became available; consult the version-specific reference and sample configurations for complete requirements and examples.

- [Supported ArcGIS Versions](Supported-ArcGIS-Versions) lists product and module compatibility.
- [v5.2.x JSON Configuration Reference](v5.2-JSON-Configuration-Reference) documents the current configuration.
- [v5.2.x sample configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/master/SampleConfigs/v5/v5.2.x) provide deployment examples.

Release sections below are cumulative unless noted otherwise. A setting introduced in an earlier release remains available in later releases unless it is explicitly deprecated or removed.

## Version 5.2.x release of ArcGIS PowerShell DSC Module

### Configuration value updates

- **`ConfigData.Version`** and **`ConfigData.OldVersion`** accept `12.2`.
- **`ConfigData.ProVersion`** accepts `3.8`.
- **`ConfigData.LicenseManagerVersion`** accepts `2025.1.1`.

### New and expanded configuration

#### Cloud relational data store

ArcGIS Enterprise 12.2 and later can use a managed cloud database for the relational data store:

- **`ConfigData.DataStore.UseCloudRelationalStore`** enables the cloud relational store option.
- **`ConfigData.DataStore.CloudRelationalStore`** configures the provider and connection, including `Type`, `DatabaseURI`, `DatabasePort`, optional read-only or proxy endpoints, `Region`, and credentials for the database administrator and SDE user.
- Supported provider types are `AzureFlexiblePostgreSQLDatabase`, `AWSRDSPostgreSQLDatabase`, and `AWSAuroraPostgreSQLDatabase`.

Use the [cloud relational data store sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine-CloudRelationalDataStore.json) as a starting point. Protect database credentials using the supported password-file or environment-variable options.

#### Server and Pro extension installers and versions

- **`ConfigData.Server.Extensions.CoordinateSystemsData`**, **`RasterData`**, and **`DJI`** provide extension version and installer settings, including `Installer.Path`, `Installer.InstallDir`, and `Installer.IsSelfExtracting`.
- **`ConfigData.Server.Extensions.*.Version`** supports explicit versions for server extensions, including Data Interoperability, Data Reviewer, Workflow Manager Classic, Location Referencing, Mapping and Charting Solutions, Deep Learning Libraries, Coordinate Systems Data, Raster Data, and DJI.
- **`ConfigData.Pro.Extensions.*.Version`** supports explicit versions for Data Interoperability, Workflow Manager Classic, and Deep Learning Libraries.

#### Video Server SRT port

- **`ConfigData.Server.LiveStreamPorts.SRTPort`** optionally configures the SRT UDP port for Video Server 12.2 and later.

### Additional deployment support

The 5.2.x sample catalog includes a [Velocity Server deployment](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Gis%20Servers/SingleMachine-VelocityServer.json). Note that the current v5.2.0 JSON schema does not list `VelocityServer` in the `ConfigData.ServerRole` enum, even though the module and sample support this role; schema validation may therefore flag that sample.

### Deprecated variables and attributes

No configuration paths were removed between the v5.1.2 and v5.2.0 JSON schemas.

## Version 5.1.x release of ArcGIS PowerShell DSC Module

### JSON Configuration File Attribute Value Updates

- **ConfigData.Version** - added accepted value of `12.1`.

- **ConfigData.OldVersion** - added accepted value of `12.0`.

- **ConfigData.ProVersion** - added accepted value of `3.7`.

### New Variable(s) and Attribute(s)
<details open>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.WebAdaptorConfig.HostName** 

    - A Fully Qualified Domain Name (FQDN) to be used for the Web Adaptor Url. When this is not defined the SslCertificates.CNameFQDN will be used instead.
    - *Optional.*

- **AllNodes.ConfigData.ServerRole**

    - New values are `GeoEnrichmentServer` and `DataPipelinesServer.`

</details>

<details open>
<summary>
<b>Server</b>
</summary>

- **Server.LogLevel** 

    - *Optional.*
    - Acceptable values are: SEVERE, WARNING, INFO, FINE, VERBOSE, DEBUG, or OFF.
    - When using -DebugSwitch with the Invoke-ArcGISConfiguration command it will set LogLevel to DEBUG.

</details>

<details open>
<summary>
<b>GeoEnrichmentServer</b>
</summary>

- **GeoEnrichmentServer.Installer.Path**

    - The path to the self extracting setup archive file downloaded from My Esri or the already extracted Setup.exe.

- **GeoEnrichmentServer.Installer.IsSelfExtracting**

    - boolean true|false. Default is true. Set to false if using a pre-extracted setup.exe.

- **GeoEnrichmentServer.Installer.InstallDir**

    - The path where the GeoEnrichment Server component will be installed.

- **GeoEnrichmentServer.Installer.PatchesDir**

    - *Optional.*
    - The path to a folder that contains patch installation (.msp) files.

- **GeoEnrichmentServer.Installer.PatchInstallOrder**

    - *Optional.*
    - An array of patch installation (.msp) file names. The patches will be installed in the exact order listed.

- **GeoEnrichmentServer.Installer.DotnetDesktopRuntimeDownloadUrl**

    - he download Url to the Microsoft .Net Desktop Runtime installer file.

- **GeoEnrichmentServer.Installer.DotnetDesktopRuntimePath**

    - The path to the.Net Desktop Runtime installer file.

- **GeoEnrichmentServer.DataStoreDataDirectory**

    - Local directory for the data store.

- **GeoEnrichmentServer.RegisterGeoEnrichmentAsPortalUtilityService**

    - Boolean (true default|false) to configure the GeoEnrichment Server environment.

- **GeoEnrichmentServer.ForceRepair**

    - Boolean (true|false default) To repair an enviornment.

</details>

<details open>
<summary>
<b>Portal</b>
</summary>

- **Portal.LogLevel** 

    - *Optional.*
    - Acceptable values are: SEVERE, WARNING, INFO, FINE, VERBOSE, DEBUG, or OFF.
    - When using -DebugSwitch with the Invoke-ArcGISConfiguration command it will set LogLevel to DEBUG.

</details>

### Deprecated Variables and Attributes

<details open>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.Role** 

    - Removed `Desktop` as an accepted value

- **AllNodes.ConfigData.DesktopVersion** 

- **AllNodes.ConfigData.InsightsVersion** 

- **AllNodes.ConfigData.OldInsightsVersion** 

- **AllNodes.ConfigData.Insights.Installer.Path** 

- **AllNodes.ConfigData.Insights.Installer.IsSelfExtracting** 

</details>

## Version 5.0.x release of ArcGIS PowerShell DSC Module

### JSON Configuration File Attribute Value Updates

- **ConfigData.Version** - added accepted value of `12.0`.

- **ConfigData.OldVersion** - added accepted value of `11.5`.

- **ConfigData.ProVersion** - added accepted value of `3.6`.

- **ConfigData.LicenseManagerVersion** - added accepted value of `2025.1`.

- **ConfigData.InsightsVersion** - added accepted value of `2025.1`.

### New Variable(s) and Attribute(s)
<details>
<summary>
<b>Server</b>
</summary>

- **Server.ForwardProxy.HttpProxyHost** - Specifies the HTTP host name of the proxy server.
- **Server.ForwardProxy.HttpProxyPort** - Specifies the HTTP port number of the proxy server.
- **Server.ForwardProxy.HttpProxyCredential.UserName** - Specifies the HTTP proxy server user name (if needed).
- **Server.ForwardProxy.HttpProxyCredential.Password** - Specifies the HTTP proxy server password (if needed).
- **Server.ForwardProxy.HttpProxyCredential.PasswordFilePath** - Specifies the HTTP proxy server encrypted password file path (if needed).
- **Server.ForwardProxy.HttpProxyCredential.PasswordEnvironmentVariableName** - Specifies the HTTP proxy server password environment variable (if needed).
- **Server.ForwardProxy.HttpsProxyHost** - Specifies the HTTPS host name of the proxy server.
- **Server.ForwardProxy.HttpsProxyPort** - Specifies the HTTPS port number of the proxy server.
- **Server.ForwardProxy.HttpsProxyCredential.UserName** - Specifies the HTTPS proxy server user name (if needed).
- **Server.ForwardProxy.HttpsProxyCredential.Password** - Specifies the HTTPS proxy server password (if needed).
- **Server.ForwardProxy.HttpsProxyCredential.PasswordFilePath** - Specifies the HTTP proxy server encrypted password file path (if needed).
- **Server.ForwardProxy.HttpsProxyCredential.PasswordEnvironmentVariableName** - Specifies the HTTP proxy server password environment variable (if needed).
- **Server.ForwardProxy.NonProxyHosts**

    - This property should always contain the machine name where your portal is installed.
    - If you want to federate ArcGIS Server with your portal, this property should also include the name of the machine where ArcGIS Server is installed. 
    - If the ArcGIS Server site contains multiple machines, a wildcard can be used for all machines in the domain.
- **Server.SocMaximumHeapSize** 

    - *Optional.*
    - This property defines the maximum file size (in MB) that an individual ArcSOC process can send to the ArcGIS Server internal web server.
- **Server.CloudServices.Provider**

    - *Required.*
    - AWS or Azure
- **Server.CloudServices.Namespace** - Required if using cloud services for Configuration Store and Services Directory. 
- **Server.CloudServices.Tags**

    - *Optional.*
- **Server.CloudServices.Azure.Credential.Type**

    - *Required.*
    - ServicePrincipal, or UserAssignedIdentity
- **Server.CloudServices.Azure.Credential.UserAssignedManagedIdentityClientId** - Required if CredentialType is UserAssignedIdentity.
- **Server.CloudServices.Azure.Credential.ServicePrincipal.TenantId** - Azure Service Principal Tenant Id.
- **Server.CloudServices.Azure.Credential.ServicePrincipal.ClientId** - Azure Service Principal Client Id.
- **Server.CloudServices.Azure.Credential.ServicePrincipal.ClientSecret** - Azure Service Principal Client Secret.
- **Server.CloudServices.Azure.Credential.ServicePrincipal.AuthorityHost** 

    - *Optional.*
    - Default value is https://login.microsoftonline.com
- **Server.CloudServices.Azure.StorageAccount.ContainerName**

    - *Required.*
    - Blob storage container name.
- **Server.CloudServices.Azure.StorageAccount.RootDir** - The parent directory of the container. Example value: arcgis.
- **Server.CloudServices.Azure.StorageAccount.AccountEndpointURL** 

    - *Required.*
    - Example value: https://<storageAccountName>.blob.core.windows.net.
- **Server.CloudServices.Azure.StorageAccount.Credential.Type** - StorageAccountKey.
- **Server.CloudServices.Azure.StorageAccount.Credential.StorageAccountKey.AccountName**

    - *Required.*
    - Storage Account Name.
- **Server.CloudServices.Azure.StorageAccount.Credential.StorageAccountKey.AccountKey**

    - *Required.*
    - Storage Account Key.
- **Server.CloudServices.Azure.CosmostDBAccount.AccountEndpointURL**

    - *Required.*
    - Example value: https://<CosmosAccountName>.documents.azure.com:443.
- **Server.CloudServices.Azure.CosmostDBAccount.SubscriptionId**

    - *Required.*
    - CosmosDB Account Subscription Id. Optional if using CosmosDBAccountKey.
- **Server.CloudServices.Azure.CosmostDBAccount.ResourceGroupName**

    - *Required.*
    - CosmosDB Account Resource Group Name. Optional if using CosmosDBAccountKey.
- **Server.CloudServices.Azure.CosmostDBAccount.DatabaseId**

    - *Required.*
    - CosmosDB Account Database Id.
- **Server.CloudServices.Azure.CosmostDBAccount.ConnectionMode**

    - *Optional.*
    - Default is Gateway. Valid values: Direct, or Gateway.
- **Server.CloudServices.Azure.CosmostDBAccount.Credential**

    - Required if using a CosmosDBAccountKey.
- **Server.CloudServices.Azure.CosmostDBAccount.Credential.Type** - CosmosDBAccountKey
- **Server.CloudServices.Azure.CosmostDBAccount.Credential.CosmosDBAccountKey.AccountName**

    - *Required.*
    - CosmosDB Account Name.
- **Server.CloudServices.Azure.CosmostDBAccount.Credential.CosmosDBAccountKey.Accountkey**

    - *Required.*
    - CosmosDB Account Key.
- **Server.CloudServices.Azure.ServiceBusNamespace.ServiceBusEndpointUrl**

    - *Required.*
    - Service Bus Endpoint URL.
- **Server.CloudServices.Azure.ServiceBusNamespace.Credential** - Required if using Service Bus AccessKey
- **Server.CloudServices.Azure.ServiceBusNamespace.Credential.Type** - ServiceBusNamespaceAccessKey
- **Server.CloudServices.Azure.ServiceBusNamespace.Credential.ServiceBusNamespaceAccessKey.SharedAccessKeyName** 

    - *Required.*
    - Shared Access Key Name.
- **Server.CloudServices.Azure.ServiceBusNamespace.Credential.ServiceBusNamespaceAccessKey.SharedAccessKey**

    - *Required.*
    - Shared Access Key.
- **Server.CloudServices.AWS.Region** - The region in which the Amazon S3 bucket resides. Example value: us-east-1.
- **Server.CloudServices.AWS.Credential.Type**

    - *Required.*
    - IAMRole or AccessKey.
- **Server.CloudServices.AWS.Credential.AccessKey** - Required if CredentialType is AccessKey
- **Server.CloudServices.AWS.Credential.AccessKey.AccessKeyId** 

    - *Required.*
    - Access Key Id.
- **Server.CloudServices.AWS.Credential.AccessKey.SecretKey**

    - *Required.*
    - Secret Access Key.
- **Server.CloudServices.AWS.Credential.AmazonS3.BucketName**

    - *Required.*
    - Bucket name. Example value: YourS3Bucket.
- **Server.CloudServices.AWS.Credential.AmazonS3.RootDir** - A parent folder name within the bucket. Example value: arcgis.
- **Server.CloudServices.AWS.Credential.AmazonS3.RegionEndpointURL** - Region Endpoint URL. Example value: https://s3.us-east-1.amazonaws.com.
- **Server.CloudServices.AWS.Credential.AmazonDynamoDB.RegionEndpointURL** - Region Endpoint URL. Example value: https://dynamodb.us-east-1.amazonaws.com
- **Server.CloudServices.AWS.Credential.AmazonQueueService.RegionEndpointURL** - Region Endpoint URL. Example value: https://sqs.us-east-1.amazonaws.com.

</details>

<details>
<summary>
<b>Portal</b>
</summary>

- **Portal.ForwardProxy.HttpProxyHost** - Specifies the HTTP host name of the proxy server.
- **Portal.ForwardProxy.HttpProxyPort** - Specifies the HTTP port number of the proxy server.
- **Portal.ForwardProxy.HttpProxyCredential.UserName** - Specifies the HTTP proxy server user name (if needed).
- **Portal.ForwardProxy.HttpProxyCredential.Password** - Specifies the HTTP proxy server password (if needed).
- **Portal.ForwardProxy.HttpProxyCredential.PasswordFilePath** - Specifies the HTTP proxy server encrypted password file path (if needed).
- **Portal.ForwardProxy.HttpProxyCredential.PasswordEnvironmentVariableName** - Specifies the HTTP proxy server password environment variable (if needed).
- **Portal.ForwardProxy.HttpsProxyHost** - Specifies the HTTPS host name of the proxy server.
- **Portal.ForwardProxy.HttpsProxyPort** - Specifies the HTTPS port number of the proxy server.
- **Portal.ForwardProxy.HttpsProxyCredential.UserName** - Specifies the HTTPS proxy server user name (if needed).

- **Portal.ForwardProxy.HttpsProxyCredential.Password** - Specifies the HTTPS proxy server password (if needed).

- **Portal.ForwardProxy.HttpsProxyCredential.PasswordFilePath** - Specifies the HTTP proxy server encrypted password file path (if needed).
- **Portal.ForwardProxy.HttpsProxyCredential.PasswordEnvironmentVariableName** - Specifies the HTTP proxy server password environment variable (if needed).
- **Portal.ForwardProxy.NonProxyHosts**
    - This property should always contain the machine name where your portal is installed.
    - If you want to federate ArcGIS Server with your portal, this property should also include the name of the machine where ArcGIS Server is installed. 
    - If the ArcGIS Server site contains multiple machines, a wildcard can be used for all machines in the domain.

</details>

<details>
<summary>
<b>GeoEventServer</b>
</summary>

- **GeoEventServer.WebSocketContextUrl**

    - *Optional.*
    - Used if you are using a web socket reverse proxy server for Stream Services.

</details>

### Deprecated Variables and Attributes

None.

## Version 4.5.0 release of ArcGIS PowerShell DSC Module
Beginning at version 4.5.0 of the PowerShell DSC Module for ArcGIS, ArcGIS Web Adaptor 11.5 Java includes support for both Tomcat 9 and Tomcat 10. There is also support for ArcGIS Data Store Graph v. 11.5 for single instance mode and cluster mode. 

In addition, additional attributes have been added to help control the URLs used for federation (even supported in the Base Enterprise Deployment JSON configuration files). These new attributes can be used to construct the desired ArcGIS Server services and ArcGIS Server Administration URLs when federating an ArcGIS Server site or Base Enterprise deployment.

### JSON Configuration File Attribute Value Updates

- **ConfigData.Version** - added accepted value of `11.5`.

- **ConfigData.OldVersion** - added accepted value of `11.4`.

- **ConfigData.ProVersion** - added accepted value of `3.5`.

- **ConfigData.LicenseManagerVersion** - added accepted value of `2025.0`.

- **ConfigData.InsightsVersion** - added accepted value of `2024.2`.

### New Variable(s) and Attribute(s)
<details>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.SslCertificates.ImportCertificateChain** 
    - Boolean
    - *Optional.* Imports the full certificate chain. Defaults to `true`.
    - This attribute is only supported when working with ArcGIS software v. 11.5+

- **AllNodes.SslCertificates.ForceImport**  
    - Boolean
    - *Optional.* Force import the full certificate chain. Defaults to `false`.
    - This attribute is only supported when working with ArcGIS software v. 11.5+


</details>

<details>
<summary>
<b>Web Adaptor</b>
</summary>

- **ConfigData.WebAdaptor.Installer.ApacheTomcat.OldVersion** 
    - String
    - *Optional.* Old version of Apache Tomcat. Only required if upgrading to a newer version.

- **ConfigData.WebAdaptor.Installer.ApacheTomcat.OldServiceName** 
    - String
    - *Optional.* Old Apache Tomcat service name. Only required if upgrading to a newer version.

- **ConfigData.WebAdaptor.JavaWebServerType** 
    - String
    - *Conditional.* Only required when `ConfigData.WebAdaptor.IsJavaWebAdaptor` is set to `True`.
    - Allowed values include: `ApacheTomcat9`, `ApacheTomcat10`
    
</details>

<details>
<summary>
<b>Federation</b>
</summary>

- **ConfigData.Federation.ServerHostName** 
    - String
    - *Optional.* User-provided domain name (Ex. friendlydns.domain.com). This should be the friendly DNS of the ArcGIS server site.
    - This attribute is used to construct the ArcGIS Server Services URL for federation. All services that will be published to Portal for ArcGIS will use this url to construct the REST API urls.

- **ConfigData.Federation.ServerUrlPort**     
    - String
    - *Optional.* User-provided custom URL Port. This should be set to the port the ArcGIS Server services URL uses for communication. Typically this is port 443 (IIS) or 8443 (Apache Tomcat).
    - This attribute is used to construct the ArcGIS Server Services URL for federation.

- **ConfigData.Federation.ServerContext** 
    - String
    - *Optional.* Custom server context (Ex. arcgis). The context name to use when connecting to ArcGIS Server through https://`ConfigData.Federation.ServerHostName`:`ConfigData.Federation.ServerUrlPort`/`ConfigData.Federation.ServerContext`.
    - Typically this is the name of the ArcGIS Server web adaptor that will be used to access the site/publish services, etc.
    - This attribute is used to construct the ArcGIS Server Services URL for federation.

- **ConfigData.Federation.ServerAdminHostName** 
    - String
    - *Optional.* User-provided domain name (Ex. friendlydns.domain.com or the server admin domain name). Depending on the desired Administration URL for federation, this can be set to a few different values. 
        - If the desired Admininstration URL for federation is to be the same as the external DNS (ArcGIS Server services URL), then this should be set to the `friendlydns.domain.com` domain.
        - If the desired Administration URL for federation is to be set as the internal ArcGIS Server Admin URL (ex. https://server.machine.com:6443/arcgis), then this attribute should be defined as the FQDN of the server machine name or the FQDN of the Load Balancer that directs 6443 traffic to multiple ArcGIS Server's (in HA configurations).
    - This attribute is used to construct the ArcGIS Server Administration URL for federation. All portal and server administrative tasks will communicate through this URL.

- **ConfigData.Federation.ServerAdminUrlPort**     
    - String
    - *Optional.* User-provided custom URL Port. This should be set to the port the desired ArcGIS Server Administration URL uses for communication. Typically this is port 6443 (directly to ArcGIS Server - :6443/arcgis), 443 (IIS Web Adaptor), 8443 (Apache Tomcat Web Adaptor). Depending on the desired Administration URL for federation, this can be set to a few different values. 
        - If the desired Admininstration URL for federation is to be the same as the external DNS (ArcGIS Server services URL), then this should be set to the same value as `ConfigData.Federation.ServerUrlPort`. 
        - If the desired Administration URL for federation is to be set as the internal ArcGIS Server Admin URL (ex. https://server.machine.com:6443/arcgis), then this attribute should be defined as `6443`.
    - This attribute is used to construct the ArcGIS Server Administration URL for federation. All portal and server administrative tasks will communicate through this URL.

- **ConfigData.Federation.ServerAdminContext** 
    - String
    - *Optional.* Custom server context (Ex. arcgis). The context name to use when connecting to ArcGIS Server through https://`ConfigData.Federation.ServerAdminHostName`:`ConfigData.Federation.ServerAdminUrlPort`/`ConfigData.Federation.ServerAdminContext`. Depending on the desired Administration URL for federation, this can be set to a few different values. 
        - If the desired Admininstration URL for federation is to be the same as the external DNS (ArcGIS Server services URL), then this should be set to the same value as `ConfigData.Federation.ServerContext`. Typically this is the name of the ArcGIS Server web adaptor that will be used to access the site/publish services, etc.
        - If the desired Administration URL for federation is to be set as the internal ArcGIS Server Admin URL (ex. https://server.machine.com:6443/arcgis), then this attribute should be defined as `arcgis`.
    - This attribute is used to construct the ArcGIS Server Administration URL for federation. All portal and server administrative tasks will communicate through this URL.

</details>

<details>
<summary>
<b>Example usage of abovementioned attributes:</b>
</summary>

- This example shows how the federation block attributes can be used to set the ArcGIS Server Administration URL to the internal ArcGIS Server Adminitration URL (https://server.machine.com:6443/arcgis)
```json
{
    "AllNodes":
    {
        "NodeName": "example.node.com",
        "SslCertificates" : [
            "ImportCertificateChain": true,
            "ForceImport": true
        ]
    },
    "ConfigData": {
        "WebAdaptor": {
            "Installer": {
                "ApacheTomcat": {
                    "OldVersion": "9.0.19",
                    "OldServiceName": "Tomcat9"
                }
            },
            "IsJavaWebAdaptor": true,
            "JavaWebServerType": "ApacheTomcat10"
        },
        "Federation": {
            "ServerHostName": "external.dns.com",
            "ServerUrlPort": "443",
            "ServerContext": "server",
            "ServerAdminHostName": "server.machine.com",
            "ServerUrlPort": "6443",
            "ServerContext": "arcgis",
        }
    }
}
```
- This example shows how the federation block attributes can be used to set the ArcGIS Server Administration URL to the same URL as the ArcGIS Server Services URL (https://external.dns.com:443/server or https://external.dns.com/server)
```json
{
    "AllNodes":
    {
        "NodeName": "example.node.com",
        "SslCertificates" : [
            "ImportCertificateChain": true,
            "ForceImport": true
        ]
    },
    "ConfigData": {
        "WebAdaptor": {
            "Installer": {
                "ApacheTomcat": {
                    "OldVersion": "9.0.19",
                    "OldServiceName": "Tomcat9"
                }
            },
            "IsJavaWebAdaptor": true,
            "JavaWebServerType": "ApacheTomcat10"
        },
        "Federation": {
            "ServerHostName": "external.dns.com",
            "ServerUrlPort": "443",
            "ServerContext": "server",
            "ServerAdminHostName": "external.dns.com",
            "ServerUrlPort": "443",
            "ServerContext": "server",
        }
    }
}
```

</details>

</details>

### Deprecated Variables and Attributes

<details>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.WebAdaptorConfig.AdminAccessEnabled** 
    - Beginning at ArcGIS Web Adaptor v. 11.5+ , `AdminAccessEnabled` has been deprecated and will always be set as `true`.

</details>

## Version 4.4.0 release of ArcGIS PowerShell DSC Module
Beginning at version 4.4.0 of the PowerShell DSC Module for ArcGIS, when `-DebugSwitch` is used with `Invoke-ArcGISConfiguration -Mode Upgrade`, the ArcGIS Server Administration API will set the `enableDebug` parameter to `true`.

In addition, starting at version 11.4, ArcGIS Data Store SSL Certificates are managed using different tooling. ArcGIS Data Store 11.3 and below utilize the [updatesslcertificate.bat](https://enterprise.arcgis.com/en/data-store/latest/install/windows/data-store-utility-reference.htm#ESRI_SECTION1_8B52D04012A94F9184DDA1AA1E6EF3C6) ArcGIS Data Store command-line utility to handle the import of the certificates. Starting at version 11.4 ArcGIS Data Store uses the [replacesslcertificate.bat](https://enterprise.arcgis.com/en/data-store/latest/install/windows/data-store-utility-reference.htm#ESRI_SECTION1_E337D68AC85447499B31B4600BB41AE0) command-line utility. The ability to import web server ssl certificates into each Data Store type (via different ports) is supported as well.

### JSON Configuration File Attribute Value Updates

- **ConfigData.Version** - added accepted value of `11.4`.

- **ConfigData.OldVersion** - added accepted value of `11.3`.

### New Variable(s) and Attribute(s)
<details>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.SslCertificates.Target** 
    - *Optional.* Only required when a domain or CA-signed certificate needs to be imported into a particular application's web server (i.e. 7443 for ArcGIS Portal, 6443 for ArcGIS Server, etc.)
    - This attribute now has additional functionality to support deploying SSL certificates into the different types of Data Store's running on ports other than 2443 (ArcGIS Data Store's default web server port). It now includes `DataStore-Relational` | `DataStore-TileCache` | `DataStore-ObjectStore` | `DataStore-GraphStore`.
    - A full list of allowed target components (array) on Node on which the certificate can be installed on [`Server` | `Portal` | `WebAdaptor` | `DataStore` | `DataStore-Relational` | `DataStore-TileCache` | `DataStore-ObjectStore` | `DataStore-GraphStore`].


</details>

<details>
<summary>
<b>ConfigData</b>
</summary>

</details>

<details>
<summary>
<b>ArcGIS Server</b>
</summary>

- **ConfigData.Server.Installer.DotnetDesktopRuntimeDownloadUrl** 
    - *Optional.* Only Required when `ConfigData.Server.Installer.DotnetDesktopRuntimePath` is specified and the installer does not yet exist. `ConfigData.DownloadSetups` must also be set to `true`.
    - String
    - Use this attribute to define the URL used to download the Dot Net Dekstop Runtime for SOE/SOI's. Only required when ConfigData.DownloadSetups is set to true and SOE/SOI's are required for the deployment.
    
- **ConfigData.Server.Installer.DotnetDesktopRuntimePath** 
    - *Optional*
    - String
    - Use this attribute to define the path of the Dot Net Desktop Runtime to be installed. If `ConfigData.DownloadSetups` is set to `true` and the `ConfigData.Server.Installer.DotnetDesktopRuntimeDownloadUrl` is defined, the value of this attribue will be the path on disk that the PowerShell DSC Module for ArcGIS will download and run the Dot Net Desktop Runtime executable. If `ConfigData.DownloadSetups` is set to `false`, then ensure the Dot Net Desktop Runtime is downloaded and staged in the appropriate location for the PowerShell DSC to deploy.

</details>

<details>
<summary>
<b>Portal for ArcGIS</b>
</summary>

</details>

<details>
<summary>
<b>GeoEvent Server</b>
</summary>

</details>

<details>
<summary>
<b>Workflow Manager Server</b>
</summary>

</details>

<details>
<summary>
<b>ArcGIS Pro</b>
</summary>

</details>

<details>
<summary>
<b>ArcGIS Desktop</b>
</summary>

</details>

<details>
<summary>
<b>Example usage of abovementioned attributes:</b>
</summary>

```json
"AllNodes":
    {
        "NodeName": "example.node.com",
        "SslCertificates" : [
            "Target": [
                "DataStore-Relational",
                "DataStore-TileCache",
                "DataStore-ObjectStore",
                "DataStore-GraphStore"
            ]
        ]
    }
"ConfigData": {
    "Server": {
        "Installer": {
            "DotnetDesktopRuntimeDownloadUrl": "https://download.visualstudio.microsoft.com/download/pr/907765b0-2bf8-494e-93aa-5ef9553c5d68/a9308dc010617e6716c0e6abd53b05ce/windowsdesktop-runtime-8.0.8-win-x64.exe",
            "DotnetDesktopRuntimePath": "C:\\Software\\Archives\\11.4\\windowsdesktop-runtime-8.0.8-win-x64.exe"
        }
    }
}
```
</details>

</details>

### Deprecated Variables and Attributes

<details>
<summary>
<b>ArcGIS Desktop</b>
</summary>

- **ConfigData.DesktopVersion** 
    - At version 4.4.0 of the PowerShell DSC Module only supports the following values: `10.8.1` and `10.8.2`. Support for `10.6, 10.6.1, 10.7, 10.7.1, ande 10.8` has been deprecated.

</details>

## Version 4.3.0 release of ArcGIS PowerShell DSC Module
Beginning with module v4.3.0, supported credentials can be read from machine-scoped environment variables instead of being placed in the JSON configuration. Environment variables are not encrypted secret storage; review their security limitations and setup in [Use Environment Variables for ArcGIS DSC Credentials](ArcGIS-DSC-Environment-Variables).

In addition, the ability to run WebGISDR import and export processes via the PowerShell DSC module has also been introduced. See [ArcGIS Enterprise Backup and Restore with WebGISDR](ArcGIS-Enterprise-WebGISDR) for details.

### JSON Configuration File Attribute Value Updates

- **ConfigData.Version** - added accepted value of `11.3`.

- **ConfigData.OldVersion** - added accepted value of `11.2`.

### New Variable(s) and Attribute(s)
<details>
<summary>
<b>AllNodes</b>
</summary>

- **AllNodes.ServerLicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password.
    - This attribute will **override** the following attributes if they are defined:
        - `ConfigData.Server.LicensePassword` 
        - `ConfigData.Server.LicensePasswordFilePath`
    - Example usage:
        ```json
        "AllNodes": [
            {
                "NodeName": "machine.name.com",
                "Role": [
                    "Server"
                ],
                "ServerLicensePasswordEnvironmentVariableName": "ARCGIS_SERVER_LICENSE_PASSWORD"
            }
        ]
        ```

- **AllNodes.GeoEventServerLicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password.
    - This attribute will **override** the following attributes if they are defined:
        - `ConfigData.Server.LicensePassword`
        - `ConfigData.Server.LicensePasswordFilePath`
        - `ConfigData.GeoEvent.LicensePassword`
        - `ConfigData.GeoEvent.LicensePasswordFilePath`
    - Example usage:
        ```json
        "AllNodes": [
            {
                "NodeName": "machine.name.com",
                "Role": [
                    "Server"
                ],
                "GeoEventServerLicensePasswordEnvironmentVariableName": "ARCGIS_GEOEVENT_SERVER_LICENSE_PASSWORD"
            }
        ]
        ```

- **AllNodes.WorkflowManagerServerLicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password.
    - This attribute will **override** the following attributes if they are defined:
        - `ConfigData.Server.LicensePassword`
        - `ConfigData.Server.LicensePasswordFilePath` 
        - `ConfigData.WorkflowManagerServer.LicensePassword` 
        - `ConfigData.WorkflowManagerServer.LicensePasswordFilePath`
    - Example usage:
        ```json
        "AllNodes": [
            {
                "NodeName": "machine.name.com",
                "Role": [
                    "Server"
                ],
                "WorkflowManagerServerLicensePasswordEnvironmentVariableName": "ARCGIS_WFM_SERVER_LICENSE_PASSWORD"
            }
        ]
        ```

- **AllNodes.ProLicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password.
    - This attribute will **override** the following attributes if they are defined:
        - `ConfigData.Pro.LicensePassword`
        - `ConfigData.Pro.LicensePasswordFilePath`
    - Example usage:
        ```json
        "AllNodes": [
            {
                "NodeName": "machine.name.com",
                "Role": [
                    "Pro"
                ],
                "ProLicensePasswordEnvironmentVariableName": "ARCGIS_PRO_LICENSE_PASSWORD"
            }
        ]
        ```

- **AllNodes.SslCertificates.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password.
    - Example usage:
        ```json
        "AllNodes": [
            {
                "NodeName": "machine.name.com",
                "Role": [
                    "Server"
                ],
                "SslCertificates": [
                    {
                        "Path": "C:\\path\\to\\certificate.pfx",
                        "PasswordEnvironmentVariableName": "ARCGIS_CERTIFICATE_PASSWORD",
                        "CNameFQDN": "machine.name.com",
                        "Target": [
                            "Server"
                        ],
                        "SslRootOrIntermediate": [
                            {
                                "Alias": "root_cert",
                                "Path": "C:\\path\\to\\root_cert.cer"
                            },
                            {
                                "Alias": "intermediate_cert",
                                "Path": "C:\\path\\to\\intermediate_cert.cer"
                            }
                        ]
                    }
                ]
            }
        ]
        ```

</details>

<details>
<summary>
<b>ConfigData</b>
</summary>

- **ConfigData.SkipPatchInstalls**
    - *Optional*, Boolean (true | false). Default value is `false`.
    - When this attribute is set to `true` the ArcGIS Enterprise patches are not downloaded or installed.
    - This attribute overrides any `PatchesDir` inside the JSON configuration file. This allows a user to keep the `ConfigData.*.Installer.PatchesDir` in their JSON configuration files at all times without requiring the patches to be downloaded and installed each time.

- **ConfigData.ServiceAccount.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the ArcGIS (Windows) Service Account.

- **ConfigData.AGOCredential.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password of the ArcGIS Online credential used to download patches and installation media.

- **ConfigData.ADServiceUser.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password of the Active Directory account to use for configuring Active Directory logins to ArcGIS Enterprise.

</details>

<details>
<summary>
<b>ArcGIS Server</b>
</summary>

- **ConfigData.Server.Installer.VolumePaths** 
    - *Optional. Only Required when `ConfigData.DownloadSetups` is set to `true`.* 
    - Array of String(s)
    - As of ArcGIS Enterprise 11.3, the ArcGIS Server self-extracting package consists of two files with .exe and .exe.001 extensions. Specify the path to the exe.001 file, ensure that both files are in the same folder. Only required when ConfigData.DownloadSetups is set to true.
    
- **ConfigData.Server.LicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the ArcGIS Server License file.

- **ConfigData.Server.PrimarySiteAdmin.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the Primary Site Administrator account for ArcGIS Server.

- **ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobServicePrincipal.AuthorityHost**
    - Required if `ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobAuthenticationType` is set to `ServicePrincipal`. 
    - Use this attribute to define the Azure Identity URL to use for the service principal credential. 

</details>

<details>
<summary>
<b>Portal for ArcGIS</b>
</summary>

- **ConfigData.Portal.Installer.VolumePaths** 
    - *Optional. Only Required when `ConfigData.DownloadSetups` is set to `true`.* 
    - Array of String(s)
    - As of ArcGIS Enterprise 11.3, the Portal for ArcGIS self-extracting package consists of two files with .exe and .exe.001 extensions. Specify the path to the exe.001 file, ensure that both files are in the same folder.
    
- **ConfigData.Portal.PortalAdministrator.PasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the Inital Administrator Account for Portal for ArcGIS.

- **ConfigData.Portal.EmailSettings.PasswordEnvironmentVariableName** 
    - *Optional*, String. Only required with SMTP servers that require authentication.
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the smtp server configuration with Portal for ArcGIS.

- **ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobServicePrincipal.AuthorityHost**
    - Required if `ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobAuthenticationType` is set to `ServicePrincipal`. 
    - Use this attribute to define the Azure Identity URL to use for the service principal credential. 

- **ConfigData.Portal.WebGISDR**
    - This JSON object can be used to import/export a webgisdr backup into ArcGIS Enterprise.
    - Required to use `-Mode WebGISDrExport` or `-Mode WebGISDrImport`
    - This JSON object includes the following *required* sub-attributes:
        - **`ConfigData.Portal.WebGISDR.WebGISDRPropertiesFilePath`**
        - **`ConfigData.Portal.WebGISDR.TimeoutInMinutes`**
        - **`ConfigData.Portal.WebGISDR.RunAsAccount.UserName`**
        - **`ConfigData.Portal.WebGISDR.RunAsAccount.Password`**
        - **`ConfigData.Portal.WebGISDR.RunAsAccount.IsDomainAccount`**
        - **`ConfigData.Portal.WebGISDR.RunAsAccount.IsMSAAccount`**

</details>

<details>
<summary>
<b>GeoEvent Server</b>
</summary>

- **ConfigData.GeoEventServer.LicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the Primary Site Administrator account for ArcGIS GeoEvent Server.

</details>

<details>
<summary>
<b>Workflow Manager Server</b>
</summary>

- **ConfigData.WorkflowManagerServer.LicensePasswordEnvironmentVariableName** 
    - *Optional*, String
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the Primary Site Administrator account for ArcGIS Workflow Manager Server.

</details>

<details>
<summary>
<b>ArcGIS Pro</b>
</summary>

- **ConfigData.Pro.Installer.EdgeWebView2RuntimeDownloadUrl** 
    - *Optional*, String.
    - Only used for ArcGIS Pro 3.3 or above
    - Attribute used to define the desired url to download Edge Web View 2 Runtime.

- **ConfigData.Pro.Installer.EdgeWebView2RuntimePath** 
    - *Required*, String.
    - Only used for ArcGIS Pro 3.3 or above
    - Attribute used to define the path of the Edge Web View 2 Runtime.

    > Note: If `ConfigData.Pro.Installer.EdgeWebView2RuntimeDownloadUrl` is defined, the Edge Web View 2 Runtime will be downloaded to the path defined in `ConfigData.Pro.Installer.EdgeWebView2RuntimePath`

</details>

<details>
<summary>
<b>ArcGIS Desktop</b>
</summary>

- **ConfigData.Desktop.LicensePasswordEnvironmentVariableName** 
    - *Optional*, String. Only required with SMTP servers that require authentication.
    - Use this attribute to define the environment variable name to use as the key to retrieve the desired password for the ArcGIS Desktop License file.

</details>

<details>
<summary>
<b>Example usage of abovementioned attributes:</b>
</summary>

```json
"ConfigData": {
    "Credentials": {
        "ServiceAccount": {
            "UserName": "arcgis",
            "PasswordEnvironmentVariableName": "ARCGIS_SVC_ACCT_PASSWORD",
            "IsDomainAccount": false
        },
        "AGOCredential": {
            "UserName": "agoluser",
            "PasswordEnvironmentVariableName": "AGOL_ACCT_PASSWORD"
        },
        "ADServiceUser": {
            "UserName": "adsvcuser",
            "PasswordEnvironmentVariableName": "AD_SVC_ACCT_PASSWORD"
        },
    },
    "Server": {
        "LicensePasswordEnvironmentVariableName": "ARCGIS_SERVER_LICENSE_PASSWORD",
        "Installer": {
            "VolumePaths": [
                "C:\\Path\\to\\ArcGIS_Server.exe.001"
            ]
        }
        "PrimarySiteAdmin": {
            "UserName": "siteadmin",
            "PasswordEnvironmentVariableName": "ARCGIS_SITEADMIN_PASSWORD"
        }
    },
    "Portal": {
        "LicensePasswordEnvironmentVariableName": "ARCGIS_PORTAL_LICENSE_PASSWORD",
        "VolumePaths": [
                "C:\\Path\\to\\Portal_for_ArcGIS.exe.001"
            ]
        "PortalAdministrator": {
            "UserName": "portaladmin",
            "Email": "portaladmin@domain.com",
            "PasswordEnvironmentVariableName": "ARCGIS_PORTALADMIN_PASSWORD",
            "SecurityQuestionIndex": 1,
            "SecurityAnswer": "vanilla"
        },
        "EmailSettings":{
            "SMTPServerAddress": "smtp.domain.com",
            "AuthenticationRequired": true,
            "UserName": "smtpuser",
            "PasswordEnvironmentVariableName": "SMTP_ACCT_PASSWORD",
        },
        "WebGISDR": {
            "WebGISDRPropertiesFilePath": "C:\\Program Files\\ArcGIS\\Portal\\tools\\webgisdr\\webgisdr-properties-dsc.properties",
            "TimeoutInMinutes": 3600,
            "RunAsAccount":{
                "UserName": "arcgis",
                "Password": "password",
                "IsDomainAccount": false,
                "IsMSAAccount": false
            }
        }            
    },
    "GeoEventServer": {
        "LicensePasswordEnvironmentVariableName": "ARCGIS_GEOEVENT_SERVER_LICENSE_PASSWORD"
    },
    "WorkflowManagerServer": {
        "LicensePasswordEnvironmentVariableName": "ARCGIS_WFM_SERVER_LICENSE_PASSWORD"
    },
    "Pro": {
        "Installer": {
            "EdgeWebView2RuntimeDownloadUrl": "https://go.microsoft.com/fwlink/p/?LinkId=2124703",
            "EdgeWebView2RuntimePath": "C:\\path\\to\\MicrosoftEdgeWebview2Setup.exe"
        }
    },
    "Desktop": {
        "LicensePasswordEnvironmentVariableName": "ARCGIS_DESKTOP_LICENSE_PASSWORD"
    }
}
```
</details>

</details>

### Deprecated Variables and Attributes

None.

## Version 4.2.1 release of ArcGIS PowerShell DSC Module
### JSON Configuration File Attribute Value Updates

- **ConfigData.InsightsVersion** - added accepted value of `2023.2` and `2023.3`.

- **ConfigData.OldInsightsVersion** - added accepted value of `2023.1` and `2023.2`.

### New Variable(s) and Attribute(s)
<details>
<summary>
<b>ConfigData</b>
</summary>

- **ConfigData.DownloadSetupsToSharedPath** 
    - *Optional*, boolean - `true` | `false` 
    - When set to true, setups will be downloaded to a shared path. The share path must pre-exist and the NT\Authority Local System account from each target node must have permissions to access the location. 
    - Default value is `false`.

</details>

### Deprecated Variables and Attributes

None.

## Version 4.2.0 release of ArcGIS PowerShell DSC Module
### JSON Configuration File Syntax Changes
- AllNodes.Role no longer accepts `ServerWebAdaptor` or `PortalWebAdaptor`. These variables are replaced by `WebAdaptor`.
- If `WebAdaptor` is listed in the `AllNodes.Role` array, then the `AllNodes.WebAdaptorConfig` attribute will also need to be added and each web adpator that will be installed on the node will need the appropriate attributes defined.
    - Please visit [Configuring ArcGIS Web Adaptors](ArcGIS-Web-Adaptor-Configuration) for additional details.
    - Also visit the [v4.2.0 Variables Reference Page](v4.0.2-Variables-reference-page-for-JSON-configuration-files) for additional details.

- **ConfigData.Version** - added accepted value of `11.2`.

- **ConfigData.ProVersion** - added accepted value of `3.2`.

- **ConfigData.LicenseManagerVersion** - added accepted value of `2023.0`.

- **ConfigData.InsightsVersion** - added accepted value of `2023.1`.

- **ConfigData.OldVersion** - added accepted value of `11.1`.

- **ConfigData.OldInsightsVersion** - added accepted value of `2022.3`. 

### New Variables and Attributes
<details>
<summary>
<b>ArcGIS Server</b>
</summary>

- **ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobAuthenticationType**
    - Required if `ConfigData.Server.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob`. 
    - Accepted values are: `AccessKey`,`ServicePrincipal`,`UserAssignedIdentity`, or `SASToken`.

- **ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobUserAssignedIdentityClientId**
    - Required if `ConfigData.Server.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob` and `ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobAuthenticationType` is set to `UserAssignedIdentity`.

- **ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobServicePrincipal**

    - Required if `ConfigData.Server.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob`
    - This JSON object includes the following *required* sub-attributes:
        - **`ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobServicePrincipal.TenantId`**
        - **`ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobServicePrincipal.ClientId`**
        - **`ConfigData.Server.ConfigStoreCloudStorageAccount.AzureBlobServicePrincipal.ClientSecret`**

</details>


<details>
<summary>
<b>Portal for ArcGIS</b>
</summary>

- **ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobAuthenticationType**
    - Required if `ConfigData.Portal.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob`. 
    - Accepted values are: `AccessKey`,`ServicePrincipal`,`UserAssignedIdentity`, or `SASToken`.

- **ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobUserAssignedIdentityClientId** 
    - Required if `ConfigData.Portal.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob` and `ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobAuthenticationType` is set to `UserAssignedIdentity`.

- **ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobServicePrincipal** 
    - This JSON object defines the Azure Blob service principal account to be used for Azure Blob Storage. 
    Required if `ConfigData.Portal.ConfigStoreCloudStorageAccount.CloudStorageType` is set to `AzureBlob`.
    - This JSON object includes the following *required* sub-attributes:
        - **`ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobServicePrincipal.TenantId`**
        - **`ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobServicePrincipal.ClientId`**
        - **`ConfigData.Portal.PortalContentCloudStorageAccount.AzureBlobServicePrincipal.ClientSecret`**

</details>

<details>
<summary>
<b>ArcGIS Data Store</b>
</summary>

- **ConfigData.DataStore.Backups.Relational.CloudStorageAccount.AWSS3Region** 
    - Required at version 11.2 and above if using S3 storage for ArcGIS Relational Data Store backups.

- **ConfigData.DataStore.Backups.TileCache.CloudStorageAccount.AWSS3Region** 
    - Required at 11.2 and above if using S3 storage for ArcGIS Tile Cache Data Store backups.

- **ConfigData.DataStore.Backups.SpatioTemporal.CloudStorageAccount.AWSS3Region** 
    - Required at 11.2 and above if using S3 storage for ArcGIS Spatiotemportal Big Data Store backups.

- **ConfigData.DataStore.Backups.ObjectStore**
    - This JSON object includes the following sub-attributes:
        - `ConfigData.DataStore.Backups.ObjectStore.Name`
        - `ConfigData.DataStore.Backups.ObjectStore.Type`
        - `ConfigData.DataStore.Backups.ObjectStore.Location`
        - `ConfigData.DataStore.Backups.ObjectStore.ForceBackupLocationUpdate`
        - `ConfigData.DataStore.Backups.ObjectStore.IsDefault`
        - `ConfigData.DataStore.Backups.ObjectStore.CloudStorageAccount.UserName`
        - `ConfigData.DataStore.Backups.ObjectStore.CloudStorageAccount.Password`
        - `ConfigData.DataStore.Backups.ObjectStore.CloudStorageAccount.PasswordFile`
        - `ConfigData.DataStore.Backups.ObjectStore.CloudStorageAccount.ForceUpdate`
        - `ConfigData.DataStore.Backups.ObjectStore.CloudStorageAccount.AWSS3Region`

</details>

<details>
<summary>
<b>ArcGIS Web Adaptor</b>
</summary>

- **ConfigData.WebAdaptor.Installer.ApacheTomcat** 
    - Added support for Java based ArcGIS Web Adaptors using Apache Tomcat. 
    - If desired, the PowerShell DSC Module can download, install, and/or configure Apache Tomcat web server on Windows. 
    - This JSON object includes the following sub-attributes:
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.Version` - The version of Apache Tomcat that will be installed. Ensure that this version is supported by the desired version of the ArcGIS Web Adaptor software system requirements.
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.Path` - The path to the Apache Tomcat installer zip file.
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.DownloadUrl` - The download url to the Apache Tomcat installer zip file. When `ConfigData.DownloadSetups` is set to true, the zip file is downloaded from the specified url (for example, `https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.19/bin/apache-tomcat-9.0.19-windows-x64.zip`) to the path specified for `ConfigData.WebAdaptor.Installer.ApacheTomcat.Path` (If a local path is specified and does not exist, the module will create it).
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.InstallDir` - The path where the component will be installed.
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.ServiceName` - The name of the ApacheTomcat Windows Service to be created.
        - `ConfigData.WebAdaptor.Installer.ApacheTomcat.SSLProtocol` - The desired TLS protocol settings. For example, `TLSv1.3,TLSv1.2`.

- **ConfigData.WebAdaptor.IsJavaWebAdaptor** 
    - Boolean `true|false`. Default value is false.
    - Set to true when installing ArcGIS WebAdaptor (Java) on Windows.

- **ConfigData.WebAdaptor.JavaWebServerWebAppDirectory** 
    - Full file path to the web server's application directory in which the `arcgis.war` file will be deployed to.
    - Required when `ConfigData.WebAdaptor.IsJavaWebAdaptor` is set to `true`

</details>

### Deprecated Variables and Attributes
The following variables and/or attributes were removed from the variables reference page for v4.2.0 of the PowerShell DSC Module.
- **AllNodes.ServerContext**
- **AllNodes.AdminAccessEnabled**
- **AllNodes.PortalLicenseFilePath**
- **AllNodes.PortalLicensePassword**
- **AllNodes.PortalLicensePasswordFilePath**

## Version 4.1.0 release of ArcGIS PowerShell DSC Module

### JSON Configuration Syntax Changes
- **ConfigData.Version** - added accepted value of `11.1`.

- **ConfigData.ProVersion** - added accepted value of `3.1`.

- **ConfigData.LicenseManagerVersion** - added accepted value of `2022.1`.

- **ConfigData.OldVersion** - added accepted value of `11.0`.

### New Variables and Attributes

- **ConfigData.*.Installer.IsSelfExtracting**

    > **Note:**
    > The '*' above indicates that this applies to all of the JSON object blocks under `ConfigData` that include an `Installer` object. For example, this applies to `Portal`, `Server`, `DataStore`, `WebAdaptor`, etc.

<details>
<summary>
<b>ArcGIS Server</b>
</summary>

- **ConfigData.Server.Extensions.*.Installer.IsSelfExtracting**
    > **Note:**
    > The '*' above indicates that this applies to all of the JSON object blocks under `ConfigData.Server.Extensions` that include an `Installer` object. For example, this applies to `DataInteroperability`, `DataReviewer`, `WorkflowManagerClassic`, `LocationReferencing`, etc.
- **ConfigData.Server.SharedKey** 

</details>

<details>
<summary>
<b>Portal for ArcGIS</b>
</summary>

- **ConfigData.Portal.Installer.WebStylesInstallerIsSelfExtracting**
- **ConfigData.Portal.PortalAdministrator.FullName**
- **ConfigData.Portal.PortalAdministrator.Description**

</details>

<details>
<summary>
<b>ArcGIS WebAdaptor</b>
</summary>

- **ConfigData.WebAdaptor.Installer.DotnetHostingBundlePath**
- **ConfigData.WebAdaptor.Installer.WebDeployPath**
- **ConfigData.WebAdaptor.Installer.DotnetHostingBundleDownloadUrl**
- **ConfigData.WebAdaptor.Installer.WebDeployDownloadUrl**

<details>
<summary>
<b>ArcGIS Desktop</b>
</summary>

- **ConfigData.Desktop.Extensions.*.Installer.IsSelfExtracting**
    > **Note:**
    > The '*' above indicates that this applies to all of the JSON object blocks under `ConfigData.Desktop.Extensions` that include an `Installer` object. For example, this applies to `DataInteroperability`, `DataReviewer`, `WorkflowManagerClassic`, `LocationReferencing`, etc.

</details>

<details>
<summary>
<b>ArcGIS Pro</b>
</summary>

- **ConfigData.Pro.Installer.DotnetDesktopRuntimeDownloadUrl**
- **ConfigData.Pro.Installer.DotnetDesktopRuntimePath**
- **ConfigData.Pro.Extensions.*.Installer.IsSelfExtracting**
    > **Note:**
    > The '*' above indicates that this applies to all of the JSON object blocks under `ConfigData.Pro.Extensions` that include an `Installer` object. For example, this applies to `DataInteroperability`.

</details>


### Deprecated Variables and Attributes

None.

</details>