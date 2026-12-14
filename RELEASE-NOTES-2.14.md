# BackupTrust Pro 2.14 (35) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

This beta fixes encrypted restores to a network share, found while testing 2.13.

## Fixes

- **Restoring to an SMB share no longer fails with "not enough room".** The restore asked macOS for a free-space figure that network shares always report as zero, so any restore into a NAS folder was refused, however much room it had. It now reads free space the same way a backup does. If no figure can be read at all, the restore goes ahead, as a backup does.

## New

- **A warning when restoring into the encrypted backup itself.** If Restore into is the encrypted backup folder, or a folder inside it, the restore sheet warns that the restored files will sit unencrypted next to their encrypted copies until you delete them. The restore is still allowed. To get a lost or damaged file back where it was, restore into the original folder instead.

## Validation

- 308 core tests, 1 skipped, 0 failures, including 3 new tests. Both editions build.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried:** this build's restore to an SMB share, and a backup that replaces a changed file on real NAS or LucidLink storage.

Version bumped to 2.14 rather than a new build of 2.13, because Munki-managed Macs compare the version number, not the build number.

macOS 14 or later.
