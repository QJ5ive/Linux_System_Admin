# Enterprise Linux System Administration — Magnolia Ridge Services

**Status:** Planned

This lab simulates day-to-day Linux administration for a fictional company, Magnolia Ridge Services. The exercises cover organizing department files, managing employee accounts and access, checking system health, and resolving common support tickets.

## Lab environment

- **Platform:** Ubuntu Server VM with Bash, systemd, and a separate administrator account with sudo access
- **Company directory:** `/srv/magnolia-lab`
- **Test data:** Fictional employees and files. Take a VM snapshot before practicing account and directory removal.

## Department layout

| Department | Example paths relative to the company directory | Linux group |
| --- | --- | --- |
| IT | `it/runbooks/`, `it/archive/` | `lab_it` |
| HR | `hr/onboarding/` | `lab_hr` |
| Finance | `finance/reports/` | `lab_finance` |
| Operations | `operations/shift-notes/` | `lab_ops` |

## Phase 1 — Company foundation

### Lab exercises

### 1. Build the company directory

Create the department folders and sample documents. Copy IT's runbooks into a dated backup and move that backup into the archive. Run these commands on a fresh VM and keep the same Bash session for the later examples.

```bash
LAB=/srv/magnolia-lab
sudo mkdir -p "$LAB"/{it/{runbooks,archive},hr/onboarding,finance/reports,operations/shift-notes}

printf '%s\n' 'Check disk usage and recent service logs.' |
  sudo tee "$LAB/it/runbooks/daily-check.txt" >/dev/null
sudo touch "$LAB"/{hr/onboarding/checklist.txt,finance/reports/monthly.txt,operations/shift-notes/handoff.txt}

backup="runbooks-$(date +%F)"
sudo cp -a -- "$LAB/it/runbooks" "$LAB/it/$backup"
sudo mv -i -- "$LAB/it/$backup" "$LAB/it/archive/"
sudo diff -r -- "$LAB/it/runbooks" "$LAB/it/archive/$backup"
sudo find "$LAB" -maxdepth 4 -print
```

A successful copy produces no differences. The original stays under `it/runbooks/`, and the copied subdirectory appears under `it/archive/`.

### 2. Manage users, groups, and permissions

Create a group for each department. Onboard an IT employee and an HR employee, give the IT employee temporary Operations access, then revoke it.

```bash
sudo groupadd lab_it
sudo groupadd lab_hr
sudo groupadd lab_finance
sudo groupadd lab_ops

sudo useradd -m -s /bin/bash -g lab_it lab_maya
sudo useradd -m -s /bin/bash -g lab_hr lab_jordan
sudo passwd lab_maya

sudo usermod -c "Maya Reed - IT" -aG lab_ops lab_maya
id lab_maya
sudo gpasswd -d lab_maya lab_ops
id lab_maya
```

Assign each department directory to its group. Mode `2770` gives the owner and group access, blocks other users, and makes new entries inherit the parent directory's group. New file permissions still depend on the creator's umask.

```bash
sudo chown root:lab_it "$LAB/it"
sudo chown root:lab_hr "$LAB/hr"
sudo chown root:lab_finance "$LAB/finance"
sudo chown root:lab_ops "$LAB/operations"
sudo chmod 2770 "$LAB"/{it,hr,finance,operations}

sudo -u lab_maya -- cat "$LAB/it/runbooks/daily-check.txt"
sudo -u lab_jordan -- ls "$LAB/it"
```

The IT employee should be able to read the runbook. The HR employee should receive **Permission denied**. Open a fresh session after any group membership change before testing access.

### 3. Set up a system health command

Install a small Bash command that any lab user can run to see the hostname, uptime, disk usage, memory usage, and failed systemd units.

```bash
sudo tee /usr/local/bin/magnolia-health >/dev/null <<'SCRIPT'
#!/usr/bin/env bash
hostname
uptime
df -h /
free -h
systemctl --failed --no-pager
SCRIPT
sudo chmod 0755 /usr/local/bin/magnolia-health
command -v magnolia-health
magnolia-health
```

If a unit appears in the failed list, inspect it with `systemctl status UNIT` and `sudo journalctl -u UNIT -n 30 --no-pager`. Replace `UNIT` with the listed unit name.

## Troubleshooting tickets

| Ticket | Diagnose and resolve | Verify |
| --- | --- | --- |
| IT employee cannot open a runbook | Temporarily remove group access from the test file with `sudo chmod 600 "$LAB/it/runbooks/daily-check.txt"`. Check the user's groups with `id` and inspect each path component with `namei -l`. Set the file group with `sudo chgrp lab_it "$LAB/it/runbooks/daily-check.txt"` and restore group read access with `sudo chmod 640 "$LAB/it/runbooks/daily-check.txt"`. | Repeat the IT and HR access checks. Expect IT read access and HR denial. |
| Employee password needs to be locked | Check `sudo passwd -S lab_maya`, apply `sudo passwd -l lab_maya`, and check the status again. Use `sudo passwd -u lab_maya` when restoring password access. Password locking leaves existing sessions and other authentication methods, such as SSH keys, active. | Confirm the status reports `L` after locking and `P` after unlocking. Test password login from the VM console if available. |
| Departing employee needs to be removed | Confirm the account with `getent passwd lab_maya`, review active processes with `ps -u lab_maya`, and check for company files owned by the user with `sudo find "$LAB" -user lab_maya -print`. End any test sessions and transfer any files that should be retained. Run `sudo userdel lab_maya` to remove the account while keeping its home directory for review. Do this after the password-lock and access tickets. | `getent passwd lab_maya` should return no entry. Confirm any retained files are accessible to their new owner. |
| A non-empty directory needs to be deleted | Create `"$LAB/operations/delete-practice"` and put a disposable test file inside. Try `rmdir` to observe the non-empty error. Inspect the contents with `sudo ls -la -- "$LAB/operations/delete-practice"`, then remove the test file with `sudo rm -i --` and its exact path. Finish with `sudo rmdir -- "$LAB/operations/delete-practice"`. | Confirm the test directory is gone and `operations/shift-notes/` is still present. |

### IT employee can read runbooks but cannot add one

Run this after the users and groups exercise and before removing `lab_maya`. Use the same Bash session so `$LAB` is still set.

**Reproduce and diagnose:** Maya can read the existing runbook, but creating a file in `runbooks/` should return `Permission denied` on a fresh lab setup. Check Maya’s group and the permissions on each directory in the path.

```bash
LAB=/srv/magnolia-lab
probe="$LAB/it/runbooks/write-check-$(date +%s%N).txt"
sudo -u lab_maya -- cat "$LAB/it/runbooks/daily-check.txt"
sudo -u lab_maya -- touch -- "$probe"  # Expected: Permission denied
id lab_maya
sudo namei -l "$LAB/it/runbooks"
```

**Root cause:** The setup changes the group and permissions on `it/` after creating `runbooks/`. That change does not update the existing subdirectory. Reading a file and creating a file are separate checks: creating a file requires write and search permissions on its parent directory.

**Fix and verify:** Give `lab_it` write access to `runbooks/` without changing other folders or existing files. Repeat the write as Maya, check the new file’s owner and group, then confirm Jordan from HR still cannot create a file there.

```bash
sudo chgrp lab_it "$LAB/it/runbooks"
sudo chmod 2770 "$LAB/it/runbooks"
sudo -u lab_maya -- touch -- "$probe"
stat -c '%U:%G %n' -- "$probe"  # Expected owner:group: lab_maya:lab_it
sudo -u lab_jordan -- touch -- "${probe%.txt}-hr.txt"  # Expected: Permission denied
```

Save the actual before-and-after output for the README or a screenshot. Show Maya’s failed write, the newly created file owned by `lab_maya:lab_it`, and Jordan’s denied write.

## Documenting results

Record actual terminal output for each exercise as you complete it. For each troubleshooting ticket, capture the symptom, root cause, commands used, and verification result. Include examples of both allowed and denied access. Use fictional data in any screenshots or terminal output shared on GitHub.


## Progressive enterprise lab roadmap

All phases extend the same Ubuntu Server environment and company directory. Preserve the baseline and take a VM snapshot before each phase. Use a disposable employee for later lifecycle tests; if Maya was removed in Phase 1, do not assume her account still exists. All phases are planned until actual results are recorded.

| Week | Phase | Extension to existing environment | Validation target |
| --- | --- | --- | --- |
| 1 | Company foundation | Complete the exercises above | Department access, health command and support tickets verified |
| 2 | Advanced access management | Apply default ACLs, SGID and least-privilege sudo to department resources | Authorized writes succeed; cross-department access fails |
| 3 | Employee lifecycle | Script onboarding, transfers and offboarding using existing groups | Test employee receives and loses correct access |
| 4 | System and service management | Extend magnolia-health and manage systemd services | Service recovery and health checks verified |
| 5 | Linux networking | Configure SSH and diagnose IP and DNS connectivity | Authorized remote access and name resolution work |
| 6 | Storage management | Add a disposable virtual disk and LVM storage for company data | Persistent mounts and data integrity verified |
| 7 | Package and patch management | Establish Ubuntu APT maintenance and rollback procedures | Package versions and service health checked |
| 8 | Logging and incident response | Investigate access failures and service incidents | Root cause and recovery documented |
| 9 | Security hardening | Harden SSH, firewall and administrative access | Required access works; prohibited access fails |
| 10 | Bash automation and backups | Schedule backups and health checks | Restore sample data and verify integrity |
| 11 | Enterprise web server | Deploy an internal Nginx intranet | HTTP response and service recovery verified |
| 12 | Enterprise capstone | Audit and troubleshoot the complete environment | Access, services, storage, backups and security pass acceptance tests |

## Repository organization

```text
Enterprise-Linux-Administration/
├── README.md
├── labs/
│   ├── 01-company-foundation/
│   ├── 02-access-management/
│   ├── 03-employee-management/
│   ├── 04-system-services/
│   ├── 05-networking/
│   ├── 06-storage/
│   ├── 07-patch-management/
│   ├── 08-incident-response/
│   ├── 09-security-hardening/
│   ├── 10-automation-backups/
│   ├── 11-web-server/
│   └── 12-enterprise-capstone/
├── scripts/
├── configurations/
├── screenshots/
└── troubleshooting/
```

Create each phase folder as its weekly lab is delivered. Keep this README as the master overview and add detailed implementation records to each phase folder.

## Weekly documentation template

- Status: Planned / In progress / Completed
- Business scenario and objective
- Prerequisites and baseline snapshot
- Implementation commands and explanations
- Expected versus actual validation results
- Troubleshooting: symptom, diagnosis, root cause, fix and verification
- Rollback or recovery procedure
- Two or three screenshots of key results
- Skills demonstrated and lessons learned

Do not publish passwords, private keys or sensitive configuration. Mark tests as pending until performed. Future phases will receive detailed implementation instructions through the weekly Linux labs.
