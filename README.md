# ptero-backup-offload

## Overview

This is a single, self-contained Ansible playbook that turns an AlmaLinux 9
[Pterodactyl](https://pterodactyl.io/) Wings node into a backup-offloading host:
it copies completed backup archives from the local Wings backup directory to a
NAS (referred to throughout as the *UNAS*) over SFTP using
[rclone](https://rclone.org/), on a systemd timer. Everything the node needs —
an SSH key, a pinned NAS host key, the rclone remote, the copy script, the timer,
and log rotation — is configured by one idempotent run.

The design is deliberately **local-first, synced outward**. Wings keeps writing
backups to fast local disk exactly as it always has; there is **no NFS/SMB mount**
on the Wings node, so a NAS outage or a slow network never blocks or corrupts a
backup — it only delays the offload. The offload uses `rclone copy`, **never
`sync`**: the NAS accumulates an archive that keeps growing even after the
Pterodactyl Panel rotates (deletes) the local copies, so your retention on the
NAS is independent of the Panel's. Finally, the copy runs with an
`--min-age` guard so an archive Wings is still writing is skipped until it has
settled, which prevents ever shipping a half-written tarball.

## Requirements

**Control node** (where you run `ansible-playbook`)

- `ansible-core` 2.14 or newer. The playbook uses only `ansible.builtin.*`
  modules — no external collections or roles are required.
- SSH access to the target node as a user that can `become` root.

**Target node** (the Wings server)

- AlmaLinux 9 (or a binary-compatible EL9 such as Rocky/RHEL 9).
- Pterodactyl Wings already installed and writing backups to
  `/var/lib/pterodactyl/backups` (the default; configurable).
- Root or `sudo`/`become` access.
- Outbound access to EPEL (for the `rclone` package) — see
  [Troubleshooting](#troubleshooting) if you are air-gapped.

**UNAS** (the destination NAS)

- SSH/SFTP enabled and reachable from the Wings node.
- A **dedicated, low-privilege user** for backups (e.g. `pterobackup`). Do not
  reuse an admin account.
- A share or directory that user can write to, which will hold the offloaded
  archives.

## Configuration

Every tunable lives in the `vars:` block at the top of
[`ptero-backup-offload.yml`](ptero-backup-offload.yml). Edit them in place, or
override any of them at run time with `-e` or a vars file (see
[Usage](#usage)).

| Variable | Default | What it does |
| --- | --- | --- |
| `unas_host` | `""` | Hostname/IP of the UNAS. **Must be set** (the playbook asserts this before doing anything). |
| `unas_ssh_port` | `22` | SSH/SFTP port on the UNAS. |
| `unas_user` | `pterobackup` | Dedicated SFTP user on the UNAS. |
| `unas_remote_path` | `ptero-backups` | Destination directory, **relative to the SFTP user's home/root**. |
| `wings_backup_dir` | `/var/lib/pterodactyl/backups` | Source directory that Wings writes backups to. |
| `offload_min_age` | `"5m"` | Skip archives modified more recently than this, so Wings isn't still writing them. |
| `offload_transfers` | `2` | Number of parallel rclone transfers. |
| `offload_retention` | `"90d"` | Delete NAS archives older than this on each run. **Set to `""` to disable pruning entirely** (pure archive). |
| `offload_timer_schedule` | `"*:0/30"` | systemd `OnCalendar` expression for how often the offload runs. |
| `offload_ssh_key` | `/root/.ssh/unas_backup_ed25519` | Path to the dedicated ed25519 keypair generated on the node. |
| `offload_script` | `/usr/local/bin/ptero-backup-offload.sh` | Path to the generated offload script. |
| `offload_log` | `/var/log/ptero-backup-offload.log` | rclone log file (rotated weekly by logrotate). |
| `rclone_remote_name` | `"unas"` | Name of the rclone SFTP remote in `rclone.conf`. |

### Disabling NAS-side pruning

By default the NAS keeps 90 days of archives (`offload_retention: "90d"`). If you
want the NAS to be a **permanent, never-pruned archive**, set the retention to an
empty string:

```yaml
offload_retention: ""
```

When it is empty, the generated script contains **no `rclone delete` command at
all** — there is no code path that can remove data from the NAS.

### OnCalendar syntax

`offload_timer_schedule` is passed straight to systemd's `OnCalendar=`. The
format is `DayOfWeek Year-Month-Day Hour:Minute:Second`, and any field can use
`*` (any) or `/N` (every N). Two examples:

```ini
# The default: at minute 0 and 30 of every hour (i.e. every 30 minutes)
*:0/30

# Once a day at 02:30
*-*-* 02:30:00
```

You can validate any expression on the node with:

```bash
systemd-analyze calendar '*:0/30'
```

## Usage

### a. Create the dedicated user on the UNAS

On the NAS, create a low-privilege user and a directory for the backups. The
exact commands depend on your NAS OS/UI; on a generic Linux NAS:

```bash
sudo useradd --create-home --shell /bin/bash pterobackup
sudo -u pterobackup mkdir -p /home/pterobackup/ptero-backups
sudo -u pterobackup mkdir -p /home/pterobackup/.ssh
sudo -u pterobackup chmod 700 /home/pterobackup/.ssh
```

The `ptero-backups` directory here corresponds to `unas_remote_path` (it is
relative to the SFTP user's home). Leave `authorized_keys` empty for now — you
will add the key in step **d**, after the playbook has generated it.

### b. Set the variables

At minimum you must provide `unas_host`. Either edit the `vars:` block in
[`ptero-backup-offload.yml`](ptero-backup-offload.yml) directly, or override at
run time. A vars file is the tidiest approach for anything beyond `unas_host`:

```bash
cat > offload.vars.yml <<'EOF'
unas_host: nas01.example.com
unas_user: pterobackup
unas_remote_path: ptero-backups
offload_retention: "90d"
offload_timer_schedule: "*:0/30"
EOF
```

### c. Run the playbook

Use an **inline inventory** — the target hostname followed by a comma (the comma
is required; it tells Ansible this is a host list, not a file):

```bash
ansible-playbook -i wings01.example.com, ptero-backup-offload.yml \
    -e @offload.vars.yml --become
```

Or without a vars file, passing the one required variable directly:

```bash
ansible-playbook -i wings01.example.com, ptero-backup-offload.yml \
    -e unas_host=nas01.example.com --become
```

The run is idempotent — it is safe to re-run at any time; a second run against an
already-configured node reports no changes.

### d. Authorize the printed public key on the UNAS

The last task prints the node's generated **public** key and the next steps. It
looks like this:

```text
1. Add this public key to pterobackup@nas01.example.com's
   authorized_keys on the UNAS:

     ssh-ed25519 AAAAC3NzaC1lZDI1... ptero-backup-offload@wings01
```

Append that line to the UNAS user's `authorized_keys`. On a generic Linux NAS:

```bash
echo 'ssh-ed25519 AAAAC3NzaC1lZDI1... ptero-backup-offload@wings01' \
    | sudo -u pterobackup tee -a /home/pterobackup/.ssh/authorized_keys
sudo -u pterobackup chmod 600 /home/pterobackup/.ssh/authorized_keys
```

### e. Verify the first run

On the **Wings node**, confirm rclone can reach and list the remote:

```bash
rclone lsd unas:ptero-backups
```

Then trigger one offload by hand and watch it:

```bash
systemctl start ptero-backup-offload.service
systemctl status ptero-backup-offload.service
tail -n 50 /var/log/ptero-backup-offload.log
```

Finally, confirm the archives actually landed on the NAS:

```bash
rclone ls unas:ptero-backups
```

You should see your backup archives listed. If `rclone lsd` fails, jump to
[Troubleshooting](#troubleshooting) before going further.

### f. Ongoing operation

The timer is already enabled and started by the playbook. Check when it will next
fire:

```bash
systemctl list-timers ptero-backup-offload.timer
```

Read the log at any time:

```bash
less /var/log/ptero-backup-offload.log
```

A **failed run self-heals**: because the service is a `oneshot` unit, a run that
exits non-zero (for example, the NAS was down or the network dropped) simply
marks that one activation failed —

```bash
systemctl status ptero-backup-offload.service   # shows "failed" for that run
journalctl -u ptero-backup-offload.service       # shows the exit code
```

— and the timer fires again at the next scheduled window with a clean slate.
Nothing is left half-done: `rclone copy` is resumable and only transfers what is
missing, and because the script uses `set -euo pipefail` the NAS-side prune never
runs if the copy failed. There is no queue to clear and no state to reset; the
next window just tries again.

## How it works

A single run configures the following on the Wings node, in order:

1. **A dedicated ed25519 keypair** (`offload_ssh_key`), generated with
   `ssh-keygen` and an empty passphrase so the timer can run unattended. Only the
   public half ever leaves the node, and only by you pasting it onto the NAS.
2. **A pinned NAS host key.** The playbook runs `ssh-keyscan` against the UNAS
   and writes the result into `known_hosts`, so rclone verifies the NAS's
   identity on every connect instead of blindly trusting it on first use. If the
   scan returns nothing (NAS unreachable), the run fails loudly rather than
   pinning nothing.
3. **An rclone SFTP remote** named `unas` in `/root/.config/rclone/rclone.conf`
   (mode `0600`), wired to the key and the pinned `known_hosts` file.
4. **The offload script** (`offload_script`, mode `0750`): an
   `rclone copy … --min-age … --transfers …` of `wings_backup_dir` to
   `unas:unas_remote_path`, optionally followed by an `rclone delete` prune when
   `offload_retention` is set.
5. **A systemd `oneshot` service + timer.** The service runs the script (niced
   and in the `idle` I/O class so it never competes with game servers for disk);
   the timer schedules it via `OnCalendar`, with `Persistent=true` to catch up a
   missed run after downtime and `RandomizedDelaySec` so a fleet of nodes doesn't
   stampede the NAS at the same instant.
6. **A logrotate policy** for the rclone log — weekly, eight rotations, compressed.

## UNAS Pro (UniFi OS)

The Usage steps above assume a general Linux NAS. A **Ubiquiti UNAS Pro** runs
UniFi OS, which is more restrictive, and it is the environment this project was
built and tested against. The differences matter:

- **You must authenticate as `root`.** UniFi OS locks sshd to
  `AllowGroups root` (verify with `sudo sshd -T | grep -i allowgroups`), so a
  dedicated `useradd` user — as in Usage step **a** — simply cannot log in and
  you'll get `unable to authenticate, attempted methods [none publickey]` no
  matter how correct the key is. Skip step **a** and set `unas_user: root`.
  Custom users and manual sshd edits also tend not to survive firmware updates,
  so fighting this isn't worth it.

- **Add the key to root, pinned to the Wings node.** `/root/.ssh` may not exist
  yet on the NAS:
  ```bash
  mkdir -p /root/.ssh && chmod 700 /root/.ssh
  echo 'from="<wings-ip>" ssh-ed25519 AAAA... ptero-backup-offload@<node>' \
      >> /root/.ssh/authorized_keys
  chmod 600 /root/.ssh/authorized_keys
  ```
  The `from="<wings-ip>"` restriction limits this root key to connections from
  the Wings node only. If the UNAS UI exposes an SSH-keys field, add it there
  too so it persists across firmware updates.

- **Write into a share's `.data` so backups show in the UI.** UniFi Drive stores
  each share's real files under
  `/volume/<pool-uuid>/.srv/.unifi-drive/<Share>/.data/`. Point
  `unas_remote_path` at a subfolder there — for example a `ptero-backups` folder
  inside the `Backups` share:
  ```yaml
  unas_remote_path: /volume/<pool-uuid>/.srv/.unifi-drive/Backups/.data/ptero-backups
  ```
  Files written here appear in the UniFi Drive UI. Writing *outside* `.data`
  (e.g. straight into the share directory) puts files where the Drive indexer
  won't show them and may clean them up — avoid that. Find `<pool-uuid>` with:
  ```bash
  df -h | grep -vE 'tmpfs|overlay|devtmpfs'    # the big /volume/<uuid> mount
  ```
  Do **not** use a path under `root`'s home (`/root/...`); that's the small,
  possibly non-persistent system partition, not the data pool.

## Troubleshooting

**Host key changed / "REMOTE HOST IDENTIFICATION HAS CHANGED".**
rclone will refuse to connect if the NAS's host key no longer matches what was
pinned. If you **reinstalled or replaced the NAS** (or regenerated its host
keys), this is expected — re-run the playbook to re-scan and re-pin the new key.
If you did **not** change anything on the NAS, treat it as suspicious (possible
man-in-the-middle) and investigate before clearing the old key.

**Permission denied / `unable to authenticate, attempted methods [none publickey]`.**
First rule out that the **user is allowed to log in at all** — on UNAS Pro,
sshd's `AllowGroups root` rejects any non-root user before the key is even
considered (see [UNAS Pro](#unas-pro-unifi-os)); the fix there is
`unas_user: root`. Otherwise it's key authorization or destination permissions.
Check, in order: the exact public key from step **d** is present in the SFTP
user's `authorized_keys` on **one line** (paste-wrapping breaks it); that file is
mode `600` and its `.ssh` directory is `700` and owned by that user; and the user
can actually write to `unas_remote_path`. Test the raw path quickly with:

```bash
rclone lsd unas:<unas_remote_path>
```

**EPEL unavailable (air-gapped or internal mirror).**
rclone is installed from EPEL, so a node with no route to the public mirrors will
fail at the package step. Point the node at your internal EPEL mirror (or provide
the `rclone` RPM another way) before running, so that `dnf install rclone`
succeeds. The rest of the playbook makes no further outbound calls.

**Backups appear on the NAS with UUID filenames.**
This is expected. Wings names each backup archive by its internal UUID (e.g.
`a1b2c3d4-….tar.gz`), and `rclone copy` preserves those names verbatim — the
offload has no knowledge of which server or which friendly backup name a UUID
maps to. If you need human-readable names, that mapping lives in the Panel
database and would have to be resolved via the Panel API. Enriching the offload
with Panel API lookups (to sort or rename archives per-server) is noted as
possible **future work**; today the NAS holds a faithful, UUID-named mirror of
what Wings produced.
