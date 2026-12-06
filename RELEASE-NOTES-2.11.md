# BackupTrust Pro 2.11 (32) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

One SMB Connect mount that timed out left an orange "required paths are still unavailable" note on every plan card for almost two days. In that time the same plans backed up every hour without a problem, so it looked as if backups were failing when they weren't. The same outage also skipped every scheduled backup for over three hours without telling anyone. This beta fixes both.

## Fixes

- **SMB preparation notes clear themselves.** A note on a plan card about SMB Connect preparation now starts with the time it was set. It is removed once every folder it was about is available again, after at least a minute on screen. A note that is still showing is current.
- **Skipped backups now notify.** When the second scheduled run in a row is skipped because the source, every destination, or saved access is missing, macOS shows one notification for the whole outage, saying when skipping began. When a backup completes again, a second notification says backups are running again. The first skip stays silent, because a Mac waking before its network is up often causes one. Both follow the switches in Settings → Notifications.
- In-app Help (Troubleshooting) and Settings → Notifications describe the new notices.

A run that finds nothing to copy still sends no notification. Its session log, ending in `Run complete: 0 copied, 0 failed`, shows that it ran.

## Validation

- 281 core tests, 1 skipped, 0 failures, including 10 new tests for the two fixes. Both editions build.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried:** the new notices in the running app. A short run of a local test build only confirmed it launches and quits cleanly.

Version bumped to 2.11 rather than a new build of 2.10, because Munki-managed Macs compare the version number, not the build number.

macOS 14 or later.
