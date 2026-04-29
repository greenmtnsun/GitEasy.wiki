# Set-Ssh

## Summary

Configures SSH-based Git access for GitEasy workflows.

## Description

`Set-Ssh` prepares GitEasy for repositories that authenticate through SSH.

Use it when SSH is preferred over HTTPS tokens or when a corporate environment requires SSH keys or smart-card-backed SSH workflows.

## When to Use

- Initial SSH setup.
- Switching a repository from HTTPS to SSH.
- Troubleshooting SSH authentication.
- Preparing GitEasy for GitHub or GitLab SSH workflows.

## Syntax

```powershell
Set-Ssh [-RemoteName <String>] [-RemoteUrl <String>]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `RemoteName` | `String` | No | See command source for validation and behavior. |
| `RemoteUrl` | `String` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Set-Ssh
```

### Example 2

```powershell
Set-Ssh -Provider 'GitHub'
```

### Example 3

```powershell
Set-Ssh -Provider 'GitLab'
```

### Example 4

```powershell
Set-Ssh; Test-Login
```

## Safety Notes

- Do not commit private keys or SSH configuration secrets.
- After SSH setup, run `Test-Login`.
- If SSH prompts unexpectedly, stop and verify the remote URL with `Show-Remote`.

## Related Commands

- [[Test-Login|Public-Test-Login]]
- [[Show-Remote|Public-Show-Remote]]
- [[Reset-Login|Public-Reset-Login]]

## Source File

`Public\Set-Ssh.ps1`

## Source

```powershell
function Set-Ssh {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [string]$RemoteName = 'origin',
        [string]$RemoteUrl
    )

    $root = Get-GERepoRoot

    if ([string]::IsNullOrWhiteSpace($RemoteUrl)) {
        $currentUrl = Get-GERemoteUrl -RemoteName $RemoteName -Path $root

        if ([string]::IsNullOrWhiteSpace($currentUrl)) {
            throw "Remote '$RemoteName' is not configured. Provide -RemoteUrl."
        }

        $RemoteUrl = Convert-GERemoteToSsh -RemoteUrl $currentUrl
    }

    Test-GERemoteUrlSafe -RemoteUrl $RemoteUrl | Out-Null

    if ($RemoteUrl -notmatch '^git@[^:]+:.+$') {
        throw 'Set-Ssh requires an SSH remote URL or an existing HTTPS remote that can be converted.'
    }

    if (-not $PSCmdlet.ShouldProcess($root, "Set $RemoteName to SSH remote URL")) {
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
        Message    = 'SSH remote configured. Run Test-Login to validate access.'
    }
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
