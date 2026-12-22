# After-action report: Ares SSD replacement, 2026-12-19 to 2026-12-21

**Date:** 2026-12-19 to 2026-12-21
**Host:** Ares
**Status:** Replacement complete; follow-up verification open.

---

## Summary

Ares, the lab's administration laptop (a Dell Latitude 3580), showed ongoing disk errors on its internal WDC WD5000LPLX-75ZNTT0 500 GB drive. The first ext4 error on the root partition was recorded at 12:00:41 ET on 2026-12-18. On 2026-12-19 the engineering team ran a read-only diagnostic from a separate administration workstation. It found rising SCSI and ext4 error counters, a 1.5 Gbps SATA link and command timeouts. SMART could not be read in that check.

The operator then listed the Ares restic repository on Randy (14 snapshots, newest 2026-12-18 04:05), accepted the 500 GB capacity and asked the engineering team to choose the drive. The engineering team selected the PNY CS900 500 GB SATA SSD. The operator then cloned the disk with ddrescue, checked the cloned root partition with e2fsck, installed the SSD internally and booted Debian from it. The operator reported the swap complete at 16:19 ET on 2026-12-21.

Only the diagnostic and the stopped backup-route check are sealed. The clone, the file-system check, the swap and the first boot are known from the operator's reports and are unsealed. The root cause of the original errors is not established. No check by the engineering team after 16:19 ET on 2026-12-21 is on record, so this report does not claim that Ares is healthy on the new SSD.

## Timeline

All times are ET. SEALED means a sealed record with file hashes exists. OPERATOR-REPORTED means the operator reported it in chat or pasted terminal output, and it was recorded in working notes with nothing sealed.

| Date and time | Event | Verification level |
|---|---|---|
| 2026-12-18 12:00:41 | First ext4 error recorded on the Ares root partition (first_error_time) | SEALED |
| 2026-12-19 08:30 to 08:32 | Read-only diagnostic from a separate administration workstation: ongoing SCSI and ext4 errors, 1.5 Gbps link, command timeouts, SMART not readable | SEALED |
| 2026-12-19 08:44 | Attempt to verify the Ares backups on Randy stopped at the route check; nothing contacted | SEALED |
| 2026-12-19 about 09:10 | Operator's own listing of the Ares restic repository on Randy: 14 snapshots, newest 2026-12-18 04:05 | OPERATOR-REPORTED |
| 2026-12-19 about 09:45 | Ares back up; operator's SMART read: overall health PASSED, reallocated 0, pending 0, offline uncorrectable 0, CRC errors 0, no errors logged | OPERATOR-REPORTED |
| 2026-12-19 about 10:19 to 10:43 | Decision that 500 GB is enough; PNY CS900 500 GB chosen over Patriot P210 512 GB; order set up for the operator's review | OPERATOR-REPORTED |
| 2026-12-20 (evening) | Drive arrived with no transfer cable; operator's own USB-to-SATA adapter used; new SSD seen as blank /dev/sdb, same size as the old disk | OPERATOR-REPORTED |
| 2026-12-20 about 22:38 | Equals key on the Ares keyboard found not working; clone done with ddrescue instead of dd | OPERATOR-REPORTED |
| 2026-12-20 about 23:32 | Copy still running, estimate then about 7 hours | OPERATOR-REPORTED |
| 2026-12-21 by 10:21 | ddrescue finished: 500,107 MB, 100.00%, 3h 31m 25s, 0 bad sectors, 0 read errors | OPERATOR-REPORTED |
| 2026-12-21 before 16:19 | e2fsck -f on the cloned root partition: clean, 0 errors | OPERATOR-REPORTED |
| 2026-12-21 16:19 | SSD installed internally, Debian UEFI boot entry added in BIOS, booted into Debian, fstrim trimmed 165 GiB (177,134,510,080 bytes) | OPERATOR-REPORTED |

The only contact by the engineering team with Ares that is on record is the read-only diagnostic of 2026-12-19. The clone, the file-system check, the swap and the first boot are known from the operator's reports. The later backup-route check was sealed.

## What went well

- **The diagnostic probes made no deliberate changes on Ares.** The checks were read-only and ran from a separate administration workstation to Ares only. No reboot, remount, fsck, process kill or configuration change was made. Normal SSH login auditing on Ares was outside the team's control and would itself write to the disk. (Sealed diagnostic.)
- **The backup check stopped where the condition said to stop.** The independent security reviewer cleared one read-only check straight to Randy, and only if a route was already configured. The engineering team found none at 08:44 ET on 2026-12-19 and stopped. No connection was made, nothing was retried and nothing was written. (Sealed.)
- **The error evidence was measured, not assumed.** Over about 56 seconds the SCSI I/O error counter rose by 3,666 and the ext4 error counter by 2,712, while the drive was still enumerated and running. (Sealed diagnostic.)
- **Backup freshness was established before the swap.** The operator's own listing showed 14 snapshots with the newest dated 2026-12-18 04:05. (Operator-reported.)
- **The replacement drive matched the original in size.** The original disk and the new SSD both showed 500107862016 bytes. (Operator-reported.)
- **The clone was reported clean.** ddrescue reported 100.00% copied, 0 bad sectors and 0 read errors. (Operator-reported.)
- **The plan kept the clone and the original apart at boot.** The clone carries identical file-system UUIDs, so the recorded plan was not to boot with both drives attached. The record does not show that both drives were ever attached at boot. The operator later reported e2fsck -f on the cloned root partition as clean, with 0 errors. (Operator-reported.)
- **The swap was completed by 16:19 ET on 2026-12-21.** The operator reported the internal install, the Debian UEFI boot entry, the first boot from the SSD and the fstrim run. (Operator-reported.)

## What did not go to plan or was not completed

- **The backup-route check stopped with no result.** At 08:44 ET on 2026-12-19 no pre-configured, pre-verified route to Randy existed. The team obtained no storage path, snapshot count, newest snapshot names, timestamps or sizes. Backup freshness rests on the operator's own listing, not on the team's attempt.
- **SMART was unreadable in the first check.** The batch-mode account had no root rights, so sudo needed a password and the non-root smartctl could not open the device. SMART health, attributes and the error log were not obtained in the sealed check.
- **Media failure versus link failure was never separated.** The operator's later SMART read showed no media errors, but it was taken after Ares came back up and is unsealed. How Ares was brought back up, and whether the errors continued after the restart, are not recorded.
- **The drive arrived without a transfer cable.** The operator used their own USB-to-SATA adapter instead.
- **The keyboard fault shaped the tool choice.** The equals key did not work on 2026-12-20, so ddrescue was used instead of dd, whose operands need that character. A number of other keys had already been reported as not working on 2026-12-19 at about 10:32 ET. The cause was not confirmed, and whether the fault was resolved is not recorded.
- **The early estimate was far above the result.** At about 23:32 ET on 2026-12-20 the estimate was about 7 hours. The reported elapsed time was 3h 31m 25s. Why the estimate was longer is not recorded.
- **The clone, check and fstrim output was not sealed.** No raw terminal capture of the clone, the e2fsck run or the fstrim run was sealed. The values are as the operator reported them. The time of the e2fsck run is not recorded.

## Lessons

1. **Pre-verify a route to Randy before it is needed.** The backup check on 2026-12-19 stopped at the route check because no pre-configured, pre-verified route to Randy existed, and setting one up was a separate decision. Backup freshness then had to come from the operator's own listing.
2. **Arrange root-level read access for the diagnostic account.** SMART was not readable on 2026-12-19 because the batch-mode account had no root rights. As a result, media failure and link failure were not separated, and the later unsealed SMART read showed no media errors.
3. **Seal the output of the steps that matter most.** The copy (ddrescue), the file-system check (e2fsck) and the trim (fstrim) are the main steps of the replacement, and no raw output of any of them was sealed. Their results can only be reported, not shown.
4. **Check hardware kits when the drive is ordered.** The SSD arrived on 2026-12-20 with no transfer cable, and the operator's own USB-to-SATA adapter filled the gap.
5. **Choose the cloning tool with the keyboard in mind.** The equals key failure on 2026-12-20 led to choosing ddrescue instead of dd, because dd takes operands of the form if=, of= and bs=. ddrescue, which was used with the recorded command ddrescue -f /dev/sda /dev/sdb, avoided the problem.
6. **Treat a copy-time estimate as provisional.** The estimate of about 7 hours at 23:32 ET on 2026-12-20 ended at 3h 31m 25s.
7. **Keep the cloned drive and the original apart at boot.** The clone carries identical file-system UUIDs, which is why the recorded plan was not to boot with both attached.

## Open items

1. SMART baseline of the new SSD and a read-only check of its error counters.
2. Confirmation that the Ares services and the backup job work from the new drive, and that a fresh backup to Randy completes.
3. Disposition of the old spinning drive.
4. Root cause of the original errors (drive versus SATA link) is undetermined; the operator's SMART output after the restart showed no media errors.
5. The keyboard fault.
6. Raw terminal output of the clone, fsck and fstrim was not sealed.

## Limits of this record

- The root cause of the disk errors is not established. The sealed evidence is consistent with a failing disk or a failing SATA link, which is an inference.
- SMART was not obtained in the sealed check, and media failure was not distinguished from a link fault.
- The team's backup verification ended at the route check with no result.
- The repository listing, the SMART values after the restart, the clone, the e2fsck result, the swap, the first boot and the fstrim result are operator-reported and unsealed.
- Not recorded: any integrity check of the backup repository, and the full snapshot list and sizes.
- The backup scheduling mechanism was not identified, and cron was not checked.
- Not recorded: any SMART self-test.
- Not recorded: whether the clone source was mounted during the copy, and whether Ares booted from its own disk or from a live USB at the time.
- Not recorded: the exact clone options beyond -f, and any map file.
- Not recorded: the order time, the price and the reason for choosing the PNY drive.
- Not recorded: how Ares was brought back up, whether errors continued after the restart, the time of the e2fsck run, the clone start and finish times, the ddrescue version and map file use, whether the boot entry needed anything beyond the BIOS menu, and the name of the boot entry.
- Not recorded: any post-swap health, service, dashboard or backup check, and any read-only check by the engineering team after 16:19 ET on 2026-12-21.

## Evidence and sources

### Companion documents in this folder

- ares-disk-error-diagnosis-2026-12-19.md: the diagnostic, the backup-route check and the SMART read after the restart.
- ares-ssd-selection-and-clone-2026-12-20.md: the drive choice, the cable gap, the keyboard fault and the clone.
- ares-ssd-swap-and-first-boot-2026-12-21.md: the e2fsck run, the swap, the first boot and fstrim.

### Sealed packets and unsealed facts

| Fact group | Sealed packet | SHA-256 |
|---|---|---|
| First ext4 error time (2026-12-18 12:00:41 ET); read-only diagnostic of 2026-12-19 08:30 to 08:32 ET (counters, link, SMART not readable, method) | ares-disk-check-20261219 | Packet summary: 01b4e517b66d1431788ca54acba269b6052a5449fe4aae87b130677c3d4e4d2a. Checksum list: d69ec0d719e4b2603e668c5e3a215358f206d859309c11921808d3b83b4339ae |
| Backup-route check stopped at 08:44 ET on 2026-12-19, nothing contacted | randy-ares-backup-check-20261219 | Packet summary: 145c5a0d9ae5ef51158539a4e9fd89b3929a0dbfa284576047455727537653b9. Checksum list: e0501f806e635f3f33a44ea09469e8758556e893477314b9eb736e4c16123a37 |
| Repository listing (14 snapshots, newest 2026-12-18 04:05) | none | operator-reported, no sealed capture |
| SMART read after the restart; drive choice; arrival and cable gap; equals key fault; ddrescue command and result; estimate; e2fsck result; swap, boot entry, first boot, fstrim | none | operator-reported, no sealed capture |
