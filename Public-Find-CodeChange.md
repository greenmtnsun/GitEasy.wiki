# Find-CodeChange

## Summary

Shows a friendly repository status summary before saving or publishing work.

## Description

`Find-CodeChange` is the GitEasy-first replacement for starting with raw `git status`.

It reports the repository path, branch, clean state, staged count, unstaged count, untracked count, status rows, and diff statistics.

## When to Use

- Before `Save-Work`.
- After Codex, editor, or manual file changes.
- When you want to verify whether a repository is clean.
- When you want a readable summary before deciding what to save.

## Syntax

```powershell
Find-CodeChange
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Find-CodeChange
```

### Example 2

```powershell
Set-Location C:\Sysadmin\Scripts\GitEasyV2; Find-CodeChange
```

### Example 3

```powershell
Set-Location C:\Sysadmin\Scripts\DBCCPROJECT; Find-CodeChange
```

## Safety Notes

- A clean working tree means no local file changes, but it does not always mean the branch is pushed.
- If `git status -sb` shows `[ahead N]`, there are local commits that still need to be published.
- Use `Show-Remote` when you need to verify where a save or push will go.

## Related Commands

- [[Save-Work|Public-Save-Work]]
- [[Show-History|Public-Show-History]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Find-CodeChange.ps1`

## Source

```powershell
function Find-CodeChange {
    [CmdletBinding()]
    param()

    return Get-GECodeChange
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
