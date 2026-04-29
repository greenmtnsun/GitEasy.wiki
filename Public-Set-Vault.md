# Set-Vault

## Summary

Configures GitEasy vault or secret storage settings.

## Description

`Set-Vault` tells GitEasy where or how secret workflow configuration should be stored.

Use it instead of hardcoding tokens, passwords, or provider secrets in scripts.

## When to Use

- Initial GitEasy setup.
- Moving GitEasy to a new machine.
- Changing where tokens or settings are stored.
- Preparing for `Set-Token` or other authentication setup.

## Syntax

```powershell
Set-Vault [-Helper <String>]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `Helper` | `String` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Set-Vault -Name 'GitEasy'
```

### Example 2

```powershell
Set-Vault -Path 'C:\Sysadmin\Scripts\GitEasyVault'
```

### Example 3

```powershell
Set-Vault; Get-VaultStatus
```

## Safety Notes

- Never commit vault files that contain secrets.
- Prefer secure storage over plain text files.
- Use `Get-VaultStatus` to verify configuration without exposing secrets.

## Related Commands

- [[Get-VaultStatus|Public-Get-VaultStatus]]
- [[Set-Token|Public-Set-Token]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Set-Vault.ps1`

## Source

```powershell
function Set-Vault {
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
