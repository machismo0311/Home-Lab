# Ares SSD replacement, 2026-12-19 to 2026-12-21

**Date:** 2026-12-19 to 2026-12-21
**Host:** Ares
**Status:** Replacement complete; follow-up verification open.

---

## Scope

This folder covers only the Ares drive replacement, from 2026-12-19 to 2026-12-21 (ET). It does not cover other lab hosts or other work.

The diagnostic of 2026-12-19 and the stopped backup-route check are sealed. The clone, check and swap steps are operator-reported and unsealed. Each document says which of its facts are sealed and which are not.

## Documents

- [ares-disk-error-diagnosis-2026-12-19.md](ares-disk-error-diagnosis-2026-12-19.md): the read-only diagnostic of the Ares internal drive showing I/O errors, the stopped backup-route check and the operator-reported SMART read.
- [ares-ssd-selection-and-clone-2026-12-20.md](ares-ssd-selection-and-clone-2026-12-20.md): why a 500 GB 2.5 inch SATA SSD was chosen, how the PNY CS900 was attached and how the disk was cloned with ddrescue.
- [ares-ssd-swap-and-first-boot-2026-12-21.md](ares-ssd-swap-and-first-boot-2026-12-21.md): the e2fsck check, the internal install, the first boot from the SSD and fstrim, with what is still unverified.
- [aar-ares-ssd-replacement-2026-12-21.md](aar-ares-ssd-replacement-2026-12-21.md): the after-action report with the full timeline, lessons and open items.

## Limits of this record

- The root cause of the original disk errors is undetermined.
- The clone, check and swap results are operator-reported and unsealed.
- No post-swap verification is on record.

## Evidence and sources

| Fact group | Sealed packet | SHA-256 |
|---|---|---|
| Read-only diagnostic of 2026-12-19 | ares-disk-check-20261219 | Packet summary: 01b4e517b66d1431788ca54acba269b6052a5449fe4aae87b130677c3d4e4d2a |
| Stopped backup-route check of 2026-12-19 | randy-ares-backup-check-20261219 | Packet summary: 145c5a0d9ae5ef51158539a4e9fd89b3929a0dbfa284576047455727537653b9 |
| Clone, check and swap steps | none | operator-reported, no sealed capture |
