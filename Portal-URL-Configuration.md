# Portal URL Configuration

This guide explains how the ArcGIS PowerShell DSC module derives Portal's
`WebContextURL` and `privatePortalURL` from a JSON configuration.

The behavior described here applies during the Portal settings stage of
`Invoke-ArcGISConfiguration -Mode InstallLicenseConfigure`, when the
configuration includes a node with the `Portal` role and preceding steps
succeed. Other modes do not necessarily run this settings stage.

For load-balancer topology choices and deployment setup, see [Using Load
Balancers with ArcGIS Enterprise](ArcGIS-Enterprise-Load-Balancers). This page
focuses on the URLs the module derives from the Portal settings.

## Configuration inputs

The tables below use these symbols:

| Symbol | JSON input or meaning |
|---|---|
| **E** | `ConfigData.Portal.ExternalLoadBalancer` |
| **W** | Host selected from the first Portal Web Adaptor node (see [hostname selection](#portal-web-adaptor-hostname-selection)) |
| **I** | `ConfigData.Portal.InternalLoadBalancer` |
| **P** | `ConfigData.Portal.InternalLoadBalancerPort` |
| **C** | `ConfigData.PortalContext`, such as `portal` |
| **H** | `Get-FQDN` result for the first node in `AllNodes` whose `Role` includes `Portal` |

**Absent** means the setting is omitted, null, or empty. Provide valid host,
port, and context values; these tables describe how values are selected, not
how malformed values are validated.

## URL selection

| External load balancer E | Portal Web Adaptor host W | Internal load balancer I | `WebContextURL` | `privatePortalURL` |
|---|---|---|---|---|
| Present | Either | Absent | `https://E/C` | `https://E/C` |
| Absent | Present | Absent | `https://W/C` | `https://W/C` |
| Absent | Absent | Absent | Not updated by this resource | `https://H:7443/arcgis` |
| Present | Either | Present | `https://E/C` | Internal LB URL; see port rules below |
| Absent | Present | Present | `https://W/C` | Internal LB URL; see port rules below |
| Absent | Absent | Present | Not updated by this resource | Internal LB URL; see port rules below |

When no public host is selected, this settings resource leaves an existing
`WebContextURL` unchanged; it does not clear or reset it.

### Internal endpoint port

These rules apply when `ConfigData.Portal.InternalLoadBalancer` is supplied:

| Internal load balancer port P | Resulting `privatePortalURL` |
|---|---|
| Absent | `https://I:7443/arcgis` |
| `443` | `https://I/arcgis` |
| Another port, such as `8443` | `https://I:8443/arcgis` |

Port `443` is omitted from the URL; other supplied ports are included. If no
internal load balancer is configured, the private URL follows the selected
public URL when one exists. Otherwise, it uses the Portal node's default
endpoint, `https://H:7443/arcgis`.

## Portal Web Adaptor hostname selection

When no external load balancer is configured, the module selects the first
`AllNodes` entry with the `WebAdaptor` role whose `WebAdaptorConfig` contains
an entry with `Role: "Portal"`.

The public hostname selection uses the following precedence:

| Priority | Hostname source |
|---|---|
| 1 | Generated Web Adaptor node's outer `HostName`, if populated |
| 2 | Generated Web Adaptor SSL certificate's `CName`, derived from a matching certificate's `CNameFQDN` |
| 3 | `Get-FQDN` of the Web Adaptor node's `NodeName` |

The node-building helper selects certificates whose `Target` includes
`WebAdaptor`. The certificate mapping requires both `CNameFQDN` and `Path`.

**`HostName` caveat:** the current node-building helper preserves
`WebAdaptorConfig[].HostName` in the nested Web Adaptor configuration, but does
not copy it to the generated node's outer `HostName`. Therefore, the nested
setting does not directly override the hostname selected by this URL logic.

## Important behavior

- **External load balancer takes precedence over the Web Adaptor hostname.**
- **Internal load balancer affects only `privatePortalURL`**, not `WebContextURL`.
- An internal load balancer always uses context `arcgis`, regardless of
  `ConfigData.PortalContext`.
- Single-machine versus HA topology does not itself change these rules.
- `ConfigData.Portal.InternalLoadBalancerPort` is ignored unless
  `ConfigData.Portal.InternalLoadBalancer` is supplied.
- Load-balancer inputs are hostnames, not complete URLs: do not include a scheme,
  path, or port. The module supplies `https://`; configure the public context
  separately with `ConfigData.PortalContext`.
- The module does not default the public context to `portal`. Supply
  `ConfigData.PortalContext` when using a public endpoint.
- `Get-FQDN` passes an IP address through unchanged; H may therefore be an IP
  address rather than a DNS name.

## Implementation references

- [Invocation, mode handling, and configuration loading](../blob/main/Modules/ArcGIS/ArcGIS.psm1)
  - `Invoke-ArcGISConfiguration`
  - Portal settings run in the `InstallLicenseConfigure` configuration flow.
- [Node construction and hostname selection](../blob/main/Modules/ArcGIS/ArcGIS.psm1)
  - `Invoke-CreateNodeToAdd` maps Web Adaptor configuration and certificates.
  - `PortalWAExternalHostName` selects the first Portal Web Adaptor hostname.
  - `PortalExternalDNSHostName` prefers the external load balancer.
  - `PortalSettingsArgs` maps JSON values into the settings configuration.
- [Private endpoint host, port, and context selection](../blob/main/Modules/ArcGIS/Configurations-OnPrem/ArcGISPortalSettings.ps1)
  - `PortalEndPoint`, `PortalEndPointPort`, and `PortalEndPointContext`.
- [Final URL construction and system-property updates](../blob/main/Modules/ArcGIS/DSCResources/ArcGIS_PortalSettings/ArcGIS_PortalSettings.psm1)
  - `Set-TargetResource` constructs and updates `WebContextURL` and
    `privatePortalURL`.
  - `Test-TargetResource` checks the same expected URLs.