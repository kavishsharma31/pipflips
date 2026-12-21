# Pipflips

**Keep your mind busy while your AI works**

Play 2048, Minesweeper, Sudoku or Numberlink in a Codex tab. With monitoring enabled, a task in the selected project starts play automatically. When work finishes, a three-second countdown gives you time for one last move before the game pauses.

[Download RC2 for Windows x64](https://github.com/kavishsharma31/pipflips/releases/download/v0.3.0-rc.2/Pipflips-0.3.0-rc.2-win-x64.zip) · [SHA-256 checksum](https://github.com/kavishsharma31/pipflips/releases/download/v0.3.0-rc.2/Pipflips-0.3.0-rc.2-win-x64.zip.sha256) · [Privacy](PRIVACY.txt) · [Recovery](RECOVERY.txt)

## Install

Use Codex Desktop on Windows x64 with support for local plugins, app tabs and project hooks. Node.js and the listener are included. Setup uses your local Codex installation. No administrator privileges or developer tools are needed on supported systems.

1. Sign in to Codex Desktop and quit it fully. If upgrading from Beta 3 or RC1, [back up your data first](RECOVERY.txt).
2. Download **Pipflips-0.3.0-rc.2-win-x64.zip** above. GitHub's automatic source archives contain documentation only.
3. Choose **Extract All** into an empty folder. Read [PRIVACY.txt](PRIVACY.txt), then double-click **Install Pipflips.cmd**. Windows may hide the extension. Keep the extracted folder for removal.
4. After setup confirms success, open Codex Desktop. In a new local chat, type **@pipflips**, select Pipflips and submit the mention alone. Choose **Open app in tab**.
5. Press **Start** and follow onboarding. Select the exact folder where you work. Monitoring is optional. Automatic play requires your consent.
6. Open that project in Codex. Review all five commands in **Settings → Hooks**. Trust them only if you agree. Fully quit and reopen Codex, then start a task in that folder.

### Verify your download

From the download folder, run this in PowerShell before installing and compare the result with the [checksum](Pipflips-0.3.0-rc.2-win-x64.zip.sha256). If the values differ, stop.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Pipflips-0.3.0-rc.2-win-x64.zip'
```

## Uninstall

Quit Codex Desktop and end CLI tasks. Double-click **Uninstall Pipflips.cmd** in the same extracted folder. It removes the plugin, local marketplace, listener and matching hooks in the selected project.

**Saves and monitoring permission remain on this PC.** To revoke access first, note your project path and choose **Disconnect** in Pipflips. If you disconnected or switched projects, follow [the removal instructions](RECOVERY.txt) to pass each previous project folder to the uninstaller.

## Known limitations

- RC2 is a Windows x64 prerelease. The command launchers are unsigned. Stop if Windows or your organization blocks installation. Keep security protections enabled.
- Mention discovery and app presentation depend on the Codex version and policy. The native result may require choosing **Open app in tab**.
- Spaces and Unicode in profile paths were tested with disposable directories. Complex paths require Windows PowerShell. Managed environments may restrict it.
- Activity detection uses hooks for one authorized project. Tasks without a transcript path cannot activate play. Other activity in that folder, including CLI or background work, can sometimes count. Long quiet periods and missed events may pause games early.
- Setup retains previous package directories on supported upgrades. If installation stops, keep your data and consult [RECOVERY.txt](RECOVERY.txt).

This repository contains release documentation and checksums. Installable downloads are under [Releases](https://github.com/kavishsharma31/pipflips/releases).
