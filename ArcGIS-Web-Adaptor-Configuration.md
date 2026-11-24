# Configuring ArcGIS Web Adaptors

Starting with version 4.2.0, the PowerShell DSC Module for ArcGIS uses a new format for specifying ArcGIS Web Adaptor node configuration. The new format supports more flexible Web Adaptor configurations.

If you use the legacy syntax with version 4.2.0 or later, the module displays this error:

```
[ERROR] Starting from version 4.2.0, the DSC Module requires a different way of specifying the Web Adaptor Node configuration. Please make sure to update your configuration file
```

The examples below show the configuration format for version 4.2.0 and later, followed by the [legacy format for version 4.1.0 and earlier](#version-410-and-earlier).

> **Important:** `ConfigData.ServerContext` and `ConfigData.PortalContext` are required for every module version. These values are used when federating ArcGIS Server and Portal for ArcGIS.

When an ArcGIS Server site has multiple Web Adaptors, the Web Adaptor named by `ConfigData.ServerContext` is used for federation with Portal for ArcGIS.

## Version 4.2.0 and Later

Use the following format in the JSON configuration file when deploying Web Adaptors with version 4.2.0 or later. When upgrading from an earlier module version, make these changes:

- In `AllNodes.Role`, use `"WebAdaptor"` instead of `"ServerWebAdaptor"` and `"PortalWebAdaptor"`.
- Add `AllNodes.WebAdaptorConfig`, an array containing each Web Adaptor configuration for the node.
- Optionally set `AllNodes.WebAdaptorConfig.HostName` to the fully qualified domain name (FQDN) of the Web Adaptor machine. This value is used to construct the Web Adaptor configuration URL. If omitted, the node's `NodeName` is used instead.
- Move `WebSiteId` from `ConfigData.WebAdaptor.WebSiteId` to `AllNodes.WebAdaptorConfig.WebSiteId`. This allows Web Adaptors to be hosted across different IIS sites. The default is `1`, the default IIS website.

> **Note:** When `AllNodes.WebAdaptorConfig.Role` is `Portal`, you can omit `AllNodes.WebAdaptorConfig.AdminAccessEnabled`. Admin access is enabled by default for Portal Web Adaptors.

Example configuration for version 4.2.0 and later:

> **Note:** The Web Adaptor named `serveradmin` matches `ConfigData.ServerContext` and is therefore used for federation.

```json
{
    "AllNodes": [
        {
            "NodeName": "machine.domain.com",
            "Role": [
                "WebAdaptor"
            ],
            "WebAdaptorConfig":[
                {
                    "Role": "Portal",
                    "Context": "portal",
                    "HostName": "machine.domain.com",
                    "WebSiteId": 1
                },
                {
                    "Role": "Server",
                    "Context": "serveradmin",
                    "AdminAccessEnabled": true,
                    "HostName": "machine.domain.com",
                    "WebSiteId": 1
                },
                {
                    "Role": "Server",
                    "Context": "server",
                    "AdminAccessEnabled": false,
                    "HostName": "machine.domain.com",
                    "WebSiteId": 1
                }
            ]
        }
    ],
    "ConfigData": {
        "ServerContext": "serveradmin",
        "PortalContext": "portal",
        "WebAdaptor": {
            "AdminAccessEnabled": true,
            "OverrideHTTPSBinding": true,
            "Installer": {
                "Path": "C:\\Software\\ArcGIS_Web_Adaptor_for_Microsoft_IIS_122_202771.exe",
                "IsSelfExtracting": true,
                "DotnetHostingBundlePath": "C:\\Software\\dotnet-hosting-10.0.14-win.exe",
                "WebDeployPath": "C:\\Software\\WebDeploy_amd64_en-US.msi",
                "PatchesDir": "C:\\Software\\patches\\12.2\\webadaptor"
            }
        }
    }
}
```


## Version 4.1.0 and Earlier

Use this legacy format when deploying Web Adaptors with version 4.1.0 or earlier. The format differs from version 4.2.0 and later as follows:

- Set `AllNodes.Role` to `"ServerWebAdaptor"`, `"PortalWebAdaptor"`, or both, depending on which type of Web Adaptor to deploy. These roles install and configure a Web Adaptor for ArcGIS Server and Portal for ArcGIS, respectively.
- `AllNodes.WebAdaptorConfig` is not available. Upgrade to version 4.2.0 or later to use it.
- Set `ConfigData.WebAdaptor.WebSiteId` to choose the IIS website. All Web Adaptors in the configuration are deployed to that same site. The default is `1`, the default IIS website.

Example configuration for version 4.1.0 and earlier:

> **Note:** The Web Adaptor named `server` matches `ConfigData.ServerContext` and is therefore used for federation.

```json
{
    "AllNodes": [
        {
            "NodeName": "machine.domain.com",
            "Role": [
                "ServerWebAdaptor",
                "PortalWebAdaptor"
            ]
        }
    ],
    "ConfigData": {
        "ServerContext": "server",
        "PortalContext": "portal",
        "WebAdaptor": {
            "AdminAccessEnabled": true,
            "OverrideHTTPSBinding": true,
            "Installer": {
                "Path": "C:\\Software\\ArcGIS_Web_Adaptor_for_Microsoft_IIS_111_185222.exe",
                "IsSelfExtracting": true,
                "DotnetHostingBundlePath": "C:\\Software\\dotnet-hosting-6.0.16-win.exe",
                "WebDeployPath": "C:\\Software\\WebDeploy_amd64_en-US.msi",
                "PatchesDir": "C:\\Software\\patches\\11.1\\webadaptor"
            },
            "WebSiteId": 1
        }
    }
}
```