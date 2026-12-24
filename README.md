# Linux Study Plan — Tasks 1 to 8

Repository tracking notes, commands, outputs, scripts, screenshots, and troubleshooting logs across all eight Linux tasks.

## Repository Structure

- `notes/` — Concept notes and command references per task
- `scripts/` — Bash scripts and systemd service files
- `outputs/` — Saved terminal and log command outputs
- `screenshots/` — Terminal and monitoring screenshots
- `README.md` — Study overview, task checklist, and progress log

## Progress Overview

| Task | Topic | Status | Key Deliverables |
| :--- | :--- | :--- | :--- |
| Task 1 | Installation & Environment | `[ ]` / `[x]` | Shell/PATH notes, `.bashrc` & `LS_COLORS` customization, `~/bin` setup |
| Task 2 | Filesystem & Navigation | `[ ]` / `[x]` | FHS map, `.log` search, top 5 largest files commands |
| Task 3 | Permissions & Ownership | `[ ]` / `[x]` | `chmod`/`chown`/`chgrp`/`umask` practice, shared/read-only dirs, permission fix |
| Task 4 | Text Processing | `[ ]` / `[x]` | Log searches, IP extraction, `grep`/`awk`/`sed`/`sort`/`uniq`/`cut`/`tr`/`wc` pipelines |
| Task 5 | Package Management & Processes | `[ ]` / `[x]` | `apt`/`dpkg`/`snap`, job/process control, `systemd` service unit |
| Task 6 | Networking & Connectivity | `[ ]` / `[x]` | IP/MAC/gateway/DNS/port checks, `ss`/`dig`/`traceroute`, IP vs. domain troubleshooting |
| Task 7 | Shell Scripting & Automation | `[ ]` / `[x]` | Automation scripts, CLI arguments, error handling, System Health Check script |
| Task 8 | System Monitoring, Logs & Automation | `[ ]` / `[x]` | `/var/log` & `journalctl` analysis, monitoring script, System Monitoring Report |

## Task Breakdown

### Task 1 – Installation & Environment
- Compared Linux, terminal, shell, console, Bash vs. Zsh, `PATH`, and environment variables (`echo $SHELL`, `echo $PATH`, `env`, `printenv`, `which bash`, `which zsh`).
- Customized `.bashrc` with aliases and `PS1` (optional Zsh/Starship).
- **Challenge:** Added `~/bin` to `PATH` and configured `LS_COLORS` / prompt styling (`.txt` white, directories blue, images violet, `.pdf`/`.docx` green).

### Task 2 – Filesystem & Navigation
- Studied the Filesystem Hierarchy Standard (FHS) and drew a filesystem map.
- Practiced `pwd`, `cd`, `ls`, and `tree`, located `.log` files, and found the five largest files.

### Task 3 – Permissions & Ownership
- Practiced `chmod`, `chown`, `chgrp`, and `umask`.
- Created shared and read-only directories, and broke and fixed script execution permissions.

### Task 4 – Text Processing
- Used `grep`, `awk`, `sed`, `sort`, `uniq`, `cut`, `tr`, and `wc` to search logs, extract IP addresses, and build multi-stage pipelines.

### Task 5 – Package Management & Processes
- Managed packages with `apt`, `dpkg`, and `snap`.
- Inspected and controlled processes (`ps`, `top`/`htop`, background jobs, stopping, pausing/resuming, `nice`/`renice`) and created a `systemd` service.

### Task 6 – Networking & Connectivity
- Covered IP address, MAC address, default gateway, DNS, ports, and TCP vs. UDP.
- Used `ip`, `hostname`, `ping`, `ss`, `curl`, `wget`, `dig`/`nslookup`, and `traceroute` to check interfaces, listening ports, DNS resolution, and downloads.
- **Challenge:** Debugged a site reachable by IP but not by domain name to isolate DNS vs. connectivity vs. server issues.

### Task 7 – Shell Scripting & Automation
- Built Bash scripts using `#!/bin/bash`, variables, user input, `if`/`case`, `for`/`while` loops, functions, exit statuses, CLI arguments, and error handling for system info, file existence, disk usage, running processes, directory backups, and timestamped logs.
- **Challenge:** Created a System Health Check script reporting hostname, current user, IP address, disk usage, memory usage, CPU info, running process count, and uptime with `PASS`/`FAIL` checks.

### Task 8 – System Monitoring, Logs & Automation
- Inspected `/var/log`, `journalctl` (by time, service, and priority), `df`, `du`, `free`, `uptime`, `vmstat`, and `dmesg` to spot errors, warnings, and a service failure.
- Created a system monitoring script and a full Linux System Monitoring Report covering CPU, memory, disk, top processes, recent errors, failed services, and overall health.

## Daily GitHub Workflow

At the end of each session, commit and push notes, scripts, command outputs, screenshots, troubleshooting notes, and `README.md` updates:

```bash
git add .
git commit -m "Day X: Add notes, scripts, and outputs for Task X"
git push origin main
