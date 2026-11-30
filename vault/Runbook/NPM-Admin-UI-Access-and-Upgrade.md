# Runbook: NPM admin UI access and upgrade

**DRAFT r3, not committed.** Not pushed. State described as of 2026-11-30.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern (America/New_York), 24-hour. Times dated 2026-11-30 are EST.

NPM (Nginx Proxy Manager) runs in Docker on the NPM host CT101, on the Proxmox host pve3. Compose file `/opt/nginx-proxy-manager/docker-compose.yml`, service `app`, container `nginx-proxy-manager-app-1`, volumes `./data:/data` and `./letsencrypt:/etc/letsencrypt`.

Systems are named by role label. Keep the label to address mapping privately, outside this repo. Replace every `<...>` placeholder before using a command or a name that contains one.

# Part A: reaching the admin UI on port 81

## A1. Shell access path

Admin laptop (Quixote), then ssh to the admin workstation as `machismo` (Kyle types the password), then a root shell on the Proxmox host pve3. The exact historical command lines are not in records; the forms below are illustrative and UNVERIFIED.

**Host key rule:** every `ssh` and `scp` uses `-o StrictHostKeyChecking=yes`. Never accept a new host key during a change. On an unknown host-key prompt, answer no and stop.

Replace the placeholder first, in both places on the line, inside its quotes.

```bash
# HOST: admin laptop (Quixote)
case "machismo@<ADMIN_WORKSTATION_HOST>" in *"<"*) echo "STOP replace the placeholder first";; *) ssh -o StrictHostKeyChecking=yes "machismo@<ADMIN_WORKSTATION_HOST>";; esac
```

This opens the first hop. The `case` guard refuses to connect while the placeholder remains, and strict checking refuses an unknown host key.

```bash
# HOST: admin workstation
case "root@<PVE3_HOST>" in *"<"*) echo "STOP replace the placeholder first";; *) ssh -o StrictHostKeyChecking=yes "root@<PVE3_HOST>";; esac
```

This opens the root shell on pve3, with the same two guards.

## A2. Port 81 filter

Port 81 is filtered in CT101 by Docker DOCKER-USER rules from `/usr/local/bin/npm-fw.sh`, run by `npm-fw.service` (enabled).

| State | Allowed source on port 81 |
|---|---|
| Original (F-05, June 2026) | the original single allow entry (stale allow entry A) |
| Live, read 2026-11-30 13:20 EST | admin workstation (Ares Wi-Fi) only |
| Persisted script, line 4 | stale allow entry A (former admin workstation address) |
| Persisted script, line 5 | admin workstation (Ares Wi-Fi) |
| Persisted script, line 6 | stale allow entry B (owner unknown) |
| Persisted script, line 12 | admin workstation (Ares Wi-Fi), as /32 |

**Caveat:** a restart of the service or a reboot reapplies the script, which could reopen port 81 to stale entries A and B. Cleanup (O1, in the follow-ups) needs Kyle's separate yes. The records do not explain why only the admin workstation was live at 13:20 after the 11:22 CT101 boot, so read the live rule rather than assuming it. The exact read command is not in records.

Team records also list an admin workstation (records address), different from the Wi-Fi one. On the morning of 2026-11-30 the admin workstation got no response from CT101 on 81 or 443 while ping worked (CL 731). Cause UNVERIFIED; the port 81 allow does not explain 443. A failed request from the admin workstation alone does not show NPM is down.

## A3. Local health check

From the pve3 root shell. The `localhost` form has not been run: UNVERIFIED.

```bash
# HOST: Proxmox host pve3, root shell
pct exec 101 -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 10 "http://localhost:81" </dev/null
```

This asks NPM for the admin page on the loopback admin port.

- **PASS:** the command itself succeeds and prints `200`. NPM is serving port 81 inside CT101. This does not test the filter or the path from the admin workstation.
- **STOP:** an error, no output or any other status. Do not change firewall rules; stop and ask.

## A4. Browser access, temporary tunnel, recovery

- Under the live rule the allowed source is the admin workstation (Ares Wi-Fi). Whether its browser reaches the UI directly now is UNVERIFIED.
- A temporary nsenter plus socat port-81 tunnel with the helper `/root/npm81.sh` on pve3 was used on 2026-11-30. It was extended to the admin laptop because the admin workstation has USB-A ports only and the laptop has USB-C for the security key (session record, relayed). It is not a standing access method.
- The helper targets the CT101 init PID, which changes when CT101 restarts. Re-read it with `lxc-info -n 101 -pH` right before every use, or have the helper read it itself each time (session record, relayed).
- The tunnel start command is not in records.
- **Removing the tunnel or the helper needs Kyle's yes.** Use the removal and rollback steps in the follow-ups.
- **Recovery if port 81 access is lost:** `pct exec 101` from the pve3 root shell (does not use port 81), or the Proxmox web console for CT101.

# Part B: future NPM upgrades

These are manual steps, not a script. They have not been run as written: UNVERIFIED.

**Rules for the whole run**

- Kyle performs every step, in order. Start a step only when the one before it passed. On any STOP: stop and ask.
- A check that fails, errors or prints nothing is not a pass.
- Get Kyle's own yes for the upgrade. A snapshot also needs Kyle's own exemption from the pve3 no-new-snapshot rule; the CL 719 exemption covered one snapshot before 2.17.1 only.
- No firewall change during an upgrade. Never pin `latest`.
- Before step 4, write down a new change label, the snapshot name, the target version and the pinned reference. Each must be filled in; none may be empty.
- All NPM names, including Headscale, go down during the recreate.
- The rollback section is never part of the run message.

### 1. Pick the target release

- **Do:** choose the release and read its release notes.
- **Check:** it is newer than the running version and fixes what you need.
- **PASS:** the release notes confirm both.
- **STOP:** not newer, or the needed fix is not stated.

### 2. Get the image digest

- **Do:** read the index digest from two public sources: the Docker Hub tags API (`https://hub.docker.com/v2/repositories/jc21/nginx-proxy-manager/tags/` followed by the version) and the registry manifest digest (`docker-content-digest`). Record both source URLs and the time. The pinned reference is `repo:tag@sha256:<index digest>`.
- **Check:** the two digests against each other.
- **PASS:** they match, with 64 hex characters, and sources and time are recorded.
- **STOP:** mismatch, or either source unavailable. Never pin `latest`.

### 3. Pick the window and give notice

- **Do:** pick a window outside the Proxmox freeze and tell the person watching Headscale.
- **Check:** no Proxmox host or CT changes from 23:30 to 03:59 Eastern (America/New_York).
- **PASS:** the window is outside the freeze and the watcher has been told.
- **STOP:** the run could reach the freeze, or the watcher has not been told.

### 4. Prechecks

- **Do:** inside CT101, from `/opt/nginx-proxy-manager`, run the checks below. Save the running container image ID and the sha256 of the custom `data/nginx/custom/http.conf` to files under `/root`, written once and never overwritten. Read the CT101 snapshot list and the thin pool (`lvs`) on the Proxmox host.
- **Check:**
  - Docker Compose v2 is present, and its `up` command supports `--pull`.
  - `docker compose config --images app` resolves to exactly one image.
  - Both saved files are new and hold a full value (an image ID of `sha256:` plus 64 hex; a 64 hex file hash).
  - The snapshot listing succeeded and does not contain the planned name.
  - `lvs` succeeded and shows two numbers: thin pool data below 88.0 percent and metadata below 75.0 percent.
- **PASS:** every item above is confirmed by its own output.
- **STOP:** any read fails or prints nothing (a failed read is not a pass), any item is not met, or a saved file already exists (ask; do not delete it).

### 5. Take one snapshot

- **Do:** in the Proxmox UI, take ONE CT101 snapshot with the planned name, without RAM.
- **Check:** the task result, then read the snapshot list again.
- **PASS:** task OK, and the list shows that exact name exactly once.
- **STOP:** task error (do not retry without a new decision), failed listing, or any other count.

### 6. Back up and pin the compose file

- **Do:** back up the compose file under a new name with `cp -n` and confirm the copy matches. Edit ONLY the `image` value under the `app` service, replacing the old reference with the pinned reference as a literal string, not a pattern. Leave every other service and line alone.
- **Check:** a diff against the backup, then `docker compose config --images app`.
- **PASS:** exactly one line out and one line in, and the command prints the pinned reference and nothing else.
- **STOP:** the backup does not match (do not edit). If a check after the edit fails, restore the backup and stop.

### 7. Pull

- **Do:** pull the `app` service image only (`docker compose pull app`).
- **Check:** the pulled image's RepoDigests.
- **PASS:** the pull succeeded and RepoDigests contains `repo@sha256:<index digest>`.
- **STOP:** before recreating, if not. The compose file is already changed, so use the rollback.

### 8. Recreate (outage starts)

- **Do:** note the outage start time in Eastern (America/New_York) from a clock you trust, then recreate only the `app` service (`docker compose up -d app`).
- **Check:** the command result.
- **PASS:** it succeeds and `app` is recreated or started. Wait about 1 minute, then go to step 9.
- **STOP:** an error. Stop, ask, and use the rollback.

### 9. Postchecks

- **Do:** run every check below. Each must pass explicitly.
- **PASS and STOP:** PASS only if every row passes. A row that fails, errors or prints nothing is a STOP.

| Check | PASS |
|---|---|
| Container state | running, restart count 0 |
| Configured image | equals the pinned reference |
| RepoDigests of the running image | contains the pinned `repo@sha256:<index digest>` |
| `NPM_BUILD_VERSION` in the container | equals the target version |
| `nginx -t` in the container | reports success |
| Custom `http.conf` sha256 | equals the saved value |
| Active HTTP/2 enabling directives in the container's `/data/nginx` and `/etc/nginx` conf files | count 0 from a search that ran without error over at least one file. Count only non-comment `listen ... http2` and `http2 on`; exclude `http2 off` |
| Headscale health from inside CT101, `https://<HEADSCALE_PUBLIC_NAME>/health` through the local NPM listener | `curl` itself succeeded, status 200 over HTTP/1.1 |
| External HTTP/2 test from outside | h2 not negotiated; result recorded |
| Person watching Headscale | confirms clients reconnected |

### 10. Renew one certificate

- **Do:** in the NPM UI, SSL Certificates, one certificate, three-dot menu, Renew.
- **Check:** the message and the expiry date.
- **PASS:** success message and a new expiry.
- **STOP:** an error. Report the certificate name and "failed". Never paste error text that could hold a token.

### 11. Record

- **Do:** enter times (Eastern), results and evidence hashes in the change log.
- **Check:** every step has an entry.
- **PASS:** the record is complete, including anything not run.
- **STOP:** do not call the upgrade verified while a result is missing. Keep the snapshot until Kyle decides.

After any repeat of step 8, run steps 9 and 10 again.

# Rollback, only on a failure

**Send this as a separate message, only on a failure, never in the same list as the run steps.** It applies to a failure at or after step 6, and only if step 4 passed.

1. Restore the compose backup. Confirm the file matches the backup.
2. Confirm the restored reference still resolves locally to the saved image ID. If not: **HALT AND ASK**. Never pull `latest`.
3. Recreate the `app` service with `--pull never`.
4. Confirm the running image ID equals the saved one.
5. Run the step 9 health checks with old-version expectations: old version, new digest absent, running image ID equal to the saved ID, configured image equal to the restored reference. The other rows apply unchanged.

- **PASS:** every item is confirmed. Tell Kyle that the old version may be in a vulnerable range.
- **STOP:** any failed, errored or empty check: **HALT AND ASK**.
- `pct rollback` of the snapshot: **HALT AND ASK**, always.
- Snapshot deletion is a separate later decision.

## Record: exact lines used on 2026-11-30 (historical, not a reusable script; do not paste as is)

Taken from `PASTE-READY-UIWAY-LKN044-20261130.txt`, in file order. The snapshot (step 1 of that list) and the certificate renewal (step 5) were UI actions. Run results are in the change record.

0a) Pre: compose v2, --pull flag, save running image ID and http.conf sha256 (files written once, never overwritten).

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'set -C; c=nginx-proxy-manager-app-1; h=/opt/nginx-proxy-manager/data/nginx/custom/http.conf; docker compose version || exit 2; docker compose up --help | grep -q -- "--pull" && echo pull_flag=yes || echo pull_flag=NO; test -f "$h" || { echo "STOP http.conf missing"; exit 4; }; docker inspect -f "{{.Image}}" $c > /root/lkn044-preimage.txt || exit 3; sha256sum < "$h" | cut -d" " -f1 > /root/lkn044-httpconf.sha256 || exit 4; echo "preimage=$(cat /root/lkn044-preimage.txt) httpconf=$(cat /root/lkn044-httpconf.sha256)"' </dev/null; echo "rc=$?"
```

It saved the baseline image ID and config hash.

0b) Pre: existing snapshots and thin pool.

```bash
# HOST: pve3 root
pct listsnapshot 101 </dev/null; echo "list_rc=$?"; lvs --noheadings -o lv_name,data_percent,metadata_percent pve/data </dev/null; echo "lvs_rc=$?"
```

It printed the snapshot list and thin pool use.

2) Pin: cp -n backup of the compose file, then change only jc21/nginx-proxy-manager:latest on the image line to the pinned digest ref.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager || exit 2; f=docker-compose.yml; b=$f.bak-lkn044-20261130; P=jc21/nginx-proxy-manager:2.17.1@sha256:04a9d0835560b9719ab577275f84fe1f713298a1c1e2bdefa034b87f10e062e1; cp -n "$f" "$b" && cmp -s "$f" "$b" || { echo "STOP backup"; exit 3; }; n=$(grep -c "^[[:space:]]*image:.*jc21/nginx-proxy-manager:latest" "$f"); echo "match=$n"; [ "$n" = 1 ] || { echo STOP; exit 4; }; sed -i "/^[[:space:]]*image:/s#jc21/nginx-proxy-manager:latest#$P#" "$f" || exit 5; p=$(grep -cF "$P" "$f"); l=$(grep -c "jc21/nginx-proxy-manager:latest" "$f"); i=$(docker compose config --images 2>/dev/null | grep -cxF "$P"); echo "pin=$p latest=$l config_pin=$i"; [ "$p" = 1 ] && [ "$l" = 0 ] && [ "$i" = 1 ] && echo PASS || { echo STOP; exit 6; }' </dev/null; echo "rc=$?"
```

It backed up the compose file and pinned the image; it was not tied to service `app`.

3) Recreate: pull the pinned image, then recreate service app. Headscale and every NPM site are down from the "outage start" time until the container is up. You watch Headscale.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager && docker compose pull app && echo "outage start $(date "+%F %T %Z")" && docker compose up -d app' </dev/null; echo "rc=$?"
```

It pulled, printed the outage start and recreated `app`.

4a) Postcheck: running, digest, version, nginx -t, http.conf unchanged. Run about 1 minute after line 3.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'c=nginx-proxy-manager-app-1; h=/opt/nginx-proxy-manager/data/nginx/custom/http.conf; D=jc21/nginx-proxy-manager@sha256:04a9d0835560b9719ab577275f84fe1f713298a1c1e2bdefa034b87f10e062e1; docker inspect -f "running={{.State.Running}} restarts={{.RestartCount}} image={{.Config.Image}}" $c; i=$(docker inspect -f "{{.Image}}" $c); echo "repodigest_match=$(docker image inspect -f "{{join .RepoDigests \" \"}}" "$i" | tr " " "\n" | grep -cxF "$D")"; echo "version=$(docker exec $c printenv NPM_BUILD_VERSION)"; echo "nginx_t_ok=$(docker exec $c nginx -t 2>&1 | grep -c "test is successful")"; [ "$(sha256sum < "$h" | cut -d" " -f1)" = "$(cat /root/lkn044-httpconf.sha256)" ] && echo httpconf_match=yes || echo httpconf_match=NO' </dev/null; echo "rc=$?"
```

It printed container state, digest, version, nginx test and config hash result.

4b) Postcheck: active HTTP/2 enabling directives (B1v2, counts "listen ... http2" and "http2 on" only, never "http2 off").

```bash
# HOST: pve3 root
pct exec 101 -- docker exec nginx-proxy-manager-app-1 sh -c 'test -d /data/nginx || { echo "STOP /data/nginx missing"; exit 3; }; n=$(find /data/nginx /etc/nginx -name "*.conf" | wc -l); o=$(grep -rhE --include="*.conf" "^[[:space:]]*listen[^#;]*[[:space:]]http2([[:space:]]|;)" /data/nginx /etc/nginx 2>&1); g=$?; [ "$g" -le 1 ] || { echo "STOP grep rc=$g"; exit 4; }; L=$(printf "%s" "$o" | grep -c .); o=$(grep -rhE --include="*.conf" "^[[:space:]]*http2[[:space:]]+on[[:space:]]*;" /data/nginx /etc/nginx 2>&1); g=$?; [ "$g" -le 1 ] || { echo "STOP grep rc=$g"; exit 4; }; O=$(printf "%s" "$o" | grep -c .); F=$(grep -rhE --include="*.conf" "^[[:space:]]*http2[[:space:]]+off[[:space:]]*;" /data/nginx /etc/nginx | wc -l); echo "conf_files=$n listen_http2=$L http2_on=$O http2_off_info=$F"; [ "$n" -gt 0 ] && [ "$L" -eq 0 ] && [ "$O" -eq 0 ] && echo PASS || { echo STOP; exit 5; }' </dev/null; echo "rc=$?"
```

It counted the directives that enable HTTP/2.

4c) Postcheck: Headscale health through NPM, from inside CT 101 (avoids the unknown LAN filter seen from Ares).

```bash
# HOST: pve3 root
pct exec 101 -- curl -s -o /dev/null -w '%{http_code} http%{http_version}\n' --max-time 10 --resolve <HEADSCALE_PUBLIC_NAME>:443:<LOOPBACK_ADDRESS> https://<HEADSCALE_PUBLIC_NAME>/health </dev/null; echo "rc=$?"
```

It requested Headscale health through NPM.

6) Rollback, ONLY on a failure after line 2: restore the compose backup, recreate with --pull never, and confirm the running image ID equals the saved one. Needs pull_flag=yes from line 0a; if 0a printed pull_flag=NO: do not run this line, HALT AND ASK.

```bash
# HOST: pve3 root
pct exec 101 -- sh -c 'cd /opt/nginx-proxy-manager || exit 2; b=docker-compose.yml.bak-lkn044-20261130; S=$(cat /root/lkn044-preimage.txt); [ -n "$S" ] && [ -f "$b" ] || { echo "STOP no backup or saved ID"; exit 3; }; L=$(docker image inspect -f "{{.Id}}" jc21/nginx-proxy-manager:latest); [ "$L" = "$S" ] || { echo "STOP latest is not the saved ID: HALT AND ASK"; exit 4; }; cp "$b" docker-compose.yml && docker compose up -d --pull never app && N=$(docker inspect -f "{{.Image}}" nginx-proxy-manager-app-1) && echo "now=$N saved=$S" && [ "$N" = "$S" ] && echo PASS || { echo STOP; exit 5; }' </dev/null; echo "rc=$?"
```

It restored the prior image. On 2026-11-30 it ran without a failure: **EXECUTION DEVIATION** (CL 742).

### Known limits of the record

Found in review and intentionally NOT fixed in the record.

- Each line ends with an `echo` of `$?` (`rc=`; in 0b, `list_rc=` and `lvs_rc=`), which reports the last command only; Kyle read PASS by the printed values.
- 0b prints the snapshot list and `lvs` values for reading by eye; a failed listing would look like "no matches".
- 4a prints values and returns rc 0 even when a value fails; PASS was judged by reading.
- 4c treats 000 or a missing `curl` as "not a STOP by itself"; the external test and Kyle's watch decided.
- 3 prints the outage start with the container's local time zone label; times in these documents are Eastern and were checked against the change log.
- 6 (rollback) depended on the local `latest` tag still resolving to the saved image ID; it ran once as an execution deviation and passed.
- Placeholders in the record (`<HEADSCALE_PUBLIC_NAME>`, `<LOOPBACK_ADDRESS>`) replace values for publication only.

Sources: FACTS-R3-ADDENDUM-LKN044-DOCS-20261130, FACTS-R2-ADDENDUM-LKN044-DOCS-20261130, FACTS-DOCS-LKN044-20261130, RECORD-LINES-20261130-LABELLED, CL 719, 731, 736, 738, 741 to 743, 747, 748.
