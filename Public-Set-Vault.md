# Set-Vault

## Summary

Choose where saved logins are stored.

## Description

Set-Vault tells the system which credential storage to use for saved logins. The default (manager) is appropriate for most modern Windows installs. Use this when first setting up GitEasy on a new machine, or when moving between credential storage backends.

## When to Use

- Initial GitEasy setup.
- Moving GitEasy to a new machine.
- Changing where tokens or settings are stored.
- Preparing for `Set-Token` or other authentication setup.

## Syntax

```powershell
Set-Vault [-Helper <String>] [-WhatIf] [-Confirm]
```

## Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `Helper` | `String` | no | The credential storage name. One of: manager, manager-core, wincred, cache. |

## Examples

### Example 1

```powershell
Set-Vault
```

### Example 2

```powershell
Set-Vault -Helper wincred
```

## Safety Notes

Safety:
    - Never store secrets in plain-text files. Pick a storage backend that the operating system protects.
    - Use Get-VaultStatus to confirm the choice without exposing any secret values.

## Related Commands

- [[Get-VaultStatus|Public-Get-VaultStatus]]
- [[Set-Token|Public-Set-Token]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Set-Vault.ps1` (lines 1-50)

## Source

```powershell
function Set-Vault {
    <#
    .SYNOPSIS
    Choose where saved logins are stored.

    .DESCRIPTION
    Set-Vault tells the system which credential storage to use for saved logins. The default (manager) is appropriate for most modern Windows installs. Use this when first setting up GitEasy on a new machine, or when moving between credential storage backends.

    .PARAMETER Helper
    The credential storage name. One of: manager, manager-core, wincred, cache.

    .EXAMPLE
    Set-Vault

    .EXAMPLE
    Set-Vault -Helper wincred

    .NOTES
    Safety:
    - Never store secrets in plain-text files. Pick a storage backend that the operating system protects.
    - Use Get-VaultStatus to confirm the choice without exposing any secret values.

    .LINK
    Get-VaultStatus

    .LINK
    Set-Token

    .LINK
    Test-Login
    #>
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [ValidateSet('manager', 'manager-core', 'wincred', 'cache')]
        [string]$Helper = 'manager'
    )

    Test-GEGitInstalled | Out-Null

    if (-not $PSCmdlet.ShouldProcess('global Git config', "Set credential.helper to $Helper")) {
        return
    }

    Invoke-GEGit -ArgumentList @('config', '--global', 'credential.helper', $Helper) | Out-Null

    [PSCustomObject]@{
        CredentialHelper = $Helper
        Message          = "Git credential helper set to $Helper."
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: 737ca5f78dd4af00037da0a6ac0daf5be225cee48278d27236123c0cccfed8d8 -->
<!-- ge-module-version: 0.10.0 -->
