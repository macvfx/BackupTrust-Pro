# BackupTrust Pro 2.12 (33) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

On one Mac, macOS had BackupTrust Pro's notifications turned off in System Settings. Every notification the app sent was silently dropped, including the skipped-backup notices added in 2.11, and nothing in the app said so. This beta shows you whether notifications can reach you.

## New

- **Settings → Notifications shows the macOS permission** at the top. There are four states: allowed; allowed but with the alert style set to None, so notifications go only to Notification Center; off in System Settings, so every notification is dropped; or not decided yet.
  - **Open Notification Settings…** opens System Settings at BackupTrust Pro.
  - **Send Test Notification** sends one, so you can check it arrives.
  - When notifications are off, an orange note says the switches below have no effect.
  - The row updates when you come back from System Settings.
- **Each launch records the permission** in Settings → Logs → App Diagnostics as `Notification permission: …`.

If you installed 2.11, check this first: the skipped-backup notices only help if macOS lets them through.

## Validation

- 286 core tests, 1 skipped, 0 failures, including 5 new tests. Both editions build.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried:** the new Settings row in the running app.

Version bumped to 2.12 rather than a new build of 2.11, because Munki-managed Macs compare the version number, not the build number.

macOS 14 or later.
