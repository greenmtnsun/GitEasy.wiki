# Private-Get-GEConflictFiles

## Summary

`Get-GEConflictFiles` is an internal GitEasy helper.

## Description

Returns ConflictFiles from the active repository.

## Internal Usage

No other GitEasy code calls this helper directly. It may be called from tests or interactively only.
## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |

## Internal Examples

No live call sites in the current source tree.

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

No public command calls this helper directly. It is reached through other helpers.

## Source File

`Private\Get-GEConflictFiles.ps1` (lines 1-7)

## Source

```powershell
function Get-GEConflictFiles {
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    $root = Get-GERepoRoot -Path $Path
    $r = Invoke-GEGit -ArgumentList @('diff', '--name-only', '--diff-filter=U') -WorkingDirectory $root -AllowFailure
    @($r.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
