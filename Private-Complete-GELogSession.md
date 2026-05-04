# Private-Complete-GELogSession

## Summary

Append the final outcome marker (SUCCESS or FAILURE) to a diagnostic log.

## Description

Closes the per-invocation log with a separator line, the outcome, and the finish time. Optionally records the user-facing message and the inner exception message for failures. Silently no-ops if the log file does not exist.

## Internal Usage

Called by:

Public commands:
- `Clear-Junk` in `Public\Clear-Junk.ps1`
- `New-Release` in `Public\New-Release.ps1`
- `New-WorkBranch` in `Public\New-WorkBranch.ps1`
- `Reset-Login` in `Public\Reset-Login.ps1`
- `Restore-File` in `Public\Restore-File.ps1`
- `Save-Work` in `Public\Save-Work.ps1`
- `Set-Ssh` in `Public\Set-Ssh.ps1`
- `Set-Token` in `Public\Set-Token.ps1`
- `Switch-Work` in `Public\Switch-Work.ps1`
- `Undo-Changes` in `Public\Undo-Changes.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | yes |
| `Outcome` | `String` | yes |
| `UserMessage` | `String` | no |
| `ErrorMessage` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS'
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS'
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS' -UserMessage 'Skipped (WhatIf).'
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS'
Complete-GELogSession -Path $session.Path -Outcome 'FAILURE' -UserMessage $finalMsg -ErrorMessage $innerMessage
```

## Safety Notes

- Appends a final outcome marker to the log.
- No-op when the log file is missing.

## Related Public Commands

- [[Clear-Junk|Public-Clear-Junk]]
- [[New-Release|Public-New-Release]]
- [[New-WorkBranch|Public-New-WorkBranch]]
- [[Reset-Login|Public-Reset-Login]]
- [[Restore-File|Public-Restore-File]]
- [[Save-Work|Public-Save-Work]]
- [[Set-Ssh|Public-Set-Ssh]]
- [[Set-Token|Public-Set-Token]]
- [[Switch-Work|Public-Switch-Work]]
- [[Undo-Changes|Public-Undo-Changes]]

## Source File

`Private\Complete-GELogSession.ps1` (lines 1-85)

## Source

```powershell
function Complete-GELogSession {
    <#
    .SYNOPSIS
    Append the final outcome marker (SUCCESS or FAILURE) to a diagnostic log.

    .DESCRIPTION
    Closes the per-invocation log with a separator line, the outcome, and the finish time. Optionally records the user-facing message and the inner exception message for failures. Silently no-ops if the log file does not exist.

    .PARAMETER Path
    The log file path returned by Start-GELogSession.

    .PARAMETER Outcome
    Either SUCCESS or FAILURE.

    .PARAMETER UserMessage
    The plain-English message that the user saw (recorded for support).

    .PARAMETER ErrorMessage
    The inner technical exception message (recorded for support).

    .EXAMPLE
    Complete-GELogSession -Path $session.Path -Outcome SUCCESS

    .EXAMPLE
    Complete-GELogSession -Path $session.Path -Outcome FAILURE -UserMessage $msg -ErrorMessage $err

    .NOTES
    Internal. Append-only.

    .LINK
    Start-GELogSession

    .LINK
    Add-GELogStep
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Path,

        [Parameter(Mandatory)]
        [ValidateSet('SUCCESS','FAILURE')]
        [string]$Outcome,

        [string]$UserMessage = '',

        [string]$ErrorMessage = ''
    )

    if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) {
        return
    }

    $tail = New-Object System.Collections.Generic.List[string]
    $tail.Add('')
    $tail.Add(('=' * 60))
    $tail.Add("Outcome: $Outcome")
    $tail.Add("Finished UTC: $((Get-Date).ToUniversalTime().ToString('o'))")

    if (-not [string]::IsNullOrWhiteSpace($UserMessage)) {
        $tail.Add('')
        $tail.Add('User-facing message:')
        $tail.Add('  ' + $UserMessage)
    }

    if (-not [string]::IsNullOrWhiteSpace($ErrorMessage)) {
        $tail.Add('')
        $tail.Add('Inner error:')
        foreach ($subLine in ($ErrorMessage -split "`r?`n")) {
            $tail.Add('  ' + $subLine)
        }
    }

    $sb = New-Object System.Text.StringBuilder
    foreach ($l in $tail) {
        [void]$sb.AppendLine($l)
    }

    [System.IO.File]::AppendAllText(
        $Path,
        $sb.ToString(),
        [System.Text.UTF8Encoding]::new($false)
    )
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
