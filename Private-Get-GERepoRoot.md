# Private-Get-GERepoRoot

## Summary

Return the absolute path to the root of the active Git repository.

## Description

Wraps git rev-parse --show-toplevel. Throws when the path is not inside a repository.

## Internal Usage

Called by:

Public commands:
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Search-History` in `Public\Search-History.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`
- `Set-Vault` in `Public\Set-Vault.ps1`
- `Show-History` in `Public\Show-History.ps1`
- `Show-Releases` in `Public\Show-Releases.ps1`
- `Show-Remote` in `Public\Show-Remote.ps1`
- `Test-Login` in `Public\Test-Login.ps1`

Private helpers:
- `Assert-GESafeSave` in `Private\Assert-GESafeSave.ps1`
- `Get-GEBranchName` in `Private\Get-GEBranchName.ps1`
- `Get-GECodeChange` in `Private\Get-GECodeChange.ps1`
- `Get-GEConflictFiles` in `Private\Get-GEConflictFiles.ps1`
- `Get-GEHistory` in `Private\Get-GEHistory.ps1`
- `Get-GERemoteSummary` in `Private\Get-GERemoteSummary.ps1`
- `Get-GERemoteUrl` in `Private\Get-GERemoteUrl.ps1`
- `Test-GERepositoryBusy` in `Private\Test-GERepositoryBusy.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GERepoRoot -Path $Path
Get-GERepoRoot -Path $Path
Get-GERepoRoot -Path $Path
Get-GERepoRoot -Path $Path
Get-GERepoRoot -Path $Path
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Reset-Login|Public-Reset-Login]]
- [[Search-History|Public-Search-History]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]
- [[Set-Vault|Public-Set-Vault]]
- [[Show-History|Public-Show-History]]
- [[Show-Releases|Public-Show-Releases]]
- [[Show-Remote|Public-Show-Remote]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Private\Get-GERepoRoot.ps1` (lines 1-31)

## Source

```powershell
function Get-GERepoRoot {
    <#
    .SYNOPSIS
    Return the absolute path to the root of the active Git repository.

    .DESCRIPTION
    Wraps git rev-parse --show-toplevel. Throws when the path is not inside a repository.

    .PARAMETER Path
    The folder to query. Defaults to the current location.

    .EXAMPLE
    $root = Get-GERepoRoot

    .NOTES
    Internal. Read-only. Many other GitEasy helpers depend on this.

    .LINK
    Find-CodeChange

    .LINK
    Save-Work
    #>
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    Test-GEGitInstalled | Out-Null
    $r = Invoke-GEGit -ArgumentList @('rev-parse', '--show-toplevel') -WorkingDirectory $Path
    $root = $r.Output | Select-Object -First 1
    if ([string]::IsNullOrWhiteSpace($root)) { throw 'Not inside a Git repository.' }
    $root
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
