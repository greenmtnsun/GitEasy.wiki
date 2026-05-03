# Get-VaultStatus

## Summary

Report which credential storage GitEasy will use for saved logins.

## Description

Get-VaultStatus returns a small object describing the configured credential storage. It never returns the secret values themselves; it only reports the storage name and whether anything is configured.

## When to Use

- After `Set-Vault`.
- Before `Set-Token`.
- When `Test-Login` fails and you suspect secret storage is misconfigured.
- When moving GitEasy to a new workstation.

## Syntax

```powershell
Get-VaultStatus
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Get-VaultStatus
```

### Example 2

```powershell
Set-Vault; Get-VaultStatus
```

## Safety Notes

Output is safe to log or share. It does not contain credentials.

## Related Commands

- [[Set-Vault|Public-Set-Vault]]
- [[Set-Token|Public-Set-Token]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Get-VaultStatus.ps1` (lines 1-38)

## Source

```powershell
function Get-VaultStatus {
    <#
    .SYNOPSIS
    Report which credential storage GitEasy will use for saved logins.

    .DESCRIPTION
    Get-VaultStatus returns a small object describing the configured credential storage. It never returns the secret values themselves; it only reports the storage name and whether anything is configured.

    .EXAMPLE
    Get-VaultStatus

    .EXAMPLE
    Set-Vault; Get-VaultStatus

    .NOTES
    Output is safe to log or share. It does not contain credentials.

    .LINK
    Set-Vault

    .LINK
    Set-Token

    .LINK
    Test-Login
    #>
    [CmdletBinding()]
    param()

    Test-GEGitInstalled | Out-Null
    $helper = Invoke-GEGit -ArgumentList @('config', '--global', '--get', 'credential.helper') -AllowFailure
    $value = $helper.Output | Select-Object -First 1

    [PSCustomObject]@{
        CredentialHelper = $value
        Configured       = ($helper.ExitCode -eq 0 -and -not [string]::IsNullOrWhiteSpace($value))
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]

<!-- ge-source-sha256: c0523f12d62291d11d24fa5afa0e162054db290d52370c79f51a09457b6b4cff -->
<!-- ge-module-version: 0.10.0 -->
