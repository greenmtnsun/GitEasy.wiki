# Private-Get-GEConflictFiles

## Summary

`Get-GEConflictFiles` is an internal GitEasy helper.

## Description

Returns ConflictFiles from the active repository.

## Internal Usage

Called by:

Private helpers:
- `Assert-GESafeSave` in `Private\Assert-GESafeSave.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |
| `LogPath` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GEConflictFiles -Path $root -LogPath $LogPath
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

No public command calls this helper directly. It is reached through other helpers.

## Source File

`Private\Get-GEConflictFiles.ps1` (lines 1-13)

## Source

```powershell
function Get-GEConflictFiles {
    [CmdletBinding()]
    param(
        [string]$Path = (Get-Location).Path,
        [string]$LogPath = ''
    )

    $root = Get-GERepoRoot -Path $Path

    $r = Invoke-GEGit -ArgumentList @('diff', '--name-only', '--diff-filter=U') -WorkingDirectory $root -LogPath $LogPath -AllowFailure

    @($r.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
