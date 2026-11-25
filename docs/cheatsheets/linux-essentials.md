# Linux essentials cheatsheet (Assignment 01)

Reference only. Prefer learning each command in context from [assignment-01.md](../assignment-01.md).

---

## Navigation and files

| Command | Meaning |
|---------|---------|
| `pwd` | Print working directory |
| `ls` | List files |
| `ls -la` | Long list, including hidden (`.` names) |
| `cd /path` | Change directory |
| `cd ~` or `cd` | Go to home directory |
| `cd ..` | Parent directory |
| `cat file` | Print file to terminal |
| `less file` | Scroll through a file (`q` to quit) |
| `head -n 5 file` | First 5 lines |
| `mkdir name` | Create directory |
| `cp src dst` | Copy |
| `mv src dst` | Move/rename |
| `rm file` | Delete file (**destructive** — ask before recursive `rm -rf`) |

---

## Filesystem map (mental model)

| Path | Typical role |
|------|----------------|
| `/` | Root of all paths |
| `/home/<user>` | Your files |
| `/etc` | System configuration |
| `/var` | Logs, caches, variable data (Docker data often under `/var/lib/docker`) |
| `/usr` | Installed programs and libraries |
| `/tmp` | Temporary files |
| `/opt` | Optional third-party software |

---

## Users, permissions, sudo

| Command | Meaning |
|---------|---------|
| `whoami` | Current username |
| `id` | User and group IDs |
| `sudo <command>` | Run command as root (after password), with logging |
| `ls -l` | See owner, group, mode bits (`rwx`) |
| `chmod` / `chown` | Change mode/owner (**explain before use**) |

**Practice rule:** Prefer `sudo` for single admin commands over staying logged in as root.

---

## Packages (apt)

| Command | Meaning |
|---------|---------|
| `sudo apt-get update` | Refresh package index (does not upgrade everything) |
| `sudo apt-get upgrade` | Upgrade installed packages (**only with approval**) |
| `sudo apt-get install pkg` | Install package(s) |
| `apt-cache policy pkg` | Show where a package would come from and versions |
| `command -v docker` | Show path to `docker` if installed |

---

## Processes and services

| Command | Meaning |
|---------|---------|
| `ps -p 1 -o pid,cmd` | What is PID 1? |
| `ps aux` | Snapshot of processes (busy output) |
| `top` / `htop` | Live process view (`q` quit); `htop` may need install |
| `systemctl status name` | Service status (e.g. `docker`) |
| `systemctl start/stop/restart name` | Control service (**approval for stop/restart on shared machines**) |

---

## Environment variables

| Command | Meaning |
|---------|---------|
| `echo $HOME` | Print one variable |
| `echo $PATH` | Executable search path |
| `export VAR=value` | Set for current shell and children |
| `env` | List environment |

---

## Networking (basics)

| Command | Meaning |
|---------|---------|
| `ip -br addr` | Brief interface addresses |
| `ip route` | Routing table |
| `ping -c 3 8.8.8.8` | Connectivity test (may be blocked by policy) |
| `curl -I https://example.com` | HTTP headers check (if `curl` installed) |

---

## WSL-related (from Windows PowerShell)

| Command | Meaning |
|---------|---------|
| `wsl --version` | WSL component versions |
| `wsl --status` | Default distro / WSL mode |
| `wsl --list --verbose` | Installed distros |
| `wsl --list --online` | Installable distros |
| `wsl -d Ubuntu-24.04` | Open a specific distro |
| `wsl --shutdown` | Stop the WSL VM (all distros) — use when restarting after group changes |

---

## Docker (introduced end of Assignment 01)

| Command | Meaning |
|---------|---------|
| `sudo docker version` | Client + server versions |
| `sudo docker info` | Daemon summary |
| `sudo docker run hello-world` | Pull/run test container |
| `sudo docker ps -a` | List containers (including stopped) |
| `sudo docker images` | List local images |

Compose plugin (installed with Engine packages; used in later assignments): `docker compose version`.

---

## Safety

- Do not run `rm -rf`, `wsl --unregister`, `docker system prune`, or volume deletes without explicit approval.
- Do not paste secrets (passwords, tokens) into chat or into this repo.
- Prefer official Docker documentation for install commands when versions change.
