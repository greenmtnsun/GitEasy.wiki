# Private-Assert-GESafeSave

## Summary

Throw a plain-English exception if it is not safe to save right now.

## Description

Assert-GESafeSave guards Save-Work against three failure modes: not being in a saveable workspace; an unfinished merge / rebase / cherry-pick / revert / bisect being in progress; and unfinished merge conflicts. It uses Test-GERepositoryBusy and Get-GEConflictFiles for those checks so the logic is single-sourced.

## Internal Usage

Called by:

Public commands:
- `Clear-Junk` in `Public\Clear-Junk.ps1`
- `New-Release` in `Public\New-Release.ps1`
- `New-WorkBranch` in `Public\New-WorkBranch.ps1`
- `Restore-File` in `Public\Restore-File.ps1`
- `Save-Work` in `Public\Save-Work.ps1`
- `Switch-Work` in `Public\Switch-Work.ps1`
- `Undo-Changes` in `Public\Undo-Changes.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |
| `LogPath` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
Assert-GESafeSave -Path ([string]$repoRoot) -LogPath $session.Path
```

## Safety Notes

- Throws a plain-English message when the precondition is not met.
- Does not modify the repository.

## Related Public Commands

- [[Clear-Junk|Public-Clear-Junk]]
- [[New-Release|Public-New-Release]]
- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]
- [[Switch-Work|Public-Switch-Work]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Private\Assert-GESafeSave.ps1` (lines 1-62)

## Source

```powershell
function Assert-GESafeSave {
    <#
    .SYNOPSIS
    Throw a plain-English exception if it is not safe to save right now.

    .DESCRIPTION
    Assert-GESafeSave guards Save-Work against three failure modes: not being in a saveable workspace; an unfinished merge / rebase / cherry-pick / revert / bisect being in progress; and unfinished merge conflicts. It uses Test-GERepositoryBusy and Get-GEConflictFiles for those checks so the logic is single-sourced.

    .PARAMETER Path
    The folder to check. Defaults to the current location.

    .PARAMETER LogPath
    Optional diagnostic log path; passed through to inner Git calls.

    .EXAMPLE
    Assert-GESafeSave

    .NOTES
    Internal. Returns $true on success; throws plain-English on every failure.

    .LINK
    Save-Work

    .LINK
    Test-GERepositoryBusy

    .LINK
    Get-GEConflictFiles
    #>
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
