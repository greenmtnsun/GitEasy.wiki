# Private-Get-GERemoteUrl

## Summary

`Get-GERemoteUrl` is an internal GitEasy helper.

## Description

Returns RemoteUrl from the active repository.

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

`Private\Get-GERemoteUrl.ps1` (lines 1-22)

## Source

```powershell
function Get-GERemoteUrl {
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
