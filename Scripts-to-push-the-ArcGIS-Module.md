The following appendices provide sample scripts to handle the ArcGIS module after you've downloaded it to your workstation machine.

## Appendix A - Prereqs.bat

Use this batch script to copy the ArcGIS module from your workstation machine to the PSModulePath. (Edit DSC_RESOURCE path)

``` batch
@echo off

if "%1"=="-h" (
  echo The script installs ArcGIS W=Enterprise on the machine using ArcGIS Setups from Fileshare
  echo Usage: Prereqs.bat [build #] 
  echo With no parameters the script uses the latest setups from Fileshare.
  exit /b
)

set DSC_RESOURCE="[... Module FileShare Path ...]"
set DSC_RESOURCE_TARGET="C:\Program Files\WindowsPowerShell\Modules\ArcGIS"


if not exist %DSC_RESOURCE_TARGET% (
  echo Target path not found.
  md %DSC_RESOURCE_TARGET% 
)

xcopy %DSC_RESOURCE% %DSC_RESOURCE_TARGET% /E /Y

PowerShell.exe -Command "& Set-ExecutionPolicy RemoteSigned -Force;winrm quickconfig -quiet; "
```

## Appendix B - Install-PreReqs.ps1

Use this script to push the ArcGIS module from your workstation to the remote machine. (Pass in a comma-separated list of your remote machines in the `Deployment` and `ModuleSourcePath` variables on the workstation. If necessary, edit the `Version` of the `Module` in the script.)
```powershell
Install-Prereqs.ps1 -ServerMachines [Comma-separated list of all target machines of the configuration] -ModuleSourcePath [module network address or local path]
```

``` powershell
Param(
    [System.Array]
    $ServerMachines,

    [System.String]
    $ModuleSourcePath
)

$DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS"
if(Test-Path "$($env:SystemDrive)\$DSC_TARGET"){
    Remove-Item "$($env:SystemDrive)\$DSC_TARGET" -Force -ErrorAction Ignore -Recurse
}
Write-Host "Copying ArcGIS Module to Local Machine"
Copy-Item -Recurse -Path $ModuleSourcePath -Destination "$($env:SystemDrive)\$DSC_TARGET" -Force
Write-Host "Successfully Copied ArcGIS Module to Local Machine"
foreach($machineName in $ServerMachines) {
    if(-not($machineName -ieq $env:computername)){
        $RD = ((Get-WMIObject -class Win32_OperatingSystem -Computername $machineName).SystemDrive)
        $RemoteSystemDrive = $RD.trimend(":")
        if(Test-Path "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET"){
            Write-Host "Deleting existing ArcGIS Module on $machineName"
            Invoke-Command -Computer $machineName -ScriptBlock {Remove-Item $args[0] -Force -Recurse } -ArgumentList "$RD\$DSC_TARGET"
        }
        Write-Host "Copying ArcGIS Module to $machineName"
        Copy-Item -Path $ModuleSourcePath -Destination "$RD\$DSC_TARGET" -ToSession (New-PSSession -ComputerName $machineName) -Recurse -Force
        Write-Host "Successfully Copied ArcGIS Module to $machineName"
        Write-Host "Unblocking ArcGIS Module on $machineName"
        Invoke-Command -Computer $machineName -ScriptBlock { Get-ChildItem -Path $args[0] -Recurse | Unblock-File } -ArgumentList "$RD\$DSC_TARGET"
        Write-Host "Successfully Unblocking ArcGIS Module on $machineName"
    }
}

```