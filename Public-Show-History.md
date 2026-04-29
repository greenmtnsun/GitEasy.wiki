# Show-History

## Summary

Shows recent commit history in a readable GitEasy format.

## Description

`Show-History` displays recent commits with hash, date, author, and message.

Use it to confirm that `Save-Work` created the expected commit and to inspect recent project activity.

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

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `Count` | `Int32` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Show-History
```

### Example 2

```powershell
Show-History -Count 5
```

### Example 3

```powershell
Show-History -Count 10
```

### Example 4

```powershell
Set-Location C:\Sysadmin\Scripts\GitEasyV2; Show-History -Count 5
```

## Safety Notes

- Use a small `-Count` for readable output.
- A commit in history may still be local only if the branch is ahead of upstream.

## Related Commands

- [[Save-Work|Public-Save-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Show-History.ps1`

## Source

```powershell
function Show-History {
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
