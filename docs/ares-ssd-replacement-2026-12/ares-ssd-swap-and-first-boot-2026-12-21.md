# Ares SSD swap, file-system check and first boot

**Date:** 2026-12-21
**Host:** Ares
**Status:** Swap complete and reported; post-swap verification incomplete; operator-reported, unsealed

---

## Summary

On 2026-12-21 the operator replaced the internal spinning drive of Ares, a Dell Latitude 3580, with a PNY CS900 500 GB SATA SSD. Before the swap the operator ran e2fsck with the force option on the cloned root partition and reported it clean with 0 errors. At 16:19 ET on 2026-12-21 the operator reported the swap complete, with Ares booted into Debian from the new SSD and fstrim run on the root file system. All of this is operator-reported. No raw capture was sealed, and no read-only verification by the engineering team after 16:19 ET is on record.

## Sequence

1. Before the swap, the operator ran `e2fsck -f` on the cloned root partition. Result as reported: clean, 0 errors. Time of the check: not recorded.
2. At 16:19 ET on 2026-12-21 the operator reported the swap complete. The operator reported these steps, in this order:
   1. Installed the PNY CS900 500 GB SATA SSD internally in the Dell Latitude 3580.
   2. Added the Debian UEFI boot entry in the laptop's BIOS.
   3. Booted into Debian from the new SSD.
   4. Ran `sudo fstrim -v /`. Result as reported: 165 GiB (177,134,510,080 bytes) trimmed.

### fstrim result

| Item | Value (as reported) |
|---|---|
| Command | `sudo fstrim -v /` |
| Trimmed, in GiB | 165 GiB |
| Trimmed, in bytes | 177,134,510,080 bytes |
| Capture | none sealed |

### Drive before and after

| | Before | After |
|---|---|---|
| Internal drive | WDC WD5000LPLX-75ZNTT0, 500 GB, spinning | PNY CS900, 500 GB, SATA SSD |
| In use | Until 2026-12-21 | From 2026-12-21 |

## Current state

Ares runs on the internal PNY CS900 500 GB SATA SSD. It replaced the WDC WD5000LPLX-75ZNTT0 500 GB spinning drive that Ares used until 2026-12-21. This state is as recorded from the operator's report.

## What has not been verified

| Item | Status | Why it matters |
|---|---|---|
| SMART baseline of the new SSD | not recorded | n/a |
| Whether any I/O errors appeared after the swap | not recorded | n/a |
| Whether the old spinning drive was kept, wiped or disposed of, and where it is now | not recorded | n/a |
| Whether the BIOS boot entry was created with the BIOS menu alone | not recorded | n/a |
| The name of the boot entry | not recorded | n/a |
| Whether the administration tooling on Ares was checked after the swap | not recorded | n/a |
| Whether the wall dashboard was checked after the swap | not recorded | n/a |
| Whether the backup job was checked after the swap | not recorded | n/a |
| Whether a backup to Randy ran from the new drive | not recorded | n/a |
| Whether the keyboard problem reported on 2026-12-19 and 2026-12-20 was resolved | not recorded | n/a |
| Any read-only check by the engineering team after 16:19 ET on 2026-12-21 | not recorded | n/a |
| Time of the pre-swap e2fsck run | not recorded | n/a |
| Root cause of the original disk errors | not recorded | The diagnosis on 2026-12-19 could not separate a failing drive from a failing SATA link, and the operator's SMART output after the restart showed no media errors. |

## Limits of this record

- Every fact here comes from the operator's report, with values pasted from the operator's own terminal and noted in the engineering team's working notes. No raw capture was sealed.
- The e2fsck result and the fstrim result are reported values, not sealed output. This record does not show them passing in a capture.
- No post-swap health, service or backup check is on record, so this document does not claim that Ares is healthy on the new SSD. It records only that the swap was reported complete and that the first boot and fstrim were reported.
- The root cause of the original disk errors is not established.

## Evidence and sources

| Fact group | Sealed packet | SHA-256 |
|---|---|---|
| Pre-swap e2fsck result (clean, 0 errors) | none | operator-reported, no sealed capture |
| 16:19 ET report that the swap was complete | none | operator-reported, no sealed capture |
| Installation of the PNY CS900, Debian UEFI boot entry, first boot from the SSD | none | operator-reported, no sealed capture |
| fstrim result (165 GiB, 177,134,510,080 bytes) | none | operator-reported, no sealed capture |
| Before and after drive, current state | none | operator-reported, no sealed capture |
| Items listed as not recorded | none | operator-reported, no sealed capture |
