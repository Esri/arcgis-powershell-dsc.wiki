# Find the SQL Server ODBC Driver Product Code

When adding an ODBC driver installer to `ConfigData.SQLServerClient`, the `ProductId` value must match the MSI package's Windows Installer `ProductCode`. Product codes can differ between driver versions and architectures, so retrieve the code from the exact MSI file you intend to deploy.

## Get the Product Code with Orca

1. Download the [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) from Microsoft.
2. Install Orca from the SDK's MSI tools. Depending on the SDK version, its installer is named `Orca-x86_en-us.msi` and is located under the Windows Kits directory, for example:
   `C:\Program Files (x86)\Windows Kits\10\bin\10.0.22000.0\x86\Orca-x86_en-us.msi`
3. In File Explorer, right-click the ODBC driver's `.msi` installer and select **Edit with Orca**.
4. Select the **Property** table and copy the value in the `ProductCode` row.
5. Use that GUID as `ProductId` in the matching `ConfigData.SQLServerClient` entry.

For example:

```json
{
  "ConfigData": {
    "SQLServerClient": [
      {
        "Name": "Microsoft ODBC Driver 17 for SQL Server",
        "InstallerPath": "C:\\Setups\\msodbcsql_17.8.1_x64.msi",
        "ProductId": "<ProductCode from this MSI>",
        "Arguments": " /quiet /qn IACCEPTMSODBCSQLLICENSETERMS=YES ADDLOCAL=ALL"
      }
    ]
  }
}
```

Replace the placeholder with the GUID from the MSI. Ensure `InstallerPath`, `ProductId`, and the driver name all correspond to the same package. See the [v5.2.x JSON configuration reference](v5.2-JSON-Configuration-Reference) for the `SQLServerClient` fields.
