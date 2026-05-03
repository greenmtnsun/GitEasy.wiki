# Private-Get-GEUpstreamBranch

## Summary

`Get-GEUpstreamBranch` is an internal GitEasy helper.

## Description

Returns UpstreamBranch from the active repository.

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

`Private\Get-GEUpstreamBranch.ps1` (lines 1-8)

## Source

```powershell
function Get-GEUpstreamBranch {
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    $root = Get-GERepoRoot -Path $Path
    $r = Invoke-GEGit -ArgumentList @('rev-parse', '--abbrev-ref', '--symbolic-full-name', '@{u}') -WorkingDirectory $root -AllowFailure
    if ($r.ExitCode -ne 0) { return $null }
    $r.Output | Select-Object -First 1
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
