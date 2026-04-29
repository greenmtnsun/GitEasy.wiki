# Restore-File

## Summary

Restores a specific file from Git without undoing unrelated work.

## Description

`Restore-File` is the targeted GitEasy restore command.

Use it when one file should be reverted while other local changes should remain untouched.

## When to Use

- A single file was changed by mistake.
- A generated file should be reset to the repository version.
- You want a targeted rollback instead of a broad undo.

## Syntax

```powershell
Restore-File
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Restore-File -Path 'README.md'
```

### Example 2

```powershell
Restore-File -Path 'Public\Save-Work.ps1'
```

### Example 3

```powershell
Find-CodeChange; Restore-File -Path 'docs\wiki\Home.md'; Find-CodeChange
```

## Safety Notes

- Restoring a file can discard local edits to that file.
- Run `Find-CodeChange` before and after restoring.
- Use `Save-Work` first if the file contains changes you might need later.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Undo-Changes|Public-Undo-Changes]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Restore-File.ps1`

## Source

```powershell
function Restore-File {
    [CmdletBinding()]
    param()
    throw 'Restore-File exists as part of the classic GitEasy public API, but its V2 engine implementation is not wired yet.'
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
