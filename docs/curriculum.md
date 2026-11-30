# Docker Learning Curriculum

Gated roadmap from beginner Linux/WSL through a professional local Docker stack.

**Rule:** Do not unlock the next assignment until the current one is `completed` in [LEARNING_PROGRESS.md](../LEARNING_PROGRESS.md) (successful output + demonstrated understanding).

---

## Learning modes

Type one of these in chat at any time:

| Mode | What happens |
|------|----------------|
| `EXPLAIN` | Concept teaching only — no file or system changes |
| `IMPLEMENT` | Guided practical task — explain commands before you run them |
| `DEBUG` | Investigate an error and explain root cause |
| `QUIZ` | Check your understanding |
| `REVIEW` | Review Dockerfiles, Compose files, or your setup |
| `NEXT` | Advance only after the current topic is verified |

---

## Part A — WSL and Linux fundamentals

| Topic | Assignment | Status |
|-------|------------|--------|
| Windows and WSL architecture | 01 | active |
| WSL 2 internals | 01 | active |
| Ubuntu 24.04 installation | 01 | active |
| Linux filesystem | 01 | active |
| Basic Linux commands | 01 | active |
| Users and permissions | 01 | active |
| sudo and package management | 01 | active |
| Processes and services | 01 | active |
| Environment variables | 01 | active |
| Linux networking (basics) | 01 | active |
| SSH fundamentals | later | locked |

---

## Part B — Docker fundamentals

| Topic | Assignment | Status |
|-------|------------|--------|
| What Docker is / why it is needed | 01 | active (intro) |
| Docker architecture, Engine, CLI, daemon | 01 | active (intro) |
| Images, containers, lifecycle | 01–03 | partial in 01 |
| Container isolation | 03 | locked |
| Registries / Docker Hub | 03 | locked |
| Image layers | 03 | locked |
| Docker networking | 04 | locked |
| Volumes / bind mounts | 05 | locked |
| Environment variables in containers | 05 | locked |

---

## Part C — Docker implementation labs

| # | Lab | Assignment | Status |
|---|-----|------------|--------|
| 1 | Docker installation (Engine on Ubuntu 24.04) | 01 | active |
| 2 | Docker service verification | 01 | active |
| 3 | Docker version verification | 01 | active |
| 4 | First Hello World container | 01 | active |
| 5 | Run Nginx container | 02 | locked |
| 6 | Access Nginx from Windows browser | 02 | locked |
| 7 | Container lifecycle management | 03 | locked |
| 8 | Download and inspect images | 03 | locked |
| 9 | Build a custom Docker image | 03 | locked |
| 10 | Create and execute a Dockerfile | 03 | locked |
| 11 | Configure container ports | 03 | locked |
| 12 | Create Docker networks | 04 | locked |
| 13 | Connect multiple containers | 04 | locked |
| 14 | Create persistent volumes | 05 | locked |
| 15 | Understand bind mounts | 05 | locked |
| 16 | Configure environment variables | 05 | locked |
| 17 | Use Docker Compose | 06 | locked |
| 18 | Run PostgreSQL using Docker | 07 | locked |
| 19 | Connect to PostgreSQL from outside the container | 07 | locked |
| 20 | Troubleshoot Docker errors | ongoing | as needed |

---

## Part D — Practical advanced topics

| Topic | Assignment | Status |
|-------|------------|--------|
| Multi-stage Docker builds | 09 | locked |
| Docker image optimization | 09 | locked |
| Docker logs | 09 | locked |
| Docker inspection | 09 | locked |
| Resource management | 09 | locked |
| Container health checks | 09 | locked |
| Restart policies | 09 | locked |
| Docker security fundamentals | 10 | locked |
| Non-root containers | 10 | locked |
| Docker cleanup | 10 | locked |
| Container backup and recovery | 10 | locked |
| Docker production best practices | 10 | locked |

---

## Capstone project (gradual)

**Goal:** Local development environment:

```
Windows 11
  └── WSL 2
        └── Ubuntu 24.04
              └── Docker Engine
                    └── Docker Compose
                          ├── Spring Boot application
                          ├── PostgreSQL database
                          └── Nginx web server
```

**Build order (do not introduce all containers at once):**

1. Understand Ubuntu + Docker Engine alone (Assignment 01)
2. Run and reach Nginx from Windows (Assignment 02)
3. Build/run a simple custom app image (Assignment 03)
4. Network containers together (Assignment 04)
5. Persist data with volumes (Assignment 05)
6. Compose a multi-service file (Assignment 06)
7. Add PostgreSQL and connect from host/app (Assignment 07)
8. Integrate Spring Boot + Postgres + Nginx (Assignment 08)
9. Harden and optimize (Assignments 09–10)

---

## Assignment index

| ID | Title | Guide | Gate |
|----|-------|-------|------|
| 01 | Foundation: WSL, Linux, Docker Engine, hello-world | [assignment-01.md](assignment-01.md) | **ACTIVE** |
| 02 | Nginx + Windows browser access | *(created when 01 completes)* | locked |
| 03 | Images, Dockerfile, ports, lifecycle | — | locked |
| 04 | Networks and multi-container | — | locked |
| 05 | Volumes, bind mounts, env vars | — | locked |
| 06 | Docker Compose | — | locked |
| 07 | PostgreSQL in Docker | — | locked |
| 08 | Spring Boot + Postgres + Nginx | — | locked |
| 09 | Advanced operations | — | locked |
| 10 | Security and production practices | — | locked |

---

## Teaching rules (every topic)

1. Explain the concept in simple language.
2. Explain why it is needed.
3. Explain internal architecture.
4. Show a real-world example.
5. Explain commands before you execute them.
6. Give one practical task.
7. Wait for your output.
8. Verify success.
9. Explain errors and troubleshooting.
10. Ask questions to verify understanding.

**Environment policy:** Prefer Docker Engine inside Ubuntu on WSL 2. Do not install Docker Desktop unless there is a specific company reason. No destructive cleanup (`docker system prune`, volume deletes, distro unregister) without explicit approval.
