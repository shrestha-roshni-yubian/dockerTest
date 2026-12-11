# From zero to portable demo (start-to-finish guide)

This document is a **reproducible walkthrough** based on a real learner setup on Windows 11.
It explains how to go from a fresh PC to running the same Nginx demo on “PC-A” and a simulated “PC-B”, including the **Git repository** steps.

Audience: anyone who wants to understand *and* repeat this path.

Reference machine used in this history:

| Item | Value |
|------|-------|
| Host | `ASUSvivo17` (Windows 11, Japanese UI) |
| Windows build | `10.0.26200.9974` |
| WSL | `2.6.3.0`, kernel `6.6.87.2-microsoft-standard-WSL2` |
| Distro | Ubuntu 24.04.5 LTS (`noble`) |
| Linux user | `shrestha` |
| Docker Engine | `29.10.1` |
| Compose | `v5.8.0` |
| Repo | `https://github.com/shrestha-roshni-yubian/dockerTest` (private) |

Related docs:

- Japanese short track: [docs/ja/README.md](ja/README.md)
- Architecture: [architecture.md](architecture.md)
- Assignment 01 detail: [assignment-01.md](assignment-01.md)
- Progress log: [LEARNING_PROGRESS.md](../LEARNING_PROGRESS.md)
- Lab: [labs/portable-demo/README.ja.md](../labs/portable-demo/README.ja.md)
- Excel logs: [spreadsheets/Docker-learning-EN.xlsx](spreadsheets/Docker-learning-EN.xlsx) (includes `checkpoint`) / [spreadsheets/Docker-learning-JA.xlsx](spreadsheets/Docker-learning-JA.xlsx) (no checkpoint)

---

## 0. What we are building

```
Windows 11
  └── WSL 2 (lightweight VM + real Linux kernel)
        └── Ubuntu 24.04 userspace
              └── Docker Engine (dockerd + CLI + containerd)
                    └── docker compose
                          └── nginx:1.27-alpine  (port 8080 → 80)
                                └── ./html bind-mounted read-only
```

**Core lesson:** what moves between PCs is the **recipe** (Git repo + pinned image tags + Compose file), not a running container.

---

## 1. Prepare Windows and WSL 2

Run in **PowerShell** (not Ubuntu):

```powershell
wsl --version
wsl --status
wsl --list --verbose
wsl --list --online
```

Expected ideas:

- WSL 2.x is available
- Default version is 2
- Ubuntu 24.04 is available online

### Install Ubuntu 24.04

```powershell
wsl --install -d Ubuntu-24.04
```

Create your Linux username/password when prompted, then open Ubuntu:

```powershell
wsl -d Ubuntu-24.04
```

### Common first-shell trap

The first Ubuntu shell may open in:

```text
/mnt/c/WINDOWS/System32
```

That is a **Windows** folder seen from Linux. Always move to Linux home:

```bash
cd ~
pwd
# expect: /home/<your-user>
```

| Path | Meaning |
|------|---------|
| `/home/...` or `~` | Linux disk (WSL `.vhdx`) |
| `/mnt/c/...` | Windows `C:` from Linux |
| `\\wsl$\Ubuntu-24.04\...` | Windows Explorer/PowerShell path into Linux (not a bash path) |

Verify Ubuntu:

```bash
cat /etc/os-release
uname -a
whoami
```

Verified example from history:

- Distro: Ubuntu 24.04.5 LTS (`noble`)
- Kernel: `6.6.87.2-microsoft-standard-WSL2`
- User: `shrestha`

---

## 2. Linux essentials (before Docker)

Practice these in Ubuntu:

```bash
ls -la ~
ls -la /
df -h /
ip -br addr
ps -p 1 -o pid,cmd
echo "USER=$USER HOME=$HOME"
```

Notes from real mistakes in this history:

- Flags need a command: use `ls -la`, not `-la` alone
- Do not paste placeholder text like `echo ...`
- Prefer `apt` packages from trusted repos over random install scripts

---

## 3. Install Docker Engine (not Docker Desktop)

This path installs **Docker Engine inside Ubuntu**. Docker Desktop is not required.

### 3.1 Prerequisites and official apt repo

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the Docker apt source (Ubuntu 24.04 / `noble`):

```bash
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<'EOF'
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
apt-cache policy docker-ce
```

Why the GPG key / `Signed-By` line matters: apt can verify packages come from Docker’s trusted repository and detect tampering.

Verified candidate from history:

- `docker-ce` candidate `5:29.10.1-1~ubuntu.24.04~noble`

### 3.2 Install packages

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Roles:

| Package | Role |
|---------|------|
| `docker-ce` | Daemon (`dockerd`) |
| `docker-ce-cli` | Client (`docker` command) |
| `containerd.io` | Container runtime |
| `docker-buildx-plugin` | Advanced builds |
| `docker-compose-plugin` | `docker compose` (v2 plugin) |

### 3.3 Verify Engine

```bash
docker --version
sudo systemctl status docker
sudo docker run hello-world
sudo docker ps -a
sudo docker images
```

Verified results from history:

- `Docker version 29.10.1, build c48360f`
- `docker.service` active (running)
- `hello-world` pulled and exited successfully (`Exited (0)`)
- Access to the API uses `/var/run/docker.sock` (root or `docker` group). `sudo` elevates access; it does not “create” the server.

Also confirm Compose:

```bash
sudo docker compose version
# verified: Docker Compose version v5.8.0
```

---

## 4. Git repository process (clone this project)

The demo lives in Git. Each PC (or each simulated PC folder) clones the same repo.

### 4.1 Why Git asked for a password — and why the password failed

This repository is **private**. GitHub no longer accepts your normal GitHub account password for `git clone` over HTTPS.

Error seen in history:

```text
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed
```

### 4.2 Create a Personal Access Token (PAT)

In a browser (while logged into GitHub):

1. Open https://github.com/settings/tokens
2. Generate new token (classic)
3. Enable scope **`repo`**
4. Copy the token once (`ghp_...`)

Use the token as the **password** when Git prompts. Never paste the token into chat or commit it.

### 4.3 Clone into Linux home (recommended)

Stay in Ubuntu Linux home (not `/mnt/c/...`):

```bash
cd ~
git clone https://github.com/shrestha-roshni-yubian/dockerTest.git
cd ~/dockerTest
ls
ls labs/portable-demo
```

Expected lab contents:

```text
README.ja.md  docker-compose.yml  html
```

If clone fails partway and leaves an empty/broken folder:

```bash
cd ~
rm -rf dockerTest
# then clone again
```

### 4.4 Important: Windows clone ≠ Linux clone

Same physical PC, two filesystems:

| Clone location | Filesystem |
|----------------|------------|
| `C:\Users\...` (Windows) | NTFS |
| `/home/...` (Ubuntu) | WSL virtual disk |

They are separate folders. For Docker Engine in WSL, keep the repo under `~/dockerTest`.

### 4.5 Update an existing clone

```bash
cd ~/dockerTest
git pull
```

If Git says the destination already exists (example with PC-B folder):

```text
fatal: destination path 'dockerTest-pcb' already exists and is not an empty directory.
```

That means the folder is already there — `cd` into it instead of cloning again.

---

## 5. PC-A: run the portable demo

### 5.1 Read the recipe

```bash
cd ~/dockerTest/labs/portable-demo
cat docker-compose.yml
```

Key lines:

```yaml
services:
  web:
    image: nginx:1.27-alpine   # pinned tag (same version on every PC)
    container_name: portable-demo-web
    ports:
      - "8080:80"             # host 8080 → container 80
    volumes:
      - ./html:/usr/share/nginx/html:ro
    restart: unless-stopped
```

When was `nginx:1.27-alpine` “installed”?
It is **not** an apt package. Docker **pulls** it automatically on the first successful `docker compose up -d` for this lab.

### 5.2 Start

```bash
sudo docker compose up -d
sudo docker compose ps
curl -I http://127.0.0.1:8080
```

Expected curl headers (from history):

```text
HTTP/1.1 200 OK
Server: nginx/1.27.5
Content-Type: text/html
Content-Length: 1557
```

### 5.3 Browser access from Windows

If `http://localhost:8080` shows connection refused, check listening + WSL IP:

```bash
sudo ss -tlnp | grep 8080
hostname -I
```

Verified:

- Listen: `0.0.0.0:8080` via `docker-proxy` (healthy)
- WSL address used successfully: `172.20.19.205`

Open in Windows browser:

```text
http://172.20.19.205:8080
```

Success screenshot (PC-A):

![portable-demo page via WSL IP](images/portable-demo-browser-wsl-ip.png)

Optional localhost repair (run in **Windows PowerShell**, not inside Ubuntu):

```powershell
wsl --shutdown
```

Then reopen Ubuntu and `sudo docker compose up -d` again.  
(`wsl` inside Ubuntu is not the Windows command; apt’s `wsl` package is unrelated.)

---

## 6. PC-B: same computer simulation (approved)

A second physical PC is **not required** to learn the idea. On one PC, use a **second Git clone** as “PC-B”.

### 6.1 Create the second workspace

```bash
cd ~
git clone https://github.com/shrestha-roshni-yubian/dockerTest.git dockerTest-pcb
cd ~/dockerTest-pcb/labs/portable-demo
```

| Role | Folder |
|------|--------|
| PC-A | `~/dockerTest` |
| PC-B | `~/dockerTest-pcb` |

Because both use host port `8080` and container name `portable-demo-web`, run **one at a time**.

### 6.2 Start PC-B, then switch back to PC-A

```bash
# on PC-B folder
sudo docker compose up -d
curl -I http://127.0.0.1:8080

# tear down PC-B instance
sudo docker compose down

# on PC-A folder
cd ~/dockerTest/labs/portable-demo
sudo docker compose up -d
```

Verified PC-B curl (2026-12-08 ~12:07 JST): `HTTP/1.1 200 OK`, `nginx/1.27.5`, length `1557`.

Terminal evidence (PC-B down → PC-A up):

![PC-B compose down then PC-A compose up](images/portable-demo-pcb-to-pca-terminal.png)

### 6.3 What this proves / what it does not

Approved for learning:

- Same Compose recipe recreates the same web page from Git
- You did not copy a running container between “PCs”

Limits of same-PC simulation:

- Same WSL and same Docker Engine
- Image may already be cached (no second pull)
- A real second PC still needs WSL + Ubuntu + Docker Engine installed first ([pc-setup-checklist.md](ja/pc-setup-checklist.md))
- This is **not** Windows-Docker vs Linux-Docker. For that, see [docker-on-windows-and-linux.md](docker-on-windows-and-linux.md).

---

## 7. Stop or clean up (only with intent)

Stop containers but keep them:

```bash
cd ~/dockerTest/labs/portable-demo
sudo docker compose stop
```

Remove this lab’s containers/network (keeps Git files; may keep the image):

```bash
sudo docker compose down
```

Optional harder reset (forces next start to pull again) — only if you explicitly want it:

```bash
sudo docker rmi nginx:1.27-alpine
```

Do **not** delete exited `hello-world` containers unless cleanup is explicitly approved.

---

## 8. Troubleshooting table (from this history)

| Symptom | Cause | Fix |
|---------|-------|-----|
| `cd ~/projects/dockerTest` fails | Example path never created | Use `~/dockerTest` or clone first |
| `cd doclerTest` fails | Typo | `dockerTest` |
| Working in `System32` | Windows path via WSL | `cd ~` |
| Git password auth failed | GitHub blocks account passwords | Use PAT as password |
| `destination path ... already exists` | Folder already cloned | `cd` into it or `git pull` |
| Ubuntu `curl` 200 but browser localhost refused | WSL localhost forwarding broken | Use `http://<WSL-IP>:8080` or PowerShell `wsl --shutdown` |
| `wsl --shutdown` in Ubuntu → not found | Wrong shell | Run in Windows PowerShell |
| `approve ...` in bash → command not found | Approval belongs in chat, not terminal | Type commands only in bash |

---

## 9. Checklist for another person / another PC

1. Windows 11 with WSL 2 + Ubuntu 24.04  
2. Docker Engine + Compose working (`sudo docker run hello-world`)  
3. GitHub access to this private repo (PAT or SSH)  
4. `git clone` into Linux home  
5. `cd labs/portable-demo && sudo docker compose up -d`  
6. `curl -I http://127.0.0.1:8080` returns `200`  
7. Browser shows **portable-demo** (localhost or WSL IP)  

If those match, the environment was reproduced successfully.

---

## 10. Where status is recorded

Learner progress for this path is tracked in [LEARNING_PROGRESS.md](../LEARNING_PROGRESS.md):

- Assignment 01 Steps 1–7 completed  
- Step 8 quiz paused (Q1 done; Q2–Q5 pending)  
- Portability PC-A verified  
- Same-PC PC-B simulation approved  

Next recommended learning step after this guide: resume Assignment 01 quiz Q2–Q5, then Assignment 02.
