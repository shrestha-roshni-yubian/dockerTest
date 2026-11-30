# Assignment 01 — Foundation

**Goal:** Inspect WSL, install Ubuntu 24.04, learn essential Linux, install Docker Engine (official method), verify it, run `hello-world`.

**Rule:** Complete one step at a time. Paste output in chat. Do not skip ahead. Do not install anything until the mentor unlocks the next step after reviewing your output.

**Related reading:** [architecture.md](architecture.md) · [linux-essentials.md](cheatsheets/linux-essentials.md) · [LEARNING_PROGRESS.md](../LEARNING_PROGRESS.md)

---

## Step 1 — Inspect Windows and WSL (no installs)

### Concept

Before changing a machine, **inspect** it. You confirm WSL version, whether a distro already exists, and which Ubuntu builds Microsoft offers online.

### Why

Installing over an unknown state causes duplicate distros, wrong WSL versions, or wasted time debugging “Docker not found” when Ubuntu was never installed.

### Internals

`wsl.exe` talks to the Windows WSL service. `--list --verbose` reads registered distros and whether each is WSL 1 or 2. `--list --online` queries Microsoft’s distro catalog.

### Real-world example

IT asks: “Is WSL 2 enabled and do you already have Ubuntu?” These five commands answer that in under a minute.

### Commands explained (read before running)

| Command | What it does |
|---------|----------------|
| `wsl --version` | WSL client, kernel, and related component versions |
| `wsl --status` | Default distribution and default WSL version |
| `wsl --list --verbose` | Installed distros, STATE (Running/Stopped), VERSION (1 or 2) |
| `wsl --list --online` | Distros you can install (look for `Ubuntu-24.04`) |
| `systeminfo \| findstr ...` | Confirms Windows OS name/version/architecture |

### Practical task (IMPLEMENT)

1. Open **Windows PowerShell** (normal user is fine unless a command fails with access denied).
2. Run **exactly**:

```powershell
wsl --version
wsl --status
wsl --list --verbose
wsl --list --online
systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type"
```

3. Copy the **full** output and paste it in chat.

### Verification checklist (mentor)

- [ ] WSL reports version 2.x (you reported ~2.6.3.0)
- [ ] Default version is WSL 2 (or we plan to set it)
- [ ] We know if any distro is already installed
- [ ] `Ubuntu-24.04` appears in the online list (or equivalent name)
- [ ] OS is Windows 11 / x64 as expected

### Stop

**Do not install Ubuntu yet.** Wait for mentor confirmation.

### Checkpoint question

In one sentence: what is the difference between `wsl --list --verbose` and `wsl --list --online`?

---

## Step 2 — Install Ubuntu 24.04 LTS

> Unlock only after Step 1 is verified.

### Concept

A **WSL distro** is a Linux userspace (Ubuntu) registered with WSL 2’s kernel. Installing Ubuntu gives you a shell, `apt`, users, and a place to run Docker Engine.

### Why

Docker Engine’s supported install path for this course is **Linux**. Ubuntu 24.04 LTS (codename **noble**) is a stable, long-support base matching many workplace docs.

### Internals

`wsl --install -d Ubuntu-24.04` downloads the distro appx/rootfs, registers it, and starts first-boot user creation. Files live in a virtual disk (ext4.vhdx) managed by WSL—not as a dual-boot partition.

### Real-world example

Onboarding script: “Install Ubuntu-24.04 from WSL, create a non-root user, then follow Docker’s Ubuntu install guide.”

### Commands explained

| Command | What it does |
|---------|----------------|
| `wsl --install -d Ubuntu-24.04` | Installs/registers Ubuntu 24.04 (confirm name from Step 1 online list) |
| `cat /etc/os-release` | Shows distro name and version inside Linux |
| `uname -a` | Kernel name/version (WSL kernel) |
| `whoami` | Your Linux username |
| `pwd` | Current directory (usually `/home/<user>` after login) |

### Practical task

**Only after mentor approval**, in PowerShell:

```powershell
wsl --install -d Ubuntu-24.04
```

Complete the username/password prompts (password stays invisible while typing — normal). Then in the Ubuntu terminal:

```bash
cat /etc/os-release
uname -a
whoami
pwd
```

Paste all outputs in chat.

### Verification checklist

- [ ] `PRETTY_NAME` contains Ubuntu 24.04
- [ ] `uname` shows a Microsoft/WSL-style Linux kernel
- [ ] `whoami` is your non-root user (not forced to stay as root)
- [ ] You can open Ubuntu again with `wsl -d Ubuntu-24.04` or Start menu

### Checkpoint question

Where do your Ubuntu files “live” from Windows’ point of view (VM disk vs dual-boot partition)?

---

## Step 3 — Essential Linux (guided lab)

> Unlock only after Step 2 is verified.

### Concept

Linux is a multi-user OS with a single rooted filesystem tree (`/`), permissions, and tools you drive from a shell.

### Why

Every Docker command and log you see later assumes you can navigate Linux, read files, use `sudo` safely, and check processes/network.

### Internals (short)

- **Filesystem:** `/etc` config, `/home` users, `/var` variable data/logs, `/usr` programs, `/tmp` temporary.
- **Permissions:** owner/group/other + read/write/execute; `sudo` elevates for admin tasks with an audit trail.
- **apt:** talks to package repositories, resolves dependencies, installs `.deb` packages.
- **Processes:** kernel schedules PIDs; services may be managed by systemd.
- **Env vars:** key/value pairs inherited by child processes (`PATH`, etc.).
- **Networking:** interfaces (`eth0`, etc.), IPs, routing — containers later get their own network namespaces.

### Real-world example

“Docker won’t start” → check `systemctl status docker`, disk space under `/var/lib/docker`, and whether your user can reach the daemon socket.

### Practical task (one block — paste full output)

In Ubuntu, run:

```bash
pwd
ls -la /
ls -la ~
echo "USER=$USER HOME=$HOME SHELL=$SHELL"
echo "PATH=$PATH"
cat /etc/os-release | head -5
df -h /
ip -br addr
ps -p 1 -o pid,cmd
```

**Do not** run `apt upgrade` or install Docker until Step 4 is unlocked.

Optional practice (safe read-only): `man ls` or `ls --help` — no need to paste.

### Verification checklist

- [ ] You can explain what `/`, `/home`, and `/etc` are for
- [ ] Output shows your home and PATH
- [ ] `ip -br addr` shows at least one interface with an address
- [ ] PID 1 command noted (often `init` or `systemd` depending on WSL config)

### Checkpoint question

Why is `sudo apt-get update` safer as a first package step than randomly downloading an `.sh` installer from an unknown site?

---

## Step 4 — Prepare Ubuntu for Docker Engine

> Unlock only after Step 3 is verified. **Ask mentor approval before each change.**

### Concept

Docker publishes an **official apt repository**. You add Docker’s GPG key and repo for Ubuntu **noble**, then install packages with `apt` — same trust model as other system software.

### Why

Distro default packages may be older or named differently. Official docs keep Engine, CLI, containerd, Buildx, and Compose plugin aligned.

### Internals

1. Install small tools (`ca-certificates`, `curl`, etc.).
2. Store Docker’s signing key in `/etc/apt/keyrings`.
3. Add a `docker.list` apt source pointing at `download.docker.com` for `noble`.
4. `apt-get update` refreshes package indexes including Docker’s.

Source of truth: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

### Real-world example

Server provisioning: add vendor apt repo once, then `apt-get install` and unattended-upgrades policies.

### Practical task

Mentor will paste the **exact** current official commands after approving. Typical sequence (do **not** run until unlocked — names must match official docs at install time):

1. `sudo apt-get update`
2. Install prerequisites
3. Add Docker GPG key + repository for `noble`
4. `sudo apt-get update` again
5. Confirm packages are visible: `apt-cache policy docker-ce`

Paste every command’s output.

### Verification checklist

- [ ] `apt-cache policy docker-ce` shows a candidate from `download.docker.com`
- [ ] No Docker Desktop requirement introduced
- [ ] You understand what the GPG key protects you from

### Checkpoint question

What does the Docker apt GPG key protect against?

---

## Step 5 — Install Docker Engine packages

> Unlock only after Step 4 is verified.

### Concept

You install the engine stack as packages: daemon, CLI, container runtime, and plugins.

### Why

One install gives you production-like tooling: `docker` CLI, `dockerd`, Buildx, and Compose v2 plugin (`docker compose`).

### Package map

| Package | Role |
|---------|------|
| `docker-ce` | Docker Engine (daemon) |
| `docker-ce-cli` | `docker` command-line client |
| `containerd.io` | Container runtime used by Docker |
| `docker-buildx-plugin` | Advanced/efficient image builds |
| `docker-compose-plugin` | `docker compose` subcommand |

### Practical task (after approval)

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Confirm with `y` if prompted. Paste the end of the install log (success lines).

### Verification checklist

- [ ] Packages installed without fatal errors
- [ ] `docker` binary exists: `command -v docker`

### Checkpoint question

Which package provides the `dockerd` daemon vs the `docker` CLI?

---

## Step 6 — Verify Docker service and version

> Unlock only after Step 5 is verified.

### Concept

Installation puts files on disk; **verification** proves the daemon is running and the CLI can speak to it.

### Why

Many “Docker doesn’t work” cases are: daemon not started, socket permissions, or CLI/daemon API mismatch.

### Commands explained

| Command | What it does |
|---------|----------------|
| `sudo systemctl status docker` | Is the service active? |
| `sudo docker version` | Client and Server API/versions |
| `sudo docker info` | Daemon config, storage driver, runtime summary |

### Practical task

```bash
sudo systemctl status docker --no-pager
sudo docker version
sudo docker info
```

Paste outputs. If status is inactive, **stop** and switch to `DEBUG` mode in chat — do not force-start until explained.

Optional (only with approval): add your user to the `docker` group so you can drop `sudo` later:

```bash
sudo usermod -aG docker $USER
```

Then fully close the Ubuntu window and reopen (or `wsl --shutdown` from PowerShell, then start Ubuntu again) for group membership to apply.

### Verification checklist

- [ ] Service is `active (running)` (or mentor-approved equivalent on WSL)
- [ ] `docker version` shows both Client and Server sections
- [ ] `docker info` returns without connection errors

### Checkpoint question

Why might `docker version` show Client info but fail on Server without `sudo`?

---

## Step 7 — First Hello World container

> Unlock only after Step 6 is verified.

### Concept

`docker run hello-world` asks the daemon to **pull** an image (if missing), **create** a container, **start** it, print a message, and **exit**.

### Why

This is the smallest proof that registry access, image storage, and container execution work end-to-end.

### Internals

1. CLI → dockerd: “run hello-world”
2. dockerd pulls `hello-world` from Docker Hub (unless cached)
3. Image layers stored under Docker’s data root (often `/var/lib/docker`)
4. Container created with a thin writable layer
5. Process runs, prints, exits → container stops (still listed with `ps -a`)

### Practical task

```bash
sudo docker run hello-world
sudo docker ps -a
sudo docker images
```

Paste all three outputs.

### Verification checklist

- [ ] Message includes success text from the hello-world image
- [ ] `docker ps -a` shows an exited hello-world container
- [ ] `docker images` lists `hello-world`

### Checkpoint question

After the message prints, is the container still running? How do you know?

---

## Step 8 — Checkpoint quiz + progress update

> Unlock only after Step 7 is verified.

### QUIZ (answer in chat)

1. Describe the path: Windows browser/PowerShell → WSL 2 → Ubuntu → Docker Engine (one short paragraph).
2. What is the difference between an **image** and a **container**?
3. What is `dockerd`, and how does the CLI reach it?
4. Why do we prefer Docker Engine in Ubuntu WSL over jumping straight to Docker Desktop in this course?
5. Name one thing you should **not** do without approval (destructive example).

### After you pass

Mentor updates [LEARNING_PROGRESS.md](../LEARNING_PROGRESS.md):

- Assignment 01 steps → `completed`
- Commands learned table filled from your session
- Errors/troubleshooting logged if any
- **Next assignment** → Assignment 02 (Nginx + Windows browser)

Type `NEXT` only after quiz answers are reviewed.

---

## Troubleshooting quick reference (Assignment 01)

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| `wsl` not recognized | WSL not installed / PATH issue | Stop; paste error; mentor guides — do not random-fix |
| Install needs reboot | Windows feature enablement | Reboot when Windows asks; re-run inspect |
| Ubuntu stuck at password | Password hidden while typing | Type carefully, Enter; reset only with mentor |
| `apt` network errors | Proxy/firewall/DNS | `DEBUG` mode; company proxy may be required |
| `Cannot connect to the Docker daemon` | dockerd down or socket permissions | Check `systemctl status docker`; sudo vs docker group |
| `hello-world` pull fails | Registry/network/DNS/TLS | Paste full error; do not disable TLS security casually |

---

## Approval gates summary

| Step | You may proceed when |
|------|----------------------|
| 1 | Always (inspect only) |
| 2 | Mentor reviewed Step 1 output |
| 3 | Ubuntu verified |
| 4–5 | Mentor approved each install change |
| 6–7 | Packages installed cleanly |
| 8 | hello-world succeeded |
| Assignment 02 | Quiz passed + progress file updated |
