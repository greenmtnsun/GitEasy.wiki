# Undo-Changes

## Summary

Safely backs out local changes through the GitEasy undo workflow.

## Description

`Undo-Changes` is the GitEasy command for abandoning or backing out local work.

Because undo operations can discard edits, the command should fail fast on ambiguity and clearly report what it is changing.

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
Find-CodeChange
```

### Example 2

```powershell
Undo-Changes
```

### Example 3

```powershell
Find-CodeChange; Undo-Changes; Find-CodeChange
```

## Safety Notes

- Always run `Find-CodeChange` before undoing work.
- Do not use this command if there are changes you have not reviewed.
- Use `Save-Work -NoPush` first if you want a local checkpoint before undoing.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\Undo-Changes.ps1`

## Source

```powershell
function Undo-Changes {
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
