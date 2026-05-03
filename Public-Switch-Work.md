# Switch-Work

## Summary

Switch to another existing working area.

## Description

Switch-Work is the GitEasy-first way to move between working areas. When wired up, it will switch safely - refusing to leave unsaved work behind unless you explicitly allow it.

    Switch-Work is part of the classic GitEasy public API but its V2 engine is not wired yet.

## When to Use

- Moving from one work branch to another.
- Returning to `main`.
- Reviewing a prior task branch.
- Switching between GitEasy development phases.

## Syntax

```powershell
Switch-Work
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Switch-Work -Name main
```

### Example 2

```powershell
Find-CodeChange; Switch-Work -Name giteasy-v2-refresh
```

## Safety Notes

When implemented, Switch-Work will run a state check, refuse to switch with unsaved conflicting changes, and report the result in plain English.

## Related Commands

- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Switch-Work.ps1` (lines 1-32)

## Source

```powershell
function Switch-Work {
    <#
    .SYNOPSIS
    Switch to another existing working area.

    .DESCRIPTION
    Switch-Work is the GitEasy-first way to move between working areas. When wired up, it will switch safely - refusing to leave unsaved work behind unless you explicitly allow it.

    Switch-Work is part of the classic GitEasy public API but its V2 engine is not wired yet.

    .EXAMPLE
    Switch-Work -Name main

    .EXAMPLE
    Find-CodeChange; Switch-Work -Name giteasy-v2-refresh

    .NOTES
    When implemented, Switch-Work will run a state check, refuse to switch with unsaved conflicting changes, and report the result in plain English.

    .LINK
    New-WorkBranch

    .LINK
    Find-CodeChange

    .LINK
    Save-Work
    #>
    [CmdletBinding()]
    param()
    throw 'Switch-Work exists as part of the classic GitEasy public API, but its V2 engine implementation is not wired yet.'
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: d7788c14975944f421028ffd789097f60d077bcfc4e860da05daf655933cd0f2 -->
<!-- ge-module-version: 0.9.0 -->
