# Change record: CT 112 node exporter restore and wait-for-address drop-in, 2026-12-01

**DRAFT r3, not committed.** Not pushed.
Author: Kyle Mason (GitHub machismo0311).

Clock: Eastern, 24-hour. All times are EST (UTC-5). Where a source shows UTC, the original is in brackets.

## 1. Document control

| Field | Value |
|---|---|
| Document ID | CHANGE-RECORD-CT112-NODE-EXPORTER-WAIT-FOR-ADDRESS-20261201 |
| Status | DRAFT r3, not committed. Both changes executed 2026-12-01 (11:54 and about 16:59). Boot race NOT proven fixed (section 13) |
| Date | 2026-12-01 |
| Author | Kyle Mason (machismo0311) |
| Approver | Kyle Mason (change approvals in section 4; commit of this document not approved) |
| Proposed repo path | `docs/change-records/CHANGE-RECORD-CT112-NODE-EXPORTER-WAIT-FOR-ADDRESS-20261201.md` |

Roles: Operator = Kyle at the pve5 root shell. Approver = Kyle. Advisor = the assistant that proposed the lines. Recorder = the team record keeper. Reviewer = the independent review. "CL n" means team record change log entry n. The live work has no change log entry (last entry before it is CL 753, 2026-11-30); its record is the Operator's pastes. Source tags are listed in section 15.

## 2. Purpose, scope, assumptions, prerequisites

**Purpose.** (1) Restore the failed `prometheus-node-exporter` on CT 112 so Prometheus can scrape it again. (2) Prevent the same failure on the next start or boot of the guest.

**System.** CT 112 on pve5, hostname `minecraft`, `<ct112-address>/24` on eth0, onboot 1. Unprivileged LXC, Debian 13. `minecraft.service` runs as user and group `minecraft` on TCP 25565. `prometheus-node-exporter` (Debian 1.9.0 package) listens on `<ct112-address>:9100` only. The CT firewall admits 9100 only from `<prometheus-address>` (Prometheus, CT 210 on Jarvis, Prometheus job `minecraft-node`). The Minecraft backup metrics are textfiles served by this exporter, so two alerts depend on it.

**Out of bounds and untouched.** `minecraft.service`; `minecraft-world-backup` and its evidence file `/usr/local/bin/minecraft-world-backup.pre-ct112-logrotate-r2` (CL 284 says keep); the `node_exporter` alias (a unit by that name was inactive and was not started); the exporter's own start command and its `/etc/default` file; the listen address; the CT firewall; Prometheus.

**Assumptions and prerequisites.**

- The Operator ran every host action from the pve5 root shell, inside the guest through `pct exec 112`. Results are from the Operator's pastes.
- Filters must run inside the guest (`sh -c '...'`). Two earlier journal reads at 08:22 and 08:32 came back blank because the pipe ran on pve5, not in the guest (PASTE C4).

## 3. Summary

- 2026-11-30 16:51:44 [21:51:44 UTC]: the exporter failed to bind and systemd used up its restart limit within that same second (NRestarts=5, read later at 08:21 on 2026-12-01). The unit stayed `failed` until 2026-12-01.
- 11:54:10: the Approver approved starting the exporter. The Operator ran the start line; its paste was received at 11:54:38, and the exporter journal shows it listening at 11:54:27 [16:54:27 UTC]. By 11:55:05 it was active and listening on `<ct112-address>:9100`. Alert mail: `MinecraftMetricsUnknown` RESOLVED 11:55:31, `InstanceDown` RESOLVED 11:57:41.
- 16:52:28: the Approver approved adding the wait-for-address unit. About 16:59 (paste received 16:59:29): a new drop-in was written, systemd reloaded, with no restart. The file did not exist before.
- The drop-in only takes effect on the next start or boot. No reboot or restart test was done, by design. The boot race is NOT proven fixed.

## 4. Approvals: who approved what

| CL | Time (EST) | What | Verbatim words (Kyle) |
|---|---|---|---|
| Not in change log | 2026-12-01 11:54:10 | Start the exporter on CT 112 | "yes, start prometheus-node-exporter on CT112" |
| Not in change log | 2026-12-01 16:52:28 | Add the wait-for-address unit on CT 112 | "yes, add the wait-for-address unit on CT112" |
| 754 | 2026-12-01 19:22:13 | Draft this record and the registry docs, draft only | "do it" |

Notes:

- The 19:22:13 yes accepts the Advisor's 18:30:59 recommendation (APPROVAL A1, A2). CL 754 is the yes and its scope. It does not approve a commit or push.
- The 16:52:28 approval was for adding the drop-in. It did not approve a reboot or restart of CT 112 or of the exporter, and none was done.

## 5. What changed and why

| When (EST) | Where | Change | Why |
|---|---|---|---|
| 11:54 (start line pasted 11:54:38) | CT 112, `prometheus-node-exporter` | One `systemctl start`. Unit went `failed` to `active` | Restore the scrape; both alerts depend on this exporter |
| About 16:59 (paste received 16:59:29) | CT 112, `/etc/systemd/system/prometheus-node-exporter.service.d/wait-for-address.conf` | New file (written only if absent), mode 644; `systemctl daemon-reload`; no restart | Stop the exporter binding before eth0 has its address |

**Cause of the failure.** The exporter is configured to bind the specific address `<ct112-address>:9100` and started before eth0 had that address. systemd used up its restart limit within the same second and left the unit failed (PASTE C3, C5). Low PID 129 is consistent with an early boot start. Why CT 112 started or restarted at about 16:51 on 2026-11-30: not in records. The mail shows a wider lab event at about 16:58 that day; it is not linked here as fact.

**Journal evidence (PASTE C5, all at 2026-11-30 21:51:44 UTC, 16:51:44 EST).** Restart counter 4, exporter PID 129 starts, error `listen tcp <ct112-address>:9100: bind: cannot assign requested address`, main process exited, restart counter 5, "Start request repeated too quickly", "Failed to start prometheus-node-exporter.service". Unit state read 08:21 EST on 2026-12-01 (PASTE C3): Result=exit-code, NRestarts=5, ExecMainStatus=1, ActiveState=failed, SubState=failed, UnitFileState=enabled.

**What the drop-in does.** One `ExecStartPre` in a `[Service]` section: `/usr/bin/timeout 60` around a shell loop that polls the guest's IPv4 addresses until `<ct112-address>` appears, sleeping 0.2 s between tries. If the address never appears within 60 s, `timeout` ends the pre-step with a failure and the start fails visibly instead of binding early. It does not change the unit's own start command, the listen address, the firewall or the game. The full file body is deliberately not reproduced in this public record; the path and sha256 identify it (section 11).

**Why ordering on `network-online.target` is not the fix.** A NetFRAME internal record (`2026-09-27-startup-race-hardening.md`, CT109 Alertmanager, same defect class) measured that `network-online.target` was static and inactive in that container, so an `After=` line alone does nothing, and fixed it with a pre-start step that waits for the exact address with a bounded timeout. That measurement was made on CT109, not on CT 112. For CT 112 it is an inference from the same container type: UNVERIFIED on CT 112.

## 6. Steps (as run)

Source: PASTE C2, C3, C5, C6 to C8, C11 and C12, from the Operator's pve5 root shell. A historical record. Do not paste as a script.

| Step | Action | Result as pasted |
|---|---|---|
| Read | Guest address, unit states, listening ports (07:53:46) | eth0 `<ct112-address>/24`; `minecraft` active; `node_exporter` inactive; `prometheus-node-exporter` failed; listening 25 (local), 22, 25565; nothing on 9100 |
| Read | Unit result fields (08:21:30) | As in section 5 |
| Read | Journal of the failure window (11:52:52) | As in section 5 |
| 1 | Start the exporter (paste received 11:54:38) | `active`; the immediate 9100 grep printed nothing because it ran before the listener was up |
| 1 check | Postcheck (11:55:05) | `active`; LISTEN `<ct112-address>:9100`; journal 11:54:27 EST [16:54:27 UTC], PID 3075, collectors filesystem, meminfo, systemd, textfile; "Listening on" address `<ct112-address>:9100`; "TLS is disabled."; game still on `*:25565` |
| 2 | Write the drop-in, daemon-reload, no restart (about 16:59) | `wrote`; sha256 equals the expected value; ExecStartPre property shows `/usr/bin/timeout`; ActiveState active; SubState running |

### 6.1 Record: exact lines run on 2026-12-01 (historical, not a reusable script)

Read of the unit result fields (08:21:30):

```bash
# HOST: pve5 root shell (reads inside CT 112 through pct exec)
pct exec 112 -- systemctl show prometheus-node-exporter -p ActiveState -p SubState -p Result -p ExecMainStatus -p NRestarts -p UnitFileState -p InactiveEnterTimestamp </dev/null
```

It prints the failure fields of the unit. It changes nothing.

Read of the failure-window journal (11:52:52; the Recorder omitted 5 lines that print parsed command-line flag values):

```bash
# HOST: pve5 root shell (reads inside CT 112 through pct exec)
pct exec 112 -- sh -c 'journalctl -u prometheus-node-exporter --since "2026-11-30 21:40 UTC" --no-pager -o short-iso | grep -viE "command line" | sed -E "s#[^[:space:]]*/[^[:space:]]+#PATH#g" | tail -20' </dev/null
```
(The filter time 2026-11-30 21:40 UTC is 16:40 EST. The command is reproduced as run.)

It prints the last 20 journal lines of the failure window with paths replaced by `PATH`.

Step 1, start (paste received 11:54:38; journal shows listening at 11:54:27):

```bash
# HOST: pve5 root shell (changes the unit inside CT 112 through pct exec)
pct exec 112 -- sh -c 'systemctl start prometheus-node-exporter; systemctl is-active prometheus-node-exporter; ss -ltn | awk "{print \$4}" | grep 9100' </dev/null
```

It starts the unit once, then prints its state and any 9100 listener. A later paste (15:48:44, PASTE C9) shows the same line and the same 11:54 journal lines with the same PID 3075. The records do not show whether the line was executed again then or was terminal scrollback; either way the unit was already active and the PID did not change.

Step 1 postcheck (11:55:05; the Recorder omitted 1 line that prints parsed command-line flag values):

```bash
# HOST: pve5 root shell (reads inside CT 112 through pct exec)
pct exec 112 -- sh -c 'systemctl is-active prometheus-node-exporter; ss -ltn; journalctl -u prometheus-node-exporter -n 8 --no-pager -o short-iso | grep -viE "command line" | sed -E "s#[^[:space:]]*/[^[:space:]]+#PATH#g"' </dev/null
```

It prints the unit state, the listening sockets and the last 8 journal lines.

Step 2, drop-in (paste received 16:59:29). The Recorder summarized the apply line so the file body is not published; the wait condition is described in section 5.

```bash
# HOST: pve5 root shell (changes files and systemd inside CT 112 through pct exec)
pct exec 112 -- sh -c '<apply line, summarized by Recorder: d=/etc/systemd/system/prometheus-node-exporter.service.d; f=$d/wait-for-address.conf; if test -e "$f"; then echo exists; else mkdir -p "$d"; write a two-line drop-in ([Service] plus one ExecStartPre line) with printf; chmod 644 "$f"; systemctl daemon-reload; echo wrote; fi; sha256sum "$f"; systemctl show prometheus-node-exporter -p DropInPaths -p ExecStartPre -p ActiveState -p SubState>' </dev/null
```

It writes the file only if absent (if the file already exists it prints `exists` and skips the write, chmod and daemon-reload, but still performs the hash and property reads), makes it mode 644, reloads systemd, prints the file hash and four unit properties. It contains no restart and no start. The Recorder rebuilt the drop-in on a scratch box from the exact apply line; the file had the same sha256 as the Operator's paste and 2 lines (RECON). That proves the content corresponds to the line; the body is still not reproduced.

### 6.2 Backups

None needed or taken. Step 1 changed only runtime state. Step 2 created a new file: the apply line printed `wrote` (not `exists`), which proves the file did not exist before. No wait-for-address unit or drop-in is recorded anywhere (GREP: 0 in the team change log, Home-Lab main, PR 67, and the private NetFRAME records repo master, PR 45 and PR 46).

## 7. Blast radius

- **Step 1:** one start of one unit in one CT. `minecraft.service` was not touched and was still listening on `*:25565` afterwards. The listener was restored (LISTEN `<ct112-address>:9100`) and both alerts sent RESOLVED mail; that scraping resumed is inferred from those mails, since Prometheus was not queried.
- **Step 2:** one unit in one CT. The apply caused no restart, so no scrape gap is expected (inferred, Prometheus was not queried): the unit stayed active and running and 9100 stayed up.
- **On a future start or boot:** the exporter can start up to 60 s later than before. If the address is missing for more than 60 s, the exporter fails. That is the same visible end state as 2026-11-30, but after a bounded wait instead of within one second.
- The game, backups, the firewall and Prometheus are unaffected. No QuarkyLab impact.

## 8. Rollback

Both need the Approver's own-words yes. Neither was run.

- **Step 2 (drop-in):** inside CT 112, remove that one file, and the now-empty `prometheus-node-exporter.service.d` directory if nothing else is in it, then `systemctl daemon-reload`. No restart needed. The effect shows only on the next start or boot.
- **Step 1 (start):** no rollback recorded. Stopping the unit inside CT 112 would undo it and, by inference, re-raise `InstanceDown` and `MinecraftMetricsUnknown` (UNVERIFIED).

## 9. Verification

| Check | When (EST) | Result |
|---|---|---|
| Failed state before | 08:21:30 | failed, NRestarts=5, enabled |
| Unit active after start | pastes received 11:54:38 and 11:55:05 | active |
| Listener | 11:55:05 | LISTEN `<ct112-address>:9100` |
| Journal after start | 11:54:27 [16:54:27 UTC] | PID 3075, "Listening on" `<ct112-address>:9100`, "TLS is disabled." |
| Game | 11:55:05 | `*:25565` still listening |
| `MinecraftMetricsUnknown` RESOLVED mail | 11:55:31 | Received (mail only) |
| `InstanceDown` RESOLVED mail | 11:57:41 | Received (mail only; Alertmanager and Prometheus were not queried) |
| Drop-in written | about 16:59 | `wrote`, sha256 `97f1086e...b21bd6` equals the expected value |
| systemd loaded the drop-in | about 16:59 | The `ExecStartPre` property shows `/usr/bin/timeout`, which only the drop-in adds. The `DropInPaths` value is shown only as a truncated prefix (the systemd pager cut the line) |
| Unit kept running through the apply | about 16:59 | ActiveState=active, SubState=running |
| **Reboot or restart test** | Not done | **NOT TESTED.** No reboot and no restart test was done, by design (the Approver's instruction). The boot race is not proven fixed |

## 10. Execution log

| Time (EST) | Event | Source |
|---|---|---|
| 2026-11-30 16:51:44 [21:51:44 UTC] | Bind failure and restart limit hit; unit failed | PASTE C3, C5 |
| 2026-11-30 17:05:34 | First `MinecraftMetricsUnknown` FIRING mail in the read window | MAIL |
| 2026-11-30 18:02:28 to 2026-12-01 11:22:27 | `InstanceDown` FIRING mails, hourly | MAIL |
| 2026-12-01 07:52:43 | CT 112 running, onboot 1 | PASTE C1 |
| 07:53:46 | eth0 has `<ct112-address>/24`; exporter failed; nothing on 9100 | PASTE C2 |
| 08:21:30 | Unit result fields read | PASTE C3 |
| 08:22 and 08:32 | Journal reads came back blank (host-side pipe) | PASTE C4 note |
| 11:51:42 | journald active; 328 lines for the unit | PASTE C4 |
| 11:52:52 | Failure-window journal read | PASTE C5 |
| 11:54:10 | Approval to start | PASTE C6 |
| 11:54:27 [16:54:27 UTC] | Exporter log shows listening, PID 3075 | PASTE C8 |
| 11:54:38 | Start line pasted | PASTE C7 |
| 11:55:05 | Postcheck pasted | PASTE C8 |
| 11:55:31, 11:57:41 | RESOLVED mails for the two alerts | MAIL |
| 15:48:44 | Later paste repeats the start line and same journal lines | PASTE C9 |
| 16:07:11 | Advisor proposes the unit, not yet drafted | PASTE C10 |
| 16:52:28 | Approval to add the wait-for-address unit | PASTE C11 |
| 16:53:51 | Advisor proposes the drop-in | PASTE C11b |
| About 16:59 (paste received 16:59:29) | Drop-in written, daemon-reload, no restart | PASTE C12 |
| 16:59:49 | Advisor close: will not reboot CT 112 to test | PASTE C13 |
| 19:22:13 | "do it" (CL 754) | APPROVAL A2 |

## 11. Evidence and artifacts

Hashes are as recorded in the inputs; none were recomputed for this draft.

| Artifact | sha256 or id | Source |
|---|---|---|
| `/etc/systemd/system/prometheus-node-exporter.service.d/wait-for-address.conf` (2 lines, in CT 112) | `97f1086edd39a5cfb77b6702fbec884561c626bf32c2602a86b14be1c3b21bd6` | PASTE C12; RECON |
| Team change log (6298 lines, last entry 753) | `4e2622ca4270abbfe028483585a23c937e17351755337c7f03c8ad8063a07388` | GREP |
| Private NetFRAME records repo, master | `e28aeffe85a2598af6a6c81723fa0a08bc00a26d` | GREP |
| PR 45 head (`docs/minecraft-ct112`) | `0e8f25829f6da32f9980a5162762c6d9757b62dd` | GREP |
| PR 46 head (`obs/minecraft-observability`) | `bc03e28545c2b27653d26f785fa74082db564d3c` | GREP |

Input file hashes for the text files in the `in` folder: not computed for this draft.

## 12. Operating posture after the change

- `prometheus-node-exporter` active and running since 11:54:27 (PID 3075), listening on `<ct112-address>:9100`, TLS disabled. Both alerts have RESOLVED mails (11:55:31 and 11:57:41); the Alertmanager state itself was not queried.
- The drop-in is present and loaded. It runs only on the next start or boot of the unit.
- The boot race is NOT proven fixed. Until a planned restart or boot is observed, the fix is unproven.
- `minecraft.service` was up when observed (07:53 and 11:55). Continuous game uptime through the night is not measured.
- Not changed: `minecraft.service`, the backup evidence file, the `node_exporter` alias, the unit's own start command and `/etc/default` file, the listen address, the CT firewall, Prometheus.

## 13. Open items

Each needs the Approver's own-words yes where it changes or restarts anything.

1. **P1** Verify on the next planned CT 112 restart or boot (none scheduled; no reboot is approved): unit active, LISTEN `<ct112-address>:9100`, journal shows no bind error, and the unit's journal shows the pre-start step finished. Until then the fix is unproven.
2. **P2** Read-only, any time: `systemctl show prometheus-node-exporter -p DropInPaths --no-pager` (with `--no-pager` so the pager does not truncate) to show the full `DropInPaths` value.
3. **P3** Consider StartLimit and RestartSec tuning as in the CT109 record (proposal only, not done).
4. **P4** netframe-enterprise-assessment PR 46 (OPEN, last updated 2026-10-09) documents the CT 112 exporter deployment (/etc/default file, listen address, firewall rule, minecraft-node job, rollback step B "stop and disable prometheus-node-exporter"). It has no drop-in (grep counts 0). After this change PR 46's description of the deployed exporter is incomplete and its rollback does not mention the drop-in. PR 45 (CT 112 build record) does not cover the exporter and is not made stale by this change. PR 45 and PR 46 were not edited; P4 is an open follow-up for Kyle.

## 14. Source differences and caveats

- Why CT 112 started or restarted at about 16:51 on 2026-11-30: not in records. The 16:58 lab event in the mail is not linked as fact.
- `network-online.target` behaviour was measured on CT109, not CT 112 (UNVERIFIED on CT 112).
- `DropInPaths` is shown only as a truncated prefix in the paste.
- Whether the 15:48 paste re-executed the start line: not in records.
- Exact time of the drop-in apply: the paste arrived 16:59:29, so it is written "about 16:59".
- Mail before 2026-11-30 16:00 was not read. `InstanceDown` mails run hourly in the window from 18:02:28 on 2026-11-30 to 11:22:27 on 2026-12-01.
- The Advisor's messages (PASTE C10, C11b, C13) are commentary, not evidence of host state.

## 15. Sources cited

| Tag | Input file |
|---|---|
| FACTS | `FACTS-REGISTRY-CT112-DOCS-20261201.txt` (takes precedence) |
| PASTE C1 to C13 | `PASTES-CT112-20261201.txt` (C1 to C9, C12 are the Operator's pastes; C6 and C11 are approvals; C10, C11b, C13 are Advisor commentary) |
| APPROVAL A1, A2 | `APPROVAL-DOCS-20261201.txt` |
| MAIL | `OUTLOOK-ALERT-SUBJECTS-20261201.txt` |
| GREP | `GREP-COUNTS-20261201.txt` |
| RECON | The Recorder's rebuild of the drop-in on a scratch box from the exact apply line (2 lines, same sha256 as the paste) |
| NetFRAME internal record | `operations/maintenance/2026-09-27-startup-race-hardening.md` (CT109); PR 45 `operations/maintenance/2026-10-09-minecraft-ct112.md`; PR 46 `operations/maintenance/2026-10-09-minecraft-observability-deployment.md` and `observability/minecraft/pve-firewall-112.delta` (REPO NEA, private) |
| Style | `STYLE-REF-PR67-CHANGE-RECORD.md` |
