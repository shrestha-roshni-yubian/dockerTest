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
| **Active step** | Step 1 — Inspect Windows and WSL |
| **Mode** | EXPLAIN + IMPLEMENT |
| **Next action** | Run the PowerShell inspection commands in [docs/assignment-01.md](docs/assignment-01.md) and paste the full output in chat |

---

## Assignment 01 — Foundation

| Step | Topic | Status |
|------|-------|--------|
| 1 | Inspect Windows and WSL configuration | `needs_output` |
| 2 | Install Ubuntu 24.04 LTS | `not_started` |
| 3 | Essential Linux commands | `not_started` |
| 4 | Prepare Ubuntu for Docker Engine | `not_started` |
| 5 | Install Docker Engine | `not_started` |
| 6 | Verify Docker service and version | `not_started` |
| 7 | Run first Hello World container | `not_started` |
| 8 | Checkpoint quiz | `not_started` |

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
| `wsl --version` | PowerShell | Show WSL client/kernel versions | pending practice |
| `wsl --status` | PowerShell | Default distro and WSL version | pending practice |
| `wsl --list --verbose` | PowerShell | Installed distros and state | pending practice |
| `wsl --list --online` | PowerShell | Distros available to install | pending practice |
| `systeminfo` (filtered) | PowerShell | Confirm Windows OS identity | pending practice |

*(More commands added as each step is completed.)*

---

## Practical implementations

| Lab | Description | Result |
|-----|-------------|--------|
| — | None yet | — |

---

## Errors encountered and troubleshooting knowledge

| Error / symptom | Root cause | Fix | Lesson |
|-----------------|------------|-----|--------|
| — | — | — | — |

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

**Assignment 01, Step 1 only.**

Do not install Ubuntu or Docker until Step 1 output is reviewed and Step 2 is unlocked in chat.
