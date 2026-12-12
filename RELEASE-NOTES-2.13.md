# BackupTrust Pro 2.13 (34) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

This beta is for testing. It changes how backups replace files, and makes restoring encrypted backups less repetitive.

## Fixes

- **A failed or cancelled copy no longer loses the previous copy.** When a backup replaced a file, it deleted the old copy first and then wrote the new one. If the copy failed (a dropped NAS, a full disk, a failed verification, a cancel), the destination was left with neither. Each file is now written under a hidden temporary name in the same folder (`.btpartial-…`), checked, and only then swapped in over the old one. This applies to plain and encrypted destinations, overflow, and Version and Keep. Abandoned temporary files older than an hour are removed on the next run.
- **Encrypted restore with Replace** decrypts each file completely before it replaces the existing copy.
- **Return no longer runs a restore twice.** After a restore finished, Restore… stayed the default button, so pressing Return ran it again and, with Replace ticked, overwrote what had just been restored. Done is now the default, with Reveal Restored Files beside it.

## New

- **The recovery key is remembered until BackupTrust quits.** A key chosen in Restore Files… or Test a Restore… is used for every later restore or test of a backup it opens, so restoring several folders asks once. It is held in memory only, never on disk or in the Keychain, so a stolen Mac still cannot read its own backups. Forget Keys in the restore sheet drops it sooner.
- **The restore sheet reopens with the last backup and restore folders.**

## Validation

- 305 core tests, 1 skipped, 0 failures, including 19 new tests for the safe file replacement. Both editions build.
- Plain and encrypted backups to an SMB NAS and an encrypted restore were tried on one Mac with a test build.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried:** a backup that replaces a changed file on real NAS or LucidLink storage, and the remembered key in the notarized build.

Version bumped to 2.13 rather than a new build of 2.12, because Munki-managed Macs compare the version number, not the build number.

macOS 14 or later.
