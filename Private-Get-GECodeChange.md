# Private-Get-GECodeChange

## Summary

Return a structured summary of the active workspace state.

## Description

Reads git status --short --untracked-files=normal and git diff --stat (both staged and unstaged) and assembles a single object describing the repository, the active working area, whether things are clean, and counts of staged, unstaged, and untracked changes. Find-CodeChange wraps this for the user. The git status call pins --untracked-files=normal so the count is deterministic regardless of the user's git config. With normal mode, an untracked directory shows as one entry (the directory itself), not one per file inside. The returned object carries the PSTypeName 'GitEasy.CodeChange'. The accompanying format file gives it a tidy default table view; pipe to Format-List for the full Status, DiffStat, and StagedDiffStat arrays.

## Internal Usage

Called by:

Public commands:
- `Find-CodeChange` in `Public\Find-CodeChange.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GECodeChange
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Find-CodeChange|Public-Find-CodeChange]]

## Source File

`Private\Get-GECodeChange.ps1` (lines 1-59)

## Source

```powershell
function Get-GECodeChange {
    <#
    .SYNOPSIS
    Return a structured summary of the active workspace state.

    .DESCRIPTION
    Reads git status --short --untracked-files=normal and git diff --stat (both staged and unstaged) and assembles a single object describing the repository, the active working area, whether things are clean, and counts of staged, unstaged, and untracked changes. Find-CodeChange wraps this for the user.

    The git status call pins --untracked-files=normal so the count is deterministic regardless of the user's git config. With normal mode, an untracked directory shows as one entry (the directory itself), not one per file inside.

    The returned object carries the PSTypeName 'GitEasy.CodeChange'. The accompanying format file gives it a tidy default table view; pipe to Format-List for the full Status, DiffStat, and StagedDiffStat arrays.

    .PARAMETER Path
    The folder to query. Defaults to the current location.

    .EXAMPLE
    $state = Get-GECodeChange

    .NOTES
    Internal. Read-only.

    .LINK
    Find-CodeChange
    #>
    [CmdletBinding()]
    param(
        [string]$Path = (Get-Location).Path
    )

    $root = Get-GERepoRoot -Path $Path
    $branch = Get-GEBranchName -Path $root
    $status = Invoke-GEGit -ArgumentList @('status', '--short', '--untracked-files=normal') -WorkingDirectory $root -AllowFailure
    $diff = Invoke-GEGit -ArgumentList @('diff', '--stat') -WorkingDirectory $root -AllowFailure
    $stagedDiff = Invoke-GEGit -ArgumentList @('diff', '--cached', '--stat') -WorkingDirectory $root -AllowFailure

    $statusLines = @($status.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })
    $diffLines = @($diff.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })
    $stagedDiffLines = @($stagedDiff.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })

    $untracked = @($statusLines | Where-Object { $_ -like '??*' })
    $staged = @($statusLines | Where-Object { $_.Length -ge 1 -and $_.Substring(0, 1) -notin @(' ', '?') })
    $unstaged = @($statusLines | Where-Object { $_.Length -ge 2 -and $_.Substring(1, 1) -notin @(' ', '?') })

    $result = [PSCustomObject]@{
        PSTypeName     = 'GitEasy.CodeChange'
        Repository     = $root
        Branch         = $branch
        IsClean        = ($statusLines.Count -eq 0)
        ChangeCount    = $statusLines.Count
        StagedCount    = $staged.Count
        UnstagedCount  = $unstaged.Count
        UntrackedCount = $untracked.Count
        Status         = $statusLines
        DiffStat       = $diffLines
        StagedDiffStat = $stagedDiffLines
    }

    return $result
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
