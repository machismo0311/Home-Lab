# Change record: NPM HTTP/2 containment and 2.17.1 upgrade (LKN-044, LKN-006), 2026-11-30

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern (America/New_York), 24-hour. Times dated 2026-11-30 are EST.

## 1. Document control

| Field | Value |
|---|---|
| Document ID | CHANGE-RECORD-NPM-LKN044-LKN006-HTTP2-CONTAINMENT-2171-UPGRADE-20261130 |
| Status | DRAFT r3, not committed. Change executed; findings Remediated with caveats (CL 743) |
| Date | 2026-11-30 |
| Author | Kyle Mason (machismo0311) |
| Approver | Kyle Mason (change approvals in section 4; commit of this document not approved) |

Systems are named by role label, not by address. The Headscale public host name is written as `<HEADSCALE_PUBLIC_NAME>`. "CL n" means team record change log entry n.

## 2. Purpose, scope, assumptions, prerequisites

**Purpose.** Record the containment and upgrade of Nginx Proxy Manager (NPM) for two findings:

| Finding | Priority | Description |
|---|---|---|
| LKN-044 | P1 | NPM 2.15.1 bundles an nginx (OpenResty 1.31.8.1) in range of "nginx2root": HTTP/2 flow-control heap overflow CVE-2026-123007 and HTTP/2 use-after-free CVE-2026-123633. Unauthenticated remote, worker-level code execution, public PoC, reported actively exploited (CSA Singapore AL-2026-168). NPM is internet-facing through the WAN 443 forward. Fixed in NPM 2.17.1 (2026-11-19) with backports; `nginx -v` does not change, so check the NPM version. |
| LKN-006 | P2 | NPM 2.15.1 authenticated RCE CVE-2026-40519. NPM holds the Cloudflare DNS API token and all TLS keys. The admin UI is meant to be restricted to the admin workstation, but the access list is known to reset. Which release fixes this CVE: not in records. |

**Scope.** NPM in Docker on the NPM host CT101, on the Proxmox host pve3. Compose file `/opt/nginx-proxy-manager/docker-compose.yml`, service `app`, container `nginx-proxy-manager-app-1`, volumes `./data:/data` and `./letsencrypt:/etc/letsencrypt`. No firewall, OPNsense or `npm-fw.sh` change.

**Blast radius.** Every NPM-served name, including Headscale, is down while the container is recreated. HTTP/2 off applies to all NPM hosts. The separately tunneled lab service uses a Cloudflare Tunnel, not NPM, and is not affected.

**Assumptions and prerequisites.**

- Kyle runs every host and UI action. Run results here are as relayed into the team record.
- The pve3 no-new-snapshot rule covers CT101. One snapshot was exempted (CL 719).
- Docker Compose v2 with the `--pull` flag (step 0a).
- No Proxmox host or CT changes from 23:30 to 03:59 Eastern (America/New_York).

## 3. Summary

- 11:42: HTTP/2 Support switched off in the NPM UI on every proxy, redirection and 404 host. External check PASS (CL 736, CL 743).
- 13:23: the remaining `http2 on` directive, line 18 of `custom/http.conf`, commented out; active count 0 at 13:24 (CL 739).
- Afternoon: one CT101 snapshot, image pinned to 2.17.1 by digest, container recreated (outage start 13:59:53) (CL 742).
- About 14:02: **EXECUTION DEVIATION.** The rollback line ran without a failure trigger and restored the prior image. The pin was re-applied and the container recreated (outage start 14:03:13) (CL 742).
- 14:16: all certificates renewed in the UI. 14:17:13: external re-test PASS (CL 742, CL 743).
- LKN-044 and LKN-006 set to Remediated with caveats (CL 743). Internal checks 4b and 4c were not re-run on the final container (CL 744).

## 4. Approvals: who approved what

| CL | Time (EST) | What | Verbatim words (Kyle) |
|---|---|---|---|
| 718 | 06:52 | HTTP/2 off, snapshot, upgrade | "Yes, turn off HTTP/2 on all NPM hosts now, then snapshot CT101 and upgrade NPM to 2.17.1 today" |
| 719 | 07:12 | One-snapshot exemption for CT101 | "I exempt CT101 from the pve3 no-new-snapshot rule for one snapshot before the NPM 2.17.1 upgrade" |
| 736 | 11:48 | Read check, then plan draft (not a run approval for snapshot or upgrade) | "Yes, have [name omitted] run the CT101 internal HTTP/2 and restart read check now, then draft the slim NPM 2.17.1 snapshot and upgrade plan for my yes" |
| 739 | 13:23 | Comment out `http2 on` | "Yes, back up custom/http.conf, comment out the http2 on line, test and reload nginx in CT101" |
| 741 | 13:40 | Manual UI-way upgrade steps | "Yes, have [name omitted] send the UI-way NPM 2.17.1 upgrade steps now: one CT101 snapshot, pin the image to 2.17.1 by digest and recreate, read-only postchecks, I watch Headscale, Renew test included" |
| 744 | 14:52 | Documentation drafts only; commit and push held | "and document" |

Notes:

- "[name omitted]" is the only edit inside the quotes.
- The 07:12 exemption covers exactly one snapshot. It does not cover a second one, a snapshot of another guest, a snapshot rollback or deletion, a vzdump or a PBS write (CL 719).
- The 13:40 approval covered a Renew test; renewing all certificates is recorded as Kyle's own action (CL 742).
- Kyle approved revising these documents as r2 at 15:03 (CL 746) and as r3 at 15:39 (CL 748), draft only. Neither approves a commit or push.

## 5. What changed and why

| When (EST) | Where | Change | Why | CL |
|---|---|---|---|---|
| 11:42 | NPM UI, every proxy, redirection and 404 host | HTTP/2 Support off | Containment for LKN-044 | 736 |
| 13:23 | CT101 `/data/nginx/custom/http.conf` line 18 | Now `# http2 on;  # LKN-044 20261130`; nginx test ok, reload rc 0 | UI toggles do not cover NPM custom config | 739 |
| Time not recorded | Proxmox UI, CT101 | Snapshot `pre_npm_2171_20261130`, TASK OK | Recovery point (CL 719) | 742 |
| Before 13:59:53, repeated before 14:03:13 | Compose `image:` line | `jc21/nginx-proxy-manager:latest` changed to the pinned ref below | Fix for LKN-044; no unpinned tag | 742 |
| 13:59:53 and 14:03:13 | Service `app` | Pull and recreate | Apply 2.17.1 | 742 |
| 14:16 | NPM UI | All certificates renewed, success reported | Kyle's own action | 742 |

Image before: `jc21/nginx-proxy-manager:latest` (unpinned), version 2.15.1 per records. Saved image ID `sha256:4393e642` (short form, full value not in records).

Image after:

```text
jc21/nginx-proxy-manager:2.17.1@sha256:04a9d0835560b9719ab577275f84fe1f713298a1c1e2bdefa034b87f10e062e1
```

This is the multi-arch OCI index digest from the Docker Hub tags API (`https://hub.docker.com/v2/repositories/jc21/nginx-proxy-manager/tags/2.17.1`), fetched 13:25:08 EST and matched against the registry manifest `docker-content-digest` (CL 740). Reference linux/amd64 manifest: `sha256:ddccef5311d962ce733bc3439f9efdc11f167888804e60c5912f8a37ecdc5d52`.

2.17.1 notes: it still includes `/data/nginx/custom/http[.]conf` (nginx.conf line 81 in the v2.17.1 source). Certbot writes the credentials file just before each run and removes it after; plugins are installed at startup.

## 6. Steps (as run)

Source: the UI-way paste list (CL 741, CL 742), run by Kyle in a root shell on the Proxmox host pve3 and in the Proxmox and NPM UIs.

| Step | Action | Intended condition | As run (CL 742) |
|---|---|---|---|
| 0a | Check compose v2 and `--pull`; save running image ID and `http.conf` sha256 (noclobber) | version line, `pull_flag=yes`, both values, rc 0 | PASS |
| 0b | List snapshots; read thin pool | name absent, data below 88.0, meta below 75.0 | PASS |
| 1 | Take snapshot in Proxmox UI, once | TASK OK, listed exactly once | TASK OK |
| 2 | `cp -n` compose backup, pin image | `pin=1 latest=0 config_pin=1 PASS` | Run twice; re-run PASS |
| 3 | Pull and recreate `app`; watch Headscale | pull completes, outage start line, rc 0 | Run twice, rc 0 |
| 4a | Running, digest, version, nginx test, `http.conf` hash | all expected values | PASS after each recreate |
| 4b | Count active HTTP/2 enabling directives | `conf_files` above 0, `listen_http2=0`, `http2_on=0` | PASS after first recreate only |
| 4c | Headscale `/health` through NPM from inside CT101 | 200 | PASS after first recreate only |
| 5 | UI certificate Renew | success and new expiry | All certificates renewed, success |
| 6 | Rollback | **Only on a failure**; restored ID equals saved ID | **EXECUTION DEVIATION:** ran about 14:02 without a failure trigger. Its checks PASSED |

### 6.1 Record: exact lines used on 2026-11-30 (historical, not a reusable script; do not paste as is)

Verbatim from the labelled record file (section 13). The runbook (proposed path `vault/Runbook/NPM-Admin-UI-Access-and-Upgrade.md`) gives future upgrades as plain numbered steps.

0a) Pre: compose v2, --pull flag, save running image ID and http.conf sha256 (files written once, never overwritten).

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'set -C; c=nginx-proxy-manager-app-1; h=/opt/nginx-proxy-manager/data/nginx/custom/http.conf; docker compose version || exit 2; docker compose up --help | grep -q -- "--pull" && echo pull_flag=yes || echo pull_flag=NO; test -f "$h" || { echo "STOP http.conf missing"; exit 4; }; docker inspect -f "{{.Image}}" $c > /root/lkn044-preimage.txt || exit 3; sha256sum < "$h" | cut -d" " -f1 > /root/lkn044-httpconf.sha256 || exit 4; echo "preimage=$(cat /root/lkn044-preimage.txt) httpconf=$(cat /root/lkn044-httpconf.sha256)"' </dev/null; echo "rc=$?"
```

It saves the running image ID and config hash; noclobber stops a re-run from overwriting that baseline. A `pull_flag=NO` result did not by itself make rc nonzero.

0b) Pre: existing snapshots and thin pool.

```bash
# HOST: pve3 root
pct listsnapshot 101 </dev/null; echo "list_rc=$?"; lvs --noheadings -o lv_name,data_percent,metadata_percent pve/data </dev/null; echo "lvs_rc=$?"
```

It reads existing snapshots and thin pool use before the one allowed snapshot. The line does not evaluate the name or the gates.

2) Pin: cp -n backup of the compose file, then change only jc21/nginx-proxy-manager:latest on the image line to the pinned digest ref.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager || exit 2; f=docker-compose.yml; b=$f.bak-lkn044-20261130; P=jc21/nginx-proxy-manager:2.17.1@sha256:04a9d0835560b9719ab577275f84fe1f713298a1c1e2bdefa034b87f10e062e1; cp -n "$f" "$b" && cmp -s "$f" "$b" || { echo "STOP backup"; exit 3; }; n=$(grep -c "^[[:space:]]*image:.*jc21/nginx-proxy-manager:latest" "$f"); echo "match=$n"; [ "$n" = 1 ] || { echo STOP; exit 4; }; sed -i "/^[[:space:]]*image:/s#jc21/nginx-proxy-manager:latest#$P#" "$f" || exit 5; p=$(grep -cF "$P" "$f"); l=$(grep -c "jc21/nginx-proxy-manager:latest" "$f"); i=$(docker compose config --images 2>/dev/null | grep -cxF "$P"); echo "pin=$p latest=$l config_pin=$i"; [ "$p" = 1 ] && [ "$l" = 0 ] && [ "$i" = 1 ] && echo PASS || { echo STOP; exit 6; }' </dev/null; echo "rc=$?"
```

It backs up the compose file and pins the image, refusing unless exactly one image line matches. It did not tie the match to service `app`.

3) Recreate: pull the pinned image, then recreate service app. Headscale and every NPM site are down from the "outage start" time until the container is up. You watch Headscale.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager && docker compose pull app && echo "outage start $(date "+%F %T %Z")" && docker compose up -d app' </dev/null; echo "rc=$?"
```

It pulls, prints the outage start and recreates `app`; the `&&` chain stops the recreate if the pull fails.

4a) Postcheck: running, digest, version, nginx -t, http.conf unchanged. Run about 1 minute after line 3.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'c=nginx-proxy-manager-app-1; h=/opt/nginx-proxy-manager/data/nginx/custom/http.conf; D=jc21/nginx-proxy-manager@sha256:04a9d0835560b9719ab577275f84fe1f713298a1c1e2bdefa034b87f10e062e1; docker inspect -f "running={{.State.Running}} restarts={{.RestartCount}} image={{.Config.Image}}" $c; i=$(docker inspect -f "{{.Image}}" $c); echo "repodigest_match=$(docker image inspect -f "{{join .RepoDigests \" \"}}" "$i" | tr " " "\n" | grep -cxF "$D")"; echo "version=$(docker exec $c printenv NPM_BUILD_VERSION)"; echo "nginx_t_ok=$(docker exec $c nginx -t 2>&1 | grep -c "test is successful")"; [ "$(sha256sum < "$h" | cut -d" " -f1)" = "$(cat /root/lkn044-httpconf.sha256)" ] && echo httpconf_match=yes || echo httpconf_match=NO' </dev/null; echo "rc=$?"
```

It prints container state, digest, version, nginx test and config hash result.

4b) Postcheck: active HTTP/2 enabling directives (B1v2, counts "listen ... http2" and "http2 on" only, never "http2 off").

```bash
# HOST: pve3 root
pct exec 101 -- docker exec nginx-proxy-manager-app-1 sh -c 'test -d /data/nginx || { echo "STOP /data/nginx missing"; exit 3; }; n=$(find /data/nginx /etc/nginx -name "*.conf" | wc -l); o=$(grep -rhE --include="*.conf" "^[[:space:]]*listen[^#;]*[[:space:]]http2([[:space:]]|;)" /data/nginx /etc/nginx 2>&1); g=$?; [ "$g" -le 1 ] || { echo "STOP grep rc=$g"; exit 4; }; L=$(printf "%s" "$o" | grep -c .); o=$(grep -rhE --include="*.conf" "^[[:space:]]*http2[[:space:]]+on[[:space:]]*;" /data/nginx /etc/nginx 2>&1); g=$?; [ "$g" -le 1 ] || { echo "STOP grep rc=$g"; exit 4; }; O=$(printf "%s" "$o" | grep -c .); F=$(grep -rhE --include="*.conf" "^[[:space:]]*http2[[:space:]]+off[[:space:]]*;" /data/nginx /etc/nginx | wc -l); echo "conf_files=$n listen_http2=$L http2_on=$O http2_off_info=$F"; [ "$n" -gt 0 ] && [ "$L" -eq 0 ] && [ "$O" -eq 0 ] && echo PASS || { echo STOP; exit 5; }' </dev/null; echo "rc=$?"
```

It counts only directives that enable HTTP/2, with guards on the directory, the grep status and the file count.

4c) Postcheck: Headscale health through NPM, from inside CT 101 (avoids the unknown LAN filter seen from Ares).

```bash
# HOST: pve3 root
pct exec 101 -- curl -s -o /dev/null -w '%{http_code} http%{http_version}\n' --max-time 10 --resolve <HEADSCALE_PUBLIC_NAME>:443:<LOOPBACK_ADDRESS> https://<HEADSCALE_PUBLIC_NAME>/health </dev/null; echo "rc=$?"
```

It requests Headscale health through NPM from inside CT101, with a 10 second limit. The line does not test the status code, so a non-200 answer could still show rc 0.

6) Rollback, ONLY on a failure after line 2: restore the compose backup, recreate with --pull never, and confirm the running image ID equals the saved one. Needs pull_flag=yes from line 0a; if 0a printed pull_flag=NO: do not run this line, HALT AND ASK.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager || exit 2; b=docker-compose.yml.bak-lkn044-20261130; S=$(cat /root/lkn044-preimage.txt); [ -n "$S" ] && [ -f "$b" ] || { echo "STOP no backup or saved ID"; exit 3; }; L=$(docker image inspect -f "{{.Id}}" jc21/nginx-proxy-manager:latest); [ "$L" = "$S" ] || { echo "STOP latest is not the saved ID: HALT AND ASK"; exit 4; }; cp "$b" docker-compose.yml && docker compose up -d --pull never app && N=$(docker inspect -f "{{.Image}}" nginx-proxy-manager-app-1) && echo "now=$N saved=$S" && [ "$N" = "$S" ] && echo PASS || { echo STOP; exit 5; }' </dev/null; echo "rc=$?"
```

It restores the compose backup and recreates without pulling, only if the local tag still resolves to the saved image ID. It ran as an execution deviation; those guards held.

**Known limits of the record** (found in review and intentionally NOT fixed in the record):

- Each line ends with an `echo` of `$?` (`rc=`; in 0b, `list_rc=` and `lvs_rc=`), which reports the last command only; Kyle read PASS by the printed values.
- 0b prints the snapshot list and `lvs` values for reading by eye; a failed listing would look like "no matches".
- 4a prints values and returns rc 0 even when a value fails; PASS was judged by reading.
- 4c treats 000 or a missing `curl` as "not a STOP by itself"; the external test and Kyle's watch decided.
- 3 prints the outage start with the container's local time zone label; times in these documents are Eastern and were checked against the change log.
- 6 (rollback) depended on the local `latest` tag still resolving to the saved image ID; it ran once as an execution deviation and passed.
- Placeholders in the record (`<HEADSCALE_PUBLIC_NAME>`, `<LOOPBACK_ADDRESS>`) replace values for publication only.

### 6.2 Backups

| Backup | Location |
|---|---|
| Custom config | CT101 `/data/nginx/custom/http.conf.bak-20261130` |
| Compose file | CT101 `/opt/nginx-proxy-manager/docker-compose.yml.bak-lkn044-20261130` |
| Prior image ID and config hash | CT101 `/root/lkn044-preimage.txt`, `/root/lkn044-httpconf.sha256` |
| Snapshot | `pre_npm_2171_20261130`, kept until Kyle decides |

- Custom config rollback (not run): copy the backup over `http.conf`, test nginx, reload.
- Snapshot rollback (`pct rollback`) is HALT AND ASK. It was not part of the list.
- A rollback to the prior image returns NPM to a version that records put in the vulnerable range.

## 7. Revision history and results

| Plan | Result |
|---|---|
| HTTP/2-off MOP draft | Not needed, never launched; Kyle toggled in the UI (CL 719) |
| Guarded MOP r1 | Review BLOCK: 23 findings, 6 HIGH, 15 MEDIUM, 2 LOW (CL 725) |
| Guarded MOP r2 | Review BLOCK. r1 findings: 17 CLOSED, 6 NOT CLOSED (CL 730, correcting CL 729). New: 18 findings, 2 HIGH, 12 MEDIUM, 4 LOW (CL 729) |
| First r3 draft | Kept unchanged, `6f5adc88` (short form, full value not in records) (CL 740) |
| r3.1 | Review BLOCK: 4 HIGH, 11 MEDIUM, 1 LOW. No r3.2 drafted (CL 740) |
| UI-way paste list | Chosen at 13:40, run by Kyle (CL 741, CL 742). No review check run on it; quoting tested with box mocks only (CL 741) |
| These documents, r1 | Review BLOCK: 1 HIGH, 9 MEDIUM, 3 LOW, R01 to R13 (CL 745) |
| These documents, r2 | Review BLOCK: R01 to R13, 10 CLOSED and 3 NOT CLOSED (R05, R10, R13); new F01 to F06, 1 HIGH, 5 MEDIUM (CL 747) |
| These documents, r3 | Revision approved as draft only (CL 748). r3 review result: not in records |

### 7.1 r1 to r2 changes

History of r2; the runbook command lines named here were removed in r3.

- R01, R02: runbook pin step selects the `app` service image and replaces it as a literal string.
- R03: separate snapshot checks before and after the snapshot.
- R04: rollback checks the saved image ID and adds post-rollback health checks.
- R05: runbook postchecks changed to exit nonzero on failure; historical limits stated.
- R06: role labels and placeholders replace addresses and the Headscale host name.
- R07: drafting attribution removed.
- R08: step table shows intended conditions; step 6 marked as an execution deviation.
- R09: rollback and recovery paths added for O1 and tunnel removal (follow-ups).
- R10: Eastern time zone handling and freeze window defined.
- R11: placeholders quoted, with refusal to run until filled.
- R12: short explanation after each command block.
- R13: full hashes recorded where known.
- Added session record facts (socat, stale PID, admin laptop) to the AAR.

### 7.2 r2 to r3 changes

- F01 to F04 and R05: the reusable guarded lines B1 to B10, R1 and R2 are removed from the runbook. Upgrade and rollback are plain numbered steps; a failed or empty check is a STOP.
- F02: the runbook local health check (A3) is now a single command with no trailing echo.
- The exact 2026-11-30 lines are kept as a labelled historical record, with known limits, here (6.1) and in the runbook. Step 4c now shows `<LOOPBACK_ADDRESS>`.
- F05 and R10: the clock is written as Eastern (America/New_York), with 2026-11-30 times labelled EST. No document claims that a command prints a fixed time zone.
- F06 and R13: full hashes for the input files and `verify-h2.sh` in sections 9 and 13.
- Earlier review results are cited by CL number.

### 7.3 Verification

| Check | When (EST) | Result |
|---|---|---|
| External h2 baseline | 06:54 | FAIL, h2 negotiated on `<HEADSCALE_PUBLIC_NAME>` |
| External h2 after UI toggle | 11:42 | PASS |
| Active `http2 on` count | 13:24 | 0 |
| 4a, 4b, 4c after first recreate | Time not recorded | PASS; 4b `conf_files=28 listen_http2=0 http2_on=0`; 4c 200 over HTTP/1.1 |
| 4a on final container | 14:04 | PASS: version 2.17.1, `repodigest_match=1`, `nginx_t_ok=1`, `httpconf_match=yes`, `restarts=0` |
| 4b, 4c on final container | Not run | Gap |
| Certificate renewal | 14:16 | Success; observed live certificate notAfter 2027-02-28 (previous 2027-01-31) |
| External re-test, final container | 14:17:13 | PASS: offer h2 and http/1.1 negotiates http/1.1; h2-only offer gets no ALPN; Headscale 200 over HTTP/1.1. Other tested public names behind NPM: no handshake, same as baseline |

**Gap closure (CL 744, a relayed assessment).** `httpconf_match=yes` at 14:04 shows the CL 739 config is still in place; proxy host configs persisted under the `./data:/data` bind mount; the external test shows Headscale 200 and no h2. **The closure is by inference plus the external test. 4b and 4c were not re-run on the final container.** CL 743 keeps the internal 4b recount open because nginx enables http2 per listen port.

## 8. Execution log

| Time (EST) | Event | Source |
|---|---|---|
| 06:52 | Approval for HTTP/2 off, snapshot and upgrade | CL 718 |
| 06:54 | External baseline FAIL | CL 718, 743 |
| 07:12 | One-snapshot exemption | CL 719 |
| 07:56 to 07:58 | Admin workstation gets no response from CT101 on 81 or 443; ping works; loopback admin port returns 200 | CL 731 |
| 08:59 | Live port 81 allow: admin workstation (Ares Wi-Fi) | CL 736 |
| About 09:21 | socat log shows "wrong number of parameters"; helper script fix follows | session record, relayed |
| 11:22:41 | CT101 boot; NPM container started 11:22:49. Cause unknown | CL 738; session record, relayed |
| 11:38 | socat attempt fails on the old CT101 init PID 3454; helper rewritten for 4282 | session record, relayed |
| 11:42 | HTTP/2 off in the UI; external PASS | CL 736, 743 |
| 11:48 | Approval for read check and plan draft | CL 736 |
| 13:20 | Reads relayed: B1 STOP from overcount, true active count 1; live port 81 allow is the admin workstation (Ares Wi-Fi) | CL 738 |
| 13:23 to 13:24 | `http2 on` commented out, reload; recheck 0 | CL 739 |
| 13:25:08 | Digest fetched and cross-checked | CL 740 |
| 13:31 | r3.1 BLOCK | CL 740 |
| 13:40 | UI-way list approved | CL 741 |
| Not recorded | 0a, 0b PASS; snapshot TASK OK | CL 742 |
| 13:59:53 | First recreate, outage start; later 4a, 4b, 4c PASS | CL 742 |
| About 14:02 | **EXECUTION DEVIATION:** rollback line 6 ran with no failure. PASS, prior image `sha256:4393e642` (short form, full value not in records) restored | CL 742 |
| 14:03:13 | **Recovery:** pin re-run PASS, second recreate, outage start; started in 3.7 s | CL 742 |
| 14:04 | 4a re-check PASS | CL 742, 743 |
| 14:16 | All certificates renewed | CL 742 |
| 14:17:13 | External re-test PASS | CL 743 |
| 14:20 | LKN-044 and LKN-006 Remediated with caveats | CL 743 |
| 14:52 | Gap closure assessment; "and document" | CL 744 |

## 9. Evidence and artifacts

Hashes are as recorded in the inputs; none were recomputed for this draft. Input file hashes are in section 13.

| Artifact | sha256 | Source |
|---|---|---|
| `GREP-EVIDENCE-LKN044-20261130.txt` | `7d18af6456432077c1b589b2b2d578e97136a63dca1ecafb4f890b6258dfd4b9` | CL 718 |
| `PASTE-READY-READS-LKN044-20261130.txt` (R0 to R5) | `22ccfd466a6b429a973c0eca8e5da4009d0cbefc3f339e8dabc545dd18961262` | CL 718 |
| `FACTS-LKN044-HTTP2-OFF-20261130.txt` | `2a57abc2e2dbe3fb632ec234ced162ef2efde7def874db5367d17446e0a6fa92` | CL 719 |
| Guarded MOP r1 | `20af94d9a8d60ee9d6d03ba4441d49e24d4bfda0c3aeefd2fd5800d9e9b6f8c7` | CL 725 |
| Guarded MOP r1 review output | `4b425a0696501eac2236e0e964689f2618586c2860b783f88418edb0809fd448` | CL 725 |
| Guarded MOP r2 | `f8648fb286129d3f733c550d688395b84ff6e695b213074248efbda491d43fa7` | CL 729 |
| Guarded MOP r2 review output | `b112b0d05c9cebd1a219450a8dda127a693608b2e6085ea5c532966116023c8e` | CL 729, 730 |
| `PASTE-READY-READS-LKN044-r3-CHECK-20261130.txt` | `1ba2b3e09b6042aee83890b30b40e641946cf417e4028863e7bd922456415b6a` | CL 738; r3 addendum |
| r3.1 plan | `d7c1b41e803596d59a7b08927ee0068a5092e6d6dcd7f676c53972807929482a` | CL 740 |
| r3.1 review output | `76936e8ba58966cb5ef82454ffd1c6b920b2ce381c0a059ef9c4832fe30fec37` | CL 740 |
| `PASTE-READY-UIWAY-LKN044-20261130.txt` | `583a39d1d78a5fdeda96c22976bc428d18f69e5d6b493ad26ca952a547b9ef14` | CL 742; r3 addendum |
| `POST-H2OFF-20261130-1142.txt` | `195bf0da165f6cd87fa44c7a74ea209f7bfb317899fc365ed495e750987a015a` | CL 736, 743; r3 addendum |
| `verify-h2.sh` | `d764a6dec9b44ed2376577fd2dd0ef55e934660474a75fad6a86f9d9f72f7de3` | CL 743; r3 addendum |
| `POST-UPGRADE-20261130-1417.txt` | `395ab88623a28004e03b471ccc98372b41a6b756953bf9b08e72dfe17b1c9410` | CL 743; r3 addendum |
| r1 change record | `ec7a5a7b959ac77c76b24643a6677406461489119c83678755eef2892e275db0` | CL 745 |
| r1 AAR | `1776013f0fe328050b63a7482d5df32b23bae207be53f5b93d700dec10265591` | CL 745 |
| r1 runbook | `6bfa3e5d3d8f65d169605234a0b23094acbde8d6901957f60180cb6b834833f2` | CL 745 |
| r1 follow-ups | `efb1f98ea98e0f7396af1761112f710e12c891f8777d66bbbcbfa02a367183d3` | CL 745 |
| r1 review output | `351210a856f295d1e7d07f1ccb5de5d0bab97557664099e1cf1e5e4ea7ebec9b` | CL 745 |
| r2 change record | `a266b1414081ab161347294522d425dd98eea30b0e705b31680686a59042b2fe` | CL 747 |
| r2 AAR | `8a96dc13c60d7e6ab2f03c37406f6c3f4f0f56f1a5046cb7390a0573435d873e` | CL 747 |
| r2 runbook | `85151cc47e6f3d8e4eeb19b1bacbaebc39c050564f127e241f5d2fa01da67236` | CL 747 |
| r2 follow-ups | `5dbab441089e37065f3640ec1073035ba417d6f1180e90107abbc9b86fdb94a8` | CL 747 |
| r2 review output | `9385b08776dd2f1da656f85f1cb8e4ca2047f9b752eceac89f809a69e6ead52e` | CL 747 |

The findings tracker was updated, with a backup suffixed `.bak-20261130-1420-lkn044close` (CL 743).

## 10. Operating posture after the change

- NPM 2.17.1, pinned by full digest, running with 0 restarts at 14:04.
- HTTP/2 off: UI toggles off and the custom `http2 on` line commented out. Keep off until Kyle decides.
- Admin UI port 81: the live DOCKER-USER rule allows the admin workstation (Ares Wi-Fi) only. Latest direct read in the inputs is 13:20 (CL 738); the 14:17 verification contacted no host beyond TLS handshakes and one HTTPS GET (CL 743).
- Persisted `npm-fw.sh` still lists stale allow entry A (former admin workstation address) and stale allow entry B (owner unknown). A restart or reboot could reopen port 81 to them. Do not describe the UI as restricted to the admin workstation without this caveat.
- Snapshot retained. The temporary port-81 tunnel and `/root/npm81.sh` on pve3 are not recorded as removed.
- The pve3 no-new-snapshot rule and PBS HOLD stand (CL 719).
- Controls cited: SI-2, SC-7, CM-7, RA-5, AC-6 (CL 743).

## 11. Open items

Detail, including whether each needs Kyle's yes: `vault/Runbook/NPM-LKN044-Open-Followups-2026-11-30.md` (proposed path).

1. `npm-fw.sh` cleanup (O1).
2. Remove the temporary tunnel and `/root/npm81.sh`.
3. Internal 4b recount on the final container.
4. Check Cloudflare credential files after renew-all (UNVERIFIED).
5. Scope the Cloudflare token to DNS edit on one zone.
6. Decide on snapshot deletion.
7. Decide on restoring HTTP/2.
8. Review the Docker compose version warning.
9. Review pve3 thin pool autoextend.
10. CT113 nesting warning (EVT-004, not part of this change).
11. Admin workstation to CT101 reachability cause.
12. Record corrections (PENDING KYLE YES).
13. Certificate renewal reminder 2027-02-15.
14. Cause of the 11:22 CT101 reboot (unknown).

## 12. Source differences and caveats

- Run results are relayed. Items marked "session record, relayed" come from the session record, not from a host read made for this document.
- Version before the change (2.15.1) is from records. The running tag was `:latest`.
- Total outage duration, rollback outage times and snapshot time: not in records.
- No external test is recorded while the prior image ran (about 14:02 to the second recreate). Exposure in that window: UNVERIFIED.
- Whether either finding was exploited before the change: no check in records; UNVERIFIED.
- Port 81 sources differ: F-05 (June 2026) had the original single allow entry (stale allow entry A); the live rule is the admin workstation (Ares Wi-Fi); the script lists entry A (line 4), the admin workstation (line 5, and line 12 as /32) and entry B (line 6); team records give the admin workstation (records address); the admin laptop (Quixote) is separate.
- CT101 booted at 11:22:41, yet the 13:20 read showed only the admin workstation allow live. How this fits with the script being reapplied on restart is not in records.
- The admin workstation could not reach CT101 on 81 or 443 in the morning; cause UNVERIFIED, and the 81 allow does not explain 443 (CL 731).
- `conf_files` was 27 at 13:20 (CL 738) and 28 after the first recreate (CL 742); reason not in records.
- CL 742 lists the external re-test as not recorded; CL 743 records it. CL 742 is left unchanged.
- The 14:04 in-container version read was accepted in place of the UI footer check (CL 743).
- Renewed expiry for certificates other than the observed live one: not in records.

## 13. Sources cited

| Input file | sha256 |
|---|---|
| `FACTS-R3-ADDENDUM-LKN044-DOCS-20261130.txt` (takes precedence) | `c7d7a7b60ce814f2c7154c5147f07a7ace11fff2846928f390d260de2d5aaf6f` |
| `FACTS-R2-ADDENDUM-LKN044-DOCS-20261130.txt` | `ebf6fb8e3b3bd35be28ddfb513ef5ae3d500cce3a228b906200278755bc98aba` |
| `FACTS-DOCS-LKN044-20261130.txt` | `6078736fd24c965c87ffdc176c909930c2bf9798ee021fb7c62327342ecb5700` |
| `CL-TEXTS-LKN044-r3-20261130.md` (CL 718, 719, 725, 729 to 731, 736, 738 to 748) | `53129be3ed40954b169f120a143d78840319acf3d8ce7b5d75baaeb1aac50e19` |
| `RECORD-LINES-20261130-LABELLED.txt` | `b4af26f466d5671c1a27db0d569e93333ae5d99025ec7eb351c99793a956b71c` |

Also cited, with hashes in section 9: `PASTE-READY-UIWAY-LKN044-20261130.txt` and the review results (CL 725, 729, 730, 740, 745, 747).
