# Private-Complete-GELogSession

## Summary

`Complete-GELogSession` is an internal GitEasy helper.

## Description

Finalizes a diagnostic log session and writes the outcome.

## Internal Usage

Called by:

Public commands:
- `Save-Work` in `Public\Save-Work.ps1`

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
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS' -UserMessage 'Skipped (WhatIf).'
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS' -UserMessage 'Skipped (WhatIf).'
Complete-GELogSession -Path $session.Path -Outcome 'SUCCESS'
Complete-GELogSession -Path $session.Path -Outcome 'FAILURE' -UserMessage $finalMsg -ErrorMessage $innerMessage
```

## Safety Notes

- Appends a final outcome marker to the log.
- No-op when the log file is missing.

## Related Public Commands

- [[Save-Work|Public-Save-Work]]

## Source File

`Private\Complete-GELogSession.ps1` (lines 1-51)

## Source

```powershell
function Complete-GELogSession {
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
