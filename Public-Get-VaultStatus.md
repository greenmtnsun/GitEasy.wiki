# Get-VaultStatus

## Summary

Shows whether GitEasy vault or secret storage configuration is present and usable.

## Description

`Get-VaultStatus` reports the current GitEasy vault state without exposing secret values.

Use it to confirm that GitEasy knows where credentials, tokens, or related settings should be stored.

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
Get-VaultStatus | Format-List
```

### Example 3

```powershell
Set-Vault; Get-VaultStatus
```

## Safety Notes

- Status output should never reveal token or secret values.
- If vault state is missing or ambiguous, fix that before running token or login commands.

## Related Commands

- [[Set-Vault|Public-Set-Vault]]
- [[Set-Token|Public-Set-Token]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Get-VaultStatus.ps1`

## Source

```powershell
function Get-VaultStatus {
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
