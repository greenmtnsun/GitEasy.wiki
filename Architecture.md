# Architecture

GitEasy uses a small public command surface backed by private helpers.

## Layout

| Path | Purpose |
| --- | --- |
| `GitEasy.psd1` | Module manifest |
| `GitEasy.psm1` | Root module loader |
| `Public\` | User-facing commands |
| `Private\` | Internal helper logic |
| `Tests\` | Pester tests |
| `Tools\` | Development tools |

## Design Rules

- Prefer GitEasy commands before raw Git commands.
- Public commands should remain stable and plain-English.
- Private helpers should use the GE prefix.
- Fail fast on unsafe repository states.
- Judge native Git success by exit code, not stderr text alone.
- Avoid UTF-8 BOM in generated files and commit message temp files.
- Public commands route every Git call through `Private\Invoke-GEGit.ps1`. They do not run `git ...` directly.
- User-facing strings (errors, host output, parameter names) stay plain-English. Engine words like upstream, HEAD, refspec, working tree, staged, fetch, rebase, fast-forward, hunk, detached are not exposed in the public surface. Sticky words like "branch", "commit", "push", "remote" are tolerated where they are unavoidable.

## Error reporting

GitEasy reports errors in two tiers:

- **User tier:** plain-English message in the host stream, e.g. `"Could not publish your saved work."`. The user is never shown raw Git output.
- **Detail tier:** a per-invocation log file containing the full Git output, exit codes, repository, branch, PowerShell version, and module version. The thrown exception message includes the log path: `"<plain-English message>. Details: <log-file-path>"`.

This lets a Git-clueless user respond to errors plainly while a Git-aware support helper reads the same log to diagnose.

## Diagnostic logs

Every invocation of a public GitEasy command opens one log file for the duration of that run. All Git calls during the run append to that file. The session ends with `Outcome: SUCCESS` or `Outcome: FAILURE`.

### Log location resolution

In order, first match wins:

1. The `-LogPath` parameter on the public command.
2. The `GITEASY_LOG_PATH` environment variable (set once in your profile for site-wide override).
3. Default: `%LOCALAPPDATA%\GitEasy\Logs`.

### Log filename

`<Command>-<UTC-timestamp>.log`, for example `Save-Work-20260502T143022Z.log`. The timestamp is UTC, ISO-style, filename-safe.

### Log encoding

UTF-8 without BOM. The same rule applies to commit message temp files.

### Pruning

Logs older than 30 days are removed automatically on each new write. The retention is set inside `Private\Start-GELogSession.ps1`. To change it, override at call time or in `Show-Diagnostic`. Logs that are still being written are never pruned.

### Helpers

| File | Role |
| --- | --- |
| `Private\Get-GELogPath.ps1` | Resolve the log directory (parameter > env var > default). |
| `Private\Start-GELogSession.ps1` | Create the directory, write the header, prune old logs, return the session object. |
| `Private\Add-GELogStep.ps1` | Append one Git call (step, exit code, stdout, stderr) to the log. |
| `Private\Complete-GELogSession.ps1` | Append the final outcome marker (`SUCCESS` or `FAILURE`) and any user-facing message. |
| `Private\Remove-GEOldLog.ps1` | Delete `.log` files older than the retention period. |
| `Private\Invoke-GEGit.ps1` | Optional `-LogPath` parameter; when set, every Git call appends to that file. |

### Public diagnostic command

`Show-Diagnostic` makes the logs accessible without the user knowing where they live:

| Form | Action |
| --- | --- |
| `Show-Diagnostic` | Open the most recent log file in the default editor. |
| `Show-Diagnostic -List` | List the most recent N logs (default 10) with timestamps and sizes. |
| `Show-Diagnostic -All` | Open the logs folder in Explorer. |
| `Show-Diagnostic -LogPath '...'` | Use a non-default log directory. |
