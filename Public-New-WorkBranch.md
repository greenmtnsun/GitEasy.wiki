# New-WorkBranch

## Summary

Start a new working area for an isolated task, fix, or doc change.

## Description

New-WorkBranch is the GitEasy-first way to start a new working area without learning raw branch creation commands. When wired up, it will create the working area and switch to it in one step.

    New-WorkBranch is part of the classic GitEasy public API but its V2 engine is not wired yet.

## When to Use

- Starting a new feature.
- Starting a bug fix.
- Starting documentation or wiki work.
- Separating experimental work from the main branch.

## Syntax

```powershell
New-WorkBranch
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
New-WorkBranch -Name fix-readme
```

### Example 2

```powershell
Find-CodeChange; New-WorkBranch -Name docs-refresh
```

## Safety Notes

When implemented, New-WorkBranch will run a Find-CodeChange-style state check first, refuse to switch away from unsaved work, and use plain-English error messages.

## Related Commands

- [[Switch-Work|Public-Switch-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\New-WorkBranch.ps1` (lines 1-32)

## Source

```powershell
function New-WorkBranch {
    <#
    .SYNOPSIS
    Start a new working area for an isolated task, fix, or doc change.

    .DESCRIPTION
    New-WorkBranch is the GitEasy-first way to start a new working area without learning raw branch creation commands. When wired up, it will create the working area and switch to it in one step.

    New-WorkBranch is part of the classic GitEasy public API but its V2 engine is not wired yet.

    .EXAMPLE
    New-WorkBranch -Name fix-readme

    .EXAMPLE
    Find-CodeChange; New-WorkBranch -Name docs-refresh

    .NOTES
    When implemented, New-WorkBranch will run a Find-CodeChange-style state check first, refuse to switch away from unsaved work, and use plain-English error messages.

    .LINK
    Switch-Work

    .LINK
    Find-CodeChange

    .LINK
    Save-Work
    #>
    [CmdletBinding()]
    param()
    throw 'New-WorkBranch exists as part of the classic GitEasy public API, but its V2 engine implementation is not wired yet.'
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: 6728ab62df225de9d391cfae3154caa59f2a1a2d3e54bcebbf1d4606e67371aa -->
<!-- ge-module-version: 0.9.0 -->
