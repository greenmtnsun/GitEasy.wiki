# Private-Get-GEConflictFiles

## Summary

Return the list of files with unresolved merge conflicts.

## Description

Runs git diff --name-only --diff-filter=U and returns the filenames as a string array. Returns an empty array if there are no conflicts. Stderr is captured separately by Invoke-GEGit so warnings do not appear as filenames.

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

`Private\Get-GEConflictFiles.ps1` (lines 1-36)

## Source

```powershell
function Get-GEConflictFiles {
    <#
    .SYNOPSIS
    Return the list of files with unresolved merge conflicts.

    .DESCRIPTION
    Runs git diff --name-only --diff-filter=U and returns the filenames as a string array. Returns an empty array if there are no conflicts. Stderr is captured separately by Invoke-GEGit so warnings do not appear as filenames.

    .PARAMETER Path
    The folder to check. Defaults to the current location.

    .PARAMETER LogPath
    Optional diagnostic log path.

    .EXAMPLE
    $conflicts = Get-GEConflictFiles
    if ($conflicts.Count -gt 0) { ... }

    .NOTES
    Internal. Read-only.

    .LINK
    Assert-GESafeSave
    #>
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
