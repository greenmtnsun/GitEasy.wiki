# Private-Get-GEBranchName

## Summary

Return the active working area name for the repository.

## Description

Tries git branch --show-current, falling back to git symbolic-ref --short HEAD. Throws when the repository is in a detached state.

## Internal Usage

Called by:

Public commands:
- `Test-Login` in `Public\Test-Login.ps1`

Private helpers:
- `Get-GECodeChange` in `Private\Get-GECodeChange.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GEBranchName -Path $root
Get-GEBranchName -Path $root
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Test-Login|Public-Test-Login]]

## Source File

`Private\Get-GEBranchName.ps1` (lines 1-34)

## Source

```powershell
function Get-GEBranchName {
    <#
    .SYNOPSIS
    Return the active working area name for the repository.

    .DESCRIPTION
    Tries git branch --show-current, falling back to git symbolic-ref --short HEAD. Throws when the repository is in a detached state.

    .PARAMETER Path
    The folder to query. Defaults to the current location.

    .EXAMPLE
    $branch = Get-GEBranchName

    .NOTES
    Internal. Read-only.

    .LINK
    Find-CodeChange
    #>
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    $root = Get-GERepoRoot -Path $Path
    $r = Invoke-GEGit -ArgumentList @('branch', '--show-current') -WorkingDirectory $root -AllowFailure
    $branch = $r.Output | Select-Object -First 1
    if ([string]::IsNullOrWhiteSpace($branch)) {
        $r = Invoke-GEGit -ArgumentList @('symbolic-ref', '--short', 'HEAD') -WorkingDirectory $root -AllowFailure
        $branch = $r.Output | Select-Object -First 1
    }
    if ([string]::IsNullOrWhiteSpace($branch)) {
        throw 'Unable to determine current branch. Repository may be detached or corrupt.'
    }
    $branch
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
