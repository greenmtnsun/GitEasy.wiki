# Private-Get-GERemoteUrl

## Summary

Return the URL of a published location, or $null if it is not configured.

## Description

Wraps git remote get-url. Returns $null on missing remote rather than throwing so callers can branch cleanly.

## Internal Usage

Called by:

Public commands:
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`
- `Test-Login` in `Public\Test-Login.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `RemoteName` | `String` | no |
| `Path` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Get-GERemoteUrl -RemoteName $RemoteName -Path $repoRoot
Get-GERemoteUrl -RemoteName $RemoteName -Path $repoRoot
Get-GERemoteUrl -RemoteName $RemoteName -Path $repoRoot
Get-GERemoteUrl -RemoteName $RemoteName -Path $repoRoot
Get-GERemoteUrl -RemoteName $RemoteName -Path $root
```

## Safety Notes

- Read-only.
- Does not modify the repository.

## Related Public Commands

- [[Reset-Login|Public-Reset-Login]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Private\Get-GERemoteUrl.ps1` (lines 1-44)

## Source

```powershell
function Get-GERemoteUrl {
    <#
    .SYNOPSIS
    Return the URL of a published location, or $null if it is not configured.

    .DESCRIPTION
    Wraps git remote get-url. Returns $null on missing remote rather than throwing so callers can branch cleanly.

    .PARAMETER RemoteName
    The published location to query. Defaults to origin.

    .PARAMETER Path
    The folder to query. Defaults to the current location.

    .EXAMPLE
    $url = Get-GERemoteUrl -RemoteName origin

    .NOTES
    Internal. Read-only.

    .LINK
    Show-Remote
    #>
    [CmdletBinding()]
    param(
        [string]$RemoteName = 'origin',
        [string]$Path = (Get-Location).Path
    )

    $root = Get-GERepoRoot -Path $Path
    $result = Invoke-GEGit -ArgumentList @('remote', 'get-url', $RemoteName) -WorkingDirectory $root -AllowFailure

    if ($result.ExitCode -ne 0) {
        return $null
    }

    $url = $result.Output | Select-Object -First 1

    if ([string]::IsNullOrWhiteSpace($url)) {
        return $null
    }

    return $url
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
