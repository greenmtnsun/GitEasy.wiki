# Private-Start-GELogSession

## Summary

Create a per-invocation diagnostic log file and return its path.

## Description

Writes the header (time, command, repository, working area, PowerShell version, GitEasy version) to a new file under the resolved log directory and returns a session object whose Path property points at the file. Prunes logs older than RetentionDays before writing the new one. Filename uses millisecond-precision UTC timestamp to avoid collisions when commands fire rapidly.

## Internal Usage

Called by:

Public commands:
- `Clear-Junk` in `Public\Clear-Junk.ps1`
- `New-Release` in `Public\New-Release.ps1`
- `New-WorkBranch` in `Public\New-WorkBranch.ps1`
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Restore-File` in `Public\Restore-File.ps1`
- `Save-Work` in `Public\Save-Work.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`
- `Switch-Work` in `Public\Switch-Work.ps1`
- `Undo-Changes` in `Public\Undo-Changes.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Command` | `String` | yes |
| `Repository` | `String` | no |
| `Branch` | `String` | no |
| `LogPath` | `String` | no |
| `RetentionDays` | `Int32` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Start-GELogSession -Command 'Clear-Junk' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'New-Release' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'New-WorkBranch' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'Reset-Login' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'Restore-File' -Repository ([string]$repoRoot) -LogPath $LogPath
```

## Safety Notes

- Creates the log directory on first use.
- Prunes logs older than the retention threshold before writing.

## Related Public Commands

- [[Clear-Junk|Public-Clear-Junk]]
- [[New-Release|Public-New-Release]]
- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Reset-Login|Public-Reset-Login]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]
- [[Switch-Work|Public-Switch-Work]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Private\Start-GELogSession.ps1` (lines 1-95)

## Source

```powershell
function Start-GELogSession {
    <#
    .SYNOPSIS
    Create a per-invocation diagnostic log file and return its path.

    .DESCRIPTION
    Writes the header (time, command, repository, working area, PowerShell version, GitEasy version) to a new file under the resolved log directory and returns a session object whose Path property points at the file. Prunes logs older than RetentionDays before writing the new one. Filename uses millisecond-precision UTC timestamp to avoid collisions when commands fire rapidly.

    .PARAMETER Command
    The friendly name of the public command (used in the filename and header).

    .PARAMETER Repository
    Optional repository path to record in the header.

    .PARAMETER Branch
    Optional working-area name to record in the header.

    .PARAMETER LogPath
    Explicit log directory override. See Get-GELogPath for resolution order.

    .PARAMETER RetentionDays
    Logs older than this many days are removed before writing. Defaults to 30.

    .EXAMPLE
    $session = Start-GELogSession -Command 'Save-Work' -Repository $root -Branch $branch

    .NOTES
    Internal. Touches the log directory.

    .LINK
    Add-GELogStep

    .LINK
    Complete-GELogSession

    .LINK
    Show-Diagnostic
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Command,

        [string]$Repository = '',

        [string]$Branch = '',

        [string]$LogPath,

        [int]$RetentionDays = 30
    )

    $logDirectory = Get-GELogPath -OverridePath $LogPath

    if (-not (Test-Path -LiteralPath $logDirectory -PathType Container)) {
        New-Item -Path $logDirectory -ItemType Directory -Force | Out-Null
    }

    Remove-GEOldLog -Directory $logDirectory -RetentionDays $RetentionDays -ErrorAction SilentlyContinue

    $stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMddTHHmmssfffZ')
    $fileName = "$Command-$stamp.log"
    $filePath = Join-Path $logDirectory $fileName

    $moduleVersion = ''
    $module = Get-Module GitEasy | Select-Object -First 1
    if ($module) {
        $moduleVersion = $module.Version.ToString()
    }

    $headerLines = @(
        "GitEasy $Command session",
        ('=' * 60),
        "Time UTC:    $((Get-Date).ToUniversalTime().ToString('o'))",
        "Command:     $Command",
        "Repository:  $Repository",
        "Branch:      $Branch",
        "PowerShell:  $($PSVersionTable.PSVersion)",
        "GitEasy:     $moduleVersion",
        ''
    )

    [System.IO.File]::WriteAllLines(
        $filePath,
        $headerLines,
        [System.Text.UTF8Encoding]::new($false)
    )

    return [PSCustomObject]@{
        Path     = $filePath
        Command  = $Command
        Started  = (Get-Date).ToUniversalTime()
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
