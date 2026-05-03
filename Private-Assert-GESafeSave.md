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

`Private\Assert-GESafeSave.ps1` (lines 1-67)

## Source

```powershell
function Assert-GESafeSave {
    [CmdletBinding()]
    param(
        [string]$Path = (Get-Location).Path,

        [string]$LogPath = ''
    )

    try {
        $rootResult = Invoke-GEGit -ArgumentList @('rev-parse', '--show-toplevel') -WorkingDirectory $Path -LogPath $LogPath
    }
    catch {
        throw 'This folder is not inside a saveable workspace. Move into your project folder first.'
    }

    $root = $rootResult.Output | Select-Object -First 1

    if ([string]::IsNullOrWhiteSpace($root)) {
        throw 'This folder is not inside a saveable workspace. Move into your project folder first.'
    }

    $gitDirResult = Invoke-GEGit -ArgumentList @('rev-parse', '--git-dir') -WorkingDirectory $root -LogPath $LogPath -AllowFailure

    if ($gitDirResult.ExitCode -eq 0) {
        $gitDir = $gitDirResult.Output | Select-Object -First 1

        if (-not [System.IO.Path]::IsPathRooted($gitDir)) {
            $gitDir = Join-Path $root $gitDir
        }

        $busyChecks = @(
            @{ Name = 'merge';       File = 'MERGE_HEAD' },
            @{ Name = 'cherry-pick'; File = 'CHERRY_PICK_HEAD' },
            @{ Name = 'revert';      File = 'REVERT_HEAD' },
            @{ Name = 'bisect';      File = 'BISECT_START' },
            @{ Name = 'rebase';      File = 'rebase-merge' },
            @{ Name = 'rebase';      File = 'rebase-apply' }
        )

        $foundOps = @()
        foreach ($check in $busyChecks) {
            if (Test-Path -LiteralPath (Join-Path $gitDir $check.File)) {
                $foundOps += $check.Name
            }
        }

        if ($foundOps.Count -gt 0) {
            $opList = (@($foundOps | Select-Object -Unique) -join ', ')
            throw "Cannot save right now. A $opList is in progress. Finish or cancel that first."
        }
    }

    $conflictResult = Invoke-GEGit -ArgumentList @('diff', '--name-only', '--diff-filter=U') -WorkingDirectory $root -LogPath $LogPath -AllowFailure

    if ($conflictResult.ExitCode -ne 0) {
        throw 'Could not check the workspace for conflicts.'
    }

    $conflicts = @($conflictResult.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })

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
