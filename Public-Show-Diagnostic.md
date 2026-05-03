# Show-Diagnostic

## Summary

Open or list the diagnostic log files written by GitEasy.

## Description

Every GitEasy command writes a small log file describing exactly what happened during that run. Show-Diagnostic gives you a friendly way to find and open those logs without knowing where they live.

    With no parameters, Show-Diagnostic opens the most recent log in the default editor. With -List, it prints a table of recent logs with timestamps and sizes. With -All, it opens the logs folder in Explorer.

## When to Use

- After a GitEasy command failed and you want to see what really happened.
- When sending diagnostic information to someone helping you troubleshoot.
- When verifying that a recent command did what you expected.
- When inspecting the log folder directly (with `-All`).

## Syntax

```powershell
Show-Diagnostic [-List] [-All] [-Count <Int32>] [-LogPath <String>]
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `List` | `SwitchParameter` | no | Print a table of recent logs. Use with -Count to control how many. |
| `All` | `SwitchParameter` | no | Open the logs folder in Explorer. |
| `Count` | `Int32` | no | With -List, the maximum number of log entries to print. Defaults to 10. |
| `LogPath` | `String` | no | Override the directory to look in. Defaults to %LOCALAPPDATA%\GitEasy\Logs and can be overridden site-wide through the GITEASY_LOG_PATH environment variable. |

## Examples

### Example 1

```powershell
Show-Diagnostic
```

### Example 2

```powershell
Show-Diagnostic -List
```

### Example 3

```powershell
Show-Diagnostic -List -Count 5
```

### Example 4

```powershell
Show-Diagnostic -All
```

## Safety Notes

Logs older than 30 days are automatically pruned each time a new log is written. To send a log to a colleague, attach the file directly - it is self-contained.

## Related Commands

- [[Save-Work|Public-Save-Work]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Show-Diagnostic.ps1` (lines 1-99)

## Source

```powershell
function Show-Diagnostic {
    <#
    .SYNOPSIS
    Open or list the diagnostic log files written by GitEasy.

    .DESCRIPTION
    Every GitEasy command writes a small log file describing exactly what happened during that run. Show-Diagnostic gives you a friendly way to find and open those logs without knowing where they live.

    With no parameters, Show-Diagnostic opens the most recent log in the default editor. With -List, it prints a table of recent logs with timestamps and sizes. With -All, it opens the logs folder in Explorer.

    .PARAMETER List
    Print a table of recent logs. Use with -Count to control how many.

    .PARAMETER All
    Open the logs folder in Explorer.

    .PARAMETER Count
    With -List, the maximum number of log entries to print. Defaults to 10.

    .PARAMETER LogPath
    Override the directory to look in. Defaults to %LOCALAPPDATA%\GitEasy\Logs and can be overridden site-wide through the GITEASY_LOG_PATH environment variable.

    .EXAMPLE
    Show-Diagnostic

    .EXAMPLE
    Show-Diagnostic -List

    .EXAMPLE
    Show-Diagnostic -List -Count 5

    .EXAMPLE
    Show-Diagnostic -All

    .NOTES
    Logs older than 30 days are automatically pruned each time a new log is written. To send a log to a colleague, attach the file directly - it is self-contained.

    .LINK
    Save-Work

    .LINK
    Test-Login
    #>
    [CmdletBinding(DefaultParameterSetName = 'Open')]
    param(
        [Parameter(ParameterSetName = 'List')]
        [switch]$List,

        [Parameter(ParameterSetName = 'All')]
        [switch]$All,

        [Parameter(ParameterSetName = 'List')]
        [int]$Count = 10,

        [Parameter()]
        [string]$LogPath
    )

    $logDirectory = Get-GELogPath -OverridePath $LogPath

    if (-not (Test-Path -LiteralPath $logDirectory -PathType Container)) {
        Write-Host "No diagnostic logs yet. Folder will be created on first failure: $logDirectory"
        return
    }

    if ($All) {
        Start-Process -FilePath 'explorer.exe' -ArgumentList $logDirectory
        return
    }

    $allLogs = @(
        Get-ChildItem -LiteralPath $logDirectory -Filter '*.log' -File -ErrorAction SilentlyContinue |
            Sort-Object LastWriteTime -Descending
    )

    if ($allLogs.Count -eq 0) {
        Write-Host "No diagnostic logs found in $logDirectory."
        return
    }

    if ($List) {
        $top = $allLogs | Select-Object -First $Count

        $rows = foreach ($log in $top) {
            [PSCustomObject]@{
                Name        = $log.Name
                LastWritten = $log.LastWriteTime.ToString('yyyy-MM-dd HH:mm:ss')
                SizeKB      = [math]::Round($log.Length / 1KB, 2)
            }
        }

        return $rows
    }

    $mostRecent = $allLogs | Select-Object -First 1
    Write-Host "Opening: $($mostRecent.FullName)"

    Start-Process -FilePath $mostRecent.FullName
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: 8a8b7fe307a8acf53bbff41000f480472b417ec7a2afbeb1ba37b3f743a03675 -->
<!-- ge-module-version: 1.0.0 -->
