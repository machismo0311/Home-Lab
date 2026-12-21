# After-Action Report: QuarkyLab Spring 2027 Readiness

**Date:** 2026-12-21
**Host:** QuarkyLab
**Status:** Documentation of completed and in-progress work. The /data mount fix (G4-A) is applied and the kernel and driver upgrade was deferred for the semester under a formal private risk-acceptance policy (G4-B). The Slurm leg of the validation has no sealed evidence, and two researcher follow-ups, a proposed January 2027 review and several documentation items remain open.

---

## Summary

The objective was to make QuarkyLab ready for the Spring 2027 semester by addressing three findings from the 2026-12-18 read-only survey: the host's security readiness (finding 5), the failed /data mount (finding 6) and the unknown origin of the installed NVIDIA driver package (finding 7). Work ran from 2026-12-18 to 2026-12-21 in two gates, G4-A for the mount and G4-B for the kernel and driver decision. On 2026-12-21 the operator applied the G4-A change once, and the apply output ends with "G4A APPLY COMPLETE". The same day, a sealed GPU visibility baseline and a sealed CUDA compute smoke test passed, both run as an unprivileged student account. The researcher and the operator deferred the G4-B kernel and driver upgrade for the semester under a formal private risk-acceptance policy. Still open: the researcher's provenance confirmation of the base image and the researcher's own CUDA check, the review dates for that policy, and the Slurm evidence gap together with documentation drift in the repository. The Slurm student path was exercised, but only in an unsealed record, and there is no recorded pass for CUDA compute under Slurm.

## Objective and scope

### The three findings

| Finding | Subject |
|---|---|
| 5 | QuarkyLab is not security-ready for the spring semester |
| 6 | The /data mount on QuarkyLab has failed |
| 7 | Which package installed the NVIDIA driver is unknown |

The operator's 2026-12-18 09:14 ET instruction, recorded verbatim in the plan, was: "OK 5-6 and seven are pretty important to fix before the semester. Someone needs to be working on this also".

### The two gates

| Gate | Purpose | Outcome on 2026-12-21 |
|---|---|---|
| G4-A | Fix for the failed /data mount (finding 6) | Applied once by the operator; apply output ends with "G4A APPLY COMPLETE" |
| G4-B | Kernel and NVIDIA driver decision (finding 7 branch) | Decision recorded: the kernel and driver upgrade is deferred for the semester under a formal private risk-acceptance policy, held outside this repository |

### In scope

- Read-only and offline evidence gathering about QuarkyLab and Randy (the storage server).
- One operator-run change for G4-A, touching exactly four items on QuarkyLab: sync-base-sif.timer, sync-base-sif.service, the one active /data line in /etc/fstab, and /usr/local/sbin/sync-base-sif.sh. Consequences were /data mounted by data.mount, a 0700 backup directory and a systemd daemon-reload.
- A written private risk-acceptance policy for the kernel and driver deferral, held outside this repository.
- Post-apply validation of GPU visibility, CUDA compute and the Slurm student path.

### Out of scope

- No kernel or driver change. G4-A made no reboot, package, kernel, NVIDIA, cron or Slurm change.
- No change to Randy. The Phase 1c read and the Randy export read established that no Randy change was justified before any QuarkyLab change.
- No kernel or driver change was performed.

## Timeline

Times are America/New_York (ET). The source states times as EST. Entries without a sealed source are labelled.

| When (ET) | Event | Record |
|---|---|---|
| 2026-12-18 08:31 | Read-only live read of QuarkyLab (kernel, modules, GPU driver, units, Slurm) | Draft plan, Sources table (quarkylab-ro-run-20261218) |
| 2026-12-18 09:14 | Operator instruction on findings 5, 6 and 7 (quoted above) | Draft plan, section Purpose and limits |
| 2026-12-18 | Draft r1 plan for findings 5, 6 and 7 written offline; nothing run, nothing fixed | quarkylab-semester-fixes-20261218 plan |
| 2026-12-18 to 2026-12-20 | The plan went through 15 version directories (remediation-plan-v1 to v7.7), with 3 static review directories (on v7.5, v7.6 and v7.7), plus offline pre-screens | Directory listing of the sealed change folder |
| 2026-12-20 02:22:59 to 02:33:39 | Phase 2 offline compile pre-screen: 640 s, 7 PASS (35 modules), 2 expected FAIL, cells_unexpected=0. Compile only, not a live DKMS run | phase2-offline-compile-v7.4-20261220 RUN-RECORD.md |
| 2026-12-20 14:42:53 to 14:42:57 | Randy NFS export read v8.2: 4 s, required_read_failures=0 | randy-export-read-v8.2-live-output-20261220 |
| 2026-12-20 14:58 to 15:53 | Phase 1c read packets v1 to v4 all REJECT (v1 BLOCKER=1 MAJOR=5 MINOR=3; v2 BLOCKER=1 MAJOR=3 MINOR=1; v3 BLOCKER=1 MAJOR=2 MINOR=0; v4 VERDICT: REJECT, no COUNTS line). The review runner also returned exit=-1 on two start attempts at 14:58:52 and 14:59:15 before the first review ran (exit=0 at 15:00:15) | Static review files; lock holder record |
| 2026-12-20 16:07 to 16:15 | Phase 1c "simple" packets: simple-v1 REJECT (MAJOR=2 MINOR=3 NIT=1), simple-v2 APPROVE (MAJOR=0 MINOR=3) | Lock holder record; static review files |
| 2026-12-20 16:17 | The security reviewer cleared Phase 1c simple-v2 as-is (C1 CLEARED, APPROVED) | APPROVAL-AND-RUN-RECORD-SIMPLE-v2-20261220.md |
| 2026-12-20 21:17 | The operator approved the three hashes for a single read-only Phase 1c run on QuarkyLab | Same approval and run record |
| 2026-12-20 21:18:24 | Phase 1c read ran once (under 1 s, zero errors). Finding 6 baseline: data.mount failed with Result: timeout since Fri 2026-11-27 23:56:18; /data not mounted | Same approval and run record |
| 2026-12-20 21:51 to 23:47 | G4-A finding 6 packets v1, v2, v3: static review REJECT each (v1 MAJOR=7 MINOR=3; v2 MAJOR=7 MINOR=3; v3 MAJOR=6 MINOR=2). The v1 static review run also lost its lock briefly at 21:51:07 and was re-queued | Static review files; lock holder record |
| 2026-12-20 (exact times not recorded) | Reported, no sealed record: the operator questioned whether the heavy harnesses were worth their cost, and the scope was reduced | working notes dated 2026-12-21; no sealed file contains the wording |
| 2026-12-21 about 01:52 to 01:53 | Reported, no sealed record: the operator asked whether the G4-A fix was worth doing, then told the engineering team to do what was needed (paraphrased from working notes). The packet v4 scope file states that the lean operator-run route was approved on 2026-12-21 at 01:54 | working notes; QUARKYLAB-G4A-SIMPLE-SCOPE-v4.md (01:54) |
| 2026-12-21 02:06 to 02:31 | Lean G4-A "simple" packets: simple-v1 REJECT (MAJOR=3 MINOR=2), simple-v2 REJECT (MAJOR=1 MINOR=2), simple-v3 REJECT (MAJOR=1 MINOR=2), simple-v4 APPROVE (BLOCKER=0 MAJOR=0 MINOR=2 NIT=0; lock held 02:29:49 to 02:30:57) | Static review files; lock holder record |
| 2026-12-21 13:46 | The operator approved deferring the kernel and driver upgrade for the semester under a formal private risk-acceptance policy | Policy file header; working notes |
| 2026-12-21 13:47 | The operator: "Both of us approve", in reply to a prompt naming the G4-A packet. The policy file records that this message did not name the policy or a hash | Policy file header; live apply output header |
| 2026-12-21 13:49 | The security reviewer approved policy v1: APPROVED AS-IS | Sign-off record (held outside this repository) |
| 2026-12-21 16:23:59 | G4-A apply run once by the operator in the QuarkyLab Proxmox root shell. Output: "/data: 1 0 / nfs4 ok v42"; sync-base-sif.timer restored only if it was active; a timestamped backup directory under the root home directory; "G4A APPLY COMPLETE" | LIVE-APPLY-OUTPUT-20261221.txt |
| 2026-12-21 16:28 | Unprivileged GPU visibility baseline passed as a student account: Quadro RTX 8000, 46080 MiB, CUDA 12.4; base.sif SHA-256 recorded | BASELINE-OUTPUT-20261221.txt |
| 2026-12-21 16:30 | The operator approved the private risk-acceptance policy on behalf of both signatories, in reply to a prompt naming the policy SHA-256 | Sign-off record (held outside this repository) |
| 2026-12-21 16:33 | CUDA compute smoke test passed as a student account: torch 2.5.1+cu121, tensorflow 2.21.0, cuda_available True count 1, CUDA_MATMUL_OK: 610.0332 | CUDA-BASELINE-OUTPUT-20261221.txt |
| 2026-12-21 after 16:33 | Slurm student path checks and wall dashboard check. Unsealed record only | SLURM-STUDENT-VERIFICATION-20261221-UNSEALED.md |

### Clearance of the G4-A simple-v4 packet

The packet was approved by the static read-only review. An independent security review by the security reviewer was part of the gate sequence for the earlier packets. No inspected file records the time or wording of the security reviewer's clearance of simple-v4, so none is stated here. The operator's approval is recorded at 13:47 on 2026-12-21, and the apply followed it.

### Review counts

| Track | Reviews | Result |
|---|---|---|
| Phase 1c | 6 (read-v1 to read-v4, simple-v1, simple-v2) | 5 REJECT, then simple-v2 APPROVE |
| G4-A finding 6 | 3 | All REJECT |
| G4-A simple | 4 | 3 REJECT, then simple-v4 APPROVE |
| G4-A total (finding 6 v1 to v3 plus simple v1 to v4) | 7 | 1 approved (simple-v4), 6 REJECT |

## What went well

- Every live change was a single operator-run paste block with a SHA-256 check before any payload byte ran, a backup directory and a rollback paste block. The apply passed on the first live run with no rollback needed.
- Read-only evidence came first. The Phase 1c read and the Randy export read established that no Randy change was justified before any QuarkyLab change.
- Finding 6 and the GPU baseline were closed without a reboot and without touching the kernel or the driver.

## What did not go well

- Seven static reviews were needed for G4-A, and six were REJECT. Three finding 6 packets (v1 to v3) were large and were abandoned in favour of the lean simple packets after the operator questioned the value of the heavy harnesses (reported, not sealed).
- Phase 1c needed six reviews (five REJECT) for a read that ran in under one second.
- The Slurm leg of the baseline has no sealed output evidence (see the unsealed record), and the mechanism that removes apptainer from the job PATH was not read.
- The repository's own Slurm README and slurm.conf do not match the live partition name or the "not deployed" status.
- The old fail-open sync script hid an unmounted /data for about three weeks (2026-11-28 to 2026-12-21, the dates given in the scope file and the Phase 1c record).

## Root causes and contributing factors

### The unmounted /data and the fail-open script

The /data mount line used the options rw, hard, _netdev, timeo=30 and retrans=3. G4-A added vers=4.2, nofail and x-systemd.mount-timeout=180 to it. The data.mount unit had failed with Result: timeout since Fri 2026-11-27 23:56:18, and /data was not mounted. The sources do not establish why the mount failed.
The old sync-base-sif.sh was 6 lines and 283 bytes (pin f12ff0ac54231986eb7eb0fbe4873e9aaf2f27121bcd10a4d67a19fc0ca63673). It exited 0 silently when /data was not mounted. For that reason the daily job reported success from 2026-11-28 while copying nothing (scope file, "Change"). The failure was therefore hidden, not only unfixed.

### Process cost of heavy review harnesses

Large packets drew repeated REJECT verdicts: three finding 6 packets, all REJECT, with MAJOR counts of 7, 7 and 6. The lean simple packets, scoped to four touched items and one operator-run paste block, reached APPROVE on the fourth review. The sources show the sequence and the counts. They do not measure the time or effort spent, and they do not establish that the heavy harnesses added no value. The operator's questioning is reported, not sealed.

### The evidence gap for Slurm

The Slurm student path checks were assembled afterwards from pasted terminal output and chat messages. No sealed packet exists for them, command timestamps were not printed, and nothing was independently re-run. The unsealed record shows that the student guardrails refused interactive srun and a whole-GPU request, and that a shard job (jobs 54 and 55) was accepted and started a shell on the node. Invoking apptainer failed in those jobs. The unsealed record prints the PATH only for job 55: PATH began with /opt/conda/envs/ml/bin, and invoking /usr/bin/apptainer in job 55 failed because that file was absent. The statement that Slurm jobs run inside base.sif automatically is an inference from that PATH and the failed apptainer call. The mechanism was not read from the Slurm configuration. A follow-up job with a direct CUDA matrix multiply was suggested, but its output was not pasted, so there is no recorded pass for CUDA compute under Slurm. The operator's report that a 60-second job appeared on the wall dashboard is recorded without the terminal output or job number.

### Documentation drift

The repository's scripts/slurm/README.md still says "Status: experimental / not deployed" and scripts/slurm/slurm.conf names a partition students, while the live partition is shown as student*. The workspace documentation mount-option line and the student guide text are also on the drift list. These were observed by reading the repository on 2026-12-21 and have not been compared with the live host except where noted. This work did not change them.

## Lessons and recommended practices

These are recommendations that follow from the facts above. They are not findings.

1. Fail closed on an unmounted dependency. A sync script that exits 0 when its source is missing reported success for about three weeks while copying nothing.
2. Run the smallest operator-run change that fits the cause. G4-A touched four items with one paste block, a hash check before any payload ran, a backup and a rollback, and it applied cleanly on its first live run.
3. Seal evidence for every test that supports a claim. The Slurm checks are unsealed, so the Slurm leg of the baseline cannot be cited as passed in the way the GPU and CUDA tests can.
4. Read configuration instead of inferring mechanisms. The explanation for the missing apptainer in Slurm jobs rests on an inference, and the Slurm configuration was not read.
5. Keep repository documentation in step with the live host. The Slurm README status line and the partition name in the repository disagree with what the live host shows.
6. Do read-only evidence work first, so that scope (for example, no Randy change) is decided by evidence before any live change.
7. Size review packets to the change. The lean packets reached APPROVE after the large packets had been rejected three times. Whether that generalizes is not established by these sources.
8. Record approvals precisely. One approval message ("Both of us approve") named neither the policy nor a hash, and the later 16:30 reply answered a prompt that named the policy hash. Prompts that name the exact hash are a practice worth keeping, and the approval record should state which prompt each reply answered.

## Open items

| # | Item | Owner (role) |
|---|---|---|
| 1 | Confirm provenance: that base.sif (SHA-256 92998d9a5e4db5c5e2dbfd3059bea513ffe3b7cce86ab991a3db7f2514b85c4b, 12515676160 bytes, mtime Jul 2 01:44, hash run by the operator 2026-12-21) is the expected image. Sign-off record follow-up item 1. The operator has not yet reported it | The researcher |
| 2 | Run the researcher's own representative CUDA compute check (sign-off record follow-up item 2). It is separate from the 16:33 smoke test run by the operator as a student account | The researcher |
| 3 | Review dates for the private risk-acceptance policy are proposed, not approved, and the policy asks the researcher to confirm them | The operator and the researcher |
| 4 | Slurm evidence gap: seal the unsealed record, or replace it with a sealed paste of a successful student sbatch CUDA job; read how student jobs get a PATH starting at /opt/conda/envs/ml/bin without apptainer | The operator (runs the jobs); the engineering team (assembles the record) |
| 5 | Repository documentation drift: scripts/slurm/README.md status line, scripts/slurm/slurm.conf partition name, the workspace documentation mount-option line, student guide text. Not changed by this work and not yet compared with the live host except where noted | Not recorded |

The source does not name an owner for items 4 and 5. The owners given for item 4 are a suggestion from the roles that did the related work, and item 5 has no recorded owner.

## Evidence and sources

All hashes below are the SHA256SUMS hash of each sealed directory, verified with sha256sum on 2026-12-21, as recorded in the verified timeline and AAR facts file. Sealed evidence is held outside this repository.

| Milestone | Sealed packet | SHA256SUMS SHA-256 |
|---|---|---|
| G4-A packet simple-v4 (four files touched design) | quarkylab-g4a-simple-v4 | 50b797ea7d0ecc0d9e256bf99a4ed96406bf1c0bf9e733620d9dba0f77dcb7f8 |
| Static read-only review of simple-v4 (APPROVE) | quarkylab-g4a-simple-v4-review | 437fb1f330eaa5838e982777d466ddaef29a18f0f78386444d084a9a8456b6f7 |
| G4-A live apply output | quarkylab-g4a-simple-v4-live-output-20261221 | 91a00d492b59e87493951a3ca4b5f7a1d559e25c519cbfc12d1762776cae64ea |
| Post-apply Apptainer --nv GPU visibility baseline | quarkylab-g4a-baseline-20261221 | 77fc612323d1b2ce0eb1e641332a46747bd1e186872ffa79aeaf66e402312324 |
| Post-apply CUDA compute smoke test | quarkylab-g4a-cuda-baseline-20261221 | 3645eb0e43f1de606b52d9f93c6c913f7f0cdf92032fc226580830c4da4c8c4c |
| Phase 1c simple-v2 live read output | quarkylab-phase1c-simple-v2-live-output-20261220 | dc3ff20c199515d4d39190ec61be3612a07dc6c497e6dc8113f646352e8e9401 |

Individual file hashes named in this report:

| File | SHA-256 |
|---|---|
| OPTION1-PASTE-BLOCK-APPLY-v4.txt | 0fbf3f78cd2bdf58c9d1b2c57c093d7f5966f898ddf9804373e3847912a73570 |
| PROPOSED-APPLY-QUARKYLAB-G4A-SIMPLE-v4.sh | 71598d11bbbc9781abccb817c4c133d44450175a6f1cffea03120edcc6b83014 |
| PROPOSED-ROLLBACK-QUARKYLAB-G4A-SIMPLE-v4.sh | de854b31c7d02966b4431470f0dd3095e59464169743cf360d9559ac311e190e |
| SYNC-BASE-SIF-GUARDED-v4.sh | 32521795c914f5fef2e91a91cf8dd71b1e0cb0b169600ed060ed9d90a7739997 |
| REVIEW-v4.txt | d792b89f6667d711368944ca6070f4075b854f9458cdc5f3dec2ce830f32748d |
| BASELINE-OUTPUT-20261221.txt | 46ffc1c29ae46ef675014cacd53b5db6b68780e26e154c0c4db45c0b14c7a0ba |
| CUDA-BASELINE-OUTPUT-20261221.txt | 7a19b2bc3a464a44d31b9811d9b2c8075174f7e0ac837dafa2e21a5e3b779799 |
| LIVE-APPLY-OUTPUT-20261221.txt | 74b6b27f4115092e2f7f3c52083d4d34d4d1b60de274d6ee47ed3ecacfd3c8e0 |

Other records used:

- AAR-AND-TIMELINE-FACTS-20261221.md (verified timeline and AAR facts, compiled 2026-12-21): the source of the timeline (section B), the counts (section C), the outcomes, the sections on what went well and what did not go well (section D) and the open items (section E), as well as the sealed packet hashes and the base.sif measurement (section A).
- SLURM-STUDENT-VERIFICATION-20261221-UNSEALED.md: Slurm student path and wall dashboard check. This record is unsealed and has no hash.
- working notes dated 2026-12-21: the two entries labelled "reported, no sealed record". These are not sealed.
- The base.sif hash, size and mtime in open item 1 are the live image measurement, produced by the operator running sha256sum on the live file on 2026-12-21 and recorded in the facts file (section A). The base.sif SHA-256 is also recorded in BASELINE-OUTPUT-20261221.txt, which is held in the sealed packet quarkylab-g4a-baseline-20261221 (hash in the table above).
