# Private-Test-GERemoteUrlSafe

## Summary

`Test-GERemoteUrlSafe` is an internal GitEasy helper.

## Description

Reports whether RemoteUrlSafe applies to the active repository.

## Internal Usage

Called by:

Public commands:
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `RemoteUrl` | `String` | yes |

## Internal Examples

Real call sites in the current source tree:

```powershell
Test-GERemoteUrlSafe -RemoteUrl $RemoteUrl
Test-GERemoteUrlSafe -RemoteUrl $RemoteUrl
```

## Safety Notes

- Read-only check.
- Returns a boolean or structured object; does not modify the repository.

## Related Public Commands

- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]

## Source File

`Private\Test-GERemoteUrlSafe.ps1` (lines 1-18)

## Source

```powershell
function Test-GERemoteUrlSafe {
    [CmdletBinding()]
    param([Parameter(Mandatory)] [string]$RemoteUrl)

    if ([string]::IsNullOrWhiteSpace($RemoteUrl)) {
        throw 'Remote URL is required.'
    }

    if ($RemoteUrl -match '://[^/]+@') {
        throw 'Do not embed usernames, passwords, or tokens in the remote URL. Use a clean HTTPS URL and Git Credential Manager.'
    }

    if (($RemoteUrl -notmatch '^https://') -and ($RemoteUrl -notmatch '^git@[^:]+:.+$')) {
        throw "Remote URL must be HTTPS or SSH format: $RemoteUrl"
    }

    return $true
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
