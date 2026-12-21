# Pre-G4 Evidence and Gate Split, 2026-12-20

**Date:** 2026-12-20
**Host:** QuarkyLab
**Status:** Read-only and offline evidence closed. The supplied records for this date document no live change in the v7.7 plan packet and list both gates as pending; completed gate approvals or executions are not recorded in these sources. Gate G4-A (Finding 6) is listed as ready to draft on dual approval. Gate G4-B (Finding 7), the kernel and NVIDIA driver decision, is open.

---

## Purpose

This record covers 2026-12-20 (America/New_York, "ET"), one day of the work to make QuarkyLab ready for Spring 2027. On that day the work gathered the evidence that was still missing before any live change and then split the live work into two independent approval gates.

The sources record times as "EST". This document writes them as ET.

Every run described below was either offline or a single read-only paste run by the operator. The remediation plan that closes the day states: "Live changes performed in this packet: None." (quoted from the plan's header line, in the form the plan gives it).

## Summary of closed evidence items

| Item | Date and time window (ET) | Kind of run | Result | Sealed record |
|---|---|---|---|---|
| Phase 2 offline compile pre-screen | 2026-12-20 02:22:59 to 02:33:39 (640 s) | Offline, no contact with any lab host | Exit code 0. 7 PASS (35 modules), 2 expected FAIL, 0 unexpected cells. Compile-only, not a live DKMS run | phase2-offline-compile-v7.4-20261220 |
| Randy NFS export read v8.2 | 2026-12-20 14:42:53 to 14:42:57 (4 s) | Single read-only paste run by the operator | required_read_failures=0, optional_read_failures=1, refused_by_guard=0, incomplete_output_flags=5. No Randy change currently justified | randy-export-read-v8.2-live-output-20261220 |
| QuarkyLab Phase 1c read (simple-v2) | 2026-12-20 21:18:24 to 21:18:24 (under 1 s, zero hangs, zero errors) | Single read-only paste run by the operator | Closed. Static review verdict APPROVE, security reviewer C1 cleared | quarkylab-phase1c-simple-v2-live-output-20261220, quarkylab-phase1c-simple-v2-review |
| Repo-key and maintainer-script documentation | 2026-12-20, time window not recorded | Offline, no contact with any lab host | Zero key mismatches across all checked endpoints. Control files of 8 core pinned packages read, nothing installed or executed | remediation-plan-v7.7 |

## 1. Phase 2 offline compile pre-screen

### What the run was

The run compiled the NVIDIA kernel modules for three driver builds against three kernels, offline, inside a bubblewrap sandbox on a build machine. It was compile-only. It was not a live DKMS run on QuarkyLab. Authorization was the operator's answer at 2026-12-20 01:55 ET, limited to offline work.

| Field | Value |
|---|---|
| Run start | 2026-12-20 02:22:59 ET |
| Run end | 2026-12-20 02:33:39 ET |
| Duration | 640 s (10 min 40 s) |
| Exit code | 0 |
| Script | PHASE2-OFFLINE-COMPILE-v3.sh, SHA-256 e40140ecba8e088c092e1e306e95cbbc4c95eaeb0a63fa71d7bd72fa78c9c417 |
| Package pins | PACKAGE-SOURCE-PINS-v1.4.txt, SHA-256 3085c1563c05b7bd7e25b4e6de05e9f4ea54f602df6e1f5d2485cfa2ac1fa4be |
| Script's own seal | 83 files OK, SHA256SUMS SHA-256 10f49485a17d33cff9723f9e59b32baec084d97e88887dcd13ac522071e2ad34 |
| Script verdict | cells_unexpected=0 |

The kernels built against were 7.0.14-35, 7.0.6-2 and the current production kernel (the pve builds of each).

### Aborted first attempt

At 02:22:33 ET on 2026-12-20 the first invocation stopped at once with exit 30 and the message "FATAL(30): scratch must have mode 700 (found 755)". The scratch directory had been created empty with the default mode. Nothing was fetched or built. The mode was set to 700 and the run was repeated unchanged at 02:22:59 ET.

### The 9-cell matrix

| Cell | Expectation | Result | Modules | Errors | Warnings | Wall s |
|---|---|---|---|---|---|---|
| r595p x 7.0.14-35 | EXPECT_PASS | PASS | 5 | 0 | 45785 | 57 |
| r595p x current kernel | EXPECT_PASS | PASS | 5 | 0 | 11 | 54 |
| r595p x 7.0.6-2 | RECORD | PASS | 5 | 0 | 45785 | 53 |
| r595o x 7.0.14-35 | EXPECT_PASS | PASS | 5 | 0 | 14056 | 116 |
| r595o x current kernel | EXPECT_PASS | PASS | 5 | 0 | 13 | 114 |
| r595o x 7.0.6-2 | RECORD | PASS | 5 | 0 | 14056 | 110 |
| d550 x 7.0.14-35 | EXPECT_FAIL | FAIL compile-error | 0 | 20 | 0 | 23 |
| d550 x current kernel | RECORD | PASS | 5 | 0 | 0 | 55 |
| d550 x 7.0.6-2 | EXPECT_FAIL | FAIL compile-error | 0 | 20 | 0 | 23 |

Result: 7 PASS and 2 expected FAIL, with 0 unexpected cells. Each PASS cell built five modules: nvidia, nvidia-drm, nvidia-modeset, nvidia-peermem and nvidia-uvm. Seven PASS cells at five modules each gives 35 modules.

The record does not define the cell labels r595p, r595o and d550. From the other sources, d550 corresponds to the Debian 550-series driver and the r595 cells to driver version 595.112.13.

### Module metadata

- The r595p and r595o cells built driver version 595.112.13. The vermagic of the modules was 7.0.14-35-pve, 7.0.6-2-pve and that of the current production kernel, each matching its kernel, with "SMP preempt mod_unload modversions". Every module carried the compiler comment "GCC: (Debian 14.2.0-19) 14.2.0".
- The d550 cell on the current production kernel built the Debian 550-series driver with the matching vermagic and the same compiler comment.
- Checks on every PASS cell: set=yes vermagic=yes gcc=yes class=none comment_set_ok=yes.

### Expected failure signature

The d550 cells on both 7.0.x kernels failed identically, with 20 compile errors each, of two kinds:

- 'struct vm_area_struct' has no member named '__vm_flags' (nv-mm.h lines 315 and 327)
- implicit declaration of function 'in_irq' (nv-time.h line 145)

The record classes these as compile-error and describes them as the incompatibility of the Debian 550-series source with the 7.0 kernel API, which was the expected negative control. The plan summarizes the two expected failures as d550 on 7.0.14-35-pve and 7.0.6-2-pve.

### Tools and isolation

make 4.4.1, xz 5.8.1, pahole v1.30 and g++ (Debian 14.2.0-19) 14.2.0 came from the pinned packages extracted into a scratch tools directory and were reported missing on the build machine itself, as designed. gcc was the machine's own (Debian 14.2.0-19). A C++ smoke test with the nvidia-modeset flags passed inside the sandbox. The sandbox isolation check passed (read-only filesystem view, private network, pid and ipc namespaces). No apt-get install and no dpkg -i were run.

### Progression across runs

| Run | Sealed name | SHA256SUMS SHA-256 | Outcome |
|---|---|---|---|
| 1 | phase2-offline-compile-20261220 | 7728e025c0602f2a74d8ccdca57ba3031a949ca6075aaf2255cf3a1b0c35fb1e | Exit 12, missing dependencies on the build machine |
| 2 | phase2-offline-compile-v7.3-20261220 | 68bf9e6e33ade1985d57bf1a09dd80d6d9f91c262c668900849c405bfd60b663 | Exit 12, 4 PASS, 2 expected FAIL, 3 unexpected ERROR (r595o on all three kernels, g++ not found, Error 127 on dp_auxretry.cpp) |
| 3 | phase2-offline-compile-v7.4-20261220 | not recorded (see the script's own seal above) | Exit 0, 7 PASS, 2 expected FAIL, 0 unexpected. Run 3 used the v7.4 bundle with pinned g++-14 and its C++ headers |

### Contact and limits

The run made no SSH or network contact with any lab host. Package fetches went only to the public NVIDIA, Proxmox and Debian package repositories named in the pins file, with signed InRelease and index hash checks. There was no apt-get install, no dpkg -i, no lab configuration change and no reboot.

The plan states the boundary: this is a compile-only pre-screen in a sandbox, not a live DKMS run. It does not test loading the modules, booting a kernel, or GPU behavior. The bulky scratch trees stayed on the build machine and are not sealed.

## 2. Randy NFS export read v8.2

### What the run was

A single read-only paste run by the operator in Randy's Proxmox web shell, from 2026-12-20 14:42:53 ET to 14:42:57 ET (4 s). The record notes the run was outside the 02:00 to 04:00 ET window, not on the same day as any QuarkyLab live change, and with the standing Randy hold intact. Randy reported kernel 7.0.14-19-pve.

Summary counters: required_read_failures=0, optional_read_failures=1 (the optional directory /etc/exports.d does not exist), refused_by_guard=0, incomplete_output_flags=5. The record does not itemize the five incomplete-output flags. The output shows partial-filter notices on the firewall excerpts and a "truncated at 65536 bytes before filtering" notice on two journal excerpts.

### Approval chain

The static review of v8.2 returned REJECT. The record says the rejection was strictly about a gap in the offline checker's handling of lambda expressions. The operator then asked, in their own card answer on 2026-12-20 at 14:31 ET, to: "Send v8.2 to the security reviewer as-is for a C1 waiver". The security reviewer's read-only audit at 14:34 ET waived C1. The record says the security reviewer directly verified zero lambda nodes and zero timeout shadowing in the script and decoded the paste block in memory.

The operator's own-words approval came at 14:41 ET: "yes to all three hashes above for a single read-only run on Randy Proxmox UI (address omitted)".

### Observed facts

NFS server state:

- nfs-server was active and enabled. nfsd had 16 threads. /proc/fs/nfsd/versions reported "+3 +4 +4.1 +4.2".
- The listener excerpt showed TCP listeners on ports 2049 and 111 (IPv4 and IPv6) and the rpc.mountd and rpcbind listeners.
- Two NFSv4.2 clients were connected and "confirmed" at the time of the run. Their client names are not repeated here.

Export definitions and live table:

- /etc/exports defined five export lines. The live tables (/proc/fs/nfsd/exports, /proc/fs/nfs/exports and /var/lib/nfs/etab) were present and non-empty. The etab entry for /datastore/quarkylab carries, among other flags, rw, sync, no_subtree_check, no_root_squash and sec=sys (the plan summarizes it as "rw,sync,no_root_squash,no_subtree_check,sec=sys").
- The command exportfs -v was deferred in v8, with the reason noted in the output (a lock-file behavior in the installed nfs-utils).

ZFS dataset and base image:

| Fact | Value as recorded |
|---|---|
| Dataset | datastore/quarkylab, mounted yes, mountpoint /datastore/quarkylab, sharenfs off |
| Properties | compression lz4, quota 2T, refquota none, readonly off |
| Space | used 13.6G, available 1.99T, df shows 1% used |
| Pool | datastore, ONLINE, 36.7T size, 331G allocated, 36.4T free |
| Top-level entries | count=6 |
| base.sif | regular file, 12515676160 bytes, modified 2026-07-02 01:44:16 -0400 |

The plan adds that size and modification time alone do not establish file integrity or provenance.

Firewall excerpts on Randy: pve-firewall active, proxmox-firewall active, nftables inactive. The cluster firewall file showed "enable: 1" and Randy's host firewall file showed "enable: 0". The record labels the firewall dumps as partial filtered excerpts that cannot rule out an earlier generic drop or an nft port set. The nft excerpt was empty. The route from Randy to QuarkyLab ran over the storage VLAN sub-interface.

### Server log window and the boot timing

The run read Randy's journal around the time of the QuarkyLab mount failure (2026-11-27 23:56 ET, 2026-11-28 04:56 UTC).

Boot list as recorded:

| Index | First entry | Last entry |
|---|---|---|
| -2 | Tue 2026-09-01 01:41:32 ET | Thu 2026-09-24 12:08:55 ET |
| -1 | Thu 2026-09-24 12:10:58 ET | Fri 2026-11-27 21:07:12 ET |
| 0 | Fri 2026-11-27 23:53:22 ET | Sun 2026-12-20 14:42:47 ET |

Randy's current boot began at 23:53:22 ET on 2026-11-27. QuarkyLab's mount attempt began at 23:54:48 ET the same night (see section 3). The plan states Randy's boot closely preceded the QuarkyLab timeout and "supports a simultaneous boot-race hypothesis (not proven as sole root cause)". A boot race is a hypothesis. It is not proven.

The NFS-unit journal for the window (2026-11-28 04:30:00 to 05:30:00 UTC) showed the rpcbind, nfs-blkmap, nfs-idmapd, nfs-mountd and nfs-server units starting between 04:53:27 and 04:53:40 UTC, including two recorded lines: a blkmapd line "open pipe file /run/rpc_pipefs/nfs/blocklayout failed: No such file or directory" and an nfsdctl line "lockd configuration failure". The record does not interpret either line. The record flagged the window as "BOOT_SPAN_UNPROVEN_OR_GAP": the boot list proves only the first and last entries of each boot, not that the journal is complete inside the boot. The kernel and firewall journal excerpts were truncated before filtering and show nothing.

### Accepted export boundary

The plan records the export boundary as an accepted baseline: `rw,sec=sys,no_root_squash` means QuarkyLab root retains server-side root identity on /datastore/quarkylab, and AUTH_SYS provides neither cryptographic user authentication nor transport encryption on the storage VLAN. The plan's conclusion is that no Randy change is currently justified by this evidence.

## 3. QuarkyLab Phase 1c read (simple-v2)

### What the run was

A single read-only paste run by the operator in QuarkyLab's Proxmox web shell, at 2026-12-20 21:18:24 ET (start and end the same second, under 1 s, zero hangs, zero errors). The script's header lines recorded host QuarkyLab, uid 0 and the running production kernel.

### Static review facts

The independent read-only automated code review (static review, REVIEW-v2.txt, SHA-256 62fb8b9d6c65c01164b59985995f8ee82dd99b222f01f0d6bd2dbacaa6940868) ended with these lines:

```
COUNTS: BLOCKER=0 MAJOR=0 MINOR=3 NIT=0
VERDICT: APPROVE
```

The three minor items were: the claim about unsetting the shell history file was overstated, because it does not disable in-memory history; the check was labeled as proving storage-VLAN layer 2 reachability, which route, neighbor and TCP checks do not independently establish (the review asked for "address, route, neighbor, and TCP diagnostics"); and systemctl cat could invoke a pager without --no-pager. The review also noted that it did not independently calculate the embedded payload's SHA-256 or compare its decoded bytes with the script file. Whether the three minor items were changed before the run is not recorded; the approved hashes below are those of the packet as run.

### Approvals

- Security reviewer, C1 ruling, 2026-12-20 16:17 ET: `C1 CLEARED (APPROVED)` as-is.
- The operator's own-words approval, 2026-12-20 21:17 ET:

> yes to all three hashes above for a single read-only Phase 1c run on QuarkyLab Proxmox UI (address omitted)

Approved SHA-256 hashes:

| File | SHA-256 |
|---|---|
| PROPOSED-RO-QUARKYLAB-PHASE1C-SIMPLE-v2.sh | 6f7a571d052f17779a0e31a74e4b1818d10a6336700bcdecbeaf6d5b85e87641 |
| QUARKYLAB-PHASE1C-SIMPLE-SCOPE-AND-ROUTE-v2.md | 181e36391ece11172ef06eeeba902319ca382eda3e234e16d0fe500536657cbc |
| OPTION1-PASTE-BLOCK-v2.txt | 2ddf2e7e1153928b795ff47421acc7766d12a69c67b8b975dfbf1dc3958831a9 |

### The /data mount (baseline for the mount gate)

The /data line in /etc/fstab used this option set, with the source being Randy's address on the storage VLAN (address omitted) and the export /datastore/quarkylab. The option set was `rw,hard,_netdev,timeo=30,retrans=3`.

The mount type is nfs, dump and pass fields are 0 and 0. There is no explicit vers=4.2 in the option set. The systemd-generated data.mount unit carried the same options.

The mount unit had failed. The output reads "Active: failed (Result: timeout) since Fri 2026-11-27 23:56:18 EST; 3 weeks 1 day ago". The journal lines for the unit were:

```
Nov 27 23:54:48 QuarkyLab systemd[1]: Mounting data.mount - /data...
Nov 27 23:56:18 QuarkyLab systemd[1]: data.mount: Mounting timed out. Terminating.
Nov 27 23:56:18 QuarkyLab systemd[1]: data.mount: Mount process exited, code=killed, status=15/TERM
Nov 27 23:56:18 QuarkyLab systemd[1]: data.mount: Failed with result 'timeout'.
Nov 27 23:56:18 QuarkyLab systemd[1]: Failed to mount data.mount - /data.
```

The failure window was 2026-11-27 23:54:48 ET to 23:56:18 ET (90 s). The mountinfo check printed NOT_MOUNTED_IN_MOUNTINFO, so /data was not mounted at the time of the run.

### Address, route, neighbor and TCP diagnostics

On QuarkyLab the storage VLAN sub-interface was UP with an address in the storage network, the route to Randy's storage address used that sub-interface directly, and the neighbor entry was REACHABLE. TCP connections to ports 2049 and 111 succeeded (TCP_2049_OK, TCP_111_OK). pve-firewall and proxmox-firewall were active and nftables was inactive. The Phase 1c approval and run record reads this as the storage VLAN passing NFS TCP traffic on 2049 and 111.

Per the static review's second minor item, these are diagnostics. They do not independently prove VLAN membership or direct layer 2 reachability.

### Kernel, driver, GPU and Apptainer (baseline for the kernel and driver gate)

| Item | Observed |
|---|---|
| Running kernel | (version omitted from this public copy) |
| NVIDIA modules | nvidia loaded, used by nvidia_uvm and nvidia_modeset |
| Driver (nvidia-smi) | (version omitted from this public copy) |
| CUDA version shown by nvidia-smi | 12.4 (the driver-reported compatibility version) |
| GPU | 0: Quadro RTX 8000, 46080 MiB, Persistence-M On, 36C, P8, 4W / 260W, 1MiB in use, 0% utilization |
| GPU processes | No running processes found |
| Host CUDA compiler | nvcc not installed on the host (the output shows the lookup failing); the record notes ML workloads run inside Apptainer containers |
| Apptainer | /usr/bin/apptainer and /usr/bin/singularity, apptainer version 1.5.2 |
| Apptainer settings captured | allow setuid = yes, allow container sif = yes, always use nv = no, use nvidia-container-cli = no (the full configuration listing is in the sealed output) |

The plan notes Phase 1c establishes basic current GPU function only. A GPU compute test inside the container was not part of this run and is planned in Gate G4-A (Finding 6).

## 4. Repo-key and maintainer-script documentation

Both documents are offline work dated 2026-12-20, with zero contact with any lab host. The time windows are not recorded.

### Repository signing keys

The record separates three properties so authentication strength is not overclaimed: vendor HTTPS retrieval, artifact consistency (file hashes and key metadata), and third-party keyserver corroboration. Keyservers accept public uploads, so a match corroborates consistent distribution but does not authenticate vendor ownership.

| Repository | Checked | Result | Residual as recorded |
|---|---|---|---|
| Proxmox VE (Debian 13) release key | 6 endpoints, 3 administrative domains (4 Proxmox, 1 Canonical keyserver, 1 keys.openpgp.org) | Zero mismatches. Keyring file SHA-256 136673be77aba35dcce385b28737689ad64fd785a797e57897589aed08db6e45, published identically on three Proxmox pages. RSA-4096 | All four Proxmox endpoints share one administrative control. Policy also requires a read-only comparison against the keyring already installed on QuarkyLab during Gate G4-B (Finding 7) preflight |
| NVIDIA CUDA (Debian 13) repo signing key | 5 endpoints, 3 administrative domains (3 NVIDIA, 1 Canonical keyserver, 1 keys.openpgp.org) | Zero mismatches. Public key file SHA-256 09edb5196bca272c091633d4e04dd6c8f3a07278834868220aa669c895f6cfd7. The cuda-keyring package (SHA-256 d0d4ef986a44400f9db33c600ef33a985175e7cc63d805a10e1839c7a1e78f5f) contains the same key. RSA-4096 | The NVIDIA documentation page does not print the 40-character fingerprint, no independent non-keyserver third party pins the key (Debian extrepo-data still carries an older key), and keyserver retrieval does not authenticate vendor ownership. A community forum post dated 2026-02-06 corroborates only informally |

The 40-character key fingerprints are in the sealed record and are not repeated here.

The record also gives the NVIDIA lifecycle reference retrieved 2026-12-20: R580 Long Term Support, end of life June 2028; R595 Production Branch, end of life March 2027; R620 Long Term Support, end of life September 2029. It notes this table does not by itself establish Quadro RTX 8000 compatibility on Debian 13.

Policy status: the NVIDIA key trust policy takes effect only if a kernel or driver change is pursued, and then the security reviewer and the operator must explicitly accept it at Gate G4-B (Finding 7). It is documented, not yet accepted.

### Maintainer scripts of 8 core pinned packages

Method: the DEBIAN control archives of 8 pinned packages were extracted offline after verifying each package's SHA-256 against the pins file. Nothing was installed and no script was executed.

| Package | Package SHA-256 |
|---|---|
| proxmox-kernel-7.0.14-35-pve-signed | a03e8094d97e55ab2b2d1910dd2959da0834728e6e301650821220c1b93002bc |
| proxmox-headers-7.0.14-35-pve | ad06cf69a20801ed88ace5d53c5283e322f1522792d17b00aee56c7440cc58ba |
| nvidia-kernel-dkms | efa0e59ffe163ed7145e9ed47c96324584d373cebca41bd185b1e3607a7b080f |
| nvidia-kernel-open-dkms | 4583d265a878c743f89baff901c6470c1ec060b7c166bfe83739159c530417ae |
| nvidia-driver | 80a5531e1b0b117c35aeb626d3ad80176f02e9913689396eefbaf0650747416f |
| nvidia-kernel-support | 6f3e844380363b111cc995f48861c2b120f08d4d193b93500037cfd949a4570c |
| nvidia-driver-cuda | 49674b4c8ac47efa2dd87dcd271e5ad5d274e400e00d8c4b647951db72358079 |
| nvidia-driver-pinning-595.112.13 | 465c517cfd6ceebac63dc88ef0bbd295743a4cf564d24d3325f2acb1d0b25325 |

Observations: none of the 8 has a preinst script. No direct network, /data, NFS or ZFS commands appear inside the extracted scripts. The pinning package installs an apt preference at Pin-Priority 1000, and removing or purging it, with the NVIDIA apt source, is the chosen rollback procedure. nvidia-kernel-support runs update-initramfs -u, so preflight must inspect the initramfs configuration and rollback must regenerate the image for the current production kernel explicitly. The two DKMS packages call the host DKMS framework, so the build set depends on host configuration and dkms status must be checked for each required target kernel.

What this does not prove: reading these 8 control archives does not prove zero indirect network, NFS, ZFS or system side effects. Several scripts invoke host kernel hooks, the DKMS framework, update-initramfs and systemd helpers whose bodies are outside these files, and about 40 leaf shared-library packages in the pins file were not downloaded or extracted. Before any live Gate G4-B (Finding 7) apply, the security reviewer and the operator must either require offline or read-only inspection of the actual transaction's remaining scripts, dkms.conf and QuarkyLab's host kernel hooks, or record explicit written acceptance of this unaudited boundary.

## 5. The gate split

The plan splits G4 into two independent approval gates, so that the /data mount work can be approved and executed without waiting for the kernel and driver branch decision and rehearsals. The supplied records for 2026-12-20 document no live change in the v7.7 plan packet and list both gates as pending. Completed gate approvals or executions are not recorded in these sources.

### Gate G4-A (Finding 6): the /data mount

Scope: a static NFSv4.2 /data mount, a fail-closed sync guard, and baseline GPU validation. Risk profile as the plan states it: low, with no reboot, no kernel change, no NVIDIA driver change and no Randy change.

Mount design decision (proposed): a static /etc/fstab mount (not x-systemd.automount or autofs) with this option set: `rw,hard,_netdev,vers=4.2,nofail,x-systemd.mount-timeout=180,timeo=30,retrans=3`

The plan's stated semantics: nofail keeps a slow or unreachable Randy from blocking QuarkyLab boot; the 180 s timeout extends the boot wait window but does not by itself guarantee recovery if Randy starts later; hard means NFS I/O blocks once mounted if Randy becomes unreachable. Server-side NFSv4.2 support is evidenced by the Randy read. Client-side negotiation is not yet confirmed and is to be confirmed in mountinfo after mounting.

Prerequisites before any live apply:

1. A dedicated Gate G4-A (Finding 6) execution packet (exact script, rollback script, negative tests for the guard) that passes static review and security reviewer C1 clearance.
2. Dual own-words approval from the operator and the researcher naming the exact packet hashes.

Planned steps on QuarkyLab only:

1. Record state and stop consumers: inventory timers, services and cron entries that touch /data or the base image sync script and record their original enabled and active states; stop those timers and services and prevent new invocations (stop plus a temporary disable or mask, or a cron pause, recorded in the run log) before touching /etc/fstab, /data or the sync script, keeping consumers stopped throughout verification; confirm no active consumers; confirm /data is unmounted and empty; take metadata-preserving backups of /etc/fstab and the sync script.
2. Mount transition without reboot: update the fstab line, reload systemd, confirm the mount unit shows the new options, and start the mount unit. If /data were already mounted during a rerun, unmount it first while consumers remain stopped, because reloading systemd alone does not apply new mount options to an already-active mount.
3. Verify in mountinfo: mountpoint /data, type nfs4, the expected source, and negotiated vers=4.2.
4. Fix the sync script's fail-closed guard: read the live script first, then require an exact mountinfo match (mountpoint, nfs or nfs4 type, expected source) and a readable /data/containers before any write, logging an error and exiting nonzero otherwise. The plan says not to rely on mountpoint -q. Offline negative tests cover an unmounted /data, a non-NFS or autofs mount, and a wrong-source mount.
5. Baseline container and GPU validation (the plan says explicitly it is not claimed read-only): check ownership and permissions and compute the SHA-256 of base.sif, confirming digest and provenance with the researcher before executing it; as an unprivileged user with minimal bindings, run a GPU visibility smoke test with the Apptainer --nv option and a representative CUDA compute test approved by the researcher, to set a Spring 2027 baseline on the current driver and kernel. The plan notes Apptainer's separate application CUDA and host/container libc compatibility requirements.
6. Restore the stopped timers and services to their recorded states on verified success only.

Rollback: keep the timers and services stopped and confirm nothing holds /data; unmount /data if mounted; restore the backed-up fstab and sync script; reload systemd and confirm the mount unit matches the pre-change fstab; leave /data unmounted, as it was before the change, and confirm it is absent from mountinfo. If the restored sync script would still write to an unmounted /data, the timers and services stay explicitly disabled or masked, with original states recorded for restoration only after a verified healthy mount and guard.

### Gate G4-B (Finding 7): kernel and NVIDIA driver decision

On 2026-12-20 the kernel and NVIDIA driver decision for QuarkyLab was open, and no package change was approved or made. The decision was later resolved on 2026-12-21: the kernel and driver upgrade was deferred for the semester under a formal private risk-acceptance policy, and the policy is held outside this repository.

Any future kernel or driver change is gated separately. Before any package change it would need, at minimum, a read-only platform and boot preflight, a complete pinned transaction specification, disposable-environment rehearsals of the upgrade and of the rollback, an independent static review, security reviewer clearance, and dual own-words approval from the operator and the researcher naming the exact hashes.

## 6. Pre-G4 status tracker

| Item | Status | Artifact or gate |
|---|---|---|
| Phase 2 offline compile | CLOSED (PASS, compile-only) | phase2-offline-compile-v7.4-20261220 |
| Randy NFS export read (v8.2) | CLOSED (PASS; no Randy change currently justified) | randy-export-read-v8.2-live-output-20261220 |
| QuarkyLab Phase 1c read (simple-v2) | CLOSED (PASS) | quarkylab-phase1c-simple-v2-live-output-20261220 |
| Repo key policy and residuals | DOCUMENTED (awaiting Gate G4-B (Finding 7) policy acceptance) | G3-5-REPO-KEYS-SECOND-SOURCE-v7.7.md |
| Core 8 .deb control-file inspection | DOCUMENTED (hook and leaf boundary gated at Gate G4-B (Finding 7)) | MAINTAINER-SCRIPTS-AUDIT-v7.7.md |
| Gate G4-A (Finding 6) standalone mount packet (proposed) | READY TO DRAFT ON DUAL APPROVAL | the operator and the researcher |
| Gate G4-B (Finding 7) kernel and driver decision | OPEN on 2026-12-20 (decision required) | the operator and the researcher |
| Gate G4-B (Finding 7) preflight, rehearsals and execution review | OPEN (required before any kernel or driver change) | Before any Gate G4-B (Finding 7) apply |

## Limits and open items

- The Phase 2 result is compile-only in a sandbox. It is not a live DKMS run, a module load, a reboot or a GPU test.
- The Randy read covers only what the script collected. The firewall dumps are partial, two journal excerpts were truncated, and five incomplete-output flags were raised. The boot race is a hypothesis.
- The Phase 1c read does not include a container GPU compute test, and client-side NFSv4.2 negotiation has not been observed.
- The key documents corroborate distribution consistency, not vendor ownership. The maintainer-script review covers 8 packages, not the full transaction.
- Both gates are proposed and listed as pending. The supplied sources do not record a completed Gate G4-A (Finding 6) or Gate G4-B (Finding 7) execution packet.

## Evidence and sources

| Fact area | Sealed record | Hashes the record gives |
|---|---|---|
| Phase 2 compile run, matrix, module metadata, progression, contact statement | phase2-offline-compile-v7.4-20261220 (RUN-RECORD.md) | Script e40140ecba8e088c092e1e306e95cbbc4c95eaeb0a63fa71d7bd72fa78c9c417; pins 3085c1563c05b7bd7e25b4e6de05e9f4ea54f602df6e1f5d2485cfa2ac1fa4be; script's own SHA256SUMS 10f49485a17d33cff9723f9e59b32baec084d97e88887dcd13ac522071e2ad34; earlier runs 7728e025c0602f2a74d8ccdca57ba3031a949ca6075aaf2255cf3a1b0c35fb1e and 68bf9e6e33ade1985d57bf1a09dd80d6d9f91c262c668900849c405bfd60b663 |
| Randy export read: window, counters, approval chain | randy-export-read-v8.2-live-output-20261220 (APPROVAL-AND-RUN-RECORD-v8.2-20261220.md) | Script 2dc2cbb72c5ec45ab7c5bec9c2a0545c70f766503d66ea94c532c61e49c99a21; route 0e06b55a45512877eefdc1f6d36fd9a07125d938d88639b183f32052b5004bae; paste block fdd209c5cad1fd636eb0ce05fcdc80abce6db4ca933e42a2abc10ff55d600e44; package SHA256SUMS c7a2e9f495405d6e1bb72a83725876a9b0a489e72f5a0e4e87f096a74c86b3ed; static review package SHA256SUMS 9e0d1979c60cf3f864597a2d4163d56a0a26b094dcf7ac80252a449e65dfb6ec; static review REJECT review file cf8a5de63af992eb83b9fec3f3f6b925ecb55639b726109c04747a72bc175a3a |
| Randy export read: NFS, export, ZFS, firewall, boot and journal facts | randy-export-read-v8.2-live-output-20261220 (RANDY-EXPORT-READ-v8.2-LIVE-OUTPUT-20261220.txt) | Not applicable |
| Phase 1c approvals, run window, key findings | quarkylab-phase1c-simple-v2-live-output-20261220 (APPROVAL-AND-RUN-RECORD-SIMPLE-v2-20261220.md) | Script 6f7a571d052f17779a0e31a74e4b1818d10a6336700bcdecbeaf6d5b85e87641; scope 181e36391ece11172ef06eeeba902319ca382eda3e234e16d0fe500536657cbc; paste block 2ddf2e7e1153928b795ff47421acc7766d12a69c67b8b975dfbf1dc3958831a9 |
| Phase 1c verbatim output: fstab options, mount unit, kernel, driver, GPU, Apptainer | quarkylab-phase1c-simple-v2-live-output-20261220 (QUARKYLAB-PHASE1C-SIMPLE-v2-LIVE-OUTPUT-20261220.txt) | Not applicable |
| Static review of Phase 1c simple-v2 | quarkylab-phase1c-simple-v2-review (REVIEW-v2.txt) | 62fb8b9d6c65c01164b59985995f8ee82dd99b222f01f0d6bd2dbacaa6940868 |
| Repo-key documentation | remediation-plan-v7.7 (G3-5-REPO-KEYS-SECOND-SOURCE-v7.7.md) | Key file hashes and package hash as printed in section 4 |
| Maintainer-script inspection | remediation-plan-v7.7 (MAINTAINER-SCRIPTS-AUDIT-v7.7.md) | Package hashes as printed in section 4 |
| Closed-evidence summary, gate split, status tracker | remediation-plan-v7.7 (REMEDIATION-PLAN-v7.7.md) | Pins file 3085c1563c05b7bd7e25b4e6de05e9f4ea54f602df6e1f5d2485cfa2ac1fa4be |
