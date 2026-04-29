# Reset-Login

## Summary

Resets GitEasy login or authentication state so it can be configured again cleanly.

## Description

`Reset-Login` is used when GitEasy authentication is stale, wrong, or pointing at the wrong provider.

It should clear or reset the GitEasy login state without damaging repository history.

## When to Use

- After token rotation.
- When Git keeps using an old credential.
- When switching between GitHub and GitLab authentication modes.
- When `Test-Login` fails because cached credentials are wrong.

## Syntax

```powershell
Reset-Login [-RemoteName <String>]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `RemoteName` | `String` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Reset-Login
```

### Example 2

```powershell
Reset-Login; Test-Login
```

### Example 3

```powershell
Reset-Login; Set-Token; Test-Login
```

## Safety Notes

- Resetting login state may require re-entering tokens, PINs, or SSH credentials.
- Do not run this in the middle of an unresolved save or merge operation.
- After reset, always run `Test-Login` before `Save-Work`.

## Related Commands

- [[Set-Token|Public-Set-Token]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Reset-Login.ps1`

## Source

```powershell
function Reset-Login {
    [CmdletBinding(SupportsShouldProcess)]
    param([string]$RemoteName = 'origin')

    $root = Get-GERepoRoot
    $remoteUrl = Get-GERemoteUrl -RemoteName $RemoteName -Path $root

    if ([string]::IsNullOrWhiteSpace($remoteUrl)) {
        throw "Remote '$RemoteName' is not configured."
    }

    if ($remoteUrl -notmatch '^https://(?<Host>[^/]+)/') {
        throw "Reset-Login currently supports HTTPS remotes only. Current remote: $remoteUrl"
    }

    $hostName = $Matches.Host

    if (-not $PSCmdlet.ShouldProcess($hostName, 'Reject cached Git HTTPS credential')) {
        return
    }

    $inputLines = @(
        'protocol=https'
        "host=$hostName"
        ''
    )

    $inputLines | git credential reject

    if ($LASTEXITCODE -ne 0) {
        throw "Git credential reject failed for host: $hostName"
    }

    [PSCustomObject]@{
        Host    = $hostName
        Message = 'Cached credential reject request sent. Run Test-Login to prompt again.'
    }
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
