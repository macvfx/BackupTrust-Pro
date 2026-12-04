# BackupTrust Pro 2.10 (31) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

Scheduled plans only run while the app is open. On one Mac the app stopped after a scheduled run and stayed closed for about nine days, with nothing logged and nothing to reopen it. Launch at login only starts the app at login. This beta makes sure the app keeps running, and that a stop leaves a record.

## New

- **Keep Running** in Settings → General, on by default. Every 5 minutes it checks whether BackupTrust Pro is open, and reopens it from Applications if it stopped for any reason other than its own **Quit** button: a crash, a force quit, or an installer or another app closing it.
  - Quitting from the menu bar's **Quit** button is respected until you open the app again.
  - After three reopens within 30 minutes it stops trying, so an app that keeps crashing at launch doesn't loop.
  - macOS may show it as a background item in System Settings → General → Login Items and ask you to allow it.
  - Only a copy installed in Applications turns it on.
- **Only one copy runs.** A second copy quits as soon as it starts, before any plan is scheduled, so no plan runs twice.
- **Launches and quits are logged** in Settings → Logs → App Diagnostics: where the app was opened from, whether Keep Running reopened it, and why it quit. If the previous session ended without a recorded quit, the next launch says so.

## Validation

- Both editions build. Keep Running is Pro only.
- Tested on the Release build: a second copy quits; a Keep Running check does nothing while the app is open; a Quit-button quit is left alone; the stop-after-three-reopens limit holds.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried:**
- Keep Running set up from an installed copy and reopening the app after a real stop. That needs this build installed in Applications.
- The core test suite was not re-run: this release changes only the app, not the backup engine.

Version bumped to 2.10 rather than a new build of 2.9, because Munki-managed Macs compare the version number, not the build number.

macOS 14 or later.
