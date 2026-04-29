# Set-Token

## Summary

Stores or updates a token used for HTTPS-based GitEasy authentication.

## Description

`Set-Token` configures token-based Git access for providers such as GitHub and GitLab.

It should store the token securely and avoid printing secret values back to the console.

## When to Use

- Configuring GitHub HTTPS authentication.
- Configuring GitLab HTTPS authentication.
- Rotating an expired or revoked token.
- Repairing token-based `Test-Login` failures.

## Syntax

```powershell
Set-Token [-RemoteUrl <String>] [-RemoteName <String>]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `RemoteUrl` | `String` | No | See command source for validation and behavior. |
| `RemoteName` | `String` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Set-Token -Provider 'GitHub'
```

### Example 2

```powershell
Set-Token -Provider 'GitLab'
```

### Example 3

```powershell
Set-Token; Test-Login
```

## Safety Notes

- Never commit tokens to the repository.
- Never paste tokens into scripts that will be saved.
- After changing a token, run `Test-Login`.

## Related Commands

- [[Set-Vault|Public-Set-Vault]]
- [[Get-VaultStatus|Public-Get-VaultStatus]]
- [[Test-Login|Public-Test-Login]]
- [[Reset-Login|Public-Reset-Login]]

## Source File

`Public\Set-Token.ps1`

## Source

```powershell
function Set-Token {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)] [string]$RemoteUrl,
        [string]$RemoteName = 'origin'
    )

    Test-GERemoteUrlSafe -RemoteUrl $RemoteUrl | Out-Null

    if ($RemoteUrl -notmatch '^https://') {
        throw 'Set-Token only accepts clean HTTPS remote URLs.'
    }

    $root = Get-GERepoRoot

    if (-not $PSCmdlet.ShouldProcess($root, "Set $RemoteName to HTTPS remote URL")) {
        return
    }

    $existing = Get-GERemoteUrl -RemoteName $RemoteName -Path $root

    if ([string]::IsNullOrWhiteSpace($existing)) {
        Invoke-GEGit -ArgumentList @('remote', 'add', $RemoteName, $RemoteUrl) -WorkingDirectory $root | Out-Null
    }
    else {
        Invoke-GEGit -ArgumentList @('remote', 'set-url', $RemoteName, $RemoteUrl) -WorkingDirectory $root | Out-Null
    }

    [PSCustomObject]@{
        Repository = $root
        Remote     = $RemoteName
        Url        = $RemoteUrl
        Message    = 'HTTPS remote configured. Run Test-Login to validate credentials.'
    }
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
