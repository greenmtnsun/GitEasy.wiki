# Clear-Junk

## Summary

Removes common temporary, generated, or junk files before saving work.

## Description

`Clear-Junk` is the GitEasy cleanup command. It is intended to remove obvious temporary artifacts before a repository state check or save.

Use it when build outputs, backup files, editor leftovers, or other clutter make the repository status harder to read.

## When to Use

- Before `Find-CodeChange` when a repo contains obvious junk files.
- Before `Save-Work` when generated clutter should not be committed.
- After test runs or tool runs that create temporary files.

## Syntax

```powershell
Clear-Junk
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Clear-Junk
```

### Example 2

```powershell
Clear-Junk; Find-CodeChange
```

### Example 3

```powershell
Set-Location C:\Sysadmin\Scripts\GitEasyV2; Clear-Junk; Find-CodeChange
```

## Safety Notes

- Cleanup should be conservative and should not delete source files.
- Run `Find-CodeChange` after cleanup to confirm what remains.
- If the command removes anything unexpected, stop and inspect before saving work.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Public\Clear-Junk.ps1`

## Source

```powershell
function Clear-Junk {
    [CmdletBinding()]
    param()
    throw 'Clear-Junk exists as part of the classic GitEasy public API, but its V2 engine implementation is not wired yet.'
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
