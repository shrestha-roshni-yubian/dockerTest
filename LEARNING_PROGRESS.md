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
| **Active assignment** | Goal B dual-environment **completed** (Linux Engine + Windows Docker Desktop) |
| **Active step** | Portability / dual-env track done |
| **Mode** | REVIEW + NEXT |
| **Next action** | Resume Assignment 01 quiz Q2–Q5 (unlocks Assignment 02) |

---

## Assignment 01 — Foundation

| Step | Topic | Status |
|------|-------|--------|
| 1 | Inspect Windows and WSL configuration | `completed` |
| 2 | Install Ubuntu 24.04 LTS | `completed` |
| 3 | Essential Linux commands | `completed` |
| 4 | Prepare Ubuntu for Docker Engine | `completed` |
| 5 | Install Docker Engine | `completed` |
| 6 | Verify Docker service and version | `completed` |
| 7 | Run first Hello World container | `completed` |
| 8 | Checkpoint quiz | `paused`（Q1 done; Q2–Q5 later） |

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

### Step 3 findings (verified)

| Check | Result |
|-------|--------|
| Checkpoint (apt vs random `.sh`) | **Passed** |
| Linux home | `/home/shrestha`, shell `/bin/bash` |
| Root filesystem (`ls -la /`) | Standard Ubuntu tree: `etc`, `home`, `var`, `usr`, `mnt`, `proc`, `sys`, … |
| `df -h /` | ~1007G WSL virtual disk, ~1.3G used |
| `ip -br addr` | `lo` + `eth0` UP (`172.20.19.205/20`) |
| PID 1 | `/sbin/init` |
| `PATH` | Linux bins + WSL interop appending many Windows `/mnt/c/...` paths |

### Step 4 findings (verified)

| Check | Result |
|-------|--------|
| Conflicting packages (`docker.io`, `containerd`, `runc`, …) | **None** |
| Architecture / codename | `amd64` / `noble` |
| Checkpoint (GPG key purpose) | **Passed** — package authenticity; detect tampering from unauthorized sources |
| Docker apt source | `/etc/apt/sources.list.d/docker.sources` → `download.docker.com` `noble/stable` |
| GPG key | `/etc/apt/keyrings/docker.asc` |
| `apt-cache policy docker-ce` | Candidate `5:29.10.1-1~ubuntu.24.04~noble` from Docker stable; Installed: none |
| Note | `ca-certificates` rehash warning during upgrade — non-blocking |

### Step 5 findings (verified)

| Check | Result |
|-------|--------|
| Checkpoint (`dockerd` vs CLI) | **Passed** — `docker-ce` = daemon; `docker-ce-cli` = client (spelling note: process name is `dockerd`, not “dockered”) |
| CLI version | `Docker version 29.10.1, build c48360f` (`docker --version`) |
| Install trigger line seen | `Processing triggers for libc-bin` (install finished) |

### Step 6 findings (verified)

| Check | Result |
|-------|--------|
| `systemctl status docker` | `active (running)`; `enabled`; Main PID `dockerd` (338); socket-triggered |
| Daemon proof | hello-world run + service status both confirm Engine is healthy |

### Step 7 findings (verified)

| Check | Result |
|-------|--------|
| `sudo docker run hello-world` | **Success** |
| `sudo docker ps -a` | Three `hello-world` containers, all `Exited (0)` (e.g. `nice_hofstadter`) |
| `sudo docker images` | `hello-world:latest` present (`1e4c05b897a7`) |
| Checkpoint (still running?) | **Passed** — exited successfully after print; Status `Exited (0)` |
| Checkpoint (sudo / socket) | **Passed with refinement** — access is via `/var/run/docker.sock` permissions (root/`docker` group), not “sudo = server” |

### Step 8 quiz (partial)

| Q | Status | Notes |
|---|--------|-------|
| 1 Architecture path | **Accepted** | Core idea correct; refined: WSL 2 = lightweight VM + Linux kernel; Ubuntu = distro userspace; Docker Engine (`dockerd`) runs inside Ubuntu and runs containers |
| 2 Image vs container | Pending |
| 3 dockerd + CLI path | Pending |
| 4 Why Engine-in-WSL | Pending |
| 5 Destructive without approval | Pending |

### Topics covered in Assignment 01

| Topic area | Items | Status |
|------------|-------|--------|
| WSL / Linux fundamentals | Windows↔WSL architecture, WSL 2 internals, Ubuntu install, filesystem, basic commands, users/permissions, sudo, apt, processes, env vars, networking basics | `in_progress` (SSH later) |
| Docker fundamentals (intro) | What Docker is, Engine/CLI/daemon, images vs containers, first pull/run | `in_progress` (quiz pending) |
| Docker implementation (start) | Official Engine install on Ubuntu 24.04, service verify, hello-world | `in_progress` (quiz pending) |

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
| `whoami` / `pwd` / `cd ~` | Ubuntu | User / directory navigation | practiced |
| `ls` / `ls -la` | Ubuntu | List files (flags belong with the command) | practiced |
| `echo $USER` / `$HOME` / `$PATH` | Ubuntu | Environment variables | practiced |
| `df -h /` | Ubuntu | Disk usage | practiced |
| `ip -br addr` | Ubuntu | Interface addresses | practiced |
| `ps -p 1 -o pid,cmd` | Ubuntu | Inspect PID 1 | practiced |
| `sudo apt update` | Ubuntu | Refresh package indexes | practiced |
| `sudo apt install ca-certificates curl` | Ubuntu | TLS + download tools for apt/key fetch | practiced |
| `curl` + apt keyrings / `docker.sources` | Ubuntu | Trust Docker’s official repository | practiced |
| `apt-cache policy docker-ce` | Ubuntu | Show install candidate and origin | practiced |
| `sudo apt install docker-ce ...` | Ubuntu | Install Engine + CLI + containerd + plugins | practiced |
| `docker --version` | Ubuntu | CLI-only version string (does not prove daemon is up) | practiced |
| `sudo docker run hello-world` | Ubuntu | End-to-end Engine test (pull + run + exit) | practiced |
| `sudo docker ps -a` | Ubuntu | List containers including stopped | practiced |
| `sudo docker images` | Ubuntu | List local images | practiced |
| `sudo systemctl status docker` | Ubuntu | Confirm daemon service state | practiced |

*(More commands added as each step is completed.)*

---

## Practical implementations

| Lab | Description | Result |
|-----|-------------|--------|
| A01-S1 | Inspect WSL / Windows (no installs) | Success — clean slate, Ubuntu-24.04 available |
| A01-S2 | Install Ubuntu 24.04 LTS + verify | Success — user `shrestha`, noble 24.04.5 |
| A01-S3 | Essential Linux lab | Success — filesystem, env, network, PID 1 |
| A01-S4A | Inspect for Docker conflicts / arch / codename | Success — clean amd64 noble, no Docker yet |
| A01-S4B | Add Docker official apt repo + GPG key | Success — `docker-ce` candidate from `download.docker.com` |
| A01-S5 | Install Docker Engine packages | Success — CLI reports 29.10.1 |
| A01-S6 | Verify `docker.service` | Success — `active (running)`, `dockerd` PID 338 |
| A01-S7 | Hello World + inspect | Success — 3 exited containers, image cached |

---

## Errors encountered and troubleshooting knowledge

| Error / symptom | Root cause | Fix | Lesson |
|-----------------|------------|-----|--------|
| `systeminfo \| findstr /B /C:"OS Name" ...` returned blank | Windows UI language is Japanese; `systeminfo` labels are not English | Use `wsl --version` Windows line, or Japanese labels / unfiltered `systeminfo` | Account for locale when scraping output |
| `\\wsl$\Ubuntu-24.04\` → `command not found` in bash | Windows UNC/path syntax is not a Linux command | Use Linux paths (`cd ~`, `ls /home/shrestha`) or browse `\\wsl$\Ubuntu-24.04\` from **Windows Explorer / PowerShell** | Shell language must match the environment |
| Prompt starts in `/mnt/c/WINDOWS/System32` | WSL inherited the Windows working directory from PowerShell | `cd ~` to go to Linux home (`/home/shrestha`) | Prefer Linux filesystem for Docker project work |
| `-la: command not found` | Typed flags without the `ls` command | Use `ls -la` (command first, then options) | Options are not commands |
| `echo ...` printed literal `...` | Ellipsis in the guide meant “fill in the real echo lines,” not to type three dots | Use the full `echo "USER=$USER ..."` lines | Copy the exact command, not the placeholder |
| `rehash: warning: skipping ca-certificates.crt...` during `ca-certificates` upgrade | Harmless message while refreshing the cert store | Usually ignore if apt finishes successfully | Not every warning is a failure |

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

## Side track — 別PCでも同じ環境

| Item | Status |
|------|--------|
| 日本語ドキュメント `docs/ja/` | 追加済み |
| ラボ `labs/portable-demo` | PC-A **completed** |
| Same-PC PC-B simulation | **completed / approved** (recipe only; not Windows-vs-Linux) |
| Full English walkthrough | [docs/from-zero-to-portable-demo.md](docs/from-zero-to-portable-demo.md) + screenshots |
| Excel logs | [Docker-learning-EN.xlsx](docs/spreadsheets/Docker-learning-EN.xlsx) (with checkpoint) / [Docker-learning-JA.xlsx](docs/spreadsheets/Docker-learning-JA.xlsx) (no checkpoint) |
| Windows vs Linux Docker methods | [docs/docker-on-windows-and-linux.md](docs/docker-on-windows-and-linux.md) / [docs/ja/docker-on-windows-and-linux.md](docs/ja/docker-on-windows-and-linux.md) |
| Linux Engine environment | **verified** (Goal B Check 1) |
| Windows Docker Desktop environment | **verified** (Goal B Check 2) |
| Assignment 01 Step 8 quiz | 保留中 |

### Goal B verification (2026-12-11 Asia/Tokyo)

| Side | Evidence |
|------|----------|
| Linux Engine | Ubuntu: `sudo docker compose up -d` → `curl -I http://127.0.0.1:8080` → `200` / `nginx/1.27.5` → `sudo docker compose down` → empty `sudo docker ps` |
| Windows Desktop | PowerShell: `docker compose up -d` → `docker ps` shows `portable-demo-web` / `nginx:1.27-alpine` → `curl.exe -I` → `200` / `nginx/1.27.5` → `docker compose down` → empty `docker ps` |
| Separation | Linux side stopped before Windows side started |
| Note | Ubuntu `docker ps` without sudo → permission denied on `/var/run/docker.sock` (expected for Engine) |

### PC-A verification (2026-12-07 Asia/Tokyo)

| Check | Result |
|-------|--------|
| Repo location | `~/dockerTest` (Linux home; cloned with HTTPS + PAT) |
| Compose | `Docker Compose version v5.8.0` |
| Image / bind | `nginx:1.27-alpine`, `./html` mounted `:ro`, host `8080` → container `80` |
| Listen | `0.0.0.0:8080` via `docker-proxy` |
| Ubuntu curl | `HTTP/1.1 200 OK` (`Server: nginx/1.27.5`) |
| Windows browser | `http://localhost:8080` → connection refused (−102) |
| Windows via WSL IP | `http://172.20.19.205:8080` → **portable-demo** page OK |
| Finding | Container healthy; Windows↔WSL localhost forwarding was broken; WSL eth IP works |

### Same-PC PC-B simulation (2026-12-08 Asia/Tokyo) — approved

| Check | Result |
|-------|--------|
| PC-B clone | `~/dockerTest-pcb` (second Git clone = “other PC” workspace) |
| PC-B curl | `HTTP/1.1 200 OK` (`nginx/1.27.5`, Content-Length 1557) at ~12:07 JST |
| Switch back | `sudo docker compose down` in pcb → `up -d` in `~/dockerTest` |
| Result | Container/network recreated from the same Compose recipe |

**Approved for learning:** two folders on one PC stand in for two PCs. What must travel is Git + Compose, not a running container.

**Limits of this simulation (honest):** same WSL, same Docker Engine, image may already be cached. A real second PC still needs WSL/Ubuntu/Docker install first.

**Note:** `wsl --shutdown` must be run in **Windows PowerShell**, not inside Ubuntu (`wsl` is not an apt package there).

**Lesson locked:** the portable unit is Git + pinned Compose recipe, not a running container.

---

## Next assignment

**Recommended:** resume Assignment 01 Step 8 quiz (Q2–Q5) to unlock Assignment 02.

**Optional:**
1. Repair Windows `localhost` from PowerShell: `wsl --shutdown`, then restart the lab.
2. Stop the lab: `sudo docker compose stop` in `~/dockerTest/labs/portable-demo`.
3. Later — real second PC using [docs/ja/pc-setup-checklist.md](docs/ja/pc-setup-checklist.md).

Do not remove the exited `hello-world` containers unless you explicitly approve cleanup later.
