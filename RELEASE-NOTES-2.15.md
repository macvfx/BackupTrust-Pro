# BackupTrust Pro 2.15 (39) — Beta

> **Beta — for testing only.** BackupTrust Pro is not a commercial product and comes with no support and no warranty. Keep your own independent backup of all data before and while using it. You are responsible for your data.

This beta fixes Cancel, old-version cleanup, and file dates on network shares.

## Fixes

- **Cancel now stops a run at any stage**, usually within a second or two: scanning, checking files on the destination, or part way through copying a file. Before, it waited for the current file to finish, and did nothing at all for scheduled runs. The unfinished copy is removed, a file it was replacing is left as it was, and the rest is copied on the next run. The button shows Stopping… until the run has ended, and the plan card then shows Cancelled.
- **Old versions are no longer deleted too soon.** With Version and keep, one run could save its old copies in several folders, each counting towards the limit, so cleanup could remove copies saved moments earlier. Each run now uses one folder, and cleanup never removes the folder of the run that is finishing. The Retention setting counts runs that replaced files, and now says so.
- **Files copied to a network share keep their original modification date.** Some servers replaced it with the time of the copy, without reporting an error. Dates are now set once the file is in place and checked at the end of the run; any the server will not keep are listed in the session log.

## Good to know

- Files copied by earlier versions keep the date they have until they are copied again.
- Old versions that were already deleted cannot be brought back.
- An enabled post-backup script now also runs after a cancel during scanning or checking, because the pre-backup script has already run by then.
- Cancelling an encrypted restore still finishes the file it is on.

## Validation

- 343 core tests, 6 skipped, 0 failures. Both editions build. All 5 storage checks passed on an SMB NAS.
- Cancelling part way through a 2 GB file, version folders and file dates were also confirmed in the app on an SMB NAS.
- Universal (arm64 + x86_64) DMG: Developer ID signed, Apple-notarized, stapled, and Gatekeeper-accepted.

**Not yet tried in the app:** cancelling a scheduled run, cancelling while files on the destination are being checked, file dates after a restore or an overflow copy, and LucidLink storage.

macOS 14 or later.
