# BackupTrust Pro

BackupTrust Pro is the direct-access edition of BackupTrust for scheduled, incremental folder backup on macOS. The current beta is **2.15 (39)**.

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

It includes backup plans and schedules, verification, overflow routing, destination locking, reconnect waiting, diagnostics, logs, per-file encryption of chosen destinations, pre- and post-backup scripts, self-managed update checking, and opt-in proactive SMB preparation through SMB Connect 0.7.4 or later.

BackupTrust Pro has its own bundle identifier, display name, update behavior, and operator guidance. It does not replace or alter the sandboxed BackupTrust Standard edition.

Version 2.15 makes Cancel stop a run at any stage, including part way through a file and for scheduled runs, stops old versions being deleted too soon, and keeps original modification dates on files copied to a network share. Version 2.14 fixes encrypted restores to a network share, which were refused for lack of room, and warns when restoring into the encrypted backup itself. Version 2.13 no longer loses the previous copy of a file when a backup that replaces it fails or is cancelled, and remembers the recovery key for restores until the app quits. Version 2.12 shows in Settings → Notifications whether macOS lets the app's notifications through, with a button to fix it and a test. Version 2.11 clears SMB preparation notes from plan cards once their folders are available again, shows when each note was set, and sends a notification when scheduled backups keep being skipped because a volume is missing, and again when they resume. Version 2.10 added Keep Running.

Version 2.7 fixes hourly plans that could silently stop running when several plans share a destination, makes skipped scheduled runs log a reason and retry, stops the menu bar showing a "Next:" time in the past, and reorganizes the menu bar buttons around Refresh and Back Up All Now.

## Requirements

- macOS 14 or later on Apple Silicon or Intel;
- normal macOS filesystem permissions for every selected path;
- for proactive SMB preparation, SMB Connect 0.7.4 or later with a unique Mount Name, saved credentials, and **Allow apps to request this volume** enabled for each share.

BackupTrust Pro never reads SMB endpoints, passwords, or SMB Connect Keychain items and never mounts a share directly. It sends only the validated Mount Name and a correlation UUID, then observes its stored `/Volumes/<Mount Name>/<relative folder>` path.

## Documentation

- [BackupTrust Pro User Guide](BackupTrust-Pro-UserGuide.md)
- [BackupTrust Pro Workflows](BackupTrust-Workflows.md)
- [Release notes](RELEASE-NOTES-2.15.md)
- [Encryption testing guide](ENCRYPTION-TESTING.md)
- Earlier release notes: [2.14 (35)](RELEASE-NOTES-2.14.md), [2.13 (34)](RELEASE-NOTES-2.13.md), [2.12 (33)](RELEASE-NOTES-2.12.md), [2.11 (32)](RELEASE-NOTES-2.11.md), [2.10 (31)](RELEASE-NOTES-2.10.md), [2.9 (30)](RELEASE-NOTES-2.9.md), [2.8 (29)](RELEASE-NOTES-2.8.md), [2.7 (28)](RELEASE-NOTES-2.7.md), [2.5 (25)](RELEASE-NOTES-2.5.md), [2.4 (24)](RELEASE-NOTES-2.4.md), [2.3 (23)](RELEASE-NOTES-2.3-BUILD-23.md), [2.2 (22)](RELEASE-NOTES-2.2-BUILD-22.md), [2.1 (21)](RELEASE-NOTES-2.1-BUILD-21.md), [2.0 (20)](docs/releases/RELEASE-NOTES-2.0-BUILD-20.md)
- [Changelog](CHANGELOG.md)

## Distribution

This public repository contains operator documentation and signed beta builds. BackupTrust Pro application source code, signing material, notarization receipts, and internal engineering records are not published here.

## License

Free to use for your own business or work, including on client jobs. You may not sell,
redistribute or sublicense the software. The terms are the
[PolyForm Internal Use License 1.0.0](LICENSE).
