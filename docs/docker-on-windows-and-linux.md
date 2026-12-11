# Run the same app on Windows Docker and Linux Docker

Earlier same-PC test (`~/dockerTest` vs `~/dockerTest-pcb`) only proved the **Git + Compose recipe**.
It did **not** prove two different Docker installs.

This guide is the real **two-environment** path:

| Environment | Where Docker runs | How you talk to it |
|-------------|-------------------|--------------------|
| **Linux** | Docker Engine inside Ubuntu (WSL 2) | Ubuntu terminal: `sudo docker ...` |
| **Windows** | Docker Desktop on Windows | PowerShell: `docker ...` |

Both can run the same Linux container image (`nginx:1.27-alpine`) for this lab.

---

## Important architecture note

- Your portable demo uses a **Linux container image**.
- On Windows, Docker Desktop usually runs Linux containers through a **WSL 2 backend**.
- So “Windows Docker” here means: **Docker Desktop managed from Windows**, not a second Git folder in Ubuntu.
- “Windows containers” (Hyper-V isolation / Windows base images) are a different mode and are **not** used for this Nginx Alpine demo.

```
Environment L (Linux):
  Windows 11
    └── WSL Ubuntu
          └── Docker Engine (dockerd)
                └── portable-demo (nginx)

Environment W (Windows):
  Windows 11
    └── Docker Desktop
          └── (WSL2 backend for Linux containers)
                └── portable-demo (nginx)
```

Do **not** run both Docker Engine (apt) and Docker Desktop against the same WSL distro at the same time unless you know how they are separated. Prefer **one active Docker** while testing each environment.

---

## Environment L — Docker on Linux (you already did this)

### Goal

Docker Engine lives in Ubuntu. Commands run in bash.

### Setup (if not done)

Follow [assignment-01.md](assignment-01.md) / [ja/pc-setup-checklist.md](ja/pc-setup-checklist.md):

1. WSL 2 + Ubuntu 24.04  
2. Install Docker Engine (`docker-ce`, Compose plugin)  
3. Verify:

```bash
sudo docker version
sudo docker compose version
sudo docker run hello-world
```

### Run portable-demo on Linux

```bash
cd ~/dockerTest/labs/portable-demo
cat docker-compose.yml
sudo docker compose down
sudo docker compose up -d
sudo docker compose ps
curl -I http://127.0.0.1:8080
```

Browser (Windows): `http://localhost:8080` or `http://<WSL-IP>:8080`

### Record

Paste:

- `sudo docker version` (Client + Server)
- `sudo docker compose ps`
- `curl -I http://127.0.0.1:8080`

Then stop before switching to Windows Docker:

```bash
sudo docker compose down
```

Optional (only if you will use Docker Desktop next and want to avoid engine conflict): stop the Linux daemon temporarily after approval:

```bash
sudo systemctl stop docker
```

---

## Environment W — Docker on Windows (Docker Desktop)

### Goal

Docker is installed as **Docker Desktop** on Windows. Commands run in **PowerShell**.

### Why this is a different environment

- Different product / install path (Desktop vs Engine apt packages)
- Different default CLI entry point (Windows `docker.exe`)
- Different service management (Desktop tray app / Windows services)

### Install (needs your explicit approval first)

1. Download Docker Desktop for Windows from the official Docker site.  
2. Install with **WSL 2 backend** enabled (recommended).  
3. Start Docker Desktop and wait until it says **Running**.  
4. In PowerShell:

```powershell
docker version
docker compose version
docker run hello-world
```

Expect both Client and Server sections in `docker version`.

> This course originally preferred Engine-in-WSL. Desktop is used here only because you asked for a real Windows-side Docker environment.

### Put the project where Windows Docker can use it

Option A (simple for Desktop): clone under your Windows user folder, then open PowerShell there.

```powershell
cd $HOME
# if not cloned yet:
# git clone https://github.com/shrestha-roshni-yubian/dockerTest.git
cd dockerTest\labs\portable-demo
Get-Content docker-compose.yml
```

Option B: use the existing Linux clone via `\\wsl$\Ubuntu-24.04\home\shrestha\dockerTest\...`  
(works, but bind mounts from `\\wsl$` can be slower/more confusing — prefer Option A for Desktop tests).

### Run portable-demo on Windows Docker

In PowerShell:

```powershell
cd $HOME\dockerTest\labs\portable-demo
docker compose down
docker compose up -d
docker compose ps
curl.exe -I http://127.0.0.1:8080
```

Browser: `http://localhost:8080`

### Record

Paste:

- `docker version`
- `docker compose ps`
- `curl.exe -I http://127.0.0.1:8080`

Stop when finished:

```powershell
docker compose down
```

---

## Comparison checklist (pass criteria)

| Check | Linux Engine (Ubuntu) | Windows Docker Desktop (PowerShell) |
|-------|------------------------|-------------------------------------|
| `docker version` shows Server | yes (`sudo docker version`) | yes (`docker version`) |
| Compose starts `portable-demo-web` | yes | yes |
| HTTP 200 on port 8080 | yes | yes |
| Same `docker-compose.yml` / image tag | `nginx:1.27-alpine` | `nginx:1.27-alpine` |

If both columns pass, you have verified the app on **two Docker environments**.

---

## Common conflicts / pitfalls

| Problem | Why | What to do |
|---------|-----|------------|
| Port 8080 already allocated | Other environment still running the lab | `compose down` on the active side first |
| `docker` works in Ubuntu but not PowerShell | Desktop not installed/running | Start Desktop, or stay on Engine-only path |
| Two different Docker contexts confusing | Engine and Desktop both present | Test one environment at a time; note which CLI you used |
| Localhost refused from Windows to WSL Engine | WSL localhost proxy issue | Use WSL IP, or use Desktop path for Windows test |
| Git password fails on private repo | GitHub needs PAT | Use Personal Access Token as password |

---

## Recommended test order

1. Finish / reconfirm **Environment L** (Linux Engine) — already mostly done.  
2. Reply: `approve docker desktop install` if you want Environment W.  
3. Install Desktop → run the same lab from PowerShell.  
4. Fill the comparison checklist above.  

Japanese short version: [ja/docker-on-windows-and-linux.md](ja/docker-on-windows-and-linux.md)
