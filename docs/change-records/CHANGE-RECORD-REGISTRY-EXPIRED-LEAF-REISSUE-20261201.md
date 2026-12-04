# Change record: registry expired leaf, bounded reissue, 2026-12-01

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern, 24-hour. All times are EST (UTC-5). Where a source shows UTC or GMT, the original is in brackets. Times dated August and September 2026 are EDT (UTC-4) and are marked EDT.

## 1. Document control

| Field | Value |
|---|---|
| Document ID | CHANGE-RECORD-REGISTRY-EXPIRED-LEAF-REISSUE-20261201 |
| Status | DRAFT r3, not committed. Change executed 2026-12-01 15:58 to 15:59; follow-up verification open (section 13) |
| Date | 2026-12-01 |
| Author | Kyle Mason (machismo0311) |
| Approver | Kyle Mason (change approval in section 4; commit of this document not approved) |
| Proposed repo path | `docs/change-records/CHANGE-RECORD-REGISTRY-EXPIRED-LEAF-REISSUE-20261201.md` |
| Paired AAR | `vault/Runbook/AAR-2026-12-01-Registry-Expired-Leaf-Reissue.md` (proposed path) |

Roles: Operator = Kyle at the pve5 root shell. Approver = Kyle. Advisor = the assistant that proposed the lines. Recorder = the team record keeper. Reviewer = the independent review. "CL n" means team record change log entry n. The live work itself has no change log entry (last entry before it is CL 753, 2026-11-30); its record is the Operator's pastes. Source tags are listed in section 15.

## 2. Purpose, scope, assumptions, prerequisites

**Purpose.** Replace the expired TLS leaf for `https://registry.netframe.local` using the recorded bounded procedure, because the renewal CronJob cannot recover from an expired certificate.

**Scope.** The private OCI registry on RKE2, MetalLB `<registry-vip>:443`, namespace `registry`: `secret/registry-tls`, `deployment/registry`, a temporary Job `registry-cert-reissue`. Signing on pve2 with the existing NetFRAME step-ca. Run host: Ares (`<admin-workstation>`). The repo README for this system is `scripts/rke2/registry/README.md`; this record does not change it.

**Why this procedure.** `registry-cert-renew` uses `step ca renew`, which authenticates with the current certificate over mTLS. When that certificate expires, step-ca answers HTTP 401 and the CronJob is stuck until a certificate is re-issued out of band (README lines 60 to 64). Forcing the CronJob would only repeat the 401.

**Assumptions and prerequisites.**

- The Operator ran every host action. Results here are from the Operator's own pastes.
- Ares has `~/.kube/config-rke2` and SSH to pve2. Checked in the preflight (kube_rc=0, `hostname` on pve2 printed `pve2`).
- `reissue-expired-cert.sh` (127 lines) and `40-cert-reissue.yaml` on Ares match the recorded hashes (section 11).
- The provisioner password is never read, printed or transmitted. Neither it nor the provisioner key id is in this record.

## 3. Summary

- 15:51:47: read-only date read from pve5: served leaf expired (notAfter 2026-11-28 19:00:08).
- 15:55:10: the Approver approved running `reissue-expired-cert.sh` for the registry cert from Ares.
- 15:58:13: preflight from pve5 to Ares passed: host, kubeconfig, both file hashes, Ares to pve2.
- 15:58:48 to 15:59:15: the script ran on Ares (about 27 s). A new leaf, serial `9BAA63EBD0FB214F96EE17E3771E3CA4`, valid 2026-12-01 15:57:52 to 2026-12-02 15:58:52, was signed, checked, injected into `secret/registry-tls`, and the registry Deployment was restarted once.
- Acceptance reads in the script passed: Secret contents, the certificate served on `<registry-vip>:443`, and `http=200 ssl_verify_result=0`. The Job was deleted.
- Not verified: that the `registry-cert-renew` CronJob renews on its own, and the Alertmanager or Prometheus state of `RegistryCertExpiringSoon` (section 13).

## 4. Approvals: who approved what

| CL | Time (EST) | What | Verbatim words (Kyle) |
|---|---|---|---|
| Not in change log | 2026-12-01 15:55:10 | Run the reissue from Ares | "yes, run reissue-expired-cert.sh for the registry cert from Ares" |
| 754 | 2026-12-01 19:22:13 | Draft the AAR and change records, draft only | "do it" |

Notes:

- The 19:22:13 yes accepts the Advisor's 18:30:59 recommendation to draft the registry AAR and change record and the CT112 change record, one review, draft only (APPROVAL A1, A2). CL 754 is the yes and its scope.
- Neither approval covers a commit or push. A commit needs Kyle's own-words yes naming it.
- The 15:55:10 approval named the script and the host. It did not approve a CronJob run, bootstrap steps, or any CA or provisioner change.

## 5. What changed and why

| When (EST) | Where | Change | Why |
|---|---|---|---|
| Steps 1 to 6, between 15:58:48 and 15:59:15 (per-step times not recorded) | Cluster, namespace `registry` | Job `registry-cert-reissue` created (pod `registry-cert-reissue-gq8qw`); key and CSR generated in the pod | Private key stays in the cluster |
| Step 4 | pve2 | CSR signed with the existing JWK provisioner `admin@netframe.local` on CA `https://ca.netframe.local`; pve2 scratch removed | New leaf without moving key material |
| Step 7 | Cluster | `secret/registry-tls` configured (type `kubernetes.io/tls`, keys `tls.crt` and `tls.key`); `deployment/registry` restarted once | The registry loads its certificate only at startup |
| Step 11 | Cluster | Job deleted | Cleanup |

Leaf before: notBefore 2026-11-27 18:59:08 [23:59:08 GMT], notAfter 2026-11-28 19:00:08 [2026-11-29 00:00:08 GMT], expired.

Leaf after: serial `9BAA63EBD0FB214F96EE17E3771E3CA4`; issuer O = NetFRAME Internal CA, CN = NetFRAME Internal CA Intermediate CA; notBefore 2026-12-01 15:57:52 [20:57:52 GMT]; notAfter 2026-12-02 15:58:52 [20:58:52 GMT]; SAN DNS:registry.netframe.local and IP Address:`<registry-vip>`; chain length 2. Same CA, provisioner, host name, SANs and CA-default lifetime (24 h 1 m).

The times printed in steps 5, 8 and 9 are certificate dates, not run times. Per-step wall-clock times other than step 0 (15:58:48) and DONE (15:59:15) are not in records, so the rows above give the span between them.

## 6. Steps (as run)

Source: PASTE R1, R4 and R5, from the Operator's pve5 root shell. A historical record of the lines as run on 2026-12-01. Do not paste as a script.

| Step | Action | Result as pasted |
|---|---|---|
| Read | Date read of the served leaf from pve5 | notBefore 2026-11-27 18:59:08 EST [Nov 27 23:59:08 2026 GMT], notAfter 2026-11-28 19:00:08 EST [Nov 29 00:00:08 2026 GMT] (expired) |
| Preflight | From pve5 to Ares: hostname, kubeconfig, two file hashes, Ares to pve2 | `ares`, `kube_rc=0`, both hashes equal recorded, `pve2` |
| 0 | Script preflight (15:58:48 EST [2026-12-01T20:58:48Z]) | ok |
| 1 | Start in-cluster key and CSR Job | `job.batch/registry-cert-reissue created` |
| 2 | Wait for CSR_READY | CSR ready |
| 3 | Read the CSR out of the pod | self-signature verify OK; CN `registry.netframe.local`; SAN as above |
| 4 | Sign on pve2 | signed; pve2 scratch removed |
| 5 | Validate chain before injecting | chain length 2; public key matches the in-cluster CSR: OK; chain verify OK |
| 6 | Inject the chain into the pod (atomic) | injected |
| 7 | Job installs the Secret and rolls the registry | CERT_ACCEPTED; `secret/registry-tls configured`; `deployment.apps/registry restarted`; rollout finished |
| 8 | Acceptance: Secret contents | same serial and dates; keys `tls.crt tls.key`; type `kubernetes.io/tls`; resourceVersion 70171077 |
| 9 | Acceptance: certificate served on `<registry-vip>:443` | same serial, dates and SANs |
| 10 | Acceptance: trust-validating client | `http=200 ssl_verify_result=0` |
| 11 | Cleanup | Job deleted; CronJob `registry-cert-renew` `0 */8 * * *`, SUSPEND False, ACTIVE 0, LAST SCHEDULE 4h59m, AGE 142d |

### 6.1 Record: exact lines run on 2026-12-01 (historical, not a reusable script)

Read of the served leaf (15:51:47; repeated at 15:58:13):

```bash
# HOST: pve5 root shell
echo | openssl s_client -connect registry.netframe.local:443 -servername registry.netframe.local 2>/dev/null | openssl x509 -noout -startdate -enddate
```

It prints the two dates of the certificate the registry is serving. It changes nothing.

Preflight (15:58:13, proposed by the Advisor at 15:56:18, run by the Operator, no change). The Ares hop prompted for the account password, which the Operator typed; the password is not in this record.

```bash
# HOST: pve5 root shell, ssh to Ares (<admin-workstation>) as machismo; the inner commands run on Ares
ssh -o StrictHostKeyChecking=yes machismo@<admin-workstation> 'hostname; test -f "$HOME/.kube/config-rke2"; echo kube_rc=$?; sha256sum "$HOME/Home-Lab/scripts/rke2/registry/reissue-expired-cert.sh" "$HOME/Home-Lab/scripts/rke2/registry/40-cert-reissue.yaml"; ssh -o BatchMode=yes -o StrictHostKeyChecking=yes pve2 hostname'
```

It checks the Ares hop, the kubeconfig, the two file hashes and whether Ares can reach pve2. No host key prompt appeared, so no new host key was accepted.

The change (15:59:27 paste; script step 0 at 15:58:48):

```bash
# HOST: pve5 root shell, ssh to Ares (<admin-workstation>); the script runs on Ares with KUBECONFIG ~/.kube/config-rke2 and ssh to pve2
ssh -o StrictHostKeyChecking=yes machismo@<admin-workstation> 'cd /home/machismo/Home-Lab/scripts/rke2/registry && bash reissue-expired-cert.sh'
```

It runs the recorded script (stages 0 through 11) once. It was not re-run after DONE.

**What was not run** (records show only the three lines above): no `kubectl create job --from=cronjob/registry-cert-renew`; the script was not run on pve5; no bootstrap steps 1 and 2 (no private key issued on pve2, none moved to a workstation); no CA, provisioner, root or intermediate change; no rerun after DONE.

### 6.2 Backups

No backup of `secret/registry-tls` or of the expired leaf is recorded (not in records). The prior leaf had expired and would not restore service. The CA, provisioner and password file were not touched. The script writes a scratch file on pve2 and removes it ("pve2 scratch removed").

## 7. Blast radius

- The `registry` Deployment (single replica) was restarted once. Clients pulling during the rollout could have failed; exact downtime not measured.
- Only `secret/registry-tls` and the `registry-cert-reissue` Job (created, then deleted) were changed in the cluster. The CronJob was not changed or suspended.
- Nothing on pve2 other than a signing call and a removed scratch directory. The in-cluster registry leaf and its private key were replaced (the new key was generated inside the cluster and stored only in `secret/registry-tls`). The CA, provisioner, root and intermediate were not changed.
- Before the change the served leaf was already expired, so clients that validate the certificate were already affected (effect not in records).
- No QuarkyLab impact is recorded.

## 8. Rollback

No rollback preparation or rollback execution is recorded (not in records).

- Restoring the prior leaf would put back a certificate that expired on 2026-11-28 and would not restore service.
- If the new Secret proved wrong, the recorded path is the same bounded script again. Whether a second run is safe was not tested (UNVERIFIED). Any run needs the Approver's own-words yes.
- Do not use bootstrap steps 1 and 2 as a rollback (README lines 66 to 68).

## 9. Verification

| Check | When (EST) | Result |
|---|---|---|
| Served leaf before | 15:51:47 and 15:58:13 | Expired: notAfter 2026-11-28 19:00:08 |
| Preflight | 15:58:13 | `ares`, `kube_rc=0`, hashes equal recorded, `pve2` |
| Chain check before injection | step 5 | public key matches the CSR; chain verify OK |
| Secret contents | step 8 | serial `9BAA63EB...3E3CA4`, dates and SANs as expected |
| Certificate served on `<registry-vip>:443` | step 9 | same serial, dates and SANs |
| Trust-validating client | step 10 | `http=200 ssl_verify_result=0` |
| Cleanup | step 11 | Job deleted; CronJob present, SUSPEND False |
| RESOLVED mail for `RegistryCertExpiringSoon` | received 15:59:13 | Found later by the Recorder (19:31 mailbox subject list). It is mail only: Alertmanager and Prometheus were not queried, so the alert is not shown as cleared. |
| `registry-cert-renew` renews by itself | 19:00 on 2026-12-01 and later | NOT VERIFIED |

The script's closing line says the next scheduled renew will succeed. That is the script's expectation, not a verified result. The 19:00 run on 2026-12-01: no record shows its result.

## 10. Execution log

| Time (EST) | Event | Source |
|---|---|---|
| 15:51:47 | Date read: leaf expired | PASTE R1 |
| 15:52:54 | Advisor advice: rerun would not fix it; run the script from Ares | PASTE R0 |
| 15:55:10 | Approval | PASTE R2 |
| 15:56:18 | Preflight line proposed | PASTE R3 |
| 15:58:13 | Preflight pasted; date read repeated | PASTE R4 |
| 15:58:48 [20:58:48Z] | Script step 0 ok | PASTE R5 |
| 15:59:13 | RESOLVED mail for `RegistryCertExpiringSoon` received (found later) | MAIL |
| 15:59:15 [20:59:15Z] | Script DONE | PASTE R5 |
| 15:59:27 | Full run pasted | PASTE R5 |
| 15:59:43 | Advisor close: will not treat the alert as done until a RESOLVED mail shows | PASTE R6 |
| 18:30:59 | Advisor recommends the docs | APPROVAL A1 |
| 19:22:13 | "do it" (CL 754) | APPROVAL A2 |
| 19:30 to 19:31 | Recorder read-only mailbox list and grep counts | MAIL, GREP |

## 11. Evidence and artifacts

Hashes are as recorded in the inputs; none were recomputed for this draft.

| Artifact | sha256 or id | Source |
|---|---|---|
| `scripts/rke2/registry/reissue-expired-cert.sh` (127 lines) | `de9076a578f070ab529a4ed1698e2cb20c5b129a37a12a91ae433d3c85021edc` | PASTE R4 (on Ares); REPO HL, GREP |
| `scripts/rke2/registry/40-cert-reissue.yaml` | `71e0098cb7438951de4efd0972fe3ef1272acd21ce26e390e99306a242365aa7` | PASTE R4 (on Ares); REPO HL, GREP |
| `scripts/rke2/registry/README.md` (124 lines, main@3db11c3f) | `9ad7a44f24ca486af32e3e043c499f7419b892f09c4b7fda74abe6af37125187` | REPO HL |
| Home-Lab main | `3db11c3fd7bd305bfc539949fa83db52aa3dd432` | GREP |
| Commit "registry: bounded expired-certificate recovery, proven in anger" (Kyle Mason, 2026-09-04 21:53:09 EDT) | `3279da2e17093901f35f9b33a9f5e412cd50a661` | REPO HL, GREP |
| Team change log (6298 lines, last entry 753) | `4e2622ca4270abbfe028483585a23c937e17351755337c7f03c8ad8063a07388` | GREP |
| New leaf serial | `9BAA63EBD0FB214F96EE17E3771E3CA4` | PASTE R5 steps 5, 8, 9 |
| `secret/registry-tls` resourceVersion | 70171077 | PASTE R5 step 8 |

Both script files are identical on main and at commit 3279da2. The commit says the script was exercised 2026-09-05 to recover a leaf that expired at 2026-08-23 12:00:05 EDT [2026-08-23T16:00:05Z]. Input file hashes for the text files in the `in` folder: not computed for this draft.

## 12. Operating posture after the change

- The registry serves the new leaf (serial `9BAA63EB...3E3CA4`), valid to 2026-12-02 15:58:52 [20:58:52 GMT]. Verified by script steps 8 to 10 at about 15:59.
- `registry-cert-renew` is present and not suspended, schedule `0 */8 * * *` UTC (19:00, 03:00 and 11:00 EST), last scheduled run about 11:00 on 2026-12-01 (from LAST SCHEDULE 4h59m at about 15:59). Whether the next runs succeed: NOT VERIFIED.
- If no scheduled renew succeeds before 2026-12-02 15:58:52, the leaf expires again and the 401 latch returns.
- `RegistryCertExpiringSoon`: a RESOLVED mail was found at 15:59:13. State in Alertmanager or Prometheus: not verified. It is not written here as cleared.
- The in-cluster registry leaf and its private key were replaced. The CA, provisioner, root and intermediate were not changed. The README is unchanged.

## 13. Open items

Each is a read; any change needs the Approver's own-words yes.

1. O1: confirm in Alertmanager or Prometheus that `RegistryCertExpiringSoon` is no longer active.
2. O2: confirm `registry-cert-renew` ran successfully on its own and replaced the leaf before 2026-12-02 15:58:52 (scheduled runs 19:00 on 2026-12-01, 03:00 and 11:00 on 2026-12-02), for example a read-only date read showing a notBefore after 15:57:52 on 2026-12-01.
3. O3: find why the renew stopped before 2026-11-28 19:00 (not in records).
4. O4: detection gap: no alert is recorded for "already expired" or "renew job failing". Consider one, as a proposal only.

## 14. Source differences and caveats

- Run results are the Operator's pastes. Items from the Advisor (PASTE R0, R3, R6) are commentary, not evidence of host state.
- Why `registry-cert-renew` stopped succeeding before 2026-11-28 19:00: not in records. The CronJob logs were not read on 2026-12-01.
- The mail shows a lab event at about 16:58 on 2026-11-30. That is after the leaf had expired, so it is not the cause.
- Mail before 2026-11-30 16:00 was not read.
- The 15:59:13 EST RESOLVED mail is 2 seconds before the script printed DONE at 15:59:15 EST. It is recorded as a mail found later, not as a verified Alertmanager or Prometheus state.
- Registry restart blip duration: not measured.
- Per-step wall-clock times other than step 0 and DONE: not in records.
- The provisioner key id printed by step was redacted in the pasted output and is not reproduced.
- README lines 91 and 92 state the documented expectation that the CronJob resumes once a valid leaf is installed. That is the expectation, not a verified result.

## 15. Sources cited

| Tag | Input file |
|---|---|
| FACTS | `FACTS-REGISTRY-CT112-DOCS-20261201.txt` (takes precedence) |
| PASTE R0 to R6 | `PASTES-REGISTRY-20261201.txt` (R1, R4, R5 are the Operator's pastes; R2 is the approval; R0, R3, R6 are Advisor commentary) |
| APPROVAL A1, A2 | `APPROVAL-DOCS-20261201.txt` |
| REPO HL | `REPO-EXCERPTS-HOME-LAB-20261201.txt` (`scripts/rke2/registry/README.md`, `reissue-expired-cert.sh`, `30-cert-renew.yaml`, commit 3279da2) |
| MAIL | `OUTLOOK-ALERT-SUBJECTS-20261201.txt` |
| GREP | `GREP-COUNTS-20261201.txt` |
| Style | `STYLE-REF-PR67-CHANGE-RECORD.md` |
