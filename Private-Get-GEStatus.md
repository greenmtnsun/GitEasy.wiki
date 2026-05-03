# Private-Get-GEStatus

## Summary

`Get-GEStatus` is an internal GitEasy helper.

## Description

Returns Status from the active repository.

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

`Private\Get-GEStatus.ps1` (lines 1-8)

## Source

```powershell
function Get-GEStatus {
    [CmdletBinding()]
    param([string]$Path = (Get-Location).Path)
    $root = Get-GERepoRoot -Path $Path
    $r = Invoke-GEGit -ArgumentList @('status', '--porcelain=v1') -WorkingDirectory $root
    $lines = @($r.Output | Where-Object { -not [string]::IsNullOrWhiteSpace($_) })
    [PSCustomObject]@{ Root = $root; Lines = $lines; IsClean = ($lines.Count -eq 0); Count = $lines.Count }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
