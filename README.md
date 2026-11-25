# dockerTest — Docker learning path

Hands-on path to install, configure, manage, and troubleshoot Docker in a professional-style local setup:

**Windows 11 → WSL 2 → Ubuntu 24.04 → Docker Engine → Docker Compose → (later) Spring Boot + PostgreSQL + Nginx**

This repository holds the curriculum and your progress tracker. You run all installs on **your** Windows/WSL machine. The mentor reviews your pasted command output before unlocking the next step.

Prefer **Docker Engine inside Ubuntu on WSL 2**. Do not install Docker Desktop unless your company specifically requires it.

---

## Start here

1. Read [docs/architecture.md](docs/architecture.md) — how the stack fits together.
2. Open [docs/assignment-01.md](docs/assignment-01.md) — **Assignment 01 only** (gated steps).
3. Track status in [LEARNING_PROGRESS.md](LEARNING_PROGRESS.md).
4. Full roadmap: [docs/curriculum.md](docs/curriculum.md).
5. Command reference: [docs/cheatsheets/linux-essentials.md](docs/cheatsheets/linux-essentials.md).

**Right now:** complete Assignment 01 Step 1 (inspect WSL — no installs). Paste PowerShell output in chat and wait for verification.

---

## Learning modes

Type in chat:

| Mode | Use for |
|------|---------|
| `EXPLAIN` | Concept only |
| `IMPLEMENT` | Guided lab |
| `DEBUG` | Error root cause |
| `QUIZ` | Check understanding |
| `REVIEW` | Review your configs |
| `NEXT` | Advance after verification |

---

## Teaching rules

- Concepts before commands; approval before environment changes.
- One practical task at a time; wait for output.
- No destructive cleanup without explicit approval.
- Topics marked complete only after demonstrated understanding.

---

## Capstone (later)

After fundamentals, build gradually:

- Spring Boot application
- PostgreSQL
- Nginx

…orchestrated with Docker Compose on Docker Engine under Ubuntu 24.04 / WSL 2.
