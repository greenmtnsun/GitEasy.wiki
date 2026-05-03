# Private-Get-GELogPath

## Summary

Resolve the directory where GitEasy diagnostic logs should be written.

## Description

Resolution order: -OverridePath parameter, then GITEASY_LOG_PATH environment variable, then %LOCALAPPDATA%\GitEasy\Logs.

## Internal Usage

Called by:

Public commands:
- `Show-Diagnostic` in `Public\Show-Diagnostic.ps1`

Private helpers:
- `Start-GELogSession` in `Private\Start-GELogSession.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `OverridePath` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GELogPath -OverridePath $LogPath
Get-GELogPath -OverridePath $LogPath
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Show-Diagnostic|Public-Show-Diagnostic]]

## Source File

`Private\Get-GELogPath.ps1` (lines 1-46)

## Source

```powershell
function Get-GELogPath {
    <#
    .SYNOPSIS
    Resolve the directory where GitEasy diagnostic logs should be written.

    .DESCRIPTION
    Resolution order: -OverridePath parameter, then GITEASY_LOG_PATH environment variable, then %LOCALAPPDATA%\GitEasy\Logs.

    .PARAMETER OverridePath
    Explicit path that wins over both the env var and the default.

    .EXAMPLE
    $dir = Get-GELogPath

    .EXAMPLE
    $dir = Get-GELogPath -OverridePath 'D:\diagnostics'

    .NOTES
    Internal. No I/O.

    .LINK
    Show-Diagnostic

    .LINK
    Start-GELogSession
    #>
    [CmdletBinding()]
    param(
        [string]$OverridePath
    )

    if (-not [string]::IsNullOrWhiteSpace($OverridePath)) {
        return $OverridePath
    }

    if (-not [string]::IsNullOrWhiteSpace($env:GITEASY_LOG_PATH)) {
        return $env:GITEASY_LOG_PATH
    }

    $localAppData = $env:LOCALAPPDATA
    if ([string]::IsNullOrWhiteSpace($localAppData)) {
        $localAppData = Join-Path $env:USERPROFILE 'AppData\Local'
    }

    return (Join-Path $localAppData 'GitEasy\Logs')
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
