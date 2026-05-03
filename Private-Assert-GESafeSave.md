# Private-Assert-GESafeSave

## Summary

`Assert-GESafeSave` is an internal GitEasy helper.

## Description

Throws if the safe-save precondition for SafeSave is not met.

## Internal Usage

Called by:

Public commands:
- `Save-Work` in `Public\Save-Work.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |
| `LogPath` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
```

## Safety Notes

- Throws a plain-English message when the precondition is not met.
- Does not modify the repository.

## Related Public Commands

- [[Save-Work|Public-Save-Work]]

## Source File

`Private\Assert-GESafeSave.ps1` (lines 1-34)

## Source

```powershell
function Assert-GESafeSave {
    [CmdletBinding()]
    param(
        [string]$Path = (Get-Location).Path,
        [string]$LogPath = ''
    )

    try {
        $root = Get-GERepoRoot -Path $Path
    }
    catch {
        throw 'This folder is not inside a saveable workspace. Move into your project folder first.'
    }

    if ([string]::IsNullOrWhiteSpace($root)) {
        throw 'This folder is not inside a saveable workspace. Move into your project folder first.'
    }

    $busy = Test-GERepositoryBusy -Path $root -LogPath $LogPath

    if ($busy.IsBusy) {
        $opList = ($busy.Operations -join ', ')
        throw "Cannot save right now. A $opList is in progress. Finish or cancel that first."
    }

    $conflicts = @(Get-GEConflictFiles -Path $root -LogPath $LogPath)

    if ($conflicts.Count -gt 0) {
        $list = ($conflicts -join ', ')
        throw "Cannot save while there are unfinished conflicts. Resolve these files first: $list"
    }

    return $true
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
