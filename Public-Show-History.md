# Show-History

## Summary

Show recent saved points in a readable form.

## Description

Show-History returns the most recent saved points (commits) for the active project folder, with the short identifier, date, author, and message for each. Run it after Save-Work to confirm the saved point was recorded, or any time you want to inspect recent work.

## When to Use

- After `Save-Work`.
- Before opening a pull request.
- When confirming a fix was committed.
- When checking recent work on a branch.

## Syntax

```powershell
Show-History [-Count <Int32>]
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `Count` | `Int32` | no | How many recent saved points to show. Defaults to 20. Validated to the range 1-200 so the output stays readable. |

## Examples

### Example 1

```powershell
Show-History
```

### Example 2

```powershell
Show-History -Count 5
```

## Safety Notes

A saved point in the history may still be local only if your active working area is ahead of the published version. Use Save-Work without -NoPush to publish, or check Find-CodeChange and Show-Remote to see the state.

## Related Commands

- [[Save-Work|Public-Save-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Show-History.ps1` (lines 1-46)

## Source

```powershell
function Show-History {
    <#
    .SYNOPSIS
    Show recent saved points in a readable form.

    .DESCRIPTION
    Show-History returns the most recent saved points (commits) for the active project folder, with the short identifier, date, author, and message for each. Run it after Save-Work to confirm the saved point was recorded, or any time you want to inspect recent work.

    .PARAMETER Count
    How many recent saved points to show. Defaults to 20. Validated to the range 1-200 so the output stays readable.

    .EXAMPLE
    Show-History

    .EXAMPLE
    Show-History -Count 5

    .NOTES
    A saved point in the history may still be local only if your active working area is ahead of the published version. Use Save-Work without -NoPush to publish, or check Find-CodeChange and Show-Remote to see the state.

    .LINK
    Save-Work

    .LINK
    Find-CodeChange

    .LINK
    Show-Remote
    #>
    [CmdletBinding()]
    param(
        [ValidateRange(1, 200)]
        [int]$Count = 20
    )

    $history = @(Get-GEHistory -Count $Count)

    if ($history.Count -eq 0) {
        return [PSCustomObject]@{
            Repository = Get-GERepoRoot
            Message    = 'No commit history found.'
        }
    }

    return $history
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: eeb65f5a0428ab57bafa893ec64c0623045184911ba3caddaa97a9918d7f3490 -->
<!-- ge-module-version: 0.10.0 -->
