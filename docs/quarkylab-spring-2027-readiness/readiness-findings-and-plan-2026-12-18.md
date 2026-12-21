# QuarkyLab Readiness Findings and First Plan, 2026-12-18

**Date:** 2026-12-18
**Host:** QuarkyLab
**Status:** Historical record of DRAFT r1. Planning document only. Nothing in it had been run and nothing on QuarkyLab had been fixed when it was written.

---

## Context

On 2026-12-18 at 09:14 ET the operator wrote:

> "OK 5-6 and seven are pretty important to fix before the semester. Someone needs to be working on this also"

The three items were findings 5 (security readiness), 6 (failed `/data` mount) and 7 (NVIDIA install source). QuarkyLab is used by students in January 2027, and the researcher needs it for the spring semester. This document records the starting point: what was known on 2026-12-18 and what the first plan, DRAFT r1, recommended.

### Limits of the draft

DRAFT r1 was prepared offline by the engineering team on Friday 2026-12-18. It was built from files already held in the lab records and from public sources fetched on 2026-12-18 between 2026-12-18 09:16 ET and 2026-12-18 09:20 ET.

- No lab host was contacted.
- No host was changed.
- The kernel modules named in the evidence were not touched, and no process was stopped.
- Nothing was committed, pushed or sent.
- Nothing in the draft had been run.

### Approval rules stated in the draft

- Every recommended change needed the operator's approval in the operator's own words.
- Every QuarkyLab change also needed the researcher's approval or the operator's, under the operator ruling of 2026-11-26 10:53 ET.
- Read-only steps that log in to QuarkyLab count as a hop to a lab host, so the security reviewer's route rule also applied: the route was to be agreed with the security reviewer before the login.

## Summary of findings 5, 6 and 7

| No. | Finding | Recommended course at that time |
|---|---|---|
| 5 | QuarkyLab is not security-ready for the spring semester (kernel and driver security advisories were open, and separate access-control items were open) | Move the kernel target from 7.0.14-31 to `proxmox-kernel-7.3.9-1-pve` or later, with NVIDIA 580.196.11 or later, keeping the operator's order: pilot host first, then QuarkyLab. Do not unload kernel modules. Handle the separate access-control changes as separately reviewed and approved changes before students arrive. |
| 6 | `data.mount` failed | Find the cause with the drafted read-only block first. Then restore the mount with the smallest change that fits the cause. Student jobs are designed to run without `/data`, but the students' quickstart lives there and shared datasets are documented there. |
| 7 | NVIDIA install source unknown, so applicability of the open driver advisory is unsettled | Settle it with the drafted read-only block (full package list in every state, holds, `dkms status`, installer files). Records already say QuarkyLab uses the Debian 550 stack. Either way the installed driver is on a branch with no fixed build, so the fix is the same: move to 580.196.11 or later in the kernel window. |

## Background: the existing kernel plan

### What happened to the existing plan

The existing plan, the kernel plan revision 5 (2026-12-05), proposed moving the pilot host first and then QuarkyLab to kernel 7.0.14-31 with NVIDIA R580 580.196.11. The operator chose the pilot-host-first order on 2026-12-09 about 23:46 ET and confirmed that QuarkyLab follows the pilot host on 2026-12-10 about 06:46 ET. The plan's proposed windows were W4 on the pilot host Mon 12-14, W5 Tue 12-15, W6 Wed 12-16, the soak-close read Mon 12-21, and W8 on QuarkyLab Tue 12-22.

The change log entry of 2026-12-10 07:11 ET records those windows as "Window passed, not run." The later keyring patch plan, revision 2 (2026-12-10), is marked DRAFT, NOT APPROVED, with its independent review not run.

The read on 2026-12-18 at 08:31 ET showed QuarkyLab still running its pinned production kernel, with an uptime of 2 weeks, 6 days and 8 hours. No record found showed the pilot-host run. The draft therefore concluded that the plan had not been carried out and that its QuarkyLab stage depended on a pilot run with no record of happening.

### The candidate kernel

The draft recommended revising the target to `proxmox-kernel-7.3` 7.3.9-1 or later, updating the kernel and the driver in the same window. QuarkyLab's cached apt data already showed `proxmox-kernel-7.3` candidate 7.3.9-1, and the 7.3.9-1 changelog says "update sources to Linux 7.3.9". The keyring patch plan, revision 2, also chose the 7.3 series for the GPU nodes. Compatibility caveats for the 7.3 series are listed under the risks of finding 5.

## Finding 5: QuarkyLab is not security-ready for the spring semester

### Evidence recorded

From the read on 2026-12-18 at 08:31 ET:

- The running kernel was the pinned production kernel (version omitted from this public copy).
- Installed 7.0 kernels: 7.0.6-2, 7.0.12-1 and 7.0.14-19, none booted.
- Cached candidates: `proxmox-kernel-7.0` 7.0.14-35 and `proxmox-kernel-7.3` 7.3.9-1.
- Local unprivileged users exist on the host.
- NVIDIA driver (Debian 550 stack, exact version omitted from this public copy) on one Quadro RTX 8000, with no GPU processes at the time of the read.
- SLURM: `slurmctld`, `slurmd` and `slurmdbd` active; partitions `student*` and `research` idle; no jobs queued.

The read also covered host access configuration. Details of host access configuration were reviewed and are held outside this repository.

The draft's reasoning: kernel and driver security advisories were open, and the plan recommended updating both the kernel and the driver in the same window. The driver has to move with the kernel because the kernel pin exists to protect the unsupported 550 driver, and the 550 branch has no fixed build. Advisory-level detail is held outside this repository.

### Recommended fix

1. **Kernel and driver in one window, on the 7.3 series.** Revise the target for the GPU nodes to `proxmox-kernel-7.3.9-1-pve` or a later 7.3 build, with NVIDIA 580.196.11 or later. Keep the operator's order: pilot host first, then QuarkyLab after the pilot soak passes. Keep the current production kernel installed as the rollback kernel.
2. **No module unloading.** Do not unload the kernel modules identified in the read. The security reviewer warned that unloading a network module can cut off network access. Any interim load-block would itself be a change needing approval, and the draft did not recommend one.
3. **Separate access-control changes.** Separate access-control changes were identified and required their own review and approval. Details of host access configuration are held outside this repository.

### Prerequisites

- The operator decides the kernel target (7.3.9-1 or later, instead of 7.0.14-31). This changes the agreed revision 5 target, so it is the operator's decision.
- The security reviewer reviews the revised target.
- A revised plan document, reviewed by the security reviewer and by an independent static review, before any window.
- Proof that NVIDIA 580.196.11 builds against the 7.3 kernel headers. The keyring patch plan, revision 2, records this as UNVERIFIED. Ubuntu builds R580 modules for a 7.3.0 kernel, which suggests it can build, but that is not proof for Proxmox. The proof is a scratch build on the pilot host that installs and loads nothing.
- Finding 7 settled, so the current driver packaging and the rollback packages are known.
- The pilot run and its soak passed, per the operator's order.
- Console access (iDRAC) confirmed before any reboot, backups current, SLURM drained, VM 104 shut down gracefully.
- A window outside kid time (Wednesday 16:00 to Friday 16:00) and outside quiet hours.

### Risks

- **GPU driver compatibility.** If 580.196.11 does not build or load on the 7.3 kernel, the GPU is lost for students and research. `nvidia-smi` failing is not an acceptable result on this host.
- **Opt-in series.** Proxmox recommends the 7.0 kernel for production or thorough testing of 7.3 on similar hardware. A NIC regression (Intel e1000e) was reported on 7.3.6-1. Whether QuarkyLab uses that driver is not recorded.
- **Reboot impact on VM 104.** VM 104, the Wazuh manager, runs on QuarkyLab. A QuarkyLab reboot takes the SIEM down for every agent for the whole window. The kernel plan revision 5 requires a graceful `qm shutdown 104` and forbids a hard stop or power cycle of VM 104, which the draft cites as the known cause of earlier Wazuh problems. After the host boots, VM 104 must be confirmed running and healthy.
- **SLURM and student access.** Jobs must be drained. Student remote access is unavailable during the reboot.
- **ZFS.** The 7.3.3-1 changelog dropped a ZFS fix because it could deadlock receive or rollback. QuarkyLab receives `syncoid` replication from Randy, so replication should be checked after the change. This is a recorded caution, not a known fault of 7.3.9-1.
- **Leftover 6.17 attempt.** Records note leftover `nvidia-open-kernel-support` and `proxmox-kernel-6.17` configuration from an earlier rolled-back attempt.

### Rollback

Keep the current production kernel installed. If the new kernel fails, boot the current production kernel from the iDRAC console and pin it again with `proxmox-boot-tool kernel pin`. For the driver, reinstall the saved Debian 550 packages offline (the earlier kernel/driver plan r5, section 8 item 4, requires saving them first), restore the hold list, and reboot into the pinned kernel.

Booting back to 6.14 restores service. It does not complete the planned security work.

### Approval required

The operator, in the operator's own words: the target change to 7.3.9-1 or later; the revised plan; the pilot-host window; and later the QuarkyLab window. QuarkyLab changes also need the researcher's approval or the operator's, naming the window and the SLURM drain. The separate access-control changes each need their own review and approval.

## Finding 6: the `/data` mount on QuarkyLab has failed

### Evidence recorded

- The read at 2026-12-18 08:31 ET lists one failed unit, `data.mount`, shown as loaded, failed, failed for `/data`, with `failed_count=1`.
- `df -hT` lists the root filesystem and the `workspace` ZFS datasets. It does not list `/data`, so `/data` was not mounted at 2026-12-18 08:31 ET.
- Documentation: Randy's `/datastore/quarkylab` export is mounted at `/data` over nfs4.2 with `_netdev`, on the storage VLAN. Randy is the NFS server. Randy exports `/datastore/quarkylab` to QuarkyLab's storage address only.
- Use: `/data/containers/base.sif` is the master copy of the student ML image, and `/data/shared` is bound read-only into student jobs. The operations runbook says `base.sif` runs from the local copy `/workspace/containers/base.sif`, refreshed daily at 05:00 ET by `sync-base-sif.timer`, and that "`/data/shared` is bound only when reachable (optional; holds just the quickstart)". The student quickstart and researcher guide still describe `/data/shared` as the read-only shared datasets and docs, and the quickstart copy students read is `/data/shared/QUICKSTART.md`.
- The cause is not recorded. The read did not include the unit status, the journal, the fstab line or Randy's state. The host had been up 2 weeks, 6 days, so the failure may date from the last boot or from later.

**Dependency on Randy's planned firewall rule.** The draft records a planned host firewall rule on Randy for TCP 2049. The rule staged in revision 9.10 allows five addresses, which include QuarkyLab's storage address, and drops other TCP 2049 traffic. The firewall work was still in offline drafting (revision 9.12 stopped during its build; revision 9.13 was in progress), and there is no record that it was applied. The draft judged it unlikely to be the cause but did not verify that. After any later apply or rollback of that rule on Randy, the `/data` mount should be checked. Nothing on Randy is changed by the plan.

### Recommended fix

1. Run the drafted read-only block (see the section on that block below) after the security reviewer approves the route. It reads the unit status and result, the generated unit, the fstab line, the journal for this and the previous boot, the storage-VLAN address and route, the local NFS client state, and the `sync-base-sif` result.
2. Fix according to the cause, with the smallest change:
   - If the cause is temporary (for example, Randy or the storage VLAN was unavailable when the mount was attempted), remount with `mount /data` and confirm with `findmnt /data`.
   - If the fstab line is wrong (source, type or options), correct that line from a backup copy of `/etc/fstab`, then `systemctl daemon-reload` and mount.
   - If the cause is on Randy (nfs-server stopped, export missing or changed), that is a Randy change and needs its own plan and approval.
3. Before students arrive, confirm the `/data/shared` contents they are told to use, including `QUICKSTART.md`, and that the local `base.sif` copy is current.

The draft's reasoning: student jobs are designed to start without `/data`, so the failure does not by itself stop jobs. But the quickstart and shared material are documented on `/data/shared`, the master image lives there, and a failed unit stays failed until someone acts. Changing the mount before knowing the cause could hide a Randy-side problem or disturb a later step of the firewall work.

### Prerequisites

The security reviewer approves the read route for the drafted block. The read output is reviewed. The operator and, for QuarkyLab, the researcher or the operator approve the chosen fix. No SLURM job should be reading `/data` during a remount; the queue was empty at 2026-12-18 08:31 ET.

### Risks

A mount attempt against an unreachable NFS server can hang if the options allow it. A remount while a job reads `/data/shared` could disturb that job. If the cause is on Randy, work on QuarkyLab alone will not fix it. A kernel change (finding 5) reboots the host and retries the mount at boot, so finding 6 should be diagnosed before that window and checked again after it.

### Rollback

For a remount, `umount /data` returns to the current state. For an fstab change, restore the backup copy of `/etc/fstab` and run `systemctl daemon-reload`.

### Approval required

The read-only block: the security reviewer approves the route. Any mount, fstab or Randy change: the operator in the operator's own words, and for QuarkyLab the researcher or the operator.

## Finding 7: which package installed the NVIDIA driver is unknown

### Evidence recorded

- `nvidia-smi` and `/proc/driver/nvidia/version` show the installed 550-series driver (exact version omitted from this public copy), CUDA 12.4.
- The read ran `dpkg-query` only for `nvidia-driver*`, `nvidia-kernel*` and `pve-nvidia*`, and printed no package lines. That does not show that no NVIDIA package is installed, because Debian names the 550 packages differently.
- Records say QuarkyLab uses the Debian 550 stack. The earlier kernel/driver plan r5, section 8 item 3, lists "the Debian 550 stack (DKMS nvidia-current, nvidia-kernel-dkms, nvidia-cuda-mps [version omitted], libcuda1, persistenced)" with 54 apt holds. The later 7.3-series draft plan r2 says the same. the internal kernel pin review says the Debian userspace stack (libcuda1, nvidia-cuda-mps, persistenced) has to be replaced to move off 550.

### Recommended fix

Run the drafted read-only block, which lists every package matching NVIDIA, CUDA, MPS or DKMS in every dpkg state, the holds, `dkms status`, `.run` installer files and the installer log, and the apt sources. Then record the installation source.

The security fix does not depend on the answer: the 550 driver branch has no fixed build, and the installed driver is on that branch either way, so the fix is to move to 580.196.11 or later in the same window as the kernel. The answer does decide the removal steps and the offline rollback packages.

The package list decides how the old driver is removed and how a rollback reinstalls it. A `.run` install and Debian packages need different removal and rollback steps. The security reviewer could not close applicability of that flaw on the package evidence alone, although the loaded driver version is known.

### Prerequisites

The security reviewer approves the read route. The finding 5 packaging decision (`.run --dkms` of 580.196.11, or NVIDIA's debian13 repository) follows from the result. The draft recorded that NVIDIA's debian13 repository carried no R580 build on 2026-12-18: its `Packages` file has 0 lines with "580.", and it does carry 595.112.13-1. So the repository route means R595 or later, and Turing support in R595 is recorded as unverified.

### Risks

Removing the wrong packaging can leave mixed driver libraries, and MPS, which student jobs use for GPU sharing, depends on the matching driver userspace. Mixing a `.run` driver with Debian CUDA libraries is a known source of breakage.

### Rollback

Not applicable to the read. For the later driver change, see the finding 5 rollback.

### Approval required

The read: the security reviewer approves the route. The later driver change: the operator in the operator's own words, and the researcher or the operator for QuarkyLab.

## Proposed order of work

1. The security reviewer reviews the plan and the drafted read-only block, and approves or declines the read route.
2. Run the read-only block once. Settle the cause of the `data.mount` failure and the NVIDIA installation source.
3. The operator decides the kernel target (7.3.9-1 or later) and confirms the pilot-host-first order still stands.
4. Prepare the revised kernel and driver plan offline, with the scratch-build proof of 580.196.11 on the 7.3 headers, then the security reviewer review and the static review.
5. Fix `/data` with the smallest approved change for its cause.
6. Pilot host, soak, then QuarkyLab, each in an approved window outside kid time.
7. The separate access-control changes, reviewed and approved separately, before students arrive in January 2027.
8. After the QuarkyLab window, re-check `/data`, SLURM, the GPU, MPS, `apptainer --nv` and VM 104.

## The drafted read-only follow-up block

File: `PROPOSED-RO-QUARKYLAB-FOLLOWUP-20261218.txt`, SHA-256: `b3c7dc0dd63e795f359a6e1605c882c95eafa1d8d83fb5e3fc940b310d0583fd`

It was a draft (the file name carries the label "PROPOSED") and had not been run. It used the same route as the 2026-12-18 08:31 ET read, so the security reviewer's approval of the route was needed first. It only reads: unit status and properties, the generated unit, fstab, `findmnt`, `/proc/mounts`, the journal, addresses and routes, module lists, timer results, package lists in every dpkg state, holds, `dkms status`, installer files and logs, and module configuration. It sends no query to Randy and does not mount, start, stop, install, load or unload anything.

## Decisions the operator would need to make before any change

1. Whether the drafted read-only block goes to the security reviewer for approval of the read route, and then whether it runs.
2. Whether the GPU-node kernel target changes from 7.0.14-31 to `proxmox-kernel-7.3.9-1-pve` or later.
3. Whether the driver stays R580 580.196.11 or later (the revision 5 choice), given that NVIDIA's debian13 repository carries no R580.
4. Whether the order stays pilot host first, then QuarkyLab.
5. The fix for `/data`, once the cause is known.
6. Each QuarkyLab change window, in the operator's own words, with the researcher's approval or the operator's.
7. The separate access-control changes, each separately.

## Unresolved at the time of the draft

- The cause of the `data.mount` failure.
- The NVIDIA installation source on QuarkyLab, although records point to the Debian 550 stack.
- Whether NVIDIA 580.196.11 builds and runs on the Proxmox 7.3 kernel.
- Whether the pilot run has happened. No record of it was found, and QuarkyLab has not changed.
- Whether the 7.3 series has hardware issues on QuarkyLab's network hardware.

## What changed after this draft

DRAFT r1 was not the final plan. The plan was revised repeatedly through 2026-12-20, and the later documents in this folder cover the result.

## Evidence and sources

| Fact or section | Source |
|---|---|
| Operator instruction at 2026-12-18 09:14 ET, limits, approval rules, all recommendations, risks, rollback, approvals | Supplied source file `quarkylab-semester-fixes-20261218.tex`: the first draft plan, DRAFT r1, "QuarkyLab Remediation Plan Before the Spring Semester", prepared 2026-12-18 (SHA-256 not recorded) |
| Live QuarkyLab state at 2026-12-18 08:31 ET (kernel, pin, installed and cached kernels, changelog check, driver, SLURM, failed unit, `df -hT`) | Read record, packet `quarkylab-ro-run-20261218`, file `result/quarkylab-stdout.txt`, SHA-256 `e1e93fde...2197f` (as the draft gives it, abbreviated; sealing status not recorded) |
| Existing kernel and driver plan, target 7.0.14-31 with NVIDIA 580.196.11, section 8 items 3 and 4, VM 104 shutdown rule | Earlier kernel/driver plan r5 (packet name withheld because it names another host), SHA-256 `f1f730aa...aced3f` (as the draft gives it, abbreviated) |
| Later plan moving GPU nodes to the 7.3 series, status DRAFT, NOT APPROVED | Later 7.3-series draft plan r2 (2026-12-10) |
| Windows marked "Window passed, not run." | Packet `same-day-close-20261115`, file `CHANGE-LOG.md`, entry of 2026-12-10 07:11 ET |
| What `/data` is, who serves it, how student jobs use it | `docs/storage/quarkylab-workspace.md` line 62; `QuarkyLab Storage.md`; `QuarkyLab-Operations.md`; `QuarkyLab-Student-Quickstart.md` (as cited by the draft) |
| Finding definitions, and the 2026-12-18 sweep entry | Internal findings tracker (as cited by the draft) |
| Replacement of the Debian userspace stack to move off 550 | the internal kernel pin review (as cited by the draft) |
| Randy staged NFS firewall rule | `COMMANDS-FW-r9.10.txt` lines 135 to 146, in packet `randy-r910-stage` |
| Newest Proxmox builds and changelog quotes (`proxmox-kernel-7.0` 7.0.14-35, `proxmox-kernel-7.3` 7.3.9-1) | Proxmox public changelog index and changelogs, fetched 2026-12-18 |
| NVIDIA debian13 repository carries no R580 (0 lines with "580."), carries 595.112.13-1 | NVIDIA debian13 CUDA repository `Packages` file |
| Quadro RTX 8000 supported by R580 | NVIDIA 580.196.11 supported-chips list |
| Drafted read-only block, not run | `PROPOSED-RO-QUARKYLAB-FOLLOWUP-20261218.txt`, SHA-256 `b3c7dc0dd63e795f359a6e1605c882c95eafa1d8d83fb5e3fc940b310d0583fd` |
