# BackupTrust Pro — User Guide

Current testing release: **2.15 (39)**.

BackupTrust Pro provides scheduled folder backups, filters, verification, overflow handling, destination locking, reconnect waiting, diagnostics, and logs. The sections below cover its direct-access, script, update, and proactive SMB preparation behavior.

## Direct Filesystem Access

Pro is not App Sandbox-enabled and does not activate security-scoped access during a backup run. The operator must still have normal macOS read permission for the source and write permission for each destination. If a stored folder moves, use **Change…** in the plan editor and select the correct folder again.

This direct-access model is intended for managed storage environments where sandbox bookmark behavior is unsuitable. It does not bypass filesystem permissions, share ACLs, Full Disk Access requirements, or offline storage.

## Confirming Scheduled Plans Are Running

Open **Settings → Logs → App Diagnostics**. Every scheduled run writes a line when it fires (`scheduled run firing`), then either `N copied, M failed | session log: …` when it finishes, or `scheduled run skipped: <reason> — retrying in 300s` if it could not start. An hourly plan should write one entry an hour. A skipped run is retried after 5 minutes. Each completed run also has its own session log in the Logs folder.

The **Next:** time in the menu bar is never earlier than now. A plan that is overdue shows about 15 seconds from now.

Since 2.11, skipped runs also notify. When the second scheduled run in a row is skipped because the source, every destination, or saved access is missing, macOS shows one notification for the whole outage, with the time skipping began. When a run completes again, a second notification says backups are running again. Both follow the switches in **Settings → Notifications**. A run that finds nothing to copy stays silent, so its session log ending in `Run complete: 0 copied, 0 failed` is the proof it ran.

None of this reaches you if macOS has BackupTrust Pro's notifications turned off. **Settings → Notifications** shows the permission at the top, with **Open Notification Settings…** and **Send Test Notification**, and each launch records it in App Diagnostics as `Notification permission: …`.

## Keep Running

Scheduled plans only run while BackupTrust Pro is open. **Settings → General → Keep running** (on by default, from 2.10) checks every 5 minutes and reopens the app if it stopped for any reason other than its own **Quit** button: a crash, a force quit, or an installer or another app closing it. macOS may list it under **System Settings → General → Login Items** as a background item and ask you to allow it.

- **Quit** from the menu bar is treated as on purpose: Keep Running leaves the app closed until you open it again.
- If the app stops three times within 30 minutes, Keep Running gives up until you open it by hand.
- Only one copy runs at a time. A second copy quits as soon as it starts, so no plan runs twice.
- Launches, quits (with the reason) and reopens are written to **App Diagnostics**. If the previous session ended without a quit being recorded, the next launch says so.

## Menu Bar Buttons

**Refresh** and **Back Up All Now** are the two large buttons. Refresh re-checks the source and destination volumes immediately. Back Up All Now (`Cmd+B`, blue) starts every enabled plan and reads **Backing Up…** while any plan is running. A status line above them shows "Checking volumes…", "Volumes checked at <time>" or "Backing up N plans…". Settings (`Cmd+,`), Logs, Help, Updates and Quit (`Cmd+Q`) are the smaller links below.

## Cancelling a Backup

**Cancel** on a plan card stops the run at any stage, including part way through a file, usually within a second or two, for scheduled and manual runs alike. The button shows **Stopping…** until the run has ended. The unfinished copy is removed, a file it was replacing is left as it was, and the remaining files are copied on the next run. A cancelled run skips mirror deletions and old-version cleanup.

## Old Versions and File Dates

With **Version and keep**, each run that replaces files saves the old copies in one folder under `_BackupVersions`, named for when the run started. The **Retention** limit counts those runs, not versions of each file. Cleanup never removes the old copies the run has just saved.

Copied files keep the original modification date. The dates are checked at the end of each run, and any a server will not keep are listed in the session log. Files copied to a network share before 2.15 may show the time of the copy until they are copied again.

## Refresh Paths and LucidLink Troubleshooting

In **Settings → Plans**, edit the affected plan and open **Diagnostics → Refresh Paths**. This checks the saved folders without starting a backup, requesting mounts, or writing test files to those folders. The result shows how many paths are available; **Settings → Logs → App Diagnostics** records the saved path, matched mount and availability for each path.

Version 2.3 recognizes nested mounts. For example, a folder at `/Volumes/Example_Cloud/Example_Filespace/Docs` can belong to the mounted filesystem `/Volumes/Example_Cloud/Example_Filespace`; the grouping directory `/Volumes/Example_Cloud` is not assumed to be the mount. Bare directories left behind by disconnected volumes are not accepted as mounted filesystems. Pro uses the saved folder path directly, without substituting a bookmark-resolved location. Use **Change…** when you intend to change the saved folder.

For a detected or previously identified Lucid path, Pro checks installed **lucid** and **lucid2**, captures their versions and status, and compares the reported mount with the selected folder and macOS's mounted-volume list. These checks run before backup attempts and during explicit refresh; **Run Diagnostics** includes them too. An inactive newer client does not invalidate a working Classic client. An available CLI version alone does not prove a filespace is linked or mounted.

CLI checks are observational: they do not mount, unmount, restart a client or upload support data. Missing CLI tools, timeouts, or unrecognized/default-instance status produce diagnostic warnings rather than an additional backup veto. Multiple-instance configurations may need manual inspection. A linked, mounted client can still encounter cloud or filesystem errors during reads; consult the recorded status and backup results.

**Run Diagnostics** goes further than Refresh Paths: it lists and reads the source, writes temporary destination probes, tries a sample copy and attempts cleanup. Its full results are saved in Logs. Normal backup attempts rejected for unavailable paths now also write App Diagnostics entries before returning.

Availability still uses a directory check with a 2.5-second wait limit; the general offline indicator does not distinguish every permission error, missing folder and timeout. The **Refresh** button inside Logs only reloads log files. **Back Up Now** refreshes availability and starts a backup if checks pass.

## Pre- and Post-Backup Scripts

Each plan may run an optional zsh script before or after the backup. Configure scripts in **Settings → Plans → Scripts**.

- A pre-script can abort the backup when **Abort on failure** is enabled.
- Each script has a bounded timeout from 30 seconds to 30 minutes.
- **Test Run** executes the configured script intentionally and reports its result.
- Script output and outcome are recorded in the plan session log.

Scripts run with the signed-in user's inherited environment and authority. Review every script before enabling it, avoid embedding credentials, and use fictional or disposable fixtures for tests.

## Prepare Offline SMB Volumes

In SMB Connect 0.7.4 or later, configure every required share with:

1. a unique **Mount Name** matching the first component of the stored `/Volumes` path;
2. saved credentials;
3. **Allow apps to request this volume** enabled.

Then enable **Settings → General → Prepare offline SMB volumes before backups**. The setting is off by default and applies to both manual and scheduled runs.

For the fictional destination `/Volumes/Example_Archive/Backups/Example_Project`, BackupTrust sends only `Example_Archive` and a correlation UUID using `smbconnect://v1/mount`. It does not receive the server address or credentials. It waits for the complete stored path and refreshes normal availability afterward.

BackupTrust groups requirements by Mount Name, coalesces concurrent requests for the same volume, and serializes different-volume requests. It sends at most one request per missing volume. A stale empty directory under `/Volumes` is not treated as a mount. A genuinely mounted volume is not remounted merely because the required relative folder is absent.

For an eligible offline path, use **Mount with SMB Connect** or **Try Again** in the menu bar. **Cancel Mount** stops BackupTrust's bounded wait, but cannot recall a URL already delivered to SMB Connect. Logs record the Mount Name, UUID, elapsed time, and factual outcome.

A timeout means BackupTrust did not observe the required filesystem path within the wait period. SMB Connect v1 has no refusal response, so do not interpret or report the timeout as a refusal. Review both apps' diagnostics.

The preparation result stays on the plan card with the time it happened, and is removed automatically once every required path is available again. An orange notice on the card is therefore current: a backup that later reached the share clears it within about a minute.

After preparation, a missing source still aborts. A plan with no reachable destination still aborts. If at least one destination is reachable, existing partial-destination behavior is preserved and unavailable destinations remain explicit in the UI and logs.

## Reconnect Waiting Is Separate

Proactive preparation occurs before a run reaches its normal availability gates. The existing three-minute reconnect wait applies only when a destination disappears after copying has started. SMB Connect auto-reconnect may restore that active mount, but it is a different workflow from the Pro pre-run request.

## Encryption

A destination can be encrypted, so files written there are unreadable without its
recovery key. Each file becomes an Apple Encrypted Archive with an added `.aea`
extension. The choice is per destination, so one plan can copy to a local drive in
the clear and to a NAS encrypted in the same run.

Pro holds only the public half of the key, which is all that encrypting needs. So a
scheduled run needs no password and cannot be stopped by a locked Keychain, this
Mac cannot read its own encrypted backups, and **the recovery key file saved when
the key is created is the only way to decrypt them.** Lose it and the backups are
unrecoverable by anyone.

**Setting up:** Settings → Encryption → **Create Key…**, save the recovery key file
somewhere separate from the backup, then choose that key from the lock menu under a
destination in the plan editor. **Encrypt all destinations with…** applies one key
across a plan, including the overflow destination — assign it there too, or
oversized and long-named files land in the clear, which the editor warns about.

**On the destination**, a `BackupTrust` folder appears holding `encryption.json`
(which key this folder uses, by name and fingerprint; no secret in it),
`README-RESTORE.txt`, and an executable `restore-encrypted-backup.sh` that restores
the folder with only `aea`, part of macOS 12 and later. <!-- claim-check: allow -->

**Restoring:** Settings → Encryption → **Restore Files…**, or the **Restore…**
button beside an encrypted destination in the plan editor. Choose the backup, its
recovery key file and a destination folder; the structure is rebuilt and restored
files keep their original dates. Existing files are skipped rather than replaced
unless you ask, previous versions are excluded unless you ask, and a file that
fails to decrypt is named while the rest still restore.

A recovery key chosen for **Restore Files…** or **Test a Restore…** is remembered
until BackupTrust quits, so restoring several folders asks for it once. It is held
in memory only, never on disk or in the Keychain; **Forget Keys** in the restore
sheet drops it sooner. The sheet also reopens with the last backup and restore
folders.

To get a lost or damaged file back where it was, restore into the original
folder, with **Replace** ticked if a broken copy is there. If **Restore into** is
the encrypted backup folder itself, the sheet warns: the restored files would sit
unencrypted next to their encrypted copies until you delete them.

**Checking a backup opens** without restoring anything: Settings → Encryption →
**Test a Restore…** decrypts a
sample with the recovery key and names anything that fails, decrypting in memory so
no plaintext is written. This is not the same as **Verify after copy**, which on an
encrypted destination can only confirm that a complete, readable archive landed —
all a machine holding no private key can confirm. Run Test Restore after setting up
an encrypted plan, and occasionally afterwards.

**Checking a backup opens** without restoring anything: Settings → Encryption →
**Test a Restore…** decrypts a
sample with the recovery key and names anything that fails, decrypting in memory so
no plaintext is written. This is not the same as **Verify after copy**, which on an
encrypted destination can only confirm that a complete, readable archive landed —
all a machine holding no private key can confirm. Run Test Restore after setting up
an encrypted plan, and occasionally afterwards.

**What is not hidden:** filenames, folder structure, file sizes and modification
dates stay visible on the destination. Only contents are encrypted.

**Turning encryption on for a destination that already holds backups** re-copies
everything in encrypted form and leaves the unencrypted copies in place, with a
warning naming how many. Mirroring will not remove them; delete them yourself once
the encrypted copies check out.

**Two limits:** a folder holds one key — pointing a different key at a folder that
already has encrypted files is refused, so use a different folder. And on Synology
DSM 7 encrypted shares the ~143-byte filename component limit drops to 139 for
encrypted destinations, because `.aea` spends four bytes.

What to try in this testing build, and what to report, is in
[ENCRYPTION-TESTING.md](ENCRYPTION-TESTING.md).

## Backing Up Code Folders

For a folder of code projects, three things keep a backup small and free of secrets. Enable them per plan in Settings.

- **Excluded Directories.** Turn on the **Xcode & Swift** preset for `DerivedData`, `.build`, `build`, Xcode's compilation and module caches (folders ending `.noindex`, `SwiftExplicitPrecompiledModules`, `XCBuildData`), `.dSYM` and `.xcarchive`. Add **Python & Dev Tools** for `__pycache__`, `.venv` and similar. Rules match folder names only and ignore case, so `build` also skips a source folder with that name.
- **File Filters switches** (all off by default): skip credential files (`signing.env`, `.sentryclirc`, `.env`, `.p12`, `.mobileprovision`, SSH keys), skip compiler output files (`.o`, `.swiftmodule`, `.pcm` and similar), skip P5 container blocks (`.p5b`), and skip sparse files (1 GB or more using under a tenth of that on disk).
- **Include hidden files** if you want `.git` history in the backup. With it off, `.git`, `.venv` and `.claude` are skipped automatically.

In a mirror plan, turning on a skip removes matching copies already on the destination.

## Updates and Support

BackupTrust Pro includes **Check for Updates…** because it is distributed outside the Mac App Store. Nothing is downloaded or installed automatically. Use **Settings → Logs** and the correlated session and diagnostic entries when troubleshooting.

See [BackupTrust Pro Workflows](BackupTrust-Workflows.md) for setup examples.
