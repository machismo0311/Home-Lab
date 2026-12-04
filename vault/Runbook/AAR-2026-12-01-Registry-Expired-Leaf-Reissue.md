# AAR 2026-12-01: Registry expired leaf and bounded reissue

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).
Proposed repo path: `vault/Runbook/AAR-2026-12-01-Registry-Expired-Leaf-Reissue.md`.

Clock: Eastern, 24-hour. All times are EST (UTC-5). Where a source shows UTC or GMT, the original is in brackets. Dates in August and September 2026 are EDT (UTC-4) and are marked EDT.

Roles: Operator = Kyle at the pve5 root shell. Approver = Kyle. Advisor = the assistant that proposed the lines. Recorder = the team record keeper. Reviewer = the independent review. "CL n" means team record change log entry n. Source tags are listed under Sources.

## Summary

The private OCI registry at `https://registry.netframe.local` (MetalLB `<registry-vip>:443`, TLS leaf from the NetFRAME step-ca) was serving a leaf that had expired on 2026-11-28 at 19:00:08. On 2026-12-01 the Operator confirmed the expiry with a read-only date read at 15:51:47, the Approver approved the recorded bounded reissue at 15:55:10, and the Operator ran `reissue-expired-cert.sh` on Ares at 15:58:48. The script reported DONE at 15:59:15. The new leaf is in `secret/registry-tls` and is the one served on `<registry-vip>:443`, and a trust-validating client got `http=200 ssl_verify_result=0`. The reissue worked. It is not yet shown that the `registry-cert-renew` CronJob renews by itself. The new leaf expires 2026-12-02 15:58:52 [20:58:52 GMT].

This AAR does not change `scripts/rke2/registry/README.md`. That file already documents the 401 latch and the bounded procedure (lines 60 to 94 on main@3db11c3f). It is cited, not rewritten.

## Impact

- The served leaf was expired from 2026-11-28 19:00:08 until the reissue at about 15:59 on 2026-12-01, about 68 h 52 m at the 15:51 read.
- Registry clients that needed to validate the certificate during that window: effect not in records. No pull failure was read or reported.
- The reissue restarted the single-replica `registry` Deployment once. Downtime was not measured.
- The Alertmanager warning `RegistryCertExpiringSoon` fired and resolved by mail several times while the leaf was already expired (see Timeline). No alert for an already expired leaf or a failing renew job is recorded.
- Whether any data was affected: nothing in records shows it. The reissue changed only the TLS Secret and the Deployment rollout.

## Root cause

- **The latch.** `registry-cert-renew` runs `step ca renew`, which authenticates to step-ca with the current certificate over mTLS (`30-cert-renew.yaml` header). Once that leaf expires, step-ca answers HTTP 401 (`authority.authorizeRenew: certificate expired on ...`) and no retry escapes it. The CronJob stays stuck until a certificate is re-issued out of band (README lines 60 to 64; commit 3279da2). The renewer cannot save itself because the credential it needs to ask for a new certificate is the certificate that is dead.
- **Structural exposure.** A 24 h certificate renewed every 8 h (`0 */8 * * *` UTC, that is 19:00, 03:00 and 11:00 EST) tolerates at most about 16 h without a successful renew (commit 3279da2 message).
- **Why the renew stopped succeeding before 2026-11-28 19:00:** not in records. The CronJob logs were not read on 2026-12-01.
- **The lab event at about 16:58 on 2026-11-30** is in the mail, but it is after the leaf had already expired, so it is not the cause.

## Timeline

| Time (EST) | Event | Source |
|---|---|---|
| 2026-11-27 18:59:08 [23:59:08 GMT] | Prior leaf notBefore | PASTE R1 |
| 2026-11-28 19:00:08 [2026-11-29 00:00:08 GMT] | Prior leaf notAfter, leaf expired; lifetime 24 h 1 m | PASTE R1 |
| 2026-11-30 16:58:15 | RESOLVED mail for `RegistryCertExpiringSoon` (first in the read window; earlier mail not read) | MAIL |
| 2026-11-30 17:14:11, 23:19:12, 2026-12-01 05:24:13, 11:29:17 | FIRING mails for the same alert | MAIL |
| 2026-12-01 15:51:47 | Operator read-only date read: still the expired dates | PASTE R1 |
| 15:52:54 | Advisor advice: rerunning the CronJob would not fix it; use the recorded reissue, from Ares | PASTE R0 |
| 15:55:10 | Approver: "yes, run reissue-expired-cert.sh for the registry cert from Ares" | PASTE R2 |
| 15:58:13 | Preflight pasted: Ares, kubeconfig present, both file hashes equal the recorded values, Ares can reach pve2 | PASTE R4 |
| 15:57:52 [20:57:52 GMT] | New leaf notBefore (1 minute backdate; the leaf was signed in step 4 of the run below) | PASTE R5 |
| 15:58:48 [20:58:48Z] | Script step 0 preflight ok | PASTE R5 |
| 15:59:13 | RESOLVED mail received, found later in the mailbox | MAIL |
| 15:59:15 [20:59:15Z] | Script prints DONE (about 27 s after step 0) | PASTE R5 |
| 15:59:27 | Operator pastes the full run output | PASTE R5 |
| 15:59:43 | Advisor close: will not treat the alert as done until RESOLVED mail shows up | PASTE R6 |
| 18:30:59 | Advisor recommends drafting this AAR and the change record | APPROVAL A1 |
| 19:22:13 | Approver: "do it" (CL 754, draft only) | APPROVAL A2 |
| 19:31 | Recorder read-only mailbox subject list and grep counts | MAIL, GREP |
| 19:00 (2026-12-01) | Scheduled `registry-cert-renew` run: result NOT VERIFIED | no record |
| 2026-12-02 15:58:52 [20:58:52 GMT] | New leaf notAfter | PASTE R5 |

## What worked

- The recorded bounded reissue existed in the repo and had been used before (the commit 3279da2 message says it was exercised 2026-09-05). Its hashes matched on Ares before it ran (script `de9076a5...e3c85021edc`, yaml `71e0098c...42365aa7`).
- The Operator checked the date first, then ran a no-change preflight that also checked the Ares to pve2 hop.
- The Ares hop used password auth and `StrictHostKeyChecking=yes`. No host key prompt appeared, so no new host key was accepted.
- The private key was generated inside the cluster and landed only in `secret/registry-tls`. Only the CSR (out) and signed chain (in) crossed the boundary. Signing used the existing JWK provisioner and the existing password file by path, so the password was never read, printed or transmitted.
- The chain was checked against the CSR public key and the root CA before injection ("public key matches the in-cluster CSR: OK", chain verify OK).
- Acceptance reads passed: Secret serial and dates (step 8), the certificate actually served on `<registry-vip>:443` with the same serial 9BAA63EBD0FB214F96EE17E3771E3CA4 (step 9), and `http=200 ssl_verify_result=0` (step 10).
- The reissue Job was deleted, and the CronJob was left unsuspended with the schedule unchanged.
- Scope stayed small: no rerun after DONE, and no change to the CA, provisioner, root or intermediate.

## What failed

### The leaf expired and the renewer could not recover
The leaf was expired for about 3 days before anyone acted. The CronJob had no path out of the 401 latch.

### Detection
`RegistryCertExpiringSoon` is a warning about a leaf that is about to expire. Its mail pattern during the outage was FIRING and RESOLVED mails, including a RESOLVED mail at 2026-11-30 16:58:15, while the served leaf was already expired by the R1 read. Why the alert resolved then: not in records (UNVERIFIED). No alert for "already expired" or "renew job failing" is recorded.

### Renew history not read
The CronJob logs were not read on 2026-12-01, so the first failed renew and its cause are unknown.

### Alert state not confirmed
At the close of the live work, a RESOLVED mail had not been confirmed. The Recorder later found one in the mailbox (15:59:13). Alertmanager and Prometheus were not queried, so the alert state is not verified.

## Why

| Item | Why |
|---|---|
| 401 latch | `step ca renew` proves itself with the current certificate over mTLS, so an expired certificate cannot authenticate. Documented in README lines 60 to 64. |
| Renew could not save itself | Forcing the CronJob (`kubectl create job --from=cronjob/registry-cert-renew`) would only repeat the 401 (PASTE R0, consistent with the README). |
| Why renew stopped before 2026-11-28 19:00 | Not in records. |
| Long undetected expiry | The only alert in records is the warning described above. Not in records beyond that. |
| 11-30 16:58 lab event | After expiry, so not a cause. Link to any alert behaviour: UNVERIFIED. |

## What was deliberately not done, and why

- **No forced CronJob run.** It would only repeat the 401. Not run.
- **Script not run on pve5.** It needs `~/.kube/config-rke2` and SSH to pve2, which Ares has. It was run on Ares over ssh from the Operator's pve5 shell.
- **No bootstrap steps 1 and 2.** README lines 66 to 68 say not to re-run them for an expired certificate: that path issues the private key on pve2 and moves it to a workstation. Nothing like that was done.
- **No CA, provisioner, root or intermediate change.** The reissue uses the same CA, provisioner, host name, SANs and CA-default lifetime.
- **No rerun after DONE** and no change to the CronJob.
- **No claim that the alert is cleared.** Only mail subjects were read.
- **No claim that the 19:00 renew ran or succeeded.** No record shows its result.

## Corrective actions

All are proposals. Any change needs the Approver's own-words yes.

| Action | Owner | Status |
|---|---|---|
| Add an alert for "leaf already expired" (for example a probe on notAfter in the past) | Kyle | Proposed, not done |
| Add an alert for "registry-cert-renew failing" or no successful run in about 16 h | Kyle | Proposed, not done |
| Review why `RegistryCertExpiringSoon` produced RESOLVED mail while the leaf was expired | Kyle | Proposed, read only |
| Read the CronJob logs and history for the first failed renew | Kyle | Proposed, read only |
| Keep `reissue-expired-cert.sh` and `40-cert-reissue.yaml` as the recovery path | Kyle | In the repo already; `scripts/rke2/registry/README.md` is not changed by this AAR |

## Follow-ups

Each is a read; any change needs the Approver's yes.

- [ ] O1: confirm in Alertmanager or Prometheus that `RegistryCertExpiringSoon` is no longer active (the 15:59:13 RESOLVED mail is noted, not a verified state)
- [ ] O2: confirm `registry-cert-renew` ran successfully on its own and replaced the leaf before 2026-12-02 15:58:52 (scheduled runs 19:00 on 2026-12-01, 03:00 and 11:00 on 2026-12-02), for example a read-only date read showing a notBefore after 15:57:52 on 2026-12-01. If not, the leaf expires again and the latch returns.
- [ ] O3: find why the renew stopped before 2026-11-28 19:00 (not in records)
- [ ] O4: detection gap: consider an expired-leaf or renew-failing alert (proposal only)

The documented expectation (README lines 91 and 92, and the script's closing line) is that the CronJob resumes on its own once a valid leaf is installed. That is the expectation, not a verified result for 2026-12-01.

## Changes committed

None yet: this document is a draft, not committed and not pushed. A commit or push needs Kyle's own-words yes naming it.

Sources: `FACTS-REGISTRY-CT112-DOCS-20261201.txt` (takes precedence); PASTE R0 to R6 in `PASTES-REGISTRY-20261201.txt`; APPROVAL A1, A2 in `APPROVAL-DOCS-20261201.txt`; MAIL `OUTLOOK-ALERT-SUBJECTS-20261201.txt`; GREP `GREP-COUNTS-20261201.txt`; REPO HL `REPO-EXCERPTS-HOME-LAB-20261201.txt` (`scripts/rke2/registry/README.md`, `reissue-expired-cert.sh`, `30-cert-renew.yaml`, commit 3279da2e17093901f35f9b33a9f5e412cd50a661). The paired change record is `CHANGE-RECORD-REGISTRY-EXPIRED-LEAF-REISSUE-20261201.md`.
