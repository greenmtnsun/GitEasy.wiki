# Private-Get-GEProviderName

## Summary

`Get-GEProviderName` is an internal GitEasy helper.

## Description

Returns ProviderName from the active repository.

## Internal Usage

Called by:

Public commands:
- `Test-Login` in `Public\Test-Login.ps1`

Private helpers:
- `Get-GERemoteSummary` in `Private\Get-GERemoteSummary.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `RemoteUrl` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GEProviderName -RemoteUrl $remoteUrl
Get-GEProviderName -RemoteUrl $remoteUrl
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Test-Login|Public-Test-Login]]

## Source File

`Private\Get-GEProviderName.ps1` (lines 1-18)

## Source

```powershell
function Get-GEProviderName {
    [CmdletBinding()]
    param([string]$RemoteUrl)

    if ([string]::IsNullOrWhiteSpace($RemoteUrl)) {
        return 'None'
    }

    if ($RemoteUrl -match 'github\.com[:/]') {
        return 'GitHub'
    }

    if ($RemoteUrl -match 'gitlab\.com[:/]') {
        return 'GitLab'
    }

    return 'Unknown'
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
