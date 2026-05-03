# Find-CodeChange

## Summary

Show a friendly summary of what has changed in your project folder.

## Description

Find-CodeChange is the GitEasy-first replacement for raw git status. It returns a structured object describing the project location, the active working area, whether the folder is clean, and counts of changes broken down by staged, unstaged, and untracked.

    Run it before Save-Work when you want to see what is about to be saved, or any time you want a readable summary of the current state.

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

## Safety Notes

A clean working area does not always mean everything has been published. If Find-CodeChange shows IsClean=True but Save-Work still finds work to publish, that is correct - it means there are saved points that have not been published yet.

## Related Commands

- [[Save-Work|Public-Save-Work]]
- [[Show-History|Public-Show-History]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Find-CodeChange.ps1` (lines 1-33)

## Source

```powershell
function Find-CodeChange {
    <#
    .SYNOPSIS
    Show a friendly summary of what has changed in your project folder.

    .DESCRIPTION
    Find-CodeChange is the GitEasy-first replacement for raw git status. It returns a structured object describing the project location, the active working area, whether the folder is clean, and counts of changes broken down by staged, unstaged, and untracked.

    Run it before Save-Work when you want to see what is about to be saved, or any time you want a readable summary of the current state.

    .EXAMPLE
    Find-CodeChange

    .EXAMPLE
    Set-Location C:\Sysadmin\Scripts\GitEasyV2; Find-CodeChange

    .NOTES
    A clean working area does not always mean everything has been published. If Find-CodeChange shows IsClean=True but Save-Work still finds work to publish, that is correct - it means there are saved points that have not been published yet.

    .LINK
    Save-Work

    .LINK
    Show-History

    .LINK
    Show-Remote
    #>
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

<!-- ge-source-sha256: b74002e37241322bd74562dd78f2830cc5a34e2466b1e8f4a0beab2762e19365 -->
<!-- ge-module-version: 0.10.0 -->
