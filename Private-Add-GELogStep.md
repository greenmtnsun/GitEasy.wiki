# Private-Add-GELogStep

## Summary

`Add-GELogStep` is an internal GitEasy helper.

## Description

Appends LogStep to an open diagnostic log.

## Internal Usage

Called by:

Private helpers:
- `Invoke-GEGit` in `Private\Invoke-GEGit.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Path` | `String` | yes |
| `Step` | `String` | yes |
| `ExitCode` | `Int32` | no |
| `Output` | `String[]` | no |
| `Note` | `String` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Add-GELogStep -Path $LogPath -Step $stepText -ExitCode $exitCode -Output $logLines
```

## Safety Notes

- Appends to an existing log file; does not create one.
- No-op when the log file is missing.

## Related Public Commands

No public command calls this helper directly. It is reached through other helpers.

## Source File

`Private\Add-GELogStep.ps1` (lines 1-54)

## Source

```powershell
function Add-GELogStep {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Path,

        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Step,

        [int]$ExitCode = 0,

        [string[]]$Output = @(),

        [string]$Note = ''
    )

    if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) {
        return
    }

    $lines = New-Object System.Collections.Generic.List[string]
    $lines.Add("[step] $Step")
    $lines.Add("[exit] $ExitCode")

    if (-not [string]::IsNullOrWhiteSpace($Note)) {
        $lines.Add("[note] $Note")
    }

    if ($Output -and $Output.Count -gt 0) {
        $lines.Add('[out]')
        foreach ($line in $Output) {
            if ($null -eq $line) { continue }
            $text = $line.ToString()
            foreach ($subLine in ($text -split "`r?`n")) {
                $lines.Add('  ' + $subLine)
            }
        }
    }

    $lines.Add('')

    $sb = New-Object System.Text.StringBuilder
    foreach ($l in $lines) {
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
