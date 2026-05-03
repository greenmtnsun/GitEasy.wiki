# Private-Test-GEGitInstalled

## Summary

Throw if git is not on PATH.

## Description

Sanity check that the git executable is reachable. Returns $true on success; throws otherwise.

## Internal Usage

Called by:

Public commands:
- `Get-VaultStatus` in `Public\Get-VaultStatus.ps1`
- `Set-Vault` in `Public\Set-Vault.ps1`

Private helpers:
- `Get-GERepoRoot` in `Private\Get-GERepoRoot.ps1`

## Parameters

This helper declares no parameters.

## Internal Examples

Real call sites in the current source tree:

```powershell
Test-GEGitInstalled
Test-GEGitInstalled
Test-GEGitInstalled
```

## Safety Notes

- Read-only check.
- Returns a boolean or structured object; does not modify the repository.

## Related Public Commands

- [[Get-VaultStatus|Public-Get-VaultStatus]]
- [[Set-Vault|Public-Set-Vault]]

## Source File

`Private\Test-GEGitInstalled.ps1` (lines 1-21)

## Source

```powershell
function Test-GEGitInstalled {
    <#
    .SYNOPSIS
    Throw if git is not on PATH.

    .DESCRIPTION
    Sanity check that the git executable is reachable. Returns $true on success; throws otherwise.

    .EXAMPLE
    Test-GEGitInstalled | Out-Null

    .NOTES
    Internal. Read-only.
    #>
    [CmdletBinding()]
    param()
    if (-not (Get-Command git -ErrorAction SilentlyContinue)) {
        throw 'Git was not found in PATH.'
    }
    $true
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
