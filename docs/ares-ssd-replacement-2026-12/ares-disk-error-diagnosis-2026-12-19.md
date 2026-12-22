# Ares disk error diagnosis, 2026-12-19

**Date:** 2026-12-19
**Host:** Ares
**Status:** Diagnosis complete (read-only); root cause not established; the operator-reported parts are unsealed.

---

## Summary

On 2026-12-19 the operator asked for a full set of checks on Ares, the lab's administration laptop (a Dell Latitude 3580). The engineering team ran three read-only probe phases from a separate administration workstation, starting at 08:30 ET. The internal disk (a WDC WD5000LPLX 500 GB drive) was still enumerated and in the "running" state, but its error counters were rising during the check: the SCSI I/O error counter rose by 3,666 and the ext4 error counter by 2,712 in about 56 seconds. The SATA link was at 1.5 Gbps and the ATA error ring held command timeouts. SMART data was not obtained in the check, so a media fault could not be told apart from a cable or link fault, and the root cause is not established. A check of the backup repository on the storage server (Randy) by the engineering team stopped at the route check; the operator then listed the repository by hand and reported 14 snapshots, the newest dated 2026-12-18 04:05 (unsealed). After Ares came back up, the operator reported a SMART read with no errors logged (unsealed), and the replacement of the drive with a SATA SSD is documented in the following two documents.

## Method and safety

### Who asked and what was allowed

The operator asked on 2026-12-19 for: "Run a full set of checks on ares". The engineering team carried out the checks on 2026-12-19, starting at 08:30 ET, from a separate administration workstation to Ares only. The connection used SSH with strict host-key checking and batch mode (no prompts), with no forwarding of credentials or ports. No other host was contacted.

The checks were read-only:

- Each probe script was streamed to a shell on Ares over standard input, and its output was captured on the workstation.
- The team wrote nothing on Ares: no file was created under the root file system, the home directory, /tmp, /var or /dev/shm.
- There was no reboot, remount, fsck, process kill or configuration change.
- The record notes that normal sshd login auditing on Ares was outside the team's control and would itself write to the disk.

### The three phases

| Phase | Time (2026-12-19, ET) | Scope | SSH exit code | stderr |
|---|---|---|---|---|
| 1 | 08:31:12 to 08:31:13 | Shell builtins plus /proc and /sys only | 0 | Empty |
| 2 | 08:31:44 | Secondary read-only probes, each bounded by a 30 second timeout | 0 | Empty |
| 3 | 08:32:08 to 08:32:09 | Extra read-only probes: non-root smartctl, pstore names, full ext4 sysfs | 0 | One line |

### The one stderr line

Phase 3 wrote one line to stderr:

```
trigger_fs_error: Permission denied
```

It appeared because the walk of the ext4 sysfs directory reached a write-only trigger attribute. The read was refused and nothing was written.

## Findings

### Numeric counters

The first reading was taken in phase 1 (08:31:12 to 08:31:13 ET) and the second in phase 3 (08:32:08 to 08:32:09 ET). The elapsed time between them was about 56 seconds.

| Counter | Reading 1 | Reading 2 | Difference |
|---|---|---|---|
| SCSI ioerr_cnt on sda | 0x253688 (2,438,792) at 08:31:12 ET | 0x2544da (2,442,458) at 08:32:08 ET | 3,666 |
| ext4 errors_count on sda2 | 2,392,547 at 08:31:12 ET | 2,395,259 at 08:32:08 ET | 2,712 |
| ext4 first_error_time | 1797613241 = Friday 2026-12-18 12:00:41 ET | n/a | n/a |
| ext4 last_error_time | 1797687073 = Saturday 2026-12-19 08:31:13 ET | 1797687129 = 08:32:09 ET | about 56 seconds later |

The ext4 first_error_time was 1797613241 (Friday 2026-12-18 12:00:41 ET). The first_error_func was ext4_check_bdev_write_error (line 217, errcode 2). The last_error_func was ext4_journal_check_start (line 83, errcode 2). The ext4 msg_count was 4,796,439 and the warning_count was 96.

Other SCSI counters on sda: iodone_cnt was 0x30fddc and iorequest_cnt was 0x30fdde.

The drive was still enumerated and running while the errors were increasing. The rates over the check were about 65 SCSI I/O errors per second and about 48 ext4 errors per second.

### The drive

The internal disk was /dev/sda, a WDC WD5000LPLX 500 GB drive, with state "running", read-write flag 0 and 976773168 sectors.

### SATA link and error ring

The SATA link was negotiated at 1.5 Gbps, and the link speed limit was also 1.5 Gbps (the lowest SATA speed). The ATA device error ring held three entries: two Timeout entries and one Unknown entry. The device transfer mode was XFER_UDMA_6 and spdn_cnt was 0. The two SCSI hosts (ahci) were running.

### Mount table

The mount table listed the root file system as "rw,relatime,errors=remount-ro". It had not been remounted read-only. The EFI partition was listed as vfat rw.

### Partitions

| Partition | Size | Use |
|---|---|---|
| sda1 | 512 MiB | EFI |
| sda2 | about 464 GiB | Root, ext4 |
| sda3 | about 976 MiB | Swap, unused |

### Unreadable utilities

Several ordinary utilities could not be executed or read during the check because of input/output errors: findmnt, df, uptime, lsblk, dmesg, lsattr, stat and tee. These were readable: bash, timeout, ls, cat, ip, systemctl, journalctl, smartctl, sudo, sha256sum and mount.

### System state

systemd reported the system state as degraded with eight failed units: anacron, apparmor, apt-daily, apt-daily-upgrade, fwupd-refresh, logrotate, man-db and systemd-timesyncd. The persistent journal could not be iterated: "Failed to iterate through journal: Input/output error".

### Thermals and power

Power and thermals were fine. AC power was online and the battery was full at 100 percent. The CPU package read 47 to 50 C, the cores 44 to 50 C, the chipset 36.5 C and the ambient temperature 36 C. The network interfaces showed no RX or TX errors.

### Interpretation recorded by the team

The recorded interpretation was that the drive was still enumerated and running, but I/O errors were ongoing and increasing, the link was at 1.5 Gbps, and the ATA error ring showed command timeouts. This is consistent with a failing disk or a failing SATA link. It is an inference, not an established cause.

## What the check could not tell

**SMART was not obtained.** In batch mode, sudo needed a password, and the non-root smartctl could not open the device (Permission denied). SMART health, attributes and the SMART error log were therefore not obtained in this check.

**Media versus link was not separated.** Because SMART could not be read, media failure was not distinguished from a cable or link fault.

**The backup scheduling mechanism was not identified.** No restic or backup systemd timer existed on Ares; only the routine timers and dpkg-db-backup.timer were present. The Ares backup to Randy was therefore not scheduled by a systemd timer on Ares. It could be cron, anacron, or pushed from elsewhere. Cron was not checked, because its files are on the disk with the errors and the check did not need them.

## Backup verification

### The engineering team's attempt (sealed, no result)

The operator authorized the Ares backup verification path on 2026-12-19 with the words: "do what needs to be done". The independent security reviewer cleared exactly one read-only check: from the administration workstation straight to Randy, using an existing SSH key or alias already configured there. If none existed, the team was to stop and report. No hop through Ares or any other host was allowed.

The team's timeline on 2026-12-19:

| Time (ET) | Event |
|---|---|
| 08:44:32 | A local, read-only route check found that no pre-configured route to Randy existed. |

The team stopped at the route check, as the reviewer's condition required. No SSH connection was run, and there were no retries, no hops and no additions of keys or host entries. Nothing was written on the workstation or on Randy. Setting up a route was a change that needed a separate decision, and it was not attempted.

Not obtained from this run: confirmation of the storage path, the snapshot count, the newest snapshot names, and timestamps and sizes.

### The operator's own listing (unsealed)

At about 09:10 ET on 2026-12-19 the operator listed the Ares restic repository on Randy by hand. The restic tool is not installed on Randy ("restic: command not found"); it runs from Ares. The operator reported 14 snapshots, the newest dated 2026-12-18 04:05. No raw capture was sealed.

Not recorded: the full snapshot list and the sizes. Any integrity check of the repository is not recorded.

## SMART after the restart (unsealed, operator-reported)

The operator read the disk model and firmware from the Ares kernel log of 2026-12-19: WDC WD5000LPLX-75ZNTT0, 500 GB (466 GiB), firmware 02.01A02.

After Ares came back up on 2026-12-19 at about 09:45 ET, the operator reported this SMART output:

| Item | Reported value |
|---|---|
| Overall health | PASSED |
| Reallocated_Sector_Ct | 0 |
| Current_Pending_Sector | 0 |
| Offline_Uncorrectable | 0 |
| UDMA_CRC_Error_Count | 0 |
| G-Sense_Error_Rate | 37222 |
| Error log | "No Errors Logged" |

These values are unsealed; no raw capture was sealed. They do not explain the error counters in the sealed check.

Not recorded: how Ares was brought back up (reboot or power cycle), whether the I/O errors seen in the earlier check continued after the restart, and any SMART self-test.

The operator also reported at about 10:32 ET on 2026-12-19 that a number of keys on the Ares keyboard did not work. The cause was not confirmed that day.

## Limits of this record

- The root cause of the disk errors is not established. The evidence is consistent with a failing disk or a failing SATA link.
- SMART health, attributes and the SMART error log were not obtained in the sealed check.
- Media failure was not distinguished from a cable or link fault.
- The mechanism that schedules the Ares backup was not identified. Cron was not checked.
- The engineering team's backup verification ended at the route check with no result. The storage path, the snapshot count, the newest snapshot names, timestamps and sizes were not obtained by the team.
- The repository listing (14 snapshots, newest 2026-12-18 04:05) and the SMART values after the restart are operator-reported and unsealed. The full snapshot list, sizes and any integrity check of the repository are not recorded.
- How Ares was brought back up, whether the I/O errors continued after the restart, and any SMART self-test are not recorded.
- Addresses, host aliases, interface names, kernel and package versions and boot times were removed from the source record on purpose and are not restored here.

## Evidence and sources

| Fact group | Sealed packet | SHA-256 values |
|---|---|---|
| Method, phases, counters, link, error ring, mount table, partitions, unreadable utilities, system state, thermals and power, SMART not obtained, backup timer finding | ares-disk-check-20261219 | Packet summary: 01b4e517b66d1431788ca54acba269b6052a5449fe4aae87b130677c3d4e4d2a. Checksum list: d69ec0d719e4b2603e668c5e3a215358f206d859309c11921808d3b83b4339ae |
| Phase 1 raw capture (standard output) | ares-disk-check-20261219 | 1e1c3e879832a043b4ac32af933fb8d960e6848e563b95ed6e2eb9fe44baae19 |
| Phase 2 raw capture (standard output) | ares-disk-check-20261219 | 7fb3f59cd2b748f9a17a7e69b9dd0ec72cf5d09bfb91de9da733b5c0fc92e8bf |
| Phase 3 raw capture (standard output) | ares-disk-check-20261219 | 577a95ecee5042b849883ec7e1c7b4fa638f3e13ec21512e4d2d7fcd99e217f8 |
| The engineering team's backup verification attempt (stopped at the route check) | randy-ares-backup-check-20261219 | Packet summary: 145c5a0d9ae5ef51158539a4e9fd89b3929a0dbfa284576047455727537653b9. Checksum list: e0501f806e635f3f33a44ea09469e8758556e893477314b9eb736e4c16123a37 |
| The operator's repository listing (14 snapshots, newest 2026-12-18 04:05, about 09:10 ET) | None | Operator-reported, no sealed capture |
| Disk model and firmware, SMART values after the restart, the keyboard report | None | Operator-reported, no sealed capture |
