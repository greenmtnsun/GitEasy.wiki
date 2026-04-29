# Switch-Work

## Summary

Switches to another existing work branch.

## Description

`Switch-Work` is the GitEasy-first way to move between branches.

It should protect against switching away from unsaved work unless the current repository state is safe.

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
Switch-Work -Name 'main'
```

### Example 2

```powershell
Switch-Work -Name 'giteasy-v2-refresh'
```

### Example 3

```powershell
Find-CodeChange; Switch-Work -Name main
```

## Safety Notes

- Run `Find-CodeChange` first if you are unsure whether local work is saved.
- Do not switch branches in the middle of unresolved conflicts.
- If a branch switch fails, inspect the repository state before retrying.

## Related Commands

- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Switch-Work.ps1`

## Source

```powershell
function Switch-Work {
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
