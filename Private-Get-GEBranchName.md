# Private-Get-GEBranchName

## Summary

`Get-GEBranchName` is an internal GitEasy helper.

## Description

Returns BranchName from the active repository.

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

`Private\Get-GEBranchName.ps1` (lines 1-15)

## Source

```powershell
function Get-GEBranchName {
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
