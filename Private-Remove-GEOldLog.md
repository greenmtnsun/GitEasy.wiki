# Private-Remove-GEOldLog

## Summary

`Remove-GEOldLog` is an internal GitEasy helper.

## Description

Deletes OldLog entries that are past the retention threshold.

## Internal Usage

Called by:

Private helpers:
- `Start-GELogSession` in `Private\Start-GELogSession.ps1`

## Parameters

| Name | Type | Required |
| --- | --- | --- |
| `Directory` | `String` | yes |
| `RetentionDays` | `Int32` | no |

## Internal Examples

Real call sites in the current source tree:

```powershell
Remove-GEOldLog -Directory $logDirectory -RetentionDays $RetentionDays -ErrorAction SilentlyContinue
```

## Safety Notes

- Only deletes files matching `*.log`.
- Files newer than the retention threshold are never touched.

## Related Public Commands

No public command calls this helper directly. It is reached through other helpers.

## Source File

`Private\Remove-GEOldLog.ps1` (lines 1-28)

## Source

```powershell
function Remove-GEOldLog {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Directory,

        [int]$RetentionDays = 30
    )

    if (-not (Test-Path -LiteralPath $Directory -PathType Container)) {
        return
    }

    if ($RetentionDays -le 0) {
        return
    }

    $cutoff = (Get-Date).AddDays(-1 * $RetentionDays)

    $oldFiles = @(
        Get-ChildItem -LiteralPath $Directory -Filter '*.log' -File -ErrorAction SilentlyContinue |
            Where-Object { $_.LastWriteTime -lt $cutoff }
    )

    foreach ($file in $oldFiles) {
        Remove-Item -LiteralPath $file.FullName -Force -ErrorAction SilentlyContinue
    }
}
```

## Related Pages

- [[Home]]
- [[Public Commands|Public-Commands]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
