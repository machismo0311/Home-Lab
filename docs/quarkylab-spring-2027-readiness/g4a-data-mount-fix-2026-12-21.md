# Gate G4-A: Fix for the Failed /data Mount on QuarkyLab

**Date:** 2026-12-21
**Host:** QuarkyLab
**Status:** Applied on 2026-12-21 (apply output ends with "G4A APPLY COMPLETE"). The follow-up unprivileged Apptainer GPU baseline check was the next operator step and its result is not part of this record.

---

## Summary

Gate G4-A repaired the /data mount on QuarkyLab and replaced a sync script that hid the failure. /data is Randy's NFS export of the lab's shared container and quickstart data. The old sync script exited 0 silently whenever /data was not mounted, so the daily sync job reported success while it copied nothing.

The fix touched four items, was run by the operator as a single paste block, and ran during the recorded interval 2026-12-21 16:23:59 to 16:24 ET and ended with the output line "G4A APPLY COMPLETE". No completion timestamp is recorded. It involved no reboot and no package, kernel, driver, cron, Slurm or Randy change.

| Item | Value |
|---|---|
| Packet | quarkylab-g4a-simple-v4 |
| Packet SHA256SUMS | 50b797ea7d0ecc0d9e256bf99a4ed96406bf1c0bf9e733620d9dba0f77dcb7f8 |
| Review verdict on the applied packet | APPROVE (BLOCKER=0 MAJOR=0 MINOR=2 NIT=0) |
| Offline tests | 203 run, 203 passed, 0 failed |
| Live apply | 2026-12-21, 16:23:59 ET to 16:24 ET |
| Backup directory | /root/g4a-simple-backup-20261221-162359 |
| Rollback run | not recorded (no rollback output exists in the sources) |

## Problem statement and root behavior

/data was not mounted on QuarkyLab. The sources do not record the boot failure itself (its date, cause or log output); they record only the state the fix addresses: the earlier fstab entry for /data, and the sync script described below.

The sync script at /usr/local/sbin/sync-base-sif.sh was 6 lines and 283 bytes, mode 0755, root:root. It did three things: it tested for the source file and exited 0 if the file was absent, it ran mkdir -p /workspace/containers, and it ran rsync -a /data/containers/base.sif /workspace/containers/base.sif. When /data was not mounted the source file was absent, so the script exited 0 without copying. The scope file states that this is why the daily job has reported success since 2026-11-28 while copying nothing.

The scope file also notes that the 2026-12-19 read recorded a stale local copy in /workspace/containers.

The old fstab line for /data, as recorded in earlier reads, was an NFS entry with the options rw, hard, _netdev, timeo=30 and retrans=3. It had no nofail option. The scope file notes that, as a result, a reboot would wait on data.mount.

## Design

### The four items touched

1. sync-base-sif.timer (stopped; restarted only if it was active before)
2. sync-base-sif.service (stopped)
3. /etc/fstab (the one active /data line is replaced)
4. /usr/local/sbin/sync-base-sif.sh (replaced with SYNC-BASE-SIF-GUARDED-v4.sh)

Also changed as a consequence: /data is mounted by data.mount, a backup directory /root/g4a-simple-backup-YYYYMMDD-HHMMSS (mode 0700) is created, and systemd reloads its unit files (daemon-reload). Nothing else changed. There was no reboot, and no package, kernel, NVIDIA, cron, Slurm or Randy change.

### The new fstab option set

The single active /data line must be an NFS entry for Randy's datastore export. It becomes:

```
<randy storage address>:/datastore/quarkylab /data nfs rw,hard,_netdev,vers=4.2,nofail,x-systemd.mount-timeout=180,timeo=30,retrans=3 0 0
```

The previous line differed only in the option set: rw,hard,_netdev,timeo=30,retrans=3. The three added options are vers=4.2, nofail and x-systemd.mount-timeout=180. The file is rewritten through a temp file in /etc and mv -T, keeping the original mode and owner.

| Option | What the sources say |
|---|---|
| rw, hard, _netdev, timeo=30, retrans=3 | Carried over unchanged from the previous line. The sources do not explain them. |
| vers=4.2 | The apply requires "vers=4.2" in the mount or super options after the mount. The scope file states that if Randy's server does not offer NFSv4.2, the mount or this check fails and the apply stops. Randy's export was not read for this packet. |
| nofail | Not explained as such. The scope file says the restored old line is "without nofail, so a reboot would again wait on data.mount", so the old line, which lacks nofail, would make a reboot wait. That the new line avoids this wait is an inference; no reboot was tested. |
| x-systemd.mount-timeout=180 | Not explained in the sources beyond the option itself. The apply separately runs the mount start under a 200 second timeout (timeout -k 5 200 systemctl start data.mount). |

### The fail-closed guard in the new sync script

The replacement script (SYNC-BASE-SIF-GUARDED-v4.sh) exits 1 on any failed check and copies nothing. Exit 0 means the local copy is current. It requires:

- /data to be a real directory.
- Exactly one mount on /data, none below it (octal escapes such as \040 decoded), filesystem root /, type nfs4, and the expected source.
- /data/containers/base.sif to be a regular file and not a symlink.
- /workspace and /workspace/containers to be real directories owned by uid 0 with no group or world write bit.
- An existing /workspace/containers/base.sif to be a regular file, not a symlink or directory.
- Every stat call to be captured on its own and checked: a stat failure or empty stat output exits 1.

If the destination exists and all five fields of stat -c '%s %Y %a %u %g' (size, mtime in whole seconds, mode in octal, uid, gid) are equal between source and destination, it exits 0 without copying and prints "sync-base-sif: unchanged". If any field differs, it copies with rsync -a --inplace into a mktemp file named /workspace/containers/.base.sif.tmp.XXXXXX, checks that the copy is a regular file whose size equals the source size, and renames it into place with mv -T. An EXIT trap removes an unfinished temp file. On success it prints "sync-base-sif: updated".

Behavior differences from the original, as the scope file lists them: it fails (exit 1) instead of exiting 0 when /data is not valid; it does not run mkdir -p, so /workspace/containers must already exist; and it copies the whole file whenever any of the five fields differs.

### The pre-patch pin

The apply pins the old script: 6 lines, 283 bytes, mode 0755 root:root, SHA-256 `f12ff0ac54231986eb7eb0fbe4873e9aaf2f27121bcd10a4d67a19fc0ca63673`. The scope file states that the pin was computed from the text captured in the 2026-12-19 gates-v6 read, and that no earlier read recorded a live SHA-256. If the live bytes differ (for example a missing final newline), the apply aborts before it stops or changes anything.

### Order of the apply steps

The scope file numbers nine steps. In summary:

1. Require uid 0 and hostname (hostname -s) equal to quarkylab, ignoring case.
2. If squeue exists, require squeue -h to succeed with empty output; otherwise abort.
3. Require the sync script to be a regular file, not a symlink, matching the pin.
4. Require exactly one active fstab line for /data, with the expected source and type nfs.
5. Record the timer's is-active and is-enabled state, create the 0700 backup directory, copy fstab and the sync script with cp -a, write timer-state.txt, verify the copies, and print the BACKUP_DIR line.
6. Stop the timer and service. Require that no other process has the script path on its command line, then re-check the pin.
7. Write the new fstab, install the guarded script (0755 root:root, SHA-256 verified before and after install), run daemon-reload, and start data.mount under a timeout.
8. Read /proc/self/mountinfo and require exactly one mount on /data, none below it, filesystem root /, type nfs4, the expected source, and vers=4.2.
9. Only after the mount check passes, start the timer if and only if it was active before, then check that it is active. Print a reminder that the unprivileged Apptainer --nv GPU baseline check is the next operator step. The completion flag is set after the last output line.

Any failure exits nonzero. The timer is started only at step 9, so a failure in steps 1 to 8 never starts it. If the start or the check after it fails, the failure message says the timer start was attempted. If a failure comes after the first file write, the message prints the BACKUP_DIR for rollback.

### The running-process check

The check in step 6 uses pgrep -f with one exact token pattern: the script path must appear in another process command line as a whole whitespace-delimited token. pgrep exit 1 means no match and continues. Exit 2 or above, empty output with exit 0, or a non-numeric PID aborts. The apply then removes its own PID and its parent PID from the list; any other PID left aborts with "sync-base-sif.sh is still running".

## Operator-run route

The operator ran the fix from the root shell in the QuarkyLab Proxmox web UI.

- **Apply:** one paste block, OPTION1-PASTE-BLOCK-APPLY-v4.txt. It prints a BACKUP_DIR line.
- **Rollback:** a separate paste block, OPTION1-PASTE-BLOCK-ROLLBACK-v4.txt. The operator first sets G4A_BACKUP_DIR to the BACKUP_DIR path printed by the apply; the value is passed to the script as its only argument.
- **Wrapper checks:** both wrappers check the payload SHA-256 before any payload byte runs. A mismatch or decode failure exits 4. The rollback wrapper exits 5 if G4A_BACKUP_DIR is unset or empty. The wrappers are checked by PASTE-BLOCK-VERIFY.txt in the review directory, not by the offline test file.
- **Backup:** the apply creates a backup directory with mode 0700 holding the copies of fstab and the old sync script and timer-state.txt.

### What the rollback does

The rollback requires uid 0, hostname quarkylab, exactly one argument (the backup directory), and fstab, sync-base-sif.sh and timer-state.txt in that directory. It stops the timer and service, disables the timer, requires no running sync process, and runs umount /data (never lazy) if /data or anything below it is in mountinfo. It restores fstab and the sync script with cp -a through a temp file and mv -T, runs daemon-reload, and verifies that nothing is mounted on or below /data, that the restored files match the backup, and that the timer is not active and is disabled.

It prints the recorded original timer state. The timer is left stopped and disabled so the restored unguarded script cannot run over an unmounted /data; re-enabling it is a separate operator decision. The restored fstab line is the old one without nofail. The rollback was not run in this record.

## Review history

Each G4-A packet was checked by an independent read-only automated code review ("static review"). The counts are BLOCKER, MAJOR, MINOR; NIT was 0 in every review.

| Order | Packet | Verdict | BLOCKER | MAJOR | MINOR |
|---|---|---|---|---|---|
| 1 | finding6 v1 | REJECT | 0 | 7 | 3 |
| 2 | finding6 v2 | REJECT | 0 | 7 | 3 |
| 3 | finding6 v3 | REJECT | 0 | 6 | 2 |
| 4 | simple v1 | REJECT | 0 | 3 | 2 |
| 5 | simple v2 | REJECT | 0 | 1 | 2 |
| 6 | simple v3 | REJECT | 0 | 1 | 2 |
| 7 | simple v4 | APPROVE | 0 | 0 | 2 |

The finding6 rows and the simple v1 and v2 rows were supplied as a summary table; the review files for them are not among the sources used here. The simple v3 and v4 rows are confirmed by their review files.

### Why the approach was reduced to the short simple packets

The scope file states that the simple-v4 packet was drafted after the lean operator-run route was approved on 2026-12-21 01:54 ET. The finding6 packets v1 to v3 and the simple packets v1 to v3 were left unchanged, and simple-v4 is a new packet. The scope file does not give the reasons for leaving the finding6 packets, so none are stated here. The sequence of counts shows the finding6 packets drew 6 to 7 majors each and the simple packets fell from 3 majors to 1. From simple-v3 to simple-v4 only three changes were made: the running-process check was replaced by the exact whole-token match, the rollback completion flag was moved to after the last output, and the test harness was given a default squeue stub in every sandbox. The guarded sync script was byte-identical to simple-v3.

### Findings in the last two reviews

**simple v3 (REJECT, 0 / 1 / 2):**

- MAJOR: the pgrep pattern missed valid Bash invocations such as "/bin/bash -- /usr/local/sbin/sync-base-sif.sh" and "/bin/bash -eo pipefail /usr/local/sbin/sync-base-sif.sh", so apply or rollback could proceed while the sync script ran.
- MINOR: the rollback set its completion flag before its final output, so a failure there would suppress the failure message.
- MINOR: the offline harness could invoke a real squeue on the host because the stub was optional.

v4 addressed all three (see the simple-v4 scope file, "What changed from simple-v3"). The v4 review states that the three previous findings are resolved.

**simple v4 (APPROVE, 0 / 0 / 2):**

- MINOR: in the rollback, the stop flag is set before systemctl stop, so if the stop fails the exit message would say the timer and service "were stopped" when they might still be running. The review notes that no unmount or restoration occurs on that path.
- MINOR: the directory-mode check accepts only three or four octal digits, so root-owned directories with modes such as 070, 050 or 000 would be rejected even though they have no group or world write bit. The review notes this fails safely.

The sources do not record any change made in response to these two minors. The packet that was applied is the v4 packet whose hashes are listed below.

### Offline test evidence

OFFLINE-TEST-RESULTS-v4.txt, dated 2026-12-21 02:29:21 ET, records "TESTS=203 PASSED=203 FAILED=0" and "RESULT: ALL PASS". Each test ran in a temporary sandbox with mocked id, hostname, systemctl, umount, chown, stat, a default squeue and per-test stubs; the process-check tests used the real pgrep against live decoy processes. bash -n was clean and ShellCheck 0.10.0 reported no findings on all three scripts.

The same file lists what was not exercised: real systemd, real NFS, a real QuarkyLab host, real root ownership and a real Slurm. The review adds that the recorded passing results were supplied evidence, not independently reproduced by the reviewer.

## Approval

The scope file is marked "PROPOSED ONLY" and lists three approvals required before any execution:

1. Independent read-only review of the packet.
2. A security reviewer clearance of the packet (named "C1 clearance" in the scope file).
3. Dual own-words approval from both the operator and the researcher, each naming the exact SHA-256 hashes listed in the scope file.

The live-apply record states the approval as follows: the operator replied "Both of us approve" (2026-12-21 13:47 ET) to the engineering team prompt naming packet 50b797ea7d0ecc0d9e256bf99a4ed96406bf1c0bf9e733620d9dba0f77dcb7f8.

The SHA256SUMS of the packet is 50b797ea7d0ecc0d9e256bf99a4ed96406bf1c0bf9e733620d9dba0f77dcb7f8. The security reviewer clearance of simple-v4 is listed as a requirement; no time or wording of such a clearance is recorded in these sources, and none is stated here.

## Live apply

**Date and time:** 2026-12-21, 16:23:59 ET to 16:24 ET (America/New_York).
**Where:** the root shell in the QuarkyLab Proxmox web UI, run by the operator.
**Paste block:** OPTION1-PASTE-BLOCK-APPLY-v4.txt (0fbf3f78cd2bdf58c9d1b2c57c093d7f5966f898ddf9804373e3847912a73570).
**Payload:** PROPOSED-APPLY-QUARKYLAB-G4A-SIMPLE-v4.sh (71598d11bbbc9781abccb817c4c133d44450175a6f1cffea03120edcc6b83014).
**Backup directory:** /root/g4a-simple-backup-20261221-162359

Verbatim operator output:

```
BACKUP_DIR /root/g4a-simple-backup-20261221-162359
/data: 1 0 / nfs4 ok v42
sync-base-sif.timer was active/enabled before; started only if it was active
BACKUP_DIR /root/g4a-simple-backup-20261221-162359
NEXT: run the unprivileged Apptainer --nv GPU baseline check as the operator.
G4A APPLY COMPLETE
root@QuarkyLab:~#
```

No line in the output carried an address marker, so no line was dropped.

| Output line | Meaning |
|---|---|
| BACKUP_DIR /root/g4a-simple-backup-20261221-162359 (first) | Printed at step 5 after the backup directory and its verified copies existed. This is the path to give to the rollback as G4A_BACKUP_DIR. |
| /data: 1 0 / nfs4 ok v42 | The step 8 mount check result: one mount on /data, none below it, filesystem root /, type nfs4, source as expected ("ok"), and vers=4.2 present ("v42"). |
| sync-base-sif.timer was active/enabled before; started only if it was active | The timer-state report. The timer is restarted at step 9 only if it was active before the apply; the wording of this line states it was active and enabled before. |
| BACKUP_DIR (second) | The same path printed again at the end, for the operator's reference. |
| NEXT: run the unprivileged Apptainer --nv GPU baseline check as the operator. | The step 9 reminder. The GPU baseline check is a separate operator step and is not part of these scripts. |
| G4A APPLY COMPLETE | Printed last; the completion flag is set only after it. |
| root@QuarkyLab:~# | The shell prompt returning. |

The output shows the apply reached its end. It does not show the contents of /data, a run of the new sync script, the post-apply fstab text, or the GPU baseline result; none of these is recorded in these sources.

## Residual limits disclosed in the scope file

### What the process check does not do

- It does not match a different path (for example the script path with a .bak suffix, a copy in /tmp, or the path under /opt), nor a renamed copy of the script, nor a process that opens the script without its path on the command line.
- It excludes only the process itself and its direct parent. A matching grandparent or other ancestor is not excluded, and the apply or rollback aborts.
- It also matches any process with the path on its command line, such as an editor, pager, tail or grep, so the operator closes such processes before running the apply.
- The paste wrapper's command line holds only a Base64 payload and no script path, so it does not match.
- It makes no claim about Bash option parsing.

### Metadata-only skip

The sync script's unchanged check compares size, mtime in whole seconds, mode, uid and gid. It does not read file contents, so a destination with identical size, mtime, mode, uid and gid but different bytes is treated as unchanged (as rsync -a would). It does not compare extended attributes, ACLs or sub-second times.

### Assumptions stated but not enforced by the scripts

- Unknown cron or systemd consumers of /data are outside script scope. The operator verifies none exist during the 2-minute maintenance window.
- The operator holds the 2-minute maintenance window with no Slurm jobs submitted. The apply checks squeue if present but does not lock, drain or stop Slurm.
- Concurrent privileged root changes to /workspace/containers or to mounts during a sync are outside the threat model. The sync script checks once, before the copy.
- The post-apply unprivileged Apptainer --nv GPU compute baseline is a separate operator step after the apply succeeds.
- Randy's export was not read for this packet.
- The hostname check relies on hostname -s. It guards against running on the wrong machine and is not a cryptographic identity check.
- The pre-patch pin came from a captured text, not a recorded live hash, as noted above.

## Evidence and sources

All facts above come from these sealed packets and records, named as they appear in the sources.

| Source | Used for | SHA-256 given by the sources |
|---|---|---|
| quarkylab-g4a-simple-v4 (packet SHA256SUMS) | Packet identity, approval target | 50b797ea7d0ecc0d9e256bf99a4ed96406bf1c0bf9e733620d9dba0f77dcb7f8 |
| QUARKYLAB-G4A-SIMPLE-SCOPE-v4.md (in quarkylab-g4a-simple-v4) | Problem, design, apply and rollback steps, limits, approvals required | d18f6e06ca808bf2d0b9c0bcd21cefd49810835ff79ba69dc17e0a6689eebec5 |
| OPTION1-PASTE-BLOCK-APPLY-v4.txt (in quarkylab-g4a-simple-v4-review) | The apply paste block | 0fbf3f78cd2bdf58c9d1b2c57c093d7f5966f898ddf9804373e3847912a73570 |
| OPTION1-PASTE-BLOCK-ROLLBACK-v4.txt (in quarkylab-g4a-simple-v4-review) | The rollback paste block | b87030e5177aa2f498528ec8dafcb7d06264bcb823faa66c8ab51b89c18abc58 |
| PASTE-BLOCK-VERIFY.txt (in quarkylab-g4a-simple-v4-review) | Wrapper verification report (hash only; contents not read for this record) | e859a670a497e783740358287b97c0e3bdcea82ddc92d2276dc08cb1e8e9b666 |
| PROPOSED-APPLY-QUARKYLAB-G4A-SIMPLE-v4.sh | The apply payload | 71598d11bbbc9781abccb817c4c133d44450175a6f1cffea03120edcc6b83014 |
| PROPOSED-ROLLBACK-QUARKYLAB-G4A-SIMPLE-v4.sh | The rollback payload | de854b31c7d02966b4431470f0dd3095e59464169743cf360d9559ac311e190e |
| SYNC-BASE-SIF-GUARDED-v4.sh | The guarded sync script (installed content) | 32521795c914f5fef2e91a91cf8dd71b1e0cb0b169600ed060ed9d90a7739997 |
| Pre-patch /usr/local/sbin/sync-base-sif.sh (pin, from the scope file) | The old script | f12ff0ac54231986eb7eb0fbe4873e9aaf2f27121bcd10a4d67a19fc0ca63673 |
| OFFLINE-TESTS-v4.py | Offline test program | 0526195df0b3f9d718e493765d4885144af3773b39097efe3d9a824c3e1a45bf |
| OFFLINE-TEST-RESULTS-v4.txt | 203 of 203 passing | d90ed6e534385bb954c2844dd86e0e3e5b37fd207c3250e48f33a7c5045fad5d |
| quarkylab-g4a-simple-v4-review: REVIEW-v4.txt | simple-v4 review, APPROVE, 0/0/2 | d792b89f6667d711368944ca6070f4075b854f9458cdc5f3dec2ce830f32748d |
| quarkylab-g4a-simple-v3-review: REVIEW-v3.txt | simple-v3 review, REJECT, 0/1/2 | not recorded (no hash listing for this directory in the sources) |
| quarkylab-g4a-simple-v4-live-output-20261221: LIVE-APPLY-OUTPUT-20261221.txt | Live apply time, approval record, verbatim output, backup directory | 74b6b27f4115092e2f7f3c52083d4d34d4d1b60de274d6ee47ed3ecacfd3c8e0 |

The review counts for finding6 v1 to v3 and simple v1 and v2 were supplied in the writing brief and are not traced to a review file in these sources.
