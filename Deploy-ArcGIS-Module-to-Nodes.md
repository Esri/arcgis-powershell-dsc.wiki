# Deploy the ArcGIS DSC Module to Nodes

Install the same ArcGIS PowerShell DSC module version on the orchestration computer and every target node before running a deployment. This page shows how to copy a module release from a local repository checkout to remote Windows nodes using PowerShell remoting.

For most environments, installing the same pinned release from the PowerShell Gallery is simpler. See [Upgrade the ArcGIS DSC module](Upgrade-ArcGIS-DSC-Module) for Gallery and manual installation guidance.

## Prerequisites

- Use Windows PowerShell 5.1 on the orchestration computer.
- Check out or download the repository release you intend to deploy. The module source is the `Modules\ArcGIS` folder.
- Configure and test WinRM connectivity to each node. For HTTPS, configure WinRM HTTPS listeners and firewall access first; see [WinRM HTTPS guidance](Use-WinRM-HTTPS).
- Use an account with administrative rights on every target. `-Credential` is optional when the current account has the required access.
- Close PowerShell sessions on target machines that have the ArcGIS module loaded.

The script below copies the module into a version-specific folder under the all-users Windows PowerShell module path. It stages the files, validates the copied manifest version, and only then publishes the version folder. It does not remove existing versions or change execution policy.

Install the same module release on the orchestration computer as well. You can install it from the PowerShell Gallery as described in the [module upgrade guide](Upgrade-ArcGIS-DSC-Module), or place the repository's `Modules\ArcGIS` contents under `C:\Program Files\WindowsPowerShell\Modules\ArcGIS\<version>`.

## Copy the module to remote nodes

Save the following as `Deploy-ArcGISModule.ps1` and run it from an elevated Windows PowerShell session. Set the computer names, source path, and optional credentials to match your environment:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string[]]$ComputerName,

    [Parameter(Mandatory = $true)]
    [string]$ModuleSourcePath,

    [System.Management.Automation.PSCredential]$Credential,

    [switch]$UseSSL
)

$ErrorActionPreference = "Stop"
$source = (Resolve-Path -LiteralPath $ModuleSourcePath).Path
$manifestPath = Join-Path $source "ArcGIS.psd1"
if (-not (Test-Path -LiteralPath $manifestPath -PathType Leaf)) {
    throw "ArcGIS.psd1 was not found in ModuleSourcePath '$source'."
}

$moduleVersion = (Test-ModuleManifest -Path $manifestPath).Version.ToString()
$sessionParameters = @{
    ComputerName = $ComputerName
    ErrorAction = "Stop"
}
if ($Credential) {
    $sessionParameters.Credential = $Credential
}
if ($UseSSL) {
    if (-not $Credential) {
        throw "Specify -Credential when using -UseSSL."
    }
    $sessionParameters.UseSSL = $true
}

$sessions = New-PSSession @sessionParameters
try {
    foreach ($session in $sessions) {
        $token = [guid]::NewGuid().ToString("N")
        $paths = Invoke-Command -Session $session -ScriptBlock {
            param($Version, $Token)

            $moduleRoot = Join-Path $env:ProgramFiles "WindowsPowerShell\Modules\ArcGIS"
            $targetPath = Join-Path $moduleRoot $Version
            $stagePath = Join-Path $moduleRoot ".staging-$Version-$Token"

            if (Test-Path -LiteralPath $targetPath) {
                throw "ArcGIS module version $Version already exists at '$targetPath'."
            }
            if (Test-Path -LiteralPath $stagePath) {
                throw "Staging path already exists: '$stagePath'."
            }

            New-Item -ItemType Directory -Path $stagePath -Force | Out-Null
            [pscustomobject]@{
                TargetPath = $targetPath
                StagePath = $stagePath
            }
        } -ArgumentList $moduleVersion, $token

        try {
            Copy-Item `
                -Path (Join-Path $source "*") `
                -Destination $paths.StagePath `
                -ToSession $session `
                -Recurse `
                -Force

            $copiedVersion = Invoke-Command -Session $session -ScriptBlock {
                param($StagePath)
                (Test-ModuleManifest -Path (Join-Path $StagePath "ArcGIS.psd1")).Version.ToString()
            } -ArgumentList $paths.StagePath

            if ($copiedVersion -ne $moduleVersion) {
                throw "Copied module version '$copiedVersion' does not match source version '$moduleVersion' on $($session.ComputerName)."
            }

            Invoke-Command -Session $session -ScriptBlock {
                param($StagePath, $TargetPath)
                Move-Item -LiteralPath $StagePath -Destination $TargetPath
            } -ArgumentList $paths.StagePath, $paths.TargetPath

            Write-Output "Installed ArcGIS module $moduleVersion on $($session.ComputerName)."
        }
        finally {
            Invoke-Command -Session $session -ScriptBlock {
                param($StagePath)
                if (Test-Path -LiteralPath $StagePath) {
                    Remove-Item -LiteralPath $StagePath -Recurse -Force
                }
            } -ArgumentList $paths.StagePath
        }
    }
}
finally {
    if ($sessions) {
        Remove-PSSession -Session $sessions
    }
}
```

Example invocation using WinRM HTTPS:

```powershell
$credential = Get-Credential
.\Deploy-ArcGISModule.ps1 `
    -ComputerName "server01.contoso.com", "portal01.contoso.com" `
    -ModuleSourcePath "C:\arcgis-powershell-dsc\Modules\ArcGIS" `
    -Credential $credential `
    -UseSSL
```

For WinRM HTTP, omit `-UseSSL`; supply `-Credential` if the current account cannot access the targets.

## Verify every node

On each node, confirm that the intended version is discoverable:

```powershell
Get-Module -ListAvailable -Name ArcGIS |
    Select-Object Name, Version, ModuleBase
```

On the orchestration computer, load the selected version explicitly before running a deployment:

```powershell
Import-Module ArcGIS -RequiredVersion "5.2.0"
Get-Command Invoke-ArcGISConfiguration
```

Replace `5.2.0` with the version in the source manifest. Ensure the orchestration computer and all target nodes use that same release. For compatibility details, see [Supported ArcGIS Versions](Supported-ArcGIS-Versions).
