# Docker Learning Progress

> Living tracker for the Docker learning path.
> A topic is marked `completed` only when you paste successful command output **and** correctly answer the checkpoint question.

## Status legend

| Status | Meaning |
|--------|---------|
| `not_started` | Not begun |
| `in_progress` | Currently studying |
| `needs_output` | Waiting for your command output |
| `completed` | Demonstrated with output + understanding |

---

## Current focus

| Field | Value |
|-------|-------|
| **Active assignment** | Assignment 01 — Foundation |
| **Active step** | Step 3 — Essential Linux commands |
| **Mode** | EXPLAIN + IMPLEMENT |
| **Next action** | From Ubuntu home (`cd ~`), run the Step 3 command block and paste full output |

---

## Assignment 01 — Foundation

| Step | Topic | Status |
|------|-------|--------|
| 1 | Inspect Windows and WSL configuration | `completed` |
| 2 | Install Ubuntu 24.04 LTS | `completed` |
| 3 | Essential Linux commands | `needs_output` |
| 4 | Prepare Ubuntu for Docker Engine | `not_started` |
| 5 | Install Docker Engine | `not_started` |
| 6 | Verify Docker service and version | `not_started` |
| 7 | Run first Hello World container | `not_started` |
| 8 | Checkpoint quiz | `not_started` |

### Step 1 findings (verified)

| Check | Result |
|-------|--------|
| WSL version | 2.6.3.0 |
| Kernel | 6.6.87.2-1 |
| Default WSL version | 2 |
| WSL1 | Not supported on this machine config (OK — we use WSL 2) |
| Installed distros | **None** (at time of Step 1) |
| Ubuntu-24.04 online | Available |
| Windows build (from `wsl --version`) | 10.0.26200.9974 (Windows 11 family) |
| `systeminfo` filtered | Empty — Japanese locale labels do not match English `findstr` strings |

### Step 2 findings (verified)

| Check | Result |
|-------|--------|
| Distro | Ubuntu 24.04.5 LTS (`noble`) |
| Kernel | `6.6.87.2-microsoft-standard-WSL2` |
| Linux user | `shrestha` (non-root) |
| Hostname | `ASUSvivo17` |
| First shell cwd | `/mnt/c/WINDOWS/System32` (Windows mount — not Linux home) |
| Reboot required | No (install completed in-session) |

### Topics covered in Assignment 01

| Topic area | Items | Status |
|------------|-------|--------|
| WSL / Linux fundamentals | Windows↔WSL architecture, WSL 2 internals, Ubuntu install, filesystem, basic commands, users/permissions, sudo, apt, processes, env vars, networking basics | `in_progress` |
| Docker fundamentals (intro) | What Docker is, Engine/CLI/daemon, images vs containers, first pull/run | `not_started` |
| Docker implementation (start) | Official Engine install on Ubuntu 24.04, service verify, hello-world | `not_started` |

---

## Commands learned

| Command | Where | Purpose | Status |
|---------|-------|---------|--------|
| `wsl --version` | PowerShell | Show WSL client/kernel versions | practiced |
| `wsl --status` | PowerShell | Default distro and WSL version | practiced |
| `wsl --list --verbose` (`wsl -l -v`) | PowerShell | Installed distros and state | practiced |
| `wsl --list --online` | PowerShell | Distros available to install | practiced |
| `systeminfo` (English findstr) | PowerShell | Confirm Windows OS identity | practiced — failed on JA locale |
| `wsl --install -d Ubuntu-24.04` | PowerShell | Install Ubuntu 24.04 | practiced |
| `wsl -d Ubuntu-24.04` | PowerShell | Launch Ubuntu | practiced |
| `cat /etc/os-release` | Ubuntu | Show distro identity | practiced |
| `uname -a` | Ubuntu | Kernel / arch | practiced |
| `whoami` / `pwd` | Ubuntu | Current user / directory | practiced |

*(More commands added as each step is completed.)*

---

## Practical implementations

| Lab | Description | Result |
|-----|-------------|--------|
| A01-S1 | Inspect WSL / Windows (no installs) | Success — clean slate, Ubuntu-24.04 available |
| A01-S2 | Install Ubuntu 24.04 LTS + verify | Success — user `shrestha`, noble 24.04.5 |

---

## Errors encountered and troubleshooting knowledge

| Error / symptom | Root cause | Fix | Lesson |
|-----------------|------------|-----|--------|
| `systeminfo \| findstr /B /C:"OS Name" ...` returned blank | Windows UI language is Japanese; `systeminfo` labels are not English | Use `wsl --version` Windows line, or Japanese labels / unfiltered `systeminfo` | Account for locale when scraping output |
| `\\wsl$\Ubuntu-24.04\` → `command not found` in bash | Windows UNC/path syntax is not a Linux command | Use Linux paths (`cd ~`, `ls /home/shrestha`) or browse `\\wsl$\Ubuntu-24.04\` from **Windows Explorer / PowerShell** | Shell language must match the environment |
| Prompt starts in `/mnt/c/WINDOWS/System32` | WSL inherited the Windows working directory from PowerShell | `cd ~` to go to Linux home (`/home/shrestha`) | Prefer Linux filesystem for Docker project work |

---

## Remaining topics (locked until Assignment 01 complete)

### Later assignments (overview)

- Assignment 02 — Nginx container + access from Windows browser
- Assignment 03 — Images, lifecycle, Dockerfile, ports
- Assignment 04 — Networks, multi-container connectivity
- Assignment 05 — Volumes, bind mounts, environment variables
- Assignment 06 — Docker Compose
- Assignment 07 — PostgreSQL in Docker + external access
- Assignment 08 — Spring Boot + PostgreSQL + Nginx stack
- Assignment 09 — Advanced: multi-stage builds, optimization, logs, inspect, resources, healthchecks, restart policies
- Assignment 10 — Security, non-root, cleanup, backup/recovery, production practices

### Curriculum areas still ahead

- Full Docker networking / volumes / Compose deep dive
- Java / Spring Boot containerization
- Production troubleshooting playbook

See [docs/curriculum.md](docs/curriculum.md) for the full roadmap.

---

## Next assignment

**Assignment 01, Step 3 — Essential Linux commands.**

Do not install Docker until Step 3 is verified and Step 4 is unlocked in chat.
