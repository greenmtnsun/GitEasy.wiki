# New-WorkBranch

## Summary

Creates a new working branch for an isolated task, fix, or documentation change.

## Description

`New-WorkBranch` is the GitEasy-first command for starting new work without remembering raw branch creation commands.

It helps keep mainline work separate from feature, bug fix, documentation, or Codex-generated changes.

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
New-WorkBranch -Name 'fix-save-work-clean-ahead'
```

### Example 2

```powershell
New-WorkBranch -Name 'docs-wiki-refresh'
```

### Example 3

```powershell
Find-CodeChange; New-WorkBranch -Name 'pester-save-work-tests'
```

## Safety Notes

- Run `Find-CodeChange` before creating or switching branches if you may have unsaved work.
- Use short branch names that clearly describe the task.
- Avoid branch names that include secrets, ticket details that should not be public, or machine-specific paths.

## Related Commands

- [[Switch-Work|Public-Switch-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Save-Work|Public-Save-Work]]

## Source File

`Public\New-WorkBranch.ps1`

## Source

```powershell
function New-WorkBranch {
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
