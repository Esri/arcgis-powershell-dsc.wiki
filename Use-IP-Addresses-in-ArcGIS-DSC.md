# Use IP Addresses in ArcGIS DSC

ArcGIS PowerShell DSC module v3.0.1 and later can use IP addresses as `AllNodes[].NodeName` values. This can be useful when hostnames are unavailable, but it affects connectivity, authentication, certificates, and the URLs generated from node names. Prefer DNS names when they are available and meet your requirements.

Using an IP address for a node does **not** guarantee that every Portal, Server, or Web Adaptor URL will use that address. A configured load balancer, Web Adaptor hostname, or certificate name can determine the endpoint instead.

## Prerequisites and planning

- Use a module version that supports the target ArcGIS software. Check [Supported ArcGIS Versions](Supported-ArcGIS-Versions).
- Ensure the orchestration computer can resolve/reach each target IP and that required ArcGIS and WinRM ports are open.
- Plan WinRM authentication before deployment. Kerberos authentication normally depends on hostnames; IP-based connections may require an appropriately restricted `TrustedHosts` configuration or WinRM HTTPS, depending on your environment. Do not replace an existing `TrustedHosts` list without reviewing it. See [WinRM HTTPS guidance](Use-WinRM-HTTPS).
- If using HTTPS for ArcGIS web endpoints, obtain a certificate whose subject alternative name is valid for the IP address and configure it for the relevant endpoint. Do not use a certificate issued only to a DNS name when clients will connect by IP.
- If deploying an IIS Web Adaptor, prepare and bind the HTTPS certificate in IIS as required. The module cannot generate an IIS certificate from an IP `NodeName`; provide a valid existing certificate.

## Set node names

Start with the sample that matches your topology, such as the [v5.2.x single-machine sample](https://github.com/Esri/arcgis-powershell-dsc/blob/master/SampleConfigs/v5/v5.2.x/Base%20Deployment/SingleMachine.json). Replace each target node's `NodeName` with its reachable IP address. For example:

```json
{
  "AllNodes": [
    {
      "NodeName": "10.44.60.13",
      "Role": ["Server", "Portal", "DataStore", "WebAdaptor"]
    }
  ]
}
```

This is only the node portion of a configuration; keep the other required sample settings.

## Configure certificates and Web Adaptor names

If the module configures a Web Adaptor, set the Web Adaptor hostname and certificate values to match how clients will connect. The certificate must be valid for that hostname or IP address. For a certificate with an IP address in its subject alternative name, the node's `CNameFQDN` may contain that IP value:

```json
{
  "NodeName": "10.44.60.13",
  "SslCertificates": [
    {
      "Path": "C:\\certificates\\web-adaptor.pfx",
      "PasswordEnvironmentVariableName": "ARCGIS_WEBADAPTOR_CERT_PASSWORD",
      "CNameFQDN": "10.44.60.13",
      "Target": ["WebAdaptor"]
    }
  ],
  "WebAdaptorConfig": [
    {
      "Role": "Portal",
      "HostName": "10.44.60.13"
    },
    {
      "Role": "Server",
      "HostName": "10.44.60.13"
    }
  ]
}
```

Merge these fields into the corresponding node in your full configuration, and ensure the certificate is installed and bound to the intended IIS site. `WebAdaptorConfig.HostName` determines the hostname used to construct the Web Adaptor configuration URL; see the [v5.2.x JSON configuration reference](v5.2-JSON-Configuration-Reference). Avoid putting certificate passwords directly in JSON; see [ArcGIS DSC environment variables](ArcGIS-DSC-Environment-Variables) or [encrypted password files](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).

## Run the deployment

Run the command that matches your deployment operation. For example:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\SingleMachine.json" `
    -Mode InstallLicenseConfigure
```

Add `-Credential` when remote operations require an explicit Windows account. If using WinRM HTTPS, include `-UseSSL` and `-Credential`. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for supported modes and parameters.

After deployment, validate the actual Portal, Server, and Web Adaptor URLs and certificate trust from the client networks that will use them. Confirm federation, DNS/load-balancer configuration, and any external URLs independently; they may use hostnames configured separately from `NodeName`.