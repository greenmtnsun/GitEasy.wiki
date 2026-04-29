# Save-Work

## Summary

Stages, commits, and usually pushes current repository changes with GitEasy safety checks.

## Description

`Save-Work` is the main GitEasy command for preserving work.

It is the friendly workflow for `git add`, `git commit`, and normally `git push`, with GitEasy checks around unsafe states.

It supports `-NoPush` for a local-only checkpoint and writes commit message files without UTF-8 BOM pollution.

## When to Use

- You changed files and want to save them.
- You want GitEasy to stage, commit, and push in one command.
- You want safety checks before a commit.
- You want a local checkpoint with `-NoPush`.

## Syntax

```powershell
Save-Work [-Message <String>] [-NoPush]
```

## Parameters

| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `Message` | `String` | No | See command source for validation and behavior. |
| `NoPush` | `SwitchParameter` | No | See command source for validation and behavior. |

## Examples

### Example 1

```powershell
Save-Work -Message 'Update README and examples'
```

### Example 2

```powershell
Save-Work -Message 'Checkpoint DBCC validation work'
```

### Example 3

```powershell
Save-Work -Message 'Local checkpoint before rebase' -NoPush
```

## Safety Notes

- The command should block real unresolved merge conflicts.
- LF/CRLF warnings are not conflicts and should not block saving.
- Native Git success should be determined by exit code, not stderr text alone.
- Known enhancement: if the repo is clean but ahead of upstream, `Save-Work` should push pending commits instead of only saying there are no changes to save.

## Related Commands

- [[Find-CodeChange|Public-Find-CodeChange]]
- [[Show-History|Public-Show-History]]
- [[Show-Remote|Public-Show-Remote]]
- [[Test-Login|Public-Test-Login]]

## Source File

`Public\Save-Work.ps1`

## Source

```powershell
function Save-Work {
    [CmdletBinding()]
    param(
        [Parameter()]
        [ValidateNotNullOrEmpty()]
        [string]$Message = 'Save work',

        [Parameter()]
        [switch]$NoPush
    )

    function Invoke-GEGitCommand {
        [CmdletBinding()]
        param(
            [Parameter(Mandatory)]
            [string[]]$ArgumentList
        )

        $StandardOutputFile = [System.IO.Path]::GetTempFileName()
        $StandardErrorFile = [System.IO.Path]::GetTempFileName()

        try {
            $Process = Start-Process -FilePath 'git.exe' -ArgumentList $ArgumentList -NoNewWindow -Wait -PassThru -RedirectStandardOutput $StandardOutputFile -RedirectStandardError $StandardErrorFile

            $OutputLines = @()

            if (Test-Path -LiteralPath $StandardOutputFile -PathType Leaf) {
                $OutputLines += @(Get-Content -LiteralPath $StandardOutputFile -ErrorAction SilentlyContinue)
            }

            if (Test-Path -LiteralPath $StandardErrorFile -PathType Leaf) {
                $OutputLines += @(Get-Content -LiteralPath $StandardErrorFile -ErrorAction SilentlyContinue)
            }

            [PSCustomObject]@{
                ExitCode = $Process.ExitCode
                Output   = $OutputLines
            }
        }
        finally {
            Remove-Item -LiteralPath $StandardOutputFile -Force -ErrorAction SilentlyContinue
            Remove-Item -LiteralPath $StandardErrorFile -Force -ErrorAction SilentlyContinue
        }
    }

    $null = Assert-GESafeSave

    $StatusResult = Invoke-GEGitCommand -ArgumentList @('status', '--porcelain')

    if ($StatusResult.ExitCode -ne 0) {
        throw 'Unable to read git status. ' + ($StatusResult.Output -join ' ')
    }

    if ($StatusResult.Output.Count -eq 0) {
        Write-Host 'No changes to save.'
        return
    }

    $AddResult = Invoke-GEGitCommand -ArgumentList @('add', '--all')

    foreach ($Line in $AddResult.Output) {
        Write-Host $Line
    }

    if ($AddResult.ExitCode -ne 0) {
        throw 'git add failed. ' + ($AddResult.Output -join ' ')
    }

    $CommitMessageFile = Join-Path ([System.IO.Path]::GetTempPath()) ('GitEasyCommitMessage_' + [guid]::NewGuid().ToString() + '.txt')

    try {
        [System.IO.File]::WriteAllText($CommitMessageFile, $Message, [System.Text.UTF8Encoding]::new($false))

        $CommitResult = Invoke-GEGitCommand -ArgumentList @('commit', '-F', $CommitMessageFile)

        foreach ($Line in $CommitResult.Output) {
            Write-Host $Line
        }

        if ($CommitResult.ExitCode -ne 0) {
            throw 'git commit failed. ' + ($CommitResult.Output -join ' ')
        }
    }
    finally {
        Remove-Item -LiteralPath $CommitMessageFile -Force -ErrorAction SilentlyContinue
    }

    $BranchResult = Invoke-GEGitCommand -ArgumentList @('branch', '--show-current')

    if ($BranchResult.ExitCode -ne 0 -or $BranchResult.Output.Count -eq 0) {
        throw 'Unable to determine current branch. ' + ($BranchResult.Output -join ' ')
    }

    $BranchName = $BranchResult.Output[0]

    Write-Host "Saved work on branch $BranchName."

    if ($NoPush) {
        Write-Host 'NoPush requested. Skipping push.'
        return
    }

    $PushResult = Invoke-GEGitCommand -ArgumentList @('push')

    foreach ($Line in $PushResult.Output) {
        Write-Host $Line
    }

    if ($PushResult.ExitCode -ne 0) {
        throw 'git push failed. ' + ($PushResult.Output -join ' ')
    }
}

```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Troubleshooting]]
- [[Known Bugs and Fixes|Known-Bugs-and-Fixes]]
