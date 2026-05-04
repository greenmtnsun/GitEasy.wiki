# Private-Invoke-GEGit

## Summary

Run a Git command and return its exit code and output as separate stdout and stderr arrays.

## Description

Invoke-GEGit is the engine's single point of contact with Git. It captures stdout and stderr separately so that warnings (for example, LF/CRLF notices) do not poison parsed output. By default it throws when Git exits non-zero; -AllowFailure suppresses that and returns the result for the caller to inspect. Pass -LogPath to append a per-step record (command, exit code, stdout, stderr) to a diagnostic log file.

## Internal Usage

Called by:

Public commands:
- `Clear-Junk` in `Public\Clear-Junk.ps1`
- `Get-VaultStatus` in `Public\Get-VaultStatus.ps1`
- `New-Release` in `Public\New-Release.ps1`
- `New-WorkBranch` in `Public\New-WorkBranch.ps1`
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Restore-File` in `Public\Restore-File.ps1`
- `Save-Work` in `Public\Save-Work.ps1`
- `Search-History` in `Public\Search-History.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`
- `Set-Vault` in `Public\Set-Vault.ps1`
- `Show-History` in `Public\Show-History.ps1`
- `Show-Releases` in `Public\Show-Releases.ps1`
- `Switch-Work` in `Public\Switch-Work.ps1`
- `Test-Login` in `Public\Test-Login.ps1`
- `Undo-Changes` in `Public\Undo-Changes.ps1`

Private helpers:
- `Get-GEBranchName` in `Private\Get-GEBranchName.ps1`
- `Get-GECodeChange` in `Private\Get-GECodeChange.ps1`
- `Get-GEConflictFiles` in `Private\Get-GEConflictFiles.ps1`
- `Get-GEHistory` in `Private\Get-GEHistory.ps1`
- `Get-GERemoteSummary` in `Private\Get-GERemoteSummary.ps1`
- `Get-GERemoteUrl` in `Private\Get-GERemoteUrl.ps1`
- `Get-GERepoRoot` in `Private\Get-GERepoRoot.ps1`
- `Test-GERepositoryBusy` in `Private\Test-GERepositoryBusy.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `ArgumentList` | `String[]` | yes |
| `WorkingDirectory` | `String` | no |
| `AllowFailure` | `SwitchParameter` | no |
| `LogPath` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Invoke-GEGit -ArgumentList @('branch', '--show-current') -WorkingDirectory $root -AllowFailure
Invoke-GEGit -ArgumentList @('symbolic-ref', '--short', 'HEAD') -WorkingDirectory $root -AllowFailure
Invoke-GEGit -ArgumentList @('status', '--short', '--untracked-files=normal') -WorkingDirectory $root -AllowFailure
Invoke-GEGit -ArgumentList @('diff', '--stat') -WorkingDirectory $root -AllowFailure
Invoke-GEGit -ArgumentList @('diff', '--cached', '--stat') -WorkingDirectory $root -AllowFailure
```

## Safety Notes

- Runs Git directly.
- Captures stdout and stderr separately so warnings do not poison parsed output.
- Optional -LogPath appends each step to a diagnostic log.

## Related Public Commands

- [[Clear-Junk|Public-Clear-Junk]]
- [[Get-VaultStatus|Public-Get-VaultStatus]]
- [[New-Release|Public-New-Release]]
- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Reset-Login|Public-Reset-Login]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]
- [[Search-History|Public-Search-History]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]
- [[Set-Vault|Public-Set-Vault]]
- [[Show-History|Public-Show-History]]
- [[Show-Releases|Public-Show-Releases]]
- [[Switch-Work|Public-Switch-Work]]
- [[Test-Login|Public-Test-Login]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Private\Invoke-GEGit.ps1` (lines 1-106)

## Source

```powershell
function Invoke-GEGit {
    <#
    .SYNOPSIS
    Run a Git command and return its exit code and output as separate stdout and stderr arrays.

    .DESCRIPTION
    Invoke-GEGit is the engine's single point of contact with Git. It captures stdout and stderr separately so that warnings (for example, LF/CRLF notices) do not poison parsed output. By default it throws when Git exits non-zero; -AllowFailure suppresses that and returns the result for the caller to inspect.

    Pass -LogPath to append a per-step record (command, exit code, stdout, stderr) to a diagnostic log file.

    .PARAMETER ArgumentList
    The Git command and its arguments, as a string array.

    .PARAMETER WorkingDirectory
    Where to run the command. Defaults to the current location.

    .PARAMETER AllowFailure
    Return the result instead of throwing when the exit code is non-zero.

    .PARAMETER LogPath
    Optional path to a diagnostic log file. When set, every call appends a step record.

    .EXAMPLE
    $r = Invoke-GEGit -ArgumentList @('rev-parse', '--show-toplevel')

    .EXAMPLE
    $r = Invoke-GEGit -ArgumentList @('push') -WorkingDirectory $root -LogPath $session.Path

    .NOTES
    Internal. Public commands route every Git call through this helper.

    .LINK
    Save-Work
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string[]]$ArgumentList,

        [string]$WorkingDirectory = (Get-Location).Path,

        [switch]$AllowFailure,

        [string]$LogPath = ''
    )

    $previousLocation = Get-Location

    try {
        Set-Location -LiteralPath $WorkingDirectory

        $previousActionPreference = $ErrorActionPreference
        $ErrorActionPreference = 'Continue'

        $merged = & git @ArgumentList 2>&1
        $exitCode = $LASTEXITCODE

        $ErrorActionPreference = $previousActionPreference
    }
    finally {
        $ErrorActionPreference = 'Stop'
        Set-Location -LiteralPath $previousLocation
    }

    $stdoutLines = New-Object System.Collections.Generic.List[string]
    $stderrLines = New-Object System.Collections.Generic.List[string]

    foreach ($entry in @($merged)) {
        if ($null -eq $entry) { continue }

        if ($entry -is [System.Management.Automation.ErrorRecord]) {
            $stderrLines.Add($entry.ToString())
        }
        else {
            $stdoutLines.Add($entry.ToString())
        }
    }

    if (-not [string]::IsNullOrWhiteSpace($LogPath)) {
        $stepText = 'git ' + ($ArgumentList -join ' ')

        $logLines = New-Object System.Collections.Generic.List[string]
        foreach ($line in $stdoutLines) {
            $logLines.Add($line)
        }
        foreach ($line in $stderrLines) {
            $logLines.Add('[stderr] ' + $line)
        }

        Add-GELogStep -Path $LogPath -Step $stepText -ExitCode $exitCode -Output $logLines
    }

    if (($exitCode -ne 0) -and (-not $AllowFailure)) {
        $combined = New-Object System.Collections.Generic.List[string]
        foreach ($line in $stdoutLines) { $combined.Add($line) }
        foreach ($line in $stderrLines) { $combined.Add($line) }

        throw ("git " + ($ArgumentList -join ' ') + " exited with code $exitCode" + [Environment]::NewLine + ($combined -join [Environment]::NewLine))
    }

    [PSCustomObject]@{
        ExitCode = $exitCode
        Output   = @($stdoutLines)
        Stderr   = @($stderrLines)
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
