# Public Commands

These pages document the supported GitEasy command surface. Prefer GitEasy commands before raw Git commands.

| Command | Source file | Synopsis |
| --- | --- | --- |
| [[Clear-Junk|Public-Clear-Junk]] | `Public\Clear-Junk.ps1` | Find or remove ignored files in the active project folder. |
| [[Find-CodeChange|Public-Find-CodeChange]] | `Public\Find-CodeChange.ps1` | Show a friendly summary of what has changed in your project folder. |
| [[Get-Updates|Public-Get-Updates]] | `Public\Get-Updates.ps1` | Get the latest updates from where the project is published, without merging them. |
| [[Get-VaultStatus|Public-Get-VaultStatus]] | `Public\Get-VaultStatus.ps1` | Report which credential storage GitEasy will use for saved logins. |
| [[New-Release|Public-New-Release]] | `Public\New-Release.ps1` | Mark the current saved point as a named release version. |
| [[New-WorkBranch|Public-New-WorkBranch]] | `Public\New-WorkBranch.ps1` | Start a new working area for an isolated task, fix, or doc change. |
| [[Reset-Login|Public-Reset-Login]] | `Public\Reset-Login.ps1` | Forget any saved login for the active project folder so it can be set up again. |
| [[Restore-File|Public-Restore-File]] | `Public\Restore-File.ps1` | Restore a single file to its last saved state without touching anything else. |
| [[Save-Work|Public-Save-Work]] | `Public\Save-Work.ps1` | Save your work and (by default) publish it to where the project is shared. |
| [[Search-History|Public-Search-History]] | `Public\Search-History.ps1` | Search saved-point history for a specific text. |
| [[Set-Ssh|Public-Set-Ssh]] | `Public\Set-Ssh.ps1` | Configure or convert the published location to SSH-based access. |
| [[Set-Token|Public-Set-Token]] | `Public\Set-Token.ps1` | Configure or update the HTTPS published location for token-based login. |
| [[Set-Vault|Public-Set-Vault]] | `Public\Set-Vault.ps1` | Choose where saved logins are stored, and optionally write a starter ignore list. |
| [[Show-Change|Public-Show-Change]] | `Public\Show-Change.ps1` | Show what has changed in your project folder. |
| [[Show-Diagnostic|Public-Show-Diagnostic]] | `Public\Show-Diagnostic.ps1` | Open or list the diagnostic log files written by GitEasy. |
| [[Show-History|Public-Show-History]] | `Public\Show-History.ps1` | Show recent saved points in a readable form. |
| [[Show-Releases|Public-Show-Releases]] | `Public\Show-Releases.ps1` | Show the named releases recorded in the active project. |
| [[Show-Remote|Public-Show-Remote]] | `Public\Show-Remote.ps1` | Show where the active project folder is published. |
| [[Switch-Work|Public-Switch-Work]] | `Public\Switch-Work.ps1` | Switch to another existing working area. |
| [[Test-Login|Public-Test-Login]] | `Public\Test-Login.ps1` | Verify that GitEasy can talk to the published location. |
| [[Undo-Changes|Public-Undo-Changes]] | `Public\Undo-Changes.ps1` | Throw away unsaved changes and return the working area to its last saved state. |

## Related Pages

- [[Home]]
- [[Private Helpers|Private-Helpers]]
- [[Architecture]]
- [[Troubleshooting]]

<!-- ge-module-version: 1.5.0 -->
