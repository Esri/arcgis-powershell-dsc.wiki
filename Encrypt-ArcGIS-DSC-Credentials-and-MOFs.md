# Encrypt ArcGIS DSC Credentials and MOFs

The ArcGIS PowerShell DSC module supports two related but distinct protections:

- **Encrypted password files** keep passwords out of configuration JSON. Set the relevant `PasswordFilePath` property to the file.
- **Encrypted MOF files** protect sensitive values in the generated DSC documents by encrypting them for the target node.

Use either method or both, according to your security requirements. These methods do not replace appropriate file permissions, secure transport, or secret-management practices.

## Create an encrypted password file

The module reads a `PasswordFilePath` on the computer running `Invoke-ArcGISConfiguration`. When created with `ConvertFrom-SecureString` without a key, the file is protected using Windows DPAPI and can be decrypted only by the same Windows account on the same computer.

Create the file on the orchestration computer, running PowerShell as the same account that will run the deployment:

```powershell
$passwordFile = "C:\Secrets\arcgis-service-account.txt"
Read-Host -AsSecureString |
    ConvertFrom-SecureString |
    Set-Content -Path $passwordFile
```

Restrict access to the file and its containing directory to the deployment account and administrators. Create a separate encrypted file for each password that needs protection.

Reference the file in the corresponding configuration property. For example:

```json
{
  "ConfigData": {
    "Credentials": {
      "ServiceAccount": {
        "UserName": "CONTOSO\\arcgis-svc",
        "PasswordFilePath": "C:\\Secrets\\arcgis-service-account.txt",
        "IsDomainAccount": true
      }
    }
  }
}
```

Use the applicable password-file property for other credentials, licenses, and certificate passwords. See the [v5.2.x JSON configuration reference](v5.2-JSON-Configuration-Reference) for the supported properties.

## Encrypt generated MOF files

DSC encrypts sensitive data in a generated MOF for a target when the node configuration specifies that target's public certificate file and certificate thumbprint. The matching private key must be installed on that target.

The recommended approach is to create a document-encryption certificate on each target and copy only its public certificate to the orchestration computer.

### 1. Create a document-encryption certificate on each target

Run the following in an elevated Windows PowerShell session on the target:

```powershell
$certificate = New-SelfSignedCertificate `
    -Type DocumentEncryptionCertLegacyCsp `
    -DnsName "DSC-$env:COMPUTERNAME" `
    -HashAlgorithm SHA256 `
    -CertStoreLocation "Cert:\LocalMachine\My"

Export-Certificate `
    -Cert $certificate `
    -FilePath "C:\Temp\DscPublicKey-$env:COMPUTERNAME.cer"

$certificate.Thumbprint
```

Keep the certificate's private key on the target. Transfer the `.cer` public certificate to the orchestration computer through an approved secure method.

### 2. Make each public certificate available to the orchestration computer

Transfer each `.cer` file to a location accessible to the account running `Invoke-ArcGISConfiguration`. Use the thumbprint printed when the corresponding target certificate was created.

### 3. Add encryption settings to each target node

In the `AllNodes` entry for each target, set `TargetNodeEncryptionCertificateFilePath` to that node's public `.cer` file on the orchestration computer, and set `TargetNodeEncryptionCertificateThumbprint` to the matching certificate thumbprint. Merge this node entry into the existing configuration:

```json
{
  "NodeName": "target01.contoso.com",
  "Role": ["Server"],
  "TargetNodeEncryptionCertificateFilePath": "C:\\Certs\\DscPublicKey-target01.cer",
  "TargetNodeEncryptionCertificateThumbprint": "0123456789ABCDEF0123456789ABCDEF01234567"
}
```

For multi-node deployments, configure each node with its own public certificate file and matching thumbprint. The public certificate file must be accessible to the account generating the configuration.

## Run and verify the deployment

Run the deployment normally with the configuration containing the `PasswordFilePath` and/or node encryption settings:

```powershell
Invoke-ArcGISConfiguration `
    -ConfigurationParametersFile "C:\Configs\EnterpriseDeployment.json" `
    -Mode InstallLicenseConfigure
```

Before deploying, confirm that password files are readable by the deployment account, each target has the matching private key, and the certificate file paths and thumbprints correspond. Protect generated MOFs and logs as sensitive deployment artifacts, even when MOF encryption is enabled.

For additional background, see Microsoft's documentation on [securing credentials in DSC](https://learn.microsoft.com/en-us/powershell/dsc/pull-server/securemof).
