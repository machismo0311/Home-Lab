# Selecting the SSD and cloning the Ares disk

**Date:** 2026-12-19 to 2026-12-21
**Host:** Ares
**Status:** Clone complete and reported clean; operator-reported, unsealed.

---

## Summary

Ares is a Dell Latitude 3580 with only a 2.5 inch SATA bay, so the replacement for its original disk had to be a 2.5 inch SATA SSD. On 2026-12-19 the operator decided that 500 GB was enough and asked the engineering team to choose between a Patriot P210 512 GB and a PNY CS900 500 GB. The team chose the PNY CS900 500 GB. It arrived on 2026-12-20 without a transfer cable, so the operator attached it to Ares with their own USB-to-SATA adapter, and the original disk and the new SSD reported exactly the same size in bytes. The disk was copied with ddrescue rather than dd, and by 10:21 ET on 2026-12-21 the copy was reported complete with 0 bad sectors and 0 read errors. The selection and clone steps are operator-reported and unsealed, while the partition layout of the original disk comes from the sealed diagnostic packet ares-disk-check-20261219.

## Why a 2.5 inch SATA SSD, and why 500 GB

### Why 2.5 inch SATA

The repository's public recovery-context runbook records that Ares is a Dell Latitude 3580 that replaced an earlier dead Ares laptop. It records that the 3580 has no M.2 NVMe slot, only a 2.5 inch SATA bay plus WLAN and WWAN slots. It also records that a WD Black 2.5 inch SATA hard drive went into that bay, and that the Ares backups are made with restic to a plain directory on Randy, the storage server. The replacement therefore had to be a 2.5 inch SATA SSD.

### Why 500 GB

On 2026-12-19, at about 10:19 ET, the operator asked whether a 500 GB drive would be enough. The operator was told that 1 TB would only be needed for large local virtual machines, ISO images or datasets. The operator said they did not need that, so a 500 GB or 512 GB SSD was enough.

## Drive selection

At about 10:43 ET on 2026-12-19 the operator asked the engineering team to order whichever of two candidates was the better one for Prime delivery. The team picked the PNY CS900 500 GB and set the order up for the operator's review.

| Candidate | Model | Capacity | Outcome |
|---|---|---|---|
| 1 | Patriot P210 | 512 GB | Not chosen |
| 2 | PNY CS900 | 500 GB | Chosen |

Not recorded: the exact time the order was placed, the price, and the engineering team's reasons for preferring the PNY drive over the Patriot drive.

## Attaching the new drive

The PNY CS900 500 GB SSD arrived on 2026-12-20. At about 21:37 ET the operator said it had not come with a transfer cable.

The operator used their own USB-to-SATA adapter, the kind with a wall power plug and a USB plug that they normally use to check the health of spinning drives.

At about 22:19 ET on 2026-12-20 the operator's lsblk output on Ares showed the new SSD as /dev/sdb, with the model "PNY 500GB SATA SSD", attached over USB, blank and unpartitioned. The original disk, /dev/sda (WDC WD5000LPLX-75ZNTT0), and /dev/sdb were exactly the same size: 500107862016 bytes each.

### Original partition layout

The layout below comes from the sealed diagnostic packet ares-disk-check-20261219, which was taken from the original disk.

| Partition | Size | Use |
|---|---|---|
| sda1 | 512 MiB | EFI |
| sda2 | about 464 GiB | root, ext4 |
| sda3 | about 976 MiB | swap, unused |

## Choosing ddrescue instead of dd

At about 22:38 ET on 2026-12-20 the operator said the equals key on Ares's keyboard did not work. A number of other keys had already been reported as not working on 2026-12-19 at about 10:32 ET; the cause was not confirmed. Commands typed on Ares therefore had to avoid the equals character where possible.

dd takes operands of the form if=, of= and bs=, so the clone used ddrescue instead. The command as recorded in the completion note was:

```
ddrescue -f /dev/sda /dev/sdb
```

### Safeguards planned

The follow-up steps recorded on the night of 2026-12-20 were:

1. Run e2fsck -f on the cloned ext4 partition.
2. Do not boot with both drives attached, because the clone carries identical file-system UUIDs.
3. Run sudo fstrim -v / after the first boot from the new drive.

These are plans as recorded on the night of 2026-12-20. This document claims no result for them. The operator-reported outcomes of the file-system check, the first boot and fstrim are in ares-ssd-swap-and-first-boot-2026-12-21.md.

## The copy

At about 23:32 ET on 2026-12-20 the operator asked whether a 7 hour estimate was normal. The copy was therefore still running at that time, and its estimate then was about 7 hours.

By 10:21 ET on 2026-12-21 the copy was reported complete and clean. The ddrescue result as reported by the operator:

| Item | Reported value |
|---|---|
| Copied | 500,107 MB (100.00%) |
| Elapsed time | 3h 31m 25s |
| Bad sectors | 0 |
| Read errors | 0 |

Not recorded: the wall-clock start and finish times of the copy (the elapsed time is ddrescue's own figure), the ddrescue version, and why the early estimate of about 7 hours was longer than the final elapsed time of 3h 31m 25s.

## Limits of this record

- No raw terminal capture of the clone was sealed. Every clone fact here was reported by the operator in chat, including values the operator pasted from their own terminal, and was recorded in the engineering team's working notes.
- Not recorded: whether a map file was used, and the exact options beyond -f.
- Not recorded: whether the source file system was mounted while it was copied.
- Not recorded: whether Ares was booted from its own disk or from a live USB at the time. The operator owns an Arch live USB, but no note says it was used.
- Not recorded: the order time, the price, the reasons for the drive choice, the copy start and finish times, and the ddrescue version.
- The result "0 bad sectors and 0 read errors" is what was reported. It is not confirmed by a sealed capture, and it does not establish why the original disk produced errors. The root cause of the disk errors is not established.
- This record does not give the results of e2fsck, the single-drive first boot or fstrim. Those operator-reported results are in ares-ssd-swap-and-first-boot-2026-12-21.md.

## Evidence and sources

| Fact group | Sealed packet | SHA-256 |
|---|---|---|
| Why a 2.5 inch SATA SSD (Dell Latitude 3580, bay layout, restic backups to Randy) | Context taken from the repository runbook (runbooks/ares-recovery-context.md); no sealed capture | not applicable |
| Choice of 500 GB and of the PNY CS900 (2026-12-19) | operator-reported, no sealed capture | not applicable |
| Arrival, missing cable, own adapter, lsblk reading, equal sizes in bytes (2026-12-20) | operator-reported, no sealed capture | not applicable |
| Original partition layout (sda1, sda2, sda3) | ares-disk-check-20261219 (sealed diagnostic of the original disk; hash given is that of the packet's summary record) | 01b4e517b66d1431788ca54acba269b6052a5449fe4aae87b130677c3d4e4d2a |
| Keyboard fault, choice of ddrescue, command, planned safeguards | operator-reported, no sealed capture | not applicable |
| Copy estimate at 23:32 ET and final ddrescue figures | operator-reported, no sealed capture | not applicable |
