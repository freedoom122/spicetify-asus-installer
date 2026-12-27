# Spicetify installer for Asus

Private migration of the owner's existing 36 enabled extensions, 13 disabled extension files, four custom app folders (three enabled), and configuration from Pateu_PC.

## Install

1. Download `Install-Spicetify.ps1` from the release (one file; customizations are embedded).
2. Open regular, **non-administrator** Windows PowerShell. Type `& "$env:USERPROFILE\Downloads\Install-Spicetify.ps1"` if you saved it in Downloads, or use the actual saved path.
3. This installer refuses to modify any Windows profile other than Asus. Follow the prompts if Spotify needs initial sign-in. It installs the official desktop client and Spicetify through WinGet if absent, imports your files, backs up previous customizations, rewrites Windows paths, and verifies that the 36 enabled extensions plus three enabled custom apps were injected before reopening Spotify.
4. After successful verification, the script removes its temporary extraction folder and its own downloaded script. It does not erase logs or your backup.

If you want to keep the installer, run it with `-KeepInstaller`. Run with `-VerifyOnly` to validate the embedded payload without patching Spotify. The installer does not migrate any Spotify account login or local storage.

Spotify updates can break extensions if no compatible Spicetify version is available. If a check fails, keep the error and backup rather than trying random scripts. See https://spicetify.app/docs/getting-started
