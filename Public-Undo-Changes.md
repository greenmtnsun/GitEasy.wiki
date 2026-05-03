# Undo-Changes

## Summary

Throw away local changes and return the working area to a clean state.

## Description

Undo-Changes is the GitEasy-first way to abandon local edits. When wired up, it will run a state check, prompt for confirmation, and return the working area to the last saved state.

    Undo-Changes is part of the classic GitEasy public API but its V2 engine is not wired yet.

## When to Use

- You want to abandon local edits.
- You want to return to a clean working tree.
- You want a GitEasy-safe undo workflow instead of raw destructive Git commands.

## Syntax

```powershell
Undo-Changes
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Find-CodeChange; Undo-Changes; Find-CodeChange
```

## Safety Notes

When implemented, Undo-Changes will:
    - Run a state check first.
    - Refuse to run unless explicitly confirmed.
    - Suggest a Save-Work -NoPush checkpoint as a safer alternative.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Undo-Changes.ps1` (lines 1-32)

## Source

```powershell
function Undo-Changes {
    <#
    .SYNOPSIS
    Throw away local changes and return the working area to a clean state.

    .DESCRIPTION
    Undo-Changes is the GitEasy-first way to abandon local edits. When wired up, it will run a state check, prompt for confirmation, and return the working area to the last saved state.

    Undo-Changes is part of the classic GitEasy public API but its V2 engine is not wired yet.

    .EXAMPLE
    Find-CodeChange; Undo-Changes; Find-CodeChange

    .NOTES
    When implemented, Undo-Changes will:
    - Run a state check first.
    - Refuse to run unless explicitly confirmed.
    - Suggest a Save-Work -NoPush checkpoint as a safer alternative.

    .LINK
    Find-CodeChange

    .LINK
    Restore-File

    .LINK
    Save-Work
    #>
    [CmdletBinding()]
    param()
    throw 'Undo-Changes exists as part of the classic GitEasy public API, but its V2 engine implementation is not wired yet.'
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: 32c8e9b46f1bb7e44f280cd9b0a209d890a697ffb0aebdf99cf48d22cb486400 -->
<!-- ge-module-version: 0.9.0 -->
