# Restore-File

## Summary

Restore a single file to its last saved state without touching anything else.

## Description

Restore-File is the targeted GitEasy restore. When wired up, it will reset one file to its last saved version while leaving every other local change alone.

    Restore-File is part of the classic GitEasy public API but its V2 engine is not wired yet.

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
Restore-File -Path README.md
```

### Example 2

```powershell
Find-CodeChange; Restore-File -Path Public\Save-Work.ps1; Find-CodeChange
```

## Safety Notes

When implemented, Restore-File will run a state check, will refuse to discard work without confirmation, and will report what was changed.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Undo-Changes|Public-Undo-Changes]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Restore-File.ps1` (lines 1-32)

## Source

```powershell
function Restore-File {
    <#
    .SYNOPSIS
    Restore a single file to its last saved state without touching anything else.

    .DESCRIPTION
    Restore-File is the targeted GitEasy restore. When wired up, it will reset one file to its last saved version while leaving every other local change alone.

    Restore-File is part of the classic GitEasy public API but its V2 engine is not wired yet.

    .EXAMPLE
    Restore-File -Path README.md

    .EXAMPLE
    Find-CodeChange; Restore-File -Path Public\Save-Work.ps1; Find-CodeChange

    .NOTES
    When implemented, Restore-File will run a state check, will refuse to discard work without confirmation, and will report what was changed.

    .LINK
    Find-CodeChange

    .LINK
    Undo-Changes

    .LINK
    Save-Work
    #>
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

<!-- ge-source-sha256: 1cdaa067928371469bd1b1f08c99ef3d2bcc6d2758f000a78a63ff79dc8e1dd2 -->
<!-- ge-module-version: 0.9.0 -->
