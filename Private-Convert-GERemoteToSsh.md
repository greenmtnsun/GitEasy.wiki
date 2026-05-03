# Private-Convert-GERemoteToSsh

## Summary

Convert an HTTPS Git URL to its SSH form.

## Description

Translates https://host/path to git@host:path. Returns SSH URLs unchanged. Throws when the input is not a recognized HTTPS URL.

## Internal Usage

Called by:

Public commands:
- `Set-Ssh` in `Public\Set-Ssh.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `RemoteUrl` | `String` | yes |

## Internal Examples

Real call sites in the current source tree:

```powershell
Convert-GERemoteToSsh -RemoteUrl $currentUrl
```

## Safety Notes

- Pure transformation; no I/O.
- Safe to call repeatedly.

## Related Public Commands

- [[Set-Ssh|Public-Set-Ssh]]

## Source File

`Private\Convert-GERemoteToSsh.ps1` (lines 1-33)

## Source

```powershell
function Convert-GERemoteToSsh {
    <#
    .SYNOPSIS
    Convert an HTTPS Git URL to its SSH form.

    .DESCRIPTION
    Translates https://host/path to git@host:path. Returns SSH URLs unchanged. Throws when the input is not a recognized HTTPS URL.

    .PARAMETER RemoteUrl
    The URL to convert.

    .EXAMPLE
    Convert-GERemoteToSsh -RemoteUrl 'https://github.com/example/repo.git'

    .NOTES
    Internal. Pure transformation. No I/O.

    .LINK
    Set-Ssh
    #>
    [CmdletBinding()]
    param([Parameter(Mandatory)] [string]$RemoteUrl)

    if ($RemoteUrl -match '^git@[^:]+:.+$') {
        return $RemoteUrl
    }

    if ($RemoteUrl -notmatch '^https://(?<Host>[^/]+)/(?<Path>.+)$') {
        throw "Remote URL is not a recognized HTTPS Git URL: $RemoteUrl"
    }

    return "git@$($Matches.Host):$($Matches.Path)"
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
