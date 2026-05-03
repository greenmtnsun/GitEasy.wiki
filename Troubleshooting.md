# Troubleshooting

## Where do I find what really happened?

Every time you run a GitEasy command, GitEasy writes a small log file describing exactly what happened. If a command fails, the error message will end with `Details: <path-to-log-file>`. Open that file in a text editor to see the full story.

If you missed the path or want to look at a recent log:

```powershell
Show-Diagnostic
```

That opens the most recent log in your default editor. Other forms:

```powershell
Show-Diagnostic -List       # Show the 10 most recent logs with timestamps and sizes.
Show-Diagnostic -All        # Open the logs folder in Explorer.
```

## Where are the log files kept?

By default, in:

```text
%LOCALAPPDATA%\GitEasy\Logs
```

You can override the location two ways:

- **Per call:** pass `-LogPath` on the command, e.g. `Save-Work -LogPath 'D:\my-logs'`.
- **For the whole session or machine:** set the `GITEASY_LOG_PATH` environment variable.

## How long are logs kept?

Logs older than 30 days are automatically removed the next time a GitEasy command writes a log. Recent logs are never touched.

## A clean save can still have unpublished work

A clean working area can still have saved changes that have not been published. Run:

```powershell
Save-Work
```

If there is unpublished work and a published location is configured, GitEasy will publish it for you and report:

```text
Published 3 saved change(s) to 'main'.
```

If you want to skip publishing on purpose:

```powershell
Save-Work -NoPush
```

## Save-Work says it cannot save

A few things can block Save-Work safely:

- **A merge or other operation is already in progress.** Finish or cancel that operation first. The error will name the kind of operation.
- **There are unfinished conflicts.** Two versions of the same file disagree. Open the named files, decide which version to keep (or combine them), then run Save-Work again.
- **You are not in a project folder.** Move into your project folder first.
- **No working area is active.** Use `Switch-Work` or `New-WorkBranch` to start one.

In every case, the error message points to a log file under the `Details:` line with the full technical explanation.

## What if I do not have a published location yet?

`Save-Work` works even when no remote is configured. It saves your work locally and prints:

```text
No published location is configured. Saved locally only.
```

When you set up a published location later, the next `Save-Work` will publish everything that has been saved up to that point.

## I want to see the same detail without opening a file

Add `-Verbose` to any GitEasy command to see the technical detail in your console as the command runs:

```powershell
Save-Work 'fix readme' -Verbose
```

## For people comfortable with Git

The log file under the path above contains the full Git command line, exit code, stdout, and stderr for every step of the run. The format is plain text and self-contained. To send a log to a colleague for diagnosis, just attach the file.
