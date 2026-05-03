# Private-Get-GEHistory

## Summary

`Get-GEHistory` is an internal GitEasy helper.

## Description

Returns History from the active repository.

## Internal Usage

Called by:

Public commands:
- `Show-History` in `Public\Show-History.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Count` | `Int32` | no |
| `Path` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GEHistory -Count $Count
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Show-History|Public-Show-History]]

## Source File

`Private\Get-GEHistory.ps1` (lines 1-34)

## Source

```powershell
function Get-GEHistory {
    [CmdletBinding()]
    param(
        [ValidateRange(1, 200)]
        [int]$Count = 20,

        [string]$Path = (Get-Location).Path
    )

    $root = Get-GERepoRoot -Path $Path
    $result = Invoke-GEGit -ArgumentList @('log', "--max-count=$Count", '--date=short', '--pretty=format:%h%x09%ad%x09%an%x09%s') -WorkingDirectory $root -AllowFailure

    if ($result.ExitCode -ne 0) {
        return @()
    }

    foreach ($line in @($result.Output)) {
        if ([string]::IsNullOrWhiteSpace($line)) {
            continue
        }

        $parts = @($line -split "`t", 4)

        if ($parts.Count -eq 4) {
            [PSCustomObject]@{
                Repository = $root
                Hash       = $parts[0]
                Date       = $parts[1]
                Author     = $parts[2]
                Message    = $parts[3]
            }
        }
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
