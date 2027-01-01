# Neo System — Compute Access (sanitized)

**Do not put real usernames, hostnames, IPs, passwords, tokens, or share paths in this file or anywhere in the vault/git repo.**

The exact roster you pasted is saved locally, outside the vault and git, at:

`~/.config/neo/compute-access.local.md`  (directory 700, file 600)

That file is the only local reference. It is not backed up to GitHub. If the Mac is lost, recreate it from your institutional records.

---

## Access map (aliases only)

| Alias / category | What it is | Typical use | Notes |
|---|---|---|---|
| `genie` | UTHSCSA login host | Orchestration, file transfer | `newgrp nal` after login; UT VPN off campus |
| `tacc` | TACC login host | Submit jobs, check allocations | Use TACC portal for allocation/status; schedule compute, don’t run heavy jobs on login |
| `arc` | UTSA ARC login host | Slurm jobs, interactive sessions | Example: `srun -p NAL -n 1 --cpus-per-task=4 -t 00:15:00 --pty bash` |
| `pacc` | UTHSCSA PACC login host | Orchestration / portal access | Portal for status |
| `peabrain` | Lab Linux host | Local pipeline / analysis | SSH alias currently configured |
| `pibrain` | Lab Linux host | Local pipeline / analysis | SSH alias currently configured |
| `prebrain` | Lab Linux host | Preprocessing / storage-adjacent work | SSH alias currently configured |
| `macstudio` | Lab Mac Studio | Local models / Mac-specific work | Add SSH alias from local roster when needed |
| `macpro` | Lab Mac Pro | Mac-specific work | Add SSH alias from local roster when needed |
| `binc` | SMB share (BINC) | Raw project data, pointers from vault | Raw data stays on share; vault gets pointer + hash |
| `biggs` | SMB share (Biggs Institute projects) | Project data | Raw data stays on share |
| `cbh` | SMB share (PETCT-CBH) | Imaging data | Approved data only; no PHI in vault |

**Current SSH aliases actually found in `~/.ssh/config`:** `peabrain`, `pibrain`, `prebrain` only. Add the others from the local roster before use.

**Off-campus:** UT VPN is required for institutional targets. Confirm VPN and target approval before moving any data.

---

## SSH config pattern (placeholders only)

Use `~/.ssh/config` with aliases, keys, and Keychain. Never put real values in this vault.

```sshconfig
Host genie
  HostName <from local-only roster>
  User <from local-only roster>
  IdentityFile ~/.ssh/id_ed25519

Host tacc
  HostName <from local-only roster>
  User <from local-only roster>
  IdentityFile ~/.ssh/id_ed25519

Host arc
  HostName <from local-only roster>
  User <from local-only roster>
  IdentityFile ~/.ssh/id_ed25519

Host pacc
  HostName <from local-only roster>
  User <from local-only roster>
  IdentityFile ~/.ssh/id_ed25519

Host peabrain pibrain prebrain
  HostName <from local-only roster per host>
  User <from local-only roster>
  IdentityFile ~/.ssh/id_ed25519
```

Then test with `ssh genie` (etc.). If a host asks for a password, prefer adding a key instead of storing a password.

---

## SMB mounts

- Mount with Finder (`Cmd+K`, `smb://...`) using credentials stored in Keychain.
- Approved project data can be read from the mount; do not copy entire datasets into the vault.
- The vault stores the share/path pointer and a sha256 for the specific file used.
- No PHI or DUA/IRB data in iCloud, Notion, NotebookLM, or the git repo.

---

## Data zones

| Zone | Allowed | Not allowed |
|---|---|---|
| MacBook + iCloud vault | Notes, public/course material, de-identified fixtures, code, job specs, pointers + hashes | PHI, DUA/IRB raw data, credentials, SSH roster, tokens |
| Institutional HPC / lab storage | Approved study data under DUA/IRB; raw data; scratch | Public-cloud copies without approval |
| Temporary cloud VMs / public APIs | Public or synthetic data; approved workloads | PHI/DUA data, credentials, unapproved data |
| NotebookLM | Public/course/MCAT material, published papers | PHI, DUA/IRB, private lab data, credentials |

---

## Burst job checklist

1. Write `job.yaml` with:
   - target profile (`genie`, `tacc`, `arc`, `pacc`, lab host)
   - data classification (`public`, `deidentified`, `approved-study`)
   - inputs (path + sha256)
   - command and environment
   - expected outputs
   - limits (CPUs, time, cost)
   - manifest path
2. Transfer only approved inputs to remote scratch.
3. Start a named `tmux` session; submit via `sbatch`/`srun`/launcher, not directly on login node for heavy work.
4. Record job ID, log path, profile.
5. Fetch outputs + logs + manifest, verify hashes.
6. Write job note under `99 Provenance/jobs/<date-job>/`.
7. Delete/expire remote scratch; confirm no data remains.
8. Update the concept/brief note with the job manifest link.

**Never** put the raw access roster in `99 Provenance`, a job manifest, a commit message, NotebookLM, Notion, or an agent prompt.
