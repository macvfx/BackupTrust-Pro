# BackupTrust Pro Changelog

## 2.15 (39) — 2026-12-30 — Beta

- **Cancel stops a run at any stage**, including part way through a file, and now works for scheduled runs. The unfinished copy is removed and a file it was replacing is left as it was.
- **Old versions are no longer deleted too soon.** Each run saves its old copies in one folder, and the Retention limit counts runs that replaced files.
- **Files copied to a network share keep their original modification date.** Files copied by earlier versions keep the date they have until copied again.

Validation: 343 core tests, six skipped, zero failures; all five storage checks passed on an SMB NAS; both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.15 release notes](RELEASE-NOTES-2.15.md).

## 2.14 (35) — 2026-12-13 — Beta

- **Restoring to an SMB share no longer fails with "not enough room".** Network shares report the free-space figure the restore asked for as zero; the restore now reads free space the same way a backup does.
- **A warning when restoring into the encrypted backup itself**, because the restored files would sit unencrypted next to their encrypted copies. The restore is still allowed.
- Version bumped from 2.13 to 2.14 so Munki-managed Macs pick up the update.

Validation: 308 core tests, one skipped, zero failures; both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.14 release notes](RELEASE-NOTES-2.14.md).

## 2.13 (34) — 2026-12-12 — Beta

- **A failed or cancelled copy no longer loses the previous copy.** Files are written under a hidden temporary name, checked, then swapped in over the old one, for plain and encrypted destinations, overflow and Version and Keep. Encrypted restore with Replace decrypts each file fully before replacing.
- **The recovery key is remembered until BackupTrust quits**, in memory only, so restoring several folders asks once. The restore sheet also reopens with the last folders.
- **Done is the restore sheet's default button** once a restore finishes, so Return no longer runs it again.
- Version bumped from 2.12 to 2.13 so Munki-managed Macs pick up the update.

Validation: 305 core tests, one skipped, zero failures; both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.13 release notes](RELEASE-NOTES-2.13.md).

## 2.12 (33) — 2026-12-06 — Beta

- **Settings → Notifications shows whether macOS allows BackupTrust Pro's notifications**, with Open Notification Settings… and Send Test Notification. On the developer's Mac they were denied: every notification, including the 2.11 skipped-run notices, was dropped by macOS with nothing in the app to say so.
- **Each launch logs the permission** in App Diagnostics.
- Version bumped from 2.11 to 2.12 so Munki-managed Macs pick up the update.

Validation: 286 core tests, one skipped, zero failures; both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.12 release notes](RELEASE-NOTES-2.12.md).

## 2.11 (32) — 2026-12-06 — Beta

- **SMB preparation notes clear themselves.** One SMB Connect mount timeout left "required paths are still unavailable" on every plan card for about 41 hours, while the plans kept backing up hourly. An automatic preparation that found the volume already mounted never touched the old note. Notes now show the time they were set and are removed once every required path is available again.
- **Skipped scheduled runs notify.** The same outage skipped all scheduled runs for 3 h 20 min with no notification. From the second consecutive skip for a missing source, destination or saved access, one notification covers the whole outage, and another says when backups run again.
- In-app Help and Settings → Notifications describe the new notices.
- Version bumped from 2.10 to 2.11 so Munki-managed Macs pick up the update.

Validation: 281 core tests, one skipped, zero failures; both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.11 release notes](RELEASE-NOTES-2.11.md).

## 2.10 (31) — 2026-12-03 — Beta

- **Keep Running** (Settings → General, on by default) reopens BackupTrust Pro within 5 minutes if it stops for any reason other than its own Quit button. Added after the app stopped unnoticed and missed about nine days of scheduled backups: launch at login only starts the app at login, so nothing reopened it. It stops after 3 reopens in 30 minutes, so an app that keeps crashing doesn't loop.
- **Only one copy runs.** A second copy quits at launch, before any plan is scheduled.
- **Launches and quits are logged** in App Diagnostics, with the reason for each quit. An unrecorded quit is reported at the next launch.
- Version bumped from 2.9 to 2.10 so Munki-managed Macs pick up the update.

Validation: both editions built; the universal DMG is Developer ID signed, Apple-notarized, stapled and Gatekeeper-accepted. See [2.10 release notes](RELEASE-NOTES-2.10.md).

## 2.7 (28) — 2026-11-09 — Beta

- An hourly plan could silently stop running for a day or more. A plan woken from the destination-lock queue could lose the race for the lock and give up without a log line, and its timer was only re-armed when a run finished, so it never ran again until relaunch or wake. It now waits its turn again.
- A scheduled run that cannot start (offline volume, expired saved access, busy window and so on) now logs the reason to the app diagnostic log and is retried after 5 minutes. Every scheduled run also logs when it fires, so an hourly plan leaves an entry every hour.
- The menu bar no longer shows a "Next:" time in the past. An overdue plan shows about 15 seconds from now. The menu bar, plan list and Schedule tab share one calculation.
- Menu bar buttons reorganized: Refresh and Back Up All Now are the two large buttons (Back Up All Now in blue); Settings, Logs, Help, Updates and Quit are quiet links; a one-line status shows what is happening.
- Version bumped from 2.5 to 2.7 so Munki-managed Macs pick up the update. An internal 2.6 (26) build was never published; its changes are included here.

Validation: 261 core tests, one skipped, zero failures; both editions built. See [2.7 release notes](RELEASE-NOTES-2.7.md).

## 2.5 (25) — 2026-10-25 — Beta

- A plan's "No destination volumes are currently available" error no longer outlives the outage that caused it. Previously it was cleared only by running the plan again, which on a daily schedule could be nearly 24 hours after the share reconnected. It now clears itself as soon as the periodic availability check confirms the volume is back.
- Added a **Refresh** button to the menu bar, next to Back Up All Now, to check volume availability immediately instead of waiting for the automatic check.
- Version bumped from 2.4 to 2.5 for this fix, rather than a new build of 2.4, so Munki-managed Macs pick up the update.

Validation: 255 core tests, one skipped, zero failures; both editions built. The universal Pro 2.5 (25) DMG passed Developer ID signing, Apple notarization, stapling, Gatekeeper and checksum checks. See [2.5 release notes](RELEASE-NOTES-2.5.md).

## 2.4 (24) — 2026-09-22 — Beta

- Restoring an encrypted backup no longer skips hidden files. A plan that includes hidden files backs `.env` up as `.env.aea`, which is still hidden, and **Restore Files…** passed over it silently while the restore script on the destination restored it. Affects 2.2 and 2.3.
- Mirror mode now removes hidden files that were deleted from the source.
- Hidden files on an overflow destination are now reported as reclaimable once the same file is on a main destination.
- What counts as backup content on a destination is decided in one place, shared by restore, mirror cleanup and overflow reclaim: BackupTrust's own folders, disk metadata, `.DS_Store` and AppleDouble `._` files are never restored, deleted or counted as failures.
- **Test a Restore…** samples exactly what a restore would read.
- About and Help state that Pro is a beta for testing only, with no support or warranty, and that keeping independent backups is the user's responsibility.

Validation: 255 core tests, one skipped, zero failures, seven of them new for these fixes; both editions built. The universal Pro 2.4 (24) DMG passed Developer ID signing, Apple notarization, stapling, Gatekeeper and checksum checks. The beta notice was checked on screen in About, Help and the Check for Updates alert. See [2.4 release notes](RELEASE-NOTES-2.4.md).

## 2.3 (23) — 2026-09-20 — Testing prerelease

- Match the actual mounted ancestor of a selected folder, including nested Lucid mounts, while rejecting stale mount directories.
- Use saved paths directly in Pro instead of substituting bookmark-resolved paths.
- Add **Refresh Paths** in the plan editor's Diagnostics section: check availability without starting a backup or requesting mounts, with results in App Diagnostics.
- For detected or saved Lucid paths, check installed `lucid` and `lucid2` versions and status, and verify the reported mount contains the selected path and exists in the OS mount list. An inactive other client does not invalidate a working client.
- Log saved paths and matched mounts when a run is rejected as unavailable, and include availability context in diagnostic sessions.
- Apply nested mount matching to destination reconnection and check the required destination folder.

Automated validation: 248 core tests, one skipped, zero failures; both editions built successfully. The universal Pro DMG passed signature, notarization, staple, Gatekeeper and checksum checks. An operator reported the affected Lucid Classic-to-SMB workflow working. See [2.3 release notes](RELEASE-NOTES-2.3-BUILD-23.md) for limitations and troubleshooting.

## 2.2 (22) — 2026-09-14 — Testing prerelease

- Added restoring encrypted backups from inside the app: **Restore Files…** in Settings → Encryption, and a **Restore…** button beside each encrypted destination in the plan editor. Until now this needed the restore script and a Terminal window.
- The original folder structure is rebuilt and restored files keep their original modification dates.
- Files already present in the restore folder are skipped rather than replaced unless asked, and previous versions under `_BackupVersions` are excluded unless asked for.
- The recovery key is checked against the backup's marker when chosen, so a wrong key is refused before anything is written.
- A pre-flight reports the file count and size and refuses to start when the restore folder lacks room. One file failing to decrypt is named in the summary while the rest still restore.
- **Test a Restore…** is unchanged and still writes nothing: it decrypts a sample in memory to prove a backup opens.

Automated validation covered the restore path directly: structure and contents, original dates, existing files left alone by default and replaced only on request, versions excluded then included, a wrong key refused before writing, one damaged file not stopping the others, cancellation, and the pre-flight counts. No run was made against an SMB NAS or a LucidLink volume, and neither the encryption nor the restore interface has yet been exercised by a person.

## 2.1 (21) — 2026-09-13 — Testing prerelease

- Added per-file encryption of chosen destinations, including the overflow destination. Files written to an encrypted destination become Apple Encrypted Archives with an added `.aea` extension.
- BackupTrust stores only the public half of an encryption key, so a scheduled run holds no secret and the Mac that wrote a backup cannot read it. The recovery key file saved when the key is created is the only way to decrypt those backups.
- A key is added only after its recovery key file has been saved and confirmed, and removing a key is refused while a plan still uses it.
- Each encrypted destination carries a marker naming its key, plain-text restore instructions, and an executable restore script that needs only the `aea` tool built into macOS.
- Added **Test a Restore**, which decrypts a sample with the recovery key and names anything that fails. Verify after copy cannot prove an encrypted backup decrypts; it confirms a complete, readable archive landed.
- Turning encryption on for a destination that already holds backups re-copies everything encrypted and leaves the unencrypted copies in place with a warning; mirroring does not remove them.
- Encryption is Pro only. Importing a plan into BackupTrust Standard has any encrypted destination refused rather than written unencrypted, while other destinations still run.

Automated validation covered encryption round trips across archive block boundaries including empty files, rejection of tampered, truncated and wrong-key files, mirror behaviour over successive runs, incremental runs, mixed encrypted and plaintext destinations, migration of an existing destination, encrypted overflow, and restoring with the stock `aea` tool. No run was made against an SMB NAS or a LucidLink volume, and the encryption interface has not yet been exercised by a person.

## 2.0 (20) — 2026-08-28 — Testing prerelease

- Corrected the in-app **Open Workflows Doc** action to open this dedicated Pro documentation repository.
- BackupTrust Standard continues to use its separate Standard documentation.

## 2.0 (19) — 2026-08-28

- Added default-off proactive preparation of missing saved SMB volumes before manual and scheduled runs through SMB Connect 0.7.4 or later.
- Added **Mount with SMB Connect**, **Try Again**, preparation status, and cancellation controls for eligible offline SMB paths.
- Added validated Mount Name and correlation UUID requests, bounded filesystem observation, same-volume coalescing, different-volume serialization, and correlated diagnostics.
- Distinguished true mounted filesystems from stale directories below `/Volumes` and rejected unsafe or duplicate-style mount identities.
- Preserved existing partial-destination behavior while making unavailable destinations explicit.
- Kept proactive pre-run preparation separate from the existing mid-run reconnect wait.

Automated validation covered the SMB request contract, path validation, mocked no-handler behavior, one-shot timeout, cancellation, stale mount points, concurrency, and both application editions. No destructive unmount or live NAS mutation was performed.
