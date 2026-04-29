# Test-Login

## Summary

Checks whether the current Git authentication setup is ready for GitEasy workflows.

## Description

`Test-Login` is the GitEasy-first authentication check.

Use it before publishing work to confirm that HTTPS token, SSH, GitHub, or GitLab authentication is ready.

## When to Use

- Before first push from a repository.
- After changing tokens or SSH configuration.
- After `Reset-Login`.
- When `Save-Work` cannot push.
- When Git prompts unexpectedly for credentials.

## Syntax

```powershell
Test-Login [-RemoteName <String>]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `RemoteName` | `String` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Test-Login
```

### Example 2

```powershell
Set-Location C:\Sysadmin\Scripts\GitEasyV2; Test-Login
```

### Example 3

```powershell
Show-Remote; Test-Login
```

## Safety Notes

- Authentication problems should be fixed before running `Save-Work`.
- Do not expose tokens in logs or screenshots.
- Use `Show-Remote` to confirm which provider and repository are being tested.

## Related Commands

- [[Set-Token|Public-Set-Token]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Reset-Login|Public-Reset-Login]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Test-Login.ps1`

## Source

```powershell
function Test-Login {
    [CmdletBinding()]
    param(
        [string]$RemoteName = 'origin'
    )

    $root = Get-GERepoRoot
    $branch = Get-GEBranchName -Path $root
    $remoteUrl = Get-GERemoteUrl -RemoteName $RemoteName -Path $root
    $provider = Get-GEProviderName -RemoteUrl $remoteUrl

    if ([string]::IsNullOrWhiteSpace($remoteUrl)) {
        return [PSCustomObject]@{
            Repository = $root
            Branch     = $branch
            Remote     = $RemoteName
            Provider   = $provider
            Url        = $null
            Passed     = $false
            ExitCode   = $null
            Message    = "Remote '$RemoteName' is not configured."
        }
    }

    $result = Invoke-GEGit -ArgumentList @('ls-remote', '--heads', $RemoteName) -WorkingDirectory $root -AllowFailure

    if ($result.ExitCode -eq 0) {
        $message = 'Remote login/connectivity test passed.'
    }
    else {
        $message = $result.Output -join [Environment]::NewLine
    }

    return [PSCustomObject]@{
        Repository = $root
        Branch     = $branch
        Remote     = $RemoteName
        Provider   = $provider
        Url        = $remoteUrl
        Passed     = ($result.ExitCode -eq 0)
        ExitCode   = $result.ExitCode
        Message    = $message
    }
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
