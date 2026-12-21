# Post-apply GPU and Slurm validation on QuarkyLab

**Date:** 2026-12-21
**Host:** QuarkyLab
**Status:** Tests 1 and 2 are sealed (each has a packet with a SHA-256 checksum file). Test 3 (Slurm student path and Pi wall check) is UNSEALED: it was assembled afterwards from pasted terminal output and chat messages, and no sealed packet exists for it.

---

## Purpose and scope

This document records what was tested on QuarkyLab after the G4-A apply on 2026-12-21, and what each test does and does not show. All three tests ran as an unprivileged student account, not as root, with the operator typing commands in a root shell on the host and switching to the student account for each test.

The tests ran in this order: GPU visibility inside the container (16:28 ET), a CUDA compute smoke test (16:33 ET), then Slurm student-path checks and a Pi wall check. The Slurm record says its commands had no printed timestamps, and that all of it happened after the CUDA smoke test at 16:33 ET and before about 16:45 ET on 2026-12-21.

## Summary

| Test | Time (ET, 2026-12-21) | Result | Evidence status | Record name |
|---|---|---|---|---|
| 1. Unprivileged GPU visibility (`nvidia-smi` in container) | 16:28 | GPU visible: Quadro RTX 8000, 46080MiB, CUDA 12.4 | Sealed | quarkylab-g4a-baseline-20261221 |
| 2. Unprivileged CUDA compute smoke test | 16:33 | PASS: matrix multiply completed, `CUDA_MATMUL_OK: 610.0332` | Sealed | quarkylab-g4a-cuda-baseline-20261221 |
| 3. Slurm student path and Pi wall check | after 16:33 and before about 16:45 (no per-command times) | Mixed: shard jobs accepted, interactive and whole-GPU requests refused, no CUDA compute pass recorded under Slurm | UNSEALED | SLURM-STUDENT-VERIFICATION-20261221-UNSEALED |

## Test 1: unprivileged GPU visibility (16:28 ET)

### What was run

The operator switched from the root shell to an unprivileged student account, changed to `/tmp`, and ran `nvidia-smi` inside the base container with Apptainer. The command was run as the unprivileged account, from `/tmp`, through a shell switch from the root shell (the account-switching wrapper is not reproduced here). The inner command was:

```
apptainer exec --nv --containall --no-home /data/containers/base.sif nvidia-smi
```

`--nv` is the Apptainer option that makes the host NVIDIA driver and GPU available inside the container. `--containall` and `--no-home` isolate the container from the user's home and other host paths.

### Container file facts

The operator listed and hashed the container image immediately before the test. The listing, as shown:

```
-rwxr-xr-x 1 root root 12515676160 Jul  2 01:44 /data/containers/base.sif
```

| Property | Value |
|---|---|
| Path | `/data/containers/base.sif` |
| Mode | `-rwxr-xr-x` |
| Owner and group | root, root |
| Size | 12515676160 (bytes, as shown by the listing) |
| Modification time as shown | Jul  2 01:44 (the listing shows no year) |
| SHA-256 | `92998d9a5e4db5c5e2dbfd3059bea513ffe3b7cce86ab991a3db7f2514b85c4b` |

### Result

The driver tool printed these facts (the tool's own timestamp line reads "Mon Dec 21 16:28:37 2026"):

| Item | Value shown |
|---|---|
| GPU model | Quadro RTX 8000 |
| GPU count shown | one (index 0) |
| Memory | 46080MiB total, 1MiB in use |
| NVIDIA-SMI version | (omitted from this public copy) |
| Driver version | (omitted from this public copy) |
| CUDA version shown by the driver tool | 12.4 |
| Utilization | 0% |
| Processes | "No running processes found" |

### The working-directory warning

The output began with a warning that the container working directory could not be changed, that `/` was used instead, and that the student's workspace directory under `/workspace/students/` did not exist (no such file or directory). The line is paraphrased here because it carries the account name. The sealed record explains the warning as expected under `--containall --no-home`, which intentionally hides the user's home and workspace directory inside the container. The tool then ran normally from `/`.

### What Test 1 shows and does not show

It shows that an unprivileged account can see the GPU through the container with the installed driver. It does not show that any compute work runs on the GPU; that is Test 2.

## Test 2: CUDA compute smoke test (16:33 ET)

### What was run

The same account, working directory and container options were used, with `python3 -` in place of `nvidia-smi`, and a short script supplied on standard input. The inner command was:

```
apptainer exec --nv --containall --no-home /data/containers/base.sif python3 -
```

The container is the same file as in Test 1; the sealed record repeats the SHA-256 `92998d9a5e4db5c5e2dbfd3059bea513ffe3b7cce86ab991a3db7f2514b85c4b`.

### What the script checks

1. It tries to import four libraries (torch, cupy, tensorflow, jax) and prints the name and version of each one that imports. Libraries that fail to import are skipped silently.
2. It imports torch and prints whether CUDA is available and how many devices torch sees.
3. If CUDA is available, it prints the device name, creates a random 1024 by 1024 matrix on the GPU, multiplies it by itself, sums the result and prints the sum rounded to four decimal places, labelled `CUDA_MATMUL_OK`.
4. Any exception in this part prints a `torch_err:` line. None was printed.

### Result

| Item | Value shown |
|---|---|
| torch | 2.5.1+cu121 |
| tensorflow | 2.21.0 |
| cupy, jax | no version line printed (not recorded whether they are absent or failed to import) |
| CUDA availability line | `cuda_available: True count: 1` |
| Device line | `device: Quadro RTX 8000` |
| Matrix multiply line | `CUDA_MATMUL_OK: 610.0332` |

The sealed record's result line is PASS. It also records that this closes the baseline CUDA compute smoke test step of the validation plan, on the current kernel and driver.

### Extra lines in the output

The same working-directory warning as in Test 1 appeared first. Two other groups of lines appeared between the version lines.

TensorFlow starting. These lines were printed while tensorflow was imported:

```
WARNING: All log messages before absl::InitializeLog() is called are written to STDERR
I0000 00:00:1797888731.374784      14 cpu_feature_guard.cc:227] This TensorFlow binary is optimized to use available CPU instructions in performance-critical operations.
To enable the following instructions: AVX2 FMA, in other operations, rebuild TensorFlow with the appropriate compiler flags.
```

The first is a logging notice, the second an informational TensorFlow message about CPU instructions (AVX2 and FMA).

Matplotlib cache warning. Two lines were printed during the same import. The first (paraphrased here because it carries the account name) said that creating the student's `.config/matplotlib` directory under `/workspace/students/` failed with error 30, a read-only file system, on `/workspace`. The second, verbatim:

```
Matplotlib created a temporary cache directory at /tmp/matplotlib-f93l3uai because there was an issue with the default path ({configdir}); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
```

The source shows that `/workspace` was read-only inside the container and that Matplotlib used a temporary cache directory under `/tmp` instead. The sealed record gives no further explanation, and none is offered here.

None of these lines stopped the test. The TensorFlow version line, CUDA availability line and matrix multiply line followed these messages.

### What Test 2 shows and does not show

It shows that one GPU was usable for a PyTorch compute operation from an unprivileged account inside the container, on the stated kernel and driver. It does not show TensorFlow, cupy or jax computing on the GPU, and it does not show anything about Slurm.

## Test 3: Slurm student path and Pi wall check (UNSEALED)

**This record is unsealed.** It was assembled by the engineering team on 2026-12-21 from the operator's pasted terminal output and chat messages. No sealed packet directory exists for these Slurm tests. Command timestamps were not printed. Nothing was independently re-run by the engineering team. The submissions were made by the operator from a root shell, as an unprivileged student account.

### What the record establishes

Partition and GRES view, as pasted:

```
PARTITION AVAIL NODES STATE GRES
student* up 1 idle gpu:rtx8000:1,shard:rtx8000:8
```

Interactive `srun` was refused. The command form was `srun --gres=gpu:1 --time=00:02:00 apptainer exec --nv --containall --no-home ... base.sif python3 ...`. The output, verbatim from the source except that one em dash is written as a hyphen (the repository rejects em dashes in documents):

```
srun: error: Interactive sessions (srun/salloc) are disabled for students. Submit work with sbatch - see /data/shared/QUICKSTART.md
srun: error: Unable to allocate resources: Unspecified error
```

A whole-GPU request through `sbatch --wait /tmp/slurm-gpu-test.sh` with `#SBATCH --gres=gpu:1` was refused:

```
sbatch: error: Students may not request whole GPUs. Use --gres=shard:N (each shard ~6GB).
sbatch: error: Batch job submission failed: Unspecified error
```

A shard request was accepted and scheduled (job 54). The script used `#SBATCH --gres=shard:1` and `--time=00:02:00`, and its body began with `apptainer exec --nv --containall --no-home /data/containers/base.sif python3 - ...`. Output:

```
Submitted batch job 54
/bin/bash: line 6: apptainer: command not found
```

Job 55 printed its environment first, then called `/usr/bin/apptainer exec ...`. The submission line was `Submitted batch job 55`. The job printed a line of the form `HOST=... USER=... PATH=...` showing the host as QuarkyLab, the user as the unprivileged student account, and a `PATH` that began with `/opt/conda/envs/ml/bin` followed by `/usr/local/nvidia/bin`, `/usr/local/cuda/bin`, `/usr/local/sbin`, `/usr/local/bin`, `/usr/sbin`, `/usr/bin`, `/sbin` and `/bin`. It then ended with:

```
/bin/bash: line 7: /usr/bin/apptainer: No such file or directory
```

The record's "Established" list, in summary:

| Established by the pasted output | Source detail |
|---|---|
| Slurm accepts and runs a student shard job (`--gres=shard:1`) on QuarkyLab | jobs 54 and 55 were submitted and started a shell on the node |
| Student guardrails refuse interactive `srun` and whole-GPU `--gres=gpu:1` requests | the messages point students to `sbatch` and `--gres=shard:N` (each shard about 6 GB per the message) |
| Inside the Slurm job, `/usr/bin/apptainer` is absent and `PATH` starts with `/opt/conda/envs/ml/bin` | shown by jobs 54 and 55 |

### Pi wall and Discord check

The operator reported, in a message quoted verbatim: "its green now.  Slurm jobs are not showing on the pi.  I am getting discord updates though". "Its green" refers to the hardening drift tile on the Pi wall dashboard.

The engineering team explained that the Pi wall shows only jobs in RUNNING or PENDING state from `squeue` on QuarkyLab, polled about every 40 seconds, so a job that finishes in seconds can be missed. The record notes that the engineering team stated this after reading the Pi wall dashboard code, and that the code paths were not re-verified for the record. The engineering team then proposed a job named `wall-test` that sleeps 60 seconds, submitted as the student account with `--gres=shard:1`.

The operator then reported, verbatim: "ok it shows up now". The record treats this as the operator's confirmation that the 60-second Slurm job appeared on the Pi wall while it was running. The terminal output of that submission and its job ID were not provided.

### Open items (NOT established)

These are preserved from the record's "NOT established" list and its open items.

1. There is no recorded CUDA compute pass under Slurm. The follow-up job whose body ran `nvidia-smi` and a PyTorch CUDA matrix multiply directly was suggested in chat after job 55; the operator did not paste its output. The record states: "there is NO recorded PASS for CUDA compute under Slurm".
2. The explanation that Slurm jobs run inside the container image (`base.sif`) automatically is an inference from the `PATH` and the missing `apptainer` binary. It was given in chat by the engineering team. The mechanism that produces this environment was not read from the Slurm configuration. It remains an open item, and the record says to read, not guess, how student jobs end up with `PATH` starting at `/opt/conda/envs/ml/bin` and without `apptainer`.
3. Job IDs after 55 are not recorded.
4. The record is unsealed. It should be sealed, or replaced with a sealed paste of a successful student `sbatch` CUDA job, so the Slurm leg of the baseline has output evidence.
5. The repository's `scripts/slurm/README.md` still says "Status: experimental / not deployed", and `scripts/slurm/slurm.conf` names a partition `students`, while the live partition shown above is `student*`. These repository files have not been compared to the live configuration.

## What this baseline supports for Spring 2027

- The unprivileged GPU visibility check and the CUDA compute check passed on the current kernel and driver. Both are sealed.
- Slurm accepts shard jobs and refuses interactive and whole-GPU student requests. This rests on the unsealed Slurm record only.
- The researcher's own representative check, and provenance confirmation of the container image, are still open. See the sign-off record, which is held outside this repository.

This baseline does not support any claim that CUDA compute works under Slurm, or that the container image mechanism for Slurm jobs is understood (open items 1 and 2 above).

## Evidence and sources

| Fact | Source |
|---|---|
| Test 1 command, container file listing, container SHA-256, driver tool output, warning explanation | quarkylab-g4a-baseline-20261221, file BASELINE-OUTPUT-20261221.txt |
| Test 2 script, versions, result lines, extra output lines, closure of the baseline CUDA compute step | quarkylab-g4a-cuda-baseline-20261221, file CUDA-BASELINE-OUTPUT-20261221.txt |
| Test 3 partition view, refusals, jobs 54 and 55, Pi wall check, established and not established lists, open items | SLURM-STUDENT-VERIFICATION-20261221-UNSEALED.md (unsealed, no checksum) |

SHA-256 values given by the sources:

| Item | SHA-256 |
|---|---|
| BASELINE-OUTPUT-20261221.txt (listed in the SHA256SUMS of quarkylab-g4a-baseline-20261221) | `46ffc1c29ae46ef675014cacd53b5db6b68780e26e154c0c4db45c0b14c7a0ba` |
| CUDA-BASELINE-OUTPUT-20261221.txt (listed in the SHA256SUMS of quarkylab-g4a-cuda-baseline-20261221) | `7a19b2bc3a464a44d31b9811d9b2c8075174f7e0ac837dafa2e21a5e3b779799` |
| /data/containers/base.sif (container image, shown in both sealed records) | `92998d9a5e4db5c5e2dbfd3059bea513ffe3b7cce86ab991a3db7f2514b85c4b` |
