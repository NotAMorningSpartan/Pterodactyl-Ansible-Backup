# ptero-backup-offload

An Ansible project that configures an AlmaLinux 9 Pterodactyl Wings node to
offload completed backups to a UNAS over SFTP using rclone, driven by a systemd
timer.

## Goal

A single, standalone Ansible playbook (`ptero-backup-offload.yml`) that sets up a
Pterodactyl Wings node to copy completed backups from
`/var/lib/pterodactyl/backups` to a UNAS over SFTP via rclone, on a systemd
timer.

## Constraints

- **One self-contained playbook file.** No roles, no `templates/` directory
  (inline file content is delivered via the `copy` module), and no collections
  beyond `ansible-core` builtins.
- Must be **idempotent** and safe to re-run.

## Design decisions (already made)

- **rclone SFTP remote** named `unas`, authenticated with a dedicated ed25519
  key. The host key is pinned via `known_hosts_file` — no blind trust of the
  server's key.
- **SFTP auth as `root` on UNAS Pro.** UniFi OS restricts sshd to
  `AllowGroups root`, so a dedicated low-privilege SFTP user cannot log in; the
  offload authenticates as `root`, with the key pinned to the Wings node via
  `from="<wings-ip>"` in the NAS's `authorized_keys`. A low-privilege user is
  preferred on a general Linux NAS but isn't possible on UNAS Pro. To appear in
  the UniFi Drive UI the destination must be an absolute path into a share's
  `.data` subdir.
- **`rclone copy`** (never `sync`, never delete on the destination) so the NAS is
  an archive that survives Panel-side backup rotation.
- **`--min-age 5m`** on the copy to skip tarballs that Wings is still writing.
- **Optional NAS-side retention** via `rclone delete --min-age <window>`,
  disabled when the retention var is an empty string.
- **systemd oneshot service + timer** (`OnCalendar`, `Persistent=true`,
  `RandomizedDelaySec`), not cron.
- **logrotate policy** for the rclone log file.
- The playbook **ends by printing the generated public key and next steps**,
  since adding the key to the UNAS user's `authorized_keys` is a manual step.

## Style

- Fully qualified module names (`ansible.builtin.*`).
- All tunables live in a `vars:` block at the top of the play.
- Comments explain the *why* for non-obvious flags.
