# Private-Get-GEProviderName

## Summary

Classify a remote URL as GitHub, GitLab, Unknown, or None.

## Description

Pure pattern match on the URL. Used to surface a friendly provider name in Show-Remote and Test-Login output without exposing raw URLs.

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

`Private\Get-GEProviderName.ps1` (lines 1-40)

## Source

```powershell
function Get-GEProviderName {
    <#
    .SYNOPSIS
    Classify a remote URL as GitHub, GitLab, Unknown, or None.

    .DESCRIPTION
    Pure pattern match on the URL. Used to surface a friendly provider name in Show-Remote and Test-Login output without exposing raw URLs.

    .PARAMETER RemoteUrl
    The URL to classify. Empty or null returns 'None'.

    .EXAMPLE
    Get-GEProviderName -RemoteUrl 'https://github.com/example/repo.git'

    .NOTES
    Internal. Pure transformation. No I/O.

    .LINK
    Show-Remote

    .LINK
    Test-Login
    #>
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
