# NPM LKN-044 and LKN-006: open follow-ups, 2026-11-30

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern (America/New_York), 24-hour. Times dated 2026-11-30 are EST.

Both findings are Remediated with caveats (CL 743). Anything that changes a system, a record or a credential needs Kyle's own yes for that item. Systems are named by role label. No Proxmox host or CT changes 23:30 to 03:59 Eastern (America/New_York).

## Access and exposure

- [ ] **1. Clean up `npm-fw.sh` (O1).** Remove stale allow entry A (former admin workstation address); decide whether to keep or remove stale allow entry B (owner unknown) and whether to add the admin laptop (Quixote).
  - Owner: Kyle
  - Why: the live rule allows the admin workstation (Ares Wi-Fi) only, but the persisted script also lists entries A and B. A restart or reboot could reopen port 81 to them (CL 738, CL 743).
  - **Needs Kyle's yes: yes, a separate one**
  - Recovery access, confirm before starting: if port 81 access is lost, use `pct exec 101` from the Proxmox host pve3 root shell (does not use port 81) or the Proxmox web console for CT101.
  - Steps (script is in CT101 at `/usr/local/bin/npm-fw.sh`; exact commands not in records):
    1. Read the allow lines. The output stays private, not in the repo.
    2. Make a `cp -n` backup and confirm it exists and matches.
    3. Edit the script.
    4. Run `bash -n` on it.
    5. Restart `npm-fw.service` only if `bash -n` passed.
    6. Verify DOCKER-USER shows the admin workstation allow and no longer shows any removed entry.
    7. Check the loopback admin port returns 200.
    8. Kyle confirms the admin workstation reaches the UI.
  - Rollback, if any of steps 4 to 8 fails: copy the backup back, run `bash -n`, restart `npm-fw.service` only if it passes, then repeat the checks in steps 6 to 8 against the original entries. Rollback restores the stale entries, so item 1 stays open.
  - Whether a service restart clears old rules before adding new ones: not in records.

- [ ] **2. Remove the temporary nsenter/socat port-81 tunnel and `/root/npm81.sh` on pve3.**
  - Owner: Kyle
  - Why: temporary admin UI access from the session; current state not confirmed (CL 742, CL 743).
  - **Needs Kyle's yes: yes**
  - Recovery access: the same as item 1.
  - Steps:
    1. Record the running tunnel process with `pgrep -af npm81.sh`. Keep the output private.
    2. Keep a `cp -n` copy of `/root/npm81.sh` and confirm it exists and matches.
    3. Stop only the process confirmed in step 1.
    4. Remove `/root/npm81.sh`, keeping the copy.
    5. Confirm the loopback admin port still returns 200 from inside CT101.
    6. Confirm the admin UI is still reachable by the normal path, or note that it is not, which is expected if the tunnel was the only path.
  - Rollback: restore the helper from the kept copy, re-read the CT101 init PID with `lxc-info -n 101 -pH`, update the helper if the PID differs, and start the tunnel the same way it was started (exact start command not in records: Kyle to supply). Supply that command before removal.
  - The tunnel was extended to the admin laptop (session record, relayed). How that part was built and whether it is still running: not in records.

- [ ] **11. Find why the admin workstation could not reach CT101 on 81 or 443.**
  - Owner: Kyle
  - Why: cause UNVERIFIED; the port 81 allow does not explain 443 (CL 731).
  - **Needs Kyle's yes: no for read-only investigation; yes for any fix**

## Verification and stability

- [ ] **3. Run the internal 4b recount on the final container.** Use the HTTP/2 enabling directive check in step 9 of the draft runbook; expect `listen_http2=0 http2_on=0`. The line used on 2026-11-30 (4b) is in the runbook as a historical record.
  - Owner: Kyle
  - Why: not re-run after the 14:03:13 recreate; the gap was closed by inference plus the external test (CL 743, CL 744).
  - **Needs Kyle's yes: no, read only**

- [ ] **14. Find the cause of the 11:22 CT101 reboot.**
  - Owner: Kyle
  - Why: cause unknown (session record, relayed). Boot 11:22:41, NPM container started 11:22:49 (CL 738); the init PID changed from 3454 to 4282, which broke the tunnel helper.
  - **Needs Kyle's yes: no for read-only review; yes for any change**

## Credentials

- [ ] **4. Check for Cloudflare credential files under `/etc/letsencrypt/credentials`.** Read file names and counts only, never contents.
  - Owner: Kyle
  - Why: UNVERIFIED whether plaintext files from 2.15.1 remain after renew-all (CL 742, CL 743).
  - **Needs Kyle's yes: no for the names and counts read; yes for any removal or change**

- [ ] **5. Limit the Cloudflare token to DNS edit on one zone** (LKN-006).
  - Owner: Kyle
  - Why: NPM holds the token; its current scope is unverified.
  - **Needs Kyle's yes: yes**

## Decisions

- [ ] **6. Decide whether to delete snapshot `pre_npm_2171_20261130`.**
  - Owner: Kyle
  - Why: it is kept until Kyle decides; the CL 719 exemption does not cover deletion.
  - **Needs Kyle's yes: yes**

- [ ] **7. Decide whether to restore HTTP/2** now that 2.17.1 is in place. Recommendation: keep it off until Kyle decides.
  - Owner: Kyle
  - Why: it was switched off as containment, in the UI and in `custom/http.conf` (CL 736, CL 739, CL 743).
  - **Needs Kyle's yes: yes**

## Platform review

- [ ] **8. Review the Docker compose version warning** seen during the run.
  - Owner: Kyle
  - Why: noted in CL 742; warning text not in records.
  - **Needs Kyle's yes: no to review; yes for any change**

- [ ] **9. Review pve3 thin pool autoextend.**
  - Owner: Kyle
  - Why: the thin pool was about 86 to 87 percent projected, against an S1 gate of 88.0 percent.
  - **Needs Kyle's yes: no to review; yes for any change**

- [ ] **10. Keep the CT113 nesting warning tracked in EVT-004.**
  - Owner: Kyle
  - Why: not part of this change (CL 742); warning details not in records.
  - **Needs Kyle's yes: no to track; yes for any change**

## Records and dates

- [ ] **12. Decide on the record corrections list** (RECORD-CORRECTIONS-CANDIDATES), status PENDING KYLE YES.
  - Owner: Kyle
  - Why: live output contradicted records (CL 731, CL 738); no record had been edited as of CL 731. List contents not in the inputs.
  - **Needs Kyle's yes: yes**

- [ ] **13. Certificate renewal reminder, 2027-02-15** (already set, CL 742).
  - Owner: Kyle
  - Why: the live certificate observed after renew-all expires 2027-02-28 (CL 743).
  - **Needs Kyle's yes: no for the reminder; yes for a manual renewal**

## Notes

Item numbers 1 to 13 follow the source follow-up list in `FACTS-DOCS-LKN044-20261130.txt`; item 14 is added from `FACTS-R2-ADDENDUM-LKN044-DOCS-20261130.txt`. Items are grouped by topic, so numbers are not in order.
