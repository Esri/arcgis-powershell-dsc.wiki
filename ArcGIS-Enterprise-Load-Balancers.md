# Using Load Balancers with ArcGIS Enterprise

The ArcGIS PowerShell DSC module can configure ArcGIS Enterprise endpoints to use external and internal load balancers that you provision and configure separately. A load balancer can be used with Web Adaptors or, where supported by your architecture, as the front end without them.

This guide covers the deployment choices and related configuration fields. For the precise rules the module uses to construct Portal's `WebContextURL` and `privatePortalURL`, see [Portal URL Configuration](Portal-URL-Configuration).

## Choose your topology

- **Load balancer in front of Web Adaptors:** Keep the Web Adaptor nodes and configure the load balancer to route to them. This preserves the Web Adaptor layer while providing a shared front-end endpoint.
- **Load balancer without Web Adaptors:** Omit the Web Adaptor role and configure the load balancer to route directly to the appropriate Portal or Server endpoints. Confirm that this design is supported for your requirements and ArcGIS Enterprise release. Portal Integrated Windows Authentication requires a Portal Web Adaptor; see Esri's guidance on [using Integrated Windows Authentication with Portal](https://enterprise.arcgis.com/en/portal/latest/administer/windows/use-integrated-windows-authentication-with-your-portal.htm).

Provision the load balancer before running the DSC deployment. Configure its listeners, health checks, backend pools, TLS certificates, routing rules, and network access according to Esri's [reverse proxy guidance for Portal](https://enterprise.arcgis.com/en/portal/latest/administer/windows/using-a-reverse-proxy-server-with-portal-for-arcgis.htm) and the requirements for each ArcGIS component.

## Configure the load balancer endpoints

Set the endpoint values in the component blocks of `ConfigData`:

- **`ConfigData.Portal.ExternalLoadBalancer`**: Public Portal hostname. The module combines it with `ConfigData.PortalContext` when setting Portal's `WebContextURL`.
- **`ConfigData.Server.ExternalLoadBalancer`**: Public Server hostname. The module combines it with `ConfigData.ServerContext` for the Server `WebContextURL` and uses it when deriving federation URLs.
- **`ConfigData.Portal.InternalLoadBalancer`**: Internal Portal endpoint used when deriving Portal's `privatePortalURL`. Set `ConfigData.Portal.InternalLoadBalancerPort` if the internal listener uses a non-default port.
- **`ConfigData.Server.InternalLoadBalancer`**: Internal Server endpoint used when deriving the federation administration URL. Set `ConfigData.Server.InternalLoadBalancerPort` if the internal listener uses a non-default port.

These settings describe hostnames/endpoints, not complete URLs: do not include `https://`, a path, or a port in the hostname value. Set the public context separately with `PortalContext` and `ServerContext`. Configure the load balancer listeners and backend routing to match those values.

For example, merge the relevant settings into your existing `ConfigData`:

```json
{
  "ConfigData": {
    "PortalContext": "portal",
    "ServerContext": "server",
    "Portal": {
      "ExternalLoadBalancer": "portal.example.com",
      "InternalLoadBalancer": "portal-internal.example.com"
    },
    "Server": {
      "ExternalLoadBalancer": "server.example.com",
      "InternalLoadBalancer": "server-internal.example.com"
    }
  }
}
```

The exact URLs derived from these settings depend on which values are supplied. Review [Portal URL selection behavior](Portal-URL-Configuration) before choosing Portal endpoints. For all supported fields, see the [v5.2.x JSON configuration reference](v5.2-JSON-Configuration-Reference).

## Remove Web Adaptors only when appropriate

If the chosen architecture does not use Web Adaptors, remove the Web Adaptor nodes and their `WebAdaptorConfig` settings from the sample configuration. Keep the `Portal` and `Server` roles on their respective nodes. Do not remove Web Adaptors solely because a load balancer exists; a load balancer can also front Web Adaptors.

When no Web Adaptor is used, confirm the required URL context and routing behavior for the ArcGIS Enterprise release and load-balancer layer. In particular, layer 3/4 routing for multiple sites may require distinct DNS names and TLS SNI; layer 7 reverse proxies must preserve the required host and path behavior.

## Deployment checklist

1. Select the topology and determine whether Web Adaptors remain behind the load balancer.
2. Provision and test the load balancer, DNS records, certificates, backend health checks, and firewall rules.
3. Start with a v5.2.x sample that matches your topology, such as [NineMachine-InternalLoadBalancer.json](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/NineMachine-InternalLoadBalancer.json), which retains Web Adaptors and provides fields for internal load-balancer endpoints.
4. Set the external and internal endpoint fields that apply to your deployment. Keep hostnames, contexts, and listener ports in their respective settings.
5. Run the deployment and verify the Portal and Server public URLs, Portal's private URL, federation Services URL and Administration URL, and load-balancer health.

For topology-specific deployment instructions, see [ArcGIS Enterprise deployment scenarios](ArcGIS-Enterprise-Deployment-Scenarios).
