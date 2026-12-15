# Scratch

A small collection of network automation scripts for common operations on Cisco Catalyst Center and F5 devices.

This repository is a personal scratch space for utilities that are quick to use, focused on specific operational tasks, and designed to be run directly from a shell.

## Setup

All scripts need Python 3.12 or newer (any patch release, e.g. Ubuntu 24.04's 3.12.3)
and the packages in `requirements.txt`; they exit with a clear message on older
Pythons. Set up a virtual environment in `venv/` (ignored by git):

```bash
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

Run the scripts with the venv's Python, e.g. `venv/bin/python f5_ucs_backup.py ...`,
or `source venv/bin/activate` first. On hosts where `python3` is older than 3.12
(RHEL 8's system Python is 3.6), create the venv with a newer interpreter,
e.g. `python3.12 -m venv venv`.

## Included scripts

- [`f5_ucs_backup.py`](#f5_ucs_backuppy): back up BIG-IP UCS archives and F5OS config databases
- [`catc_backup_cleanup.py`](#catc_backup_cleanuppy): delete old Catalyst Center backups

How each script gets its credentials is described in its section.

`cc_deploy_template.py` has moved to its own repo,
[durd/catc-deploy-template](https://github.com/durd/catc-deploy-template),
as `catc_deploy_template.py`.

### `f5_ucs_backup.py`
Backs up BIG-IP / TMOS UCS archives and F5OS config database snapshots using the device REST APIs.

Features:
- Supports both TMOS and F5OS devices
- Reads credentials from environment variables or prompts interactively
- Optionally encrypts TMOS UCS backups
- Keeps local and/or device-side backups based on retention settings
- Supports host lists from CLI arguments or a file
- Works with certificate verification override via `--insecure`

Example:

```bash
./f5_ucs_backup.py bigip01 f5os:rseries01 -o /backup/f5
./f5_ucs_backup.py -f hosts.txt -o /backup/f5 --encrypt -k 14 -d 1 --insecure
```

Required environment variables:

```bash
export F5_USER="myuser"
export F5_PASSWORD="mypassword"
export F5_UCS_PASSPHRASE="secret"   # only for --encrypt on TMOS
```

---

### `catc_backup_cleanup.py`
Deletes old Catalyst Center backup artifacts.

This script supports two modes:

1. `storage` mode
   - Runs directly against the NFS/SFTP backup share
   - Deletes backup-id folders older than a configured number of days
   - Useful when the physical appliance does not expose a delete API

2. `api` mode
   - Uses the Catalyst Center REST API to identify and delete old backups
   - Best for deployments where the backup API is available

Examples:

```bash
./catc_backup_cleanup.py storage \
  --backup-root /mnt/backup-share \
  --days 30 \
  --apply

./catc_backup_cleanup.py api \
  --host https://catc.example.com \
  --username admin \
  --days 30 \
  --apply
```

---

## Repository structure

```text
.
├── catc_backup_cleanup.py
├── f5_ucs_backup.py
├── requirements.txt
├── AGENTS.md
└── README.md
```

## Notes

- These scripts are intentionally lightweight and operationally focused.
- They assume direct access to target systems and standard Linux/macOS shell execution.

## License

No explicit license has been set for this repository.
