# Show-Remote

## Summary

Shows the configured Git remotes for the current repository.

## Description

`Show-Remote` helps verify where the repository will fetch from and push to.

Use it before publishing when you want to make sure the current folder is connected to the expected GitHub or GitLab remote.

## When to Use

- Before first publish.
- When a repo was recently cloned or reconnected.
- When switching between GitHub and GitLab.
- When a push appears to go to the wrong place.

## Syntax

```powershell
Show-Remote
```

## Parameters

This command declares no parameters.

## Examples

### Example 1

```powershell
Show-Remote
```

### Example 2

```powershell
Set-Location C:\Sysadmin\Scripts\GitEasyV2; Show-Remote
```

### Example 3

```powershell
Find-CodeChange; Show-Remote
```

## Safety Notes

- Remote mismatch should be treated as a fail-fast condition before saving or pushing.
- Check both fetch and push URLs if authentication behaves differently between read and write operations.

## Related Commands

- [[Test-Login|Public-Test-Login]]
- [[Save-Work|Public-Save-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]

## Source File

`Public\Show-Remote.ps1`

## Source

```powershell
function Show-Remote {
    [CmdletBinding()]
    param()

    $remotes = @(Get-GERemoteSummary)

    if ($remotes.Count -eq 0) {
        return [PSCustomObject]@{
            Repository = Get-GERepoRoot
            Remote     = $null
            Purpose    = $null
            Provider   = 'None'
            Url        = $null
            Message    = 'No remotes are configured.'
        }
    }

    return $remotes
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
