# Private-Start-GELogSession

## Summary

`Start-GELogSession` is an internal GitEasy helper.

## Description

Opens a diagnostic log session.

## Internal Usage

Called by:

Public commands:
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Save-Work` in `Public\Save-Work.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`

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
Start-GELogSession -Command 'Reset-Login' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'Save-Work' -Repository ([string]$repoRoot) -Branch $branch -LogPath $LogPath
Start-GELogSession -Command 'Set-Ssh' -Repository ([string]$repoRoot) -LogPath $LogPath
Start-GELogSession -Command 'Set-Token' -Repository ([string]$repoRoot) -LogPath $LogPath
```

## Safety Notes

- Creates the log directory on first use.
- Prunes logs older than the retention threshold before writing.

## Related Public Commands

- [[Reset-Login|Public-Reset-Login]]
- [[Save-Work|Public-Save-Work]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]

## Source File

`Private\Start-GELogSession.ps1` (lines 1-58)

## Source

```powershell
function Start-GELogSession {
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

    $stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMddTHHmmssZ')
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
