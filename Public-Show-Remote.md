# Show-Remote

## Summary

Show where the active project folder is published.

## Description

Show-Remote reports the published locations configured for the active project folder, including the kind of provider (GitHub, GitLab, or Other) and whether it is used for fetching, publishing, or both. Run it before publishing when you want to confirm the project folder is connected to the right place.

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
Find-CodeChange; Show-Remote
```

## Safety Notes

Mismatched published locations should be treated as a stop-and-investigate signal before saving or publishing. If the listed URL is not what you expected, do not save until you understand why.

## Related Commands

- [[Test-Login|Public-Test-Login]]
- [[Save-Work|Public-Save-Work]]
- [[Find-CodeChange|Public-Find-CodeChange]]

## Source File

`Public\Show-Remote.ps1` (lines 1-44)

## Source

```powershell
function Show-Remote {
    <#
    .SYNOPSIS
    Show where the active project folder is published.

    .DESCRIPTION
    Show-Remote reports the published locations configured for the active project folder, including the kind of provider (GitHub, GitLab, or Other) and whether it is used for fetching, publishing, or both. Run it before publishing when you want to confirm the project folder is connected to the right place.

    .EXAMPLE
    Show-Remote

    .EXAMPLE
    Find-CodeChange; Show-Remote

    .NOTES
    Mismatched published locations should be treated as a stop-and-investigate signal before saving or publishing. If the listed URL is not what you expected, do not save until you understand why.

    .LINK
    Test-Login

    .LINK
    Save-Work

    .LINK
    Find-CodeChange
    #>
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

<!-- ge-source-sha256: 5930750c322ae080cb0a21c774e6e9cf209c652c1d234b434347f02e3f1600ca -->
<!-- ge-module-version: 0.10.0 -->
