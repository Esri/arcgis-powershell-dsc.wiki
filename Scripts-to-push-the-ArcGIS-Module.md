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

$Version = "0.8.2"
$OchestratingOS = (Get-WmiObject -Computer $env:computername -Class Win32_OperatingSystem).caption

if($OchestratingOS -match 'Windows Server 2012'){
    $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS"
}elseif($OchestratingOS -match 'Windows Server 2016'){
    $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS\$Version"
}

if(Test-Path "$($env:SystemDrive)\$DSC_TARGET"){
    Remove-Item "$($env:SystemDrive)\$DSC_TARGET" -Force -ErrorAction Ignore -Recurse
}
Copy-Item -Recurse -Path $ModuleSourcePath -Destination "$($env:SystemDrive)\$DSC_TARGET" -Force

foreach($machineName in $ServerMachines) {
    if(-not($machineName -ieq $env:computername)){
        Write-Host "Copying Module to $machineName"
        $RD = (Get-WMIObject -class Win32_OperatingSystem -Computername $machineName).SystemDrive
        $RemoteMachineOS = (Get-WmiObject -Computer $machineName -Class Win32_OperatingSystem).caption
        if($RemoteMachineOS -match 'Windows Server 2012'){
            $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS"
        }elseif($RemoteMachineOS -match 'Windows Server 2016'){
            $DSC_TARGET = "Program Files\WindowsPowerShell\Modules\ArcGIS\$Version"
        }

        $RemoteSystemDrive = $RD.Substring(0,$RD.Length-1)
        if(Test-Path "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET"){
            Remove-Item "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET" -Force -ErrorAction Ignore -Recurse
        }
        Copy-Item $ModuleSourcePath -Destination "\\$machineName\$RemoteSystemDrive$\$DSC_TARGET" -Recurse -Force
    }
}

```