# Use Environment Variables for ArcGIS DSC Credentials

Starting with module v4.3.0, the ArcGIS PowerShell DSC module can read supported passwords from Windows machine-scoped environment variables. This keeps those values out of the JSON configuration file, but environment variables are not encrypted secret storage. Use this method only when its security characteristics meet your requirements; see [other credential and MOF protection options](Encrypt-ArcGIS-DSC-Credentials-and-MOFs).

## How it works

For supported credential properties, set the corresponding `PasswordEnvironmentVariableName` (or credential-specific `...PasswordEnvironmentVariableName`) in the JSON configuration. Its value is the environment variable's **name**, not the password. The module reads the variable from the **Machine** scope on the computer running `Invoke-ArcGISConfiguration` and stops with an error if it is missing or empty.

Create the variables on the orchestration computer; they do not need to be created on target nodes for this lookup. Use machine-scoped variables, not process- or user-scoped variables. The Windows account running the command must be able to read each variable.

## Create a machine-scoped variable

In an elevated Windows PowerShell session on the orchestration computer, set the variable using a secure prompt:

```powershell
$name = "ARCGIS_SERVICE_ACCOUNT_PASSWORD"
$securePassword = Read-Host "Service account password" -AsSecureString
$passwordPointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)

try {
    $plainTextPassword = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($passwordPointer)
    [Environment]::SetEnvironmentVariable(
        $name,
        $plainTextPassword,
        [EnvironmentVariableTarget]::Machine
    )
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($passwordPointer)
    $securePassword.Dispose()
    Remove-Variable plainTextPassword -ErrorAction SilentlyContinue
}
```

Machine scope requires administrator rights. The variable is persisted outside the PowerShell process and may be accessible to other processes or users with sufficient machine access. Restrict access to the computer and rotate or remove the variable when it is no longer needed. Do not put secret values directly in commands or scripts.

To confirm that a variable is present without displaying its value:

```powershell
$name = "ARCGIS_SERVICE_ACCOUNT_PASSWORD"
if ([string]::IsNullOrEmpty(
    [Environment]::GetEnvironmentVariable($name, [EnvironmentVariableTarget]::Machine)
)) {
    throw "Machine-scoped environment variable '$name' is missing or empty."
}
```

To rotate a secret, set the machine variable again with the new value before running the deployment. To remove it when no longer needed, use an elevated PowerShell session:

```powershell
[Environment]::SetEnvironmentVariable(
    "ARCGIS_SERVICE_ACCOUNT_PASSWORD",
    $null,
    [EnvironmentVariableTarget]::Machine
)
```

## Reference a variable in the JSON configuration

Set the property to the environment variable name. For example, for the service-account password:

```json
{
  "ConfigData": {
    "Credentials": {
      "ServiceAccount": {
        "UserName": "CONTOSO\\arcgis-svc",
        "PasswordEnvironmentVariableName": "ARCGIS_SERVICE_ACCOUNT_PASSWORD",
        "IsDomainAccount": true
      }
    }
  }
}
```

This is a partial example; retain the rest of the deployment configuration. Other supported credentials use similar properties, including:

- `AllNodes[].SslCertificates[].PasswordEnvironmentVariableName`
- `AllNodes[].ServerLicensePasswordEnvironmentVariableName`
- `AllNodes[].GeoEventServerLicensePasswordEnvironmentVariableName`
- `AllNodes[].WorkflowManagerServerLicensePasswordEnvironmentVariableName`
- `AllNodes[].ProLicensePasswordEnvironmentVariableName`
- `ConfigData.Credentials.AGOCredential.PasswordEnvironmentVariableName`
- `ConfigData.Credentials.ADServiceUser.PasswordEnvironmentVariableName`
- Portal administrator, email, WebGISDR, server administrator, proxy, and supported cloud-storage credentials
- `ConfigData.Portal.PortalAdministrator.SecurityAnswerEnvironmentVariableName` for the Portal security answer

Property names and placement depend on the credential. For the complete list and precedence rules, see the [v5.2.x JSON configuration reference](v5.2-JSON-Configuration-Reference). Use one password source per property unless that reference specifies how multiple sources are resolved.

## Run the configuration

Run `Invoke-ArcGISConfiguration` as the account that can read the machine-scoped variables. The `-Credential` parameter is a separate Windows credential for remote operations; it is not the ArcGIS service-account password:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\Enterprise.json" `
    -Mode InstallLicenseConfigure
```

Choose the mode appropriate for the operation. See the [ArcGIS DSC Command Reference](ArcGIS-DSC-Command-Reference) for supported modes and parameters.
