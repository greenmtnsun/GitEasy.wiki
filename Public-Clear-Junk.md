# Clear-Junk

## Summary

Remove obvious temporary or generated files before saving work.

## Description

Clear-Junk is the GitEasy cleanup command. When wired up, it will conservatively remove generated outputs, editor leftovers, and similar clutter so Find-CodeChange and Save-Work see a cleaner working area.

    Clear-Junk is part of the classic GitEasy public API but its V2 engine is not wired yet.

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

## Safety Notes

When implemented, Clear-Junk will be conservative: never delete source files, always log what was removed, and always be safely re-runnable.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Public\Clear-Junk.ps1` (lines 1-32)

## Source

```powershell
function Clear-Junk {
    <#
    .SYNOPSIS
    Remove obvious temporary or generated files before saving work.

    .DESCRIPTION
    Clear-Junk is the GitEasy cleanup command. When wired up, it will conservatively remove generated outputs, editor leftovers, and similar clutter so Find-CodeChange and Save-Work see a cleaner working area.

    Clear-Junk is part of the classic GitEasy public API but its V2 engine is not wired yet.

    .EXAMPLE
    Clear-Junk

    .EXAMPLE
    Clear-Junk; Find-CodeChange

    .NOTES
    When implemented, Clear-Junk will be conservative: never delete source files, always log what was removed, and always be safely re-runnable.

    .LINK
    Find-CodeChange

    .LINK
    Save-Work

    .LINK
    Undo-Changes
    #>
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

<!-- ge-source-sha256: b505b5a9d1a698c7d70ffe7354f390dad63f82bf01bba0a8810546a5ce61361e -->
<!-- ge-module-version: 0.9.0 -->
