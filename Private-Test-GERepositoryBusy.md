# Private-Test-GERepositoryBusy

## Summary

`Test-GERepositoryBusy` is an internal GitEasy helper.

## Description

Reports whether RepositoryBusy applies to the active repository.

## Internal Usage

No other GitEasy code calls this helper directly. It may be called from tests or interactively only.
## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |

## Internal Examples

No live call sites in the current source tree.

## Safety Notes

- Read-only check.
- Returns a boolean or structured object; does not modify the repository.

## Related Public Commands

No public command calls this helper directly. It is reached through other helpers.

## Source File

`Private\Test-GERepositoryBusy.ps1` (lines 1-25)

## Source

```powershell
function Test-GERepositoryBusy {
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    $root = Get-GERepoRoot -Path $Path
    $gitDirResult = Invoke-GEGit -ArgumentList @('rev-parse', '--git-dir') -WorkingDirectory $root
    $gitDir = $gitDirResult.Output | Select-Object -First 1
    if (-not [System.IO.Path]::IsPathRooted($gitDir)) {
        $gitDir = Join-Path $root $gitDir
    }
    $checks = @(
        @{ Name = 'merge'; Path = 'MERGE_HEAD' }
        @{ Name = 'cherry-pick'; Path = 'CHERRY_PICK_HEAD' }
        @{ Name = 'revert'; Path = 'REVERT_HEAD' }
        @{ Name = 'bisect'; Path = 'BISECT_START' }
        @{ Name = 'rebase'; Path = 'rebase-merge' }
        @{ Name = 'rebase'; Path = 'rebase-apply' }
    )
    $found = @()
    foreach ($check in $checks) {
        if (Test-Path -LiteralPath (Join-Path $gitDir $check.Path)) {
            $found += $check.Name
        }
    }
    [PSCustomObject]@{ IsBusy = ($found.Count -gt 0); Operations = @($found | Select-Object -Unique) }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
