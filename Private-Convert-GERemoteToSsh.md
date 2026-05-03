# Private-Convert-GERemoteToSsh

## Summary

`Convert-GERemoteToSsh` is an internal GitEasy helper.

## Description

Converts a RemoteToSsh representation to another form.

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

`Private\Convert-GERemoteToSsh.ps1` (lines 1-14)

## Source

```powershell
function Convert-GERemoteToSsh {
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
