# dockerTest — Docker learning path

Hands-on path to install, configure, manage, and troubleshoot Docker in a professional-style local setup:

**Windows 11 → WSL 2 → Ubuntu 24.04 → Docker Engine → Docker Compose → (later) Spring Boot + PostgreSQL + Nginx**

Goal of this repo: **run the same containerized program on different PCs** with a reproducible setup.

Prefer **Docker Engine inside Ubuntu on WSL 2**. Do not install Docker Desktop unless your company specifically requires it.

---

## Start here (full walkthrough)

**[docs/from-zero-to-portable-demo.md](docs/from-zero-to-portable-demo.md)** — English start-to-finish guide with real commands, Git/PAT steps, troubleshooting, and screenshots from this learning history (WSL → Docker Engine → portable-demo PC-A / same-PC PC-B).

### Excel learning logs (Commands & Results)

| File | Contents |
|------|----------|
| [docs/spreadsheets/Docker-learning-EN.xlsx](docs/spreadsheets/Docker-learning-EN.xlsx) | English — `C&R`, **`Environment Diagram`**, `checkpoint`, `screenshot`, `notes` |
| [docs/spreadsheets/Docker-learning-JA.xlsx](docs/spreadsheets/Docker-learning-JA.xlsx) | Japanese — `コマンドと結果`, **`環境図`**, `スクリーンショットとメモ`, `メモ` (**no checkpoint**) |

### Two Docker environments (Windows vs Linux)

Same-folder tests are **not** Windows-vs-Linux. Use these guides for real dual-environment verification:

- English: [docs/docker-on-windows-and-linux.md](docs/docker-on-windows-and-linux.md)
- Japanese: [docs/ja/docker-on-windows-and-linux.md](docs/ja/docker-on-windows-and-linux.md)

---

## 別PCでも同じ環境（日本語・優先）

1. [docs/ja/README.md](docs/ja/README.md) — 目次  
2. [docs/ja/same-environment-across-pcs.md](docs/ja/same-environment-across-pcs.md) — 考え方  
3. [docs/ja/pc-setup-checklist.md](docs/ja/pc-setup-checklist.md) — 各PCの土台  
4. [docs/ja/migration-methods.md](docs/ja/migration-methods.md) — Git / save-load / レジストリ  
5. [labs/portable-demo/README.ja.md](labs/portable-demo/README.ja.md) — **今すぐ検証するデモ（Nginx :8080）**

---

## English curriculum (Assignment path)

1. [docs/from-zero-to-portable-demo.md](docs/from-zero-to-portable-demo.md) — **full walkthrough + screenshots**
2. [docs/architecture.md](docs/architecture.md)
3. [docs/assignment-01.md](docs/assignment-01.md)
4. [LEARNING_PROGRESS.md](LEARNING_PROGRESS.md)
5. [docs/curriculum.md](docs/curriculum.md)
6. [docs/cheatsheets/linux-essentials.md](docs/cheatsheets/linux-essentials.md)

Assignment 01 Steps 1–7 are done on the learner PC. Step 8 quiz is **paused** while the portability track runs.

---

## Learning modes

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
