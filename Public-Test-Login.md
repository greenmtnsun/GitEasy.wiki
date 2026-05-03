# Test-Login

## Summary

Verify that GitEasy can talk to the published location.

## Description

Test-Login checks whether the current login can read the published location for the active project folder. It reports the project, the active working area, the published location, the provider (GitHub, GitLab, or Other), and whether the connectivity test passed.

    Run Test-Login before publishing for the first time, after Set-Token or Set-Ssh, or any time Save-Work cannot publish.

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

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `RemoteName` | `String` | no | The name of the published location to test. Defaults to origin. |

## Examples

### Example 1

```powershell
Test-Login
```

### Example 2

```powershell
Show-Remote; Test-Login
```

## Safety Notes

A failed Test-Login should be fixed before running Save-Work. The returned object includes the technical exit code for follow-up.

## Related Commands

- [[Set-Token|Public-Set-Token]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Reset-Login|Public-Reset-Login]]
- [[Show-Remote|Public-Show-Remote]]

## Source File

`Public\Test-Login.ps1` (lines 1-77)

## Source

```powershell
function Test-Login {
    <#
    .SYNOPSIS
    Verify that GitEasy can talk to the published location.

    .DESCRIPTION
    Test-Login checks whether the current login can read the published location for the active project folder. It reports the project, the active working area, the published location, the provider (GitHub, GitLab, or Other), and whether the connectivity test passed.

    Run Test-Login before publishing for the first time, after Set-Token or Set-Ssh, or any time Save-Work cannot publish.

    .PARAMETER RemoteName
    The name of the published location to test. Defaults to origin.

    .EXAMPLE
    Test-Login

    .EXAMPLE
    Show-Remote; Test-Login

    .NOTES
    A failed Test-Login should be fixed before running Save-Work. The returned object includes the technical exit code for follow-up.

    .LINK
    Set-Token

    .LINK
    Set-Ssh

    .LINK
    Reset-Login

    .LINK
    Show-Remote
    #>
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

<!-- ge-source-sha256: bb15a6cb3d0a63f695ce6192604a5411412f58c39633d9433507293b8c835c6b -->
<!-- ge-module-version: 0.10.0 -->
