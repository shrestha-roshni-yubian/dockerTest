# Windows → WSL 2 → Ubuntu → Docker Engine

This document explains the architecture you are building for local Docker study.

---

## 1. The big picture (simple language)

Your company laptop runs **Windows 11**. Docker containers are designed for **Linux** (shared kernel, namespaces, cgroups). Instead of installing a full second PC or relying on Docker Desktop’s managed VM only, you use **WSL 2**: Windows runs a lightweight virtual machine with a real Linux kernel. Inside that VM you install **Ubuntu 24.04**, and inside Ubuntu you install **Docker Engine**.

```
Windows 11 (your apps, browser, PowerShell)
    │
    │  WSL service / Hyper-V lightweight VM
    ▼
WSL 2 (Linux kernel from Microsoft)
    │
    ▼
Ubuntu 24.04 (users, packages, filesystem, systemd/services)
    │
    ▼
Docker Engine (dockerd + CLI + containerd)
    │
    ├── Images (read-only templates, layered)
    └── Containers (running processes isolated from each other)
```

---

## 2. Why this stack is needed

| Without this | Problem |
|--------------|---------|
| Docker only on Windows (non-Linux containers) | Most server images (Nginx, Postgres, Java app servers) expect Linux |
| Full Hyper-V Ubuntu VM only | Heavier; weaker Windows↔Linux file/port integration for daily dev |
| Docker Desktop only | Fine for many companies, but this course prefers Engine-in-WSL so you learn Linux + daemon operations the way many servers work |
| No containers | “Works on my machine” differences across PCs |

**Goal:** Same Ubuntu + Docker Engine + Compose stack on any authorized PC, matching how many Linux servers run containers.

---

## 3. Internal architecture

### 3.1 Windows and WSL

- **WSL 1** translated Linux system calls to Windows (no real Linux kernel).
- **WSL 2** runs a real Linux kernel inside a lightweight utility VM (`vmcompute` / Hyper-V based).
- Distros (Ubuntu, etc.) are **filesystems + userspace** registered with WSL; they share the WSL 2 kernel.
- From PowerShell, `wsl` starts or attaches to that environment.

### 3.2 Ubuntu 24.04 inside WSL 2

- Your Linux username, home directory (`/home/...`), and packages live here.
- Package manager: `apt` (Debian/Ubuntu).
- Services: Docker installs `dockerd` managed typically via systemd (WSL recent versions support this; we verify on your machine).

### 3.3 Docker Engine pieces

| Component | Role |
|-----------|------|
| **docker CLI** | What you type (`docker run`, `docker ps`) |
| **dockerd** | Daemon: creates containers, pulls images, manages networks/volumes |
| **containerd** | Lower-level runtime manager used by the daemon |
| **runc** (via containerd) | Starts the actual container process with namespaces/cgroups |
| **image** | Immutable template (layers) |
| **container** | Writable layer + isolated process(es) created from an image |

**Request path:** CLI → (API socket, often `/var/run/docker.sock`) → dockerd → containerd → container process.

### 3.4 Isolation (preview)

Containers on the same Docker host share the **host Linux kernel** but get separate:

- Process ID namespace
- Network namespace
- Mount namespace
- User namespace (when configured)
- Resource limits via cgroups

They are not full VMs; that is why they start fast and stay lightweight.

### 3.5 Windows browser to a container (later lab)

When a container publishes a port (e.g. Nginx `:80` → host `:8080`), WSL 2 commonly makes that port reachable on Windows as `http://localhost:8080`. Assignment 02 verifies this; Assignment 01 only needs `hello-world` (no browser).

---

## 4. Real-world example

A developer joins a team whose README says:

> “Install Ubuntu 24.04 on WSL 2, install Docker Engine, run `docker compose up`.”

Every teammate gets the same Postgres version, same Nginx config, same app runtime — without installing Postgres/Java as native Windows services. Your learning path builds that capability step by step.

---

## 5. What we install vs what we skip

| Install | Skip (unless company requires) |
|---------|--------------------------------|
| Ubuntu 24.04 LTS via WSL | Random third-party Docker scripts of unknown origin |
| Docker Engine from [docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/) | Docker Desktop (default preference for this course: Engine in WSL) |
| Official apt repo + packages (`docker-ce`, CLI, containerd, buildx, compose plugin) | Destructive WSL unregister / disk wipe without approval |

---

## 6. Mental model checklist

After Assignment 01 you should be able to answer:

1. What runs on Windows vs inside the WSL VM?
2. What is the difference between an image and a container?
3. What process is the Docker daemon?
4. Why does `docker` often need `sudo` until your user is in the `docker` group?

Deep diagrams and labs continue in [assignment-01.md](assignment-01.md).
