# AAR 2026-11-30: NPM HTTP/2 containment and 2.17.1 upgrade

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern (America/New_York), 24-hour. Times dated 2026-11-30 are EST.

Systems are named by role label. "CL n" means team record change log entry n. "Session record, relayed" marks facts taken from the session record.

## Summary

Nginx Proxy Manager (NPM) on the NPM host CT101 (Proxmox host pve3) was exposed to HTTP/2 flaws (LKN-044, P1: CVE-2026-123007 and CVE-2026-123633) and an authenticated RCE (LKN-006, P2: CVE-2026-40519). HTTP/2 was switched off, then NPM was upgraded from 2.15.1 (per records) to 2.17.1, pinned by digest. A rollback that ran with no failure (execution deviation) was recovered within the same session. Both findings are Remediated with caveats (CL 743).

## Impact

- Every NPM-served name, including Headscale, was down during recreates. Outage starts recorded: 13:59:53 and 14:03:13. The second start took 3.7 s. Total downtime: not in records.
- The rollback at about 14:02 put the prior image back until the second recreate. No external test is recorded for that window; exposure in it is UNVERIFIED.
- CT101 rebooted at 11:22. Effect on NPM users: not in records.
- Admin UI tunnel attempts failed on two faults (socat colon splitting and a stale PID). Time lost: not in records.
- The separately tunneled lab service (Cloudflare Tunnel, not NPM) was not affected.
- Exploitation before or during the change: no check in records; UNVERIFIED.

## Root cause

- **Exposure:** NPM 2.15.1 bundled an nginx in the affected range and was internet-facing with HTTP/2 negotiated (06:54 baseline FAIL). The image tag was unpinned `:latest`. Why the version was behind: not in records.
- **Rollback deviation:** rollback line 6 was run outside its trigger (CL 742).
- **B1 overcount:** the check pattern counted disabling lines as active (CL 738).
- **socat failure:** socat split an inline inner command at colons (session record, relayed).
- **Stale PID:** the tunnel helper held the CT101 init PID from before the reboot (session record, relayed).
- **11:22 reboot:** cause unknown.

## Timeline

| Time (EST) | Event | Source |
|---|---|---|
| 06:52 | Kyle approves HTTP/2 off, snapshot and upgrade | CL 718 |
| 06:54 | External baseline FAIL | CL 718 |
| 07:12 | One-snapshot exemption for CT101 | CL 719 |
| 07:56 to 07:58 | Admin workstation gets no response from CT101 on 81 or 443; ping works | CL 731 |
| About 09:21 | socat log shows "wrong number of parameters"; helper script fix follows | session record, relayed |
| 11:22 | CT101 rebooted (boot 11:22:41, NPM started 11:22:49), cause unknown | CL 738; session record, relayed |
| 11:38 | socat attempt fails on old init PID 3454 | session record, relayed |
| 11:42 | HTTP/2 off in the UI; external PASS | CL 736, 743 |
| 13:20 | B1 STOP from overcount; true active count 1 | CL 738 |
| 13:23 to 13:24 | Custom `http2 on` commented out; recheck 0 | CL 739 |
| 13:31 | r3.1 plan BLOCK | CL 740 |
| 13:40 | Kyle chooses the manual UI-way list | CL 741 |
| 13:59:53 | First recreate; 4a, 4b, 4c PASS afterward | CL 742 |
| About 14:02 | **EXECUTION DEVIATION:** rollback with no failure; PASS, prior image restored | CL 742 |
| 14:03:13 | Second recreate (pin re-run first) | CL 742 |
| 14:04 | 4a re-check PASS | CL 742, 743 |
| 14:16 | All certificates renewed | CL 742 |
| 14:17:13 | External re-test PASS | CL 743 |
| 14:52 | Gap closure assessment; Kyle: "and document" | CL 744 |

## What worked

- Turning HTTP/2 off first gave containment before the upgrade, confirmed by an external test at 11:42.
- Reading the actual config found a custom `http2 on` directive that the UI toggles did not cover.
- Putting the inner socat command in a helper script `/root/npm81.sh` on pve3 and having socat EXEC it fixed the colon splitting (session record, relayed).
- `lxc-info -n 101 -pH` showed the new init PID 4282 and the helper was rewritten (session record, relayed).
- The tunnel was extended to the admin laptop, which has USB-C for the security key (session record, relayed).
- The rollback guards held: saved ID check, backup copy, `--pull never` and ID compare. The rollback was safe even though unwanted.
- Re-running the pin and recreate steps restored 2.17.1.
- The digest was cross-checked between the Docker Hub tags API and the registry manifest.
- The short manual UI route chosen by Kyle completed the upgrade.
- An independent external test verified the final container.

## What failed

### Rollback slip (execution deviation)
Rollback line 6 ran at about 14:02 although nothing had failed (CL 742). Its text said "ONLY on a failure after line 2"; that was the intended condition and it was not met. The line itself passed and restored the saved image, `sha256:4393e642` (short form, full value not in records).

### B1 overcount
The original pattern `^[^#]*http2` counted 9 `http2 off;` lines in `proxy_host/1.conf` to `9.conf` as active. It reported 10 active when only 1 enabling directive existed (`http2 on`, line 18 of `custom/http.conf`). The check stopped with rc 5 (CL 738).

### socat colon splitting
First attempts passed the inner command inline through socat EXEC or SYSTEM. socat splits its address arguments at colons, so the loopback admin port (address colon port) broke the inner command, giving "wrong number of parameters" in the socat log Kyle pasted about 09:21 (session record, relayed).

### Stale PID after reboot
CT101 rebooted at 11:22 and its init PID changed from 3454 to 4282. The 11:38 socat attempt by Kyle failed because the helper targeted 3454 (session record, relayed; CL 736 records the PID change).

### Admin hardware fit
The admin workstation has USB-A ports only, so the tunnel had to be extended to the admin laptop for the security key (session record, relayed).

### Planning
Three guarded plan revisions each got a review BLOCK:

- r1: 23 findings, 6 HIGH, 15 MEDIUM, 2 LOW (CL 725).
- r2: 17 r1 findings closed and 6 not closed (CL 730, correcting CL 729); 18 new findings, 2 HIGH, 12 MEDIUM, 4 LOW (CL 729).
- r3.1: 4 HIGH, 11 MEDIUM, 1 LOW (CL 740).

### Verification gap
After the second recreate only 4a was re-run (CL 742). 4b and 4c were not re-run on the final container; the gap closure is by inference plus the external test (CL 743, CL 744). The historical 4a line also returned rc 0 even with failure values, so its PASS rested on reading the output.

## Why

| Item | Why |
|---|---|
| Rollback slip | Observed in the list: line 6 sat in the same file as the run steps, numbered after step 5, though headed "ONLY on a failure". The list header (line 4 of PASTE-READY-UIWAY-LKN044-20261130.txt, sha256 583a39d1d78a5fdeda96c22976bc428d18f69e5d6b493ad26ca952a547b9ef14) said: "Run every line in your root shell on pve3, one at a time, in order." The actual reason it was pasted: not in records. |
| B1 overcount | The pattern matched any non-comment line mentioning `http2`, including `http2 off;`, instead of only enabling directives. |
| socat | Colons are separators in socat address arguments, and the inline command contained one. |
| Stale PID | The helper used a fixed PID, and a CT restart assigns a new init PID. |
| 11:22 reboot | Unknown. |
| Planning | Recorded review verdicts blocked the guarded plans (CL 725, 729, 740). The r3.1 HIGH items concern image selection, rollback pull behavior, snapshot marker proof and the freeze boundary (CL 740). |
| Verification gap | Not in records. |

## Corrective actions

| Action | Owner | Status |
|---|---|---|
| Keep rollback in a separate section and message, sent only on a failure | Kyle | Written into the draft upgrade runbook; not committed |
| Count only enabling directives (`listen ... http2`, `http2 on`), exclude `http2 off` | Kyle | Used in the 2026-11-30 list (4b); in the draft runbook |
| Require every postcheck to pass explicitly; a failed or empty check is a STOP | Kyle | Plain step in the draft runbook; not run as written |
| Select the `app` service image explicitly and replace it literally | Kyle | Plain step in the draft runbook; not run as written |
| Keep any socat inner command in a helper script | Kyle | Done on 2026-11-30 (session record, relayed) |
| Re-read the CT101 init PID with `lxc-info -n 101 -pH` right before every use, or have the helper read it itself | Kyle | Noted in the draft runbook; helper change proposed |
| Check custom config as well as UI toggles | Kyle | Proposed |
| Check the NPM version, since `nginx -v` does not change with the 2.17.1 backports | Kyle | Version check in the draft runbook |
| Re-run all postchecks after every recreate, including after a rollback and re-run | Kyle | In the draft runbook |

The manual UI route had no review check; its quoting was tested with box mocks only (CL 741). The exact lines used are kept in the change record and runbook as a historical record with known limits, not as a reusable script.

## Follow-ups

Full detail and rollback paths: `NPM-LKN044-Open-Followups-2026-11-30.md`.

- [ ] `npm-fw.sh` cleanup of stale allow entries A and B (needs Kyle's yes)
- [ ] Remove the temporary tunnel and `/root/npm81.sh` (needs Kyle's yes)
- [ ] Internal 4b recount on the final container (read only)
- [ ] Check Cloudflare credential files, names and counts only (read only; changes need Kyle's yes)
- [ ] Cloudflare token scope (needs Kyle's yes to change)
- [ ] Snapshot `pre_npm_2171_20261130` deletion decision (needs Kyle's yes)
- [ ] HTTP/2 restore decision (needs Kyle's yes; recommend keep off until decided)
- [ ] Find the cause of the 11:22 CT101 reboot (read only; changes need Kyle's yes)
- [ ] Remaining items: compose warning, thin pool autoextend, CT113 warning, reachability, record corrections, renewal reminder

## Changes committed

None yet: these documents are drafts, not committed and not pushed. A commit or push needs Kyle's own-words yes naming it (CL 744, CL 746, CL 748).

Sources: `FACTS-R3-ADDENDUM-LKN044-DOCS-20261130.txt`; `FACTS-R2-ADDENDUM-LKN044-DOCS-20261130.txt`; `FACTS-DOCS-LKN044-20261130.txt`; `CL-TEXTS-LKN044-r3-20261130.md` (CL 718, 719, 725, 729 to 731, 736, 738 to 748); `RECORD-LINES-20261130-LABELLED.txt`.
