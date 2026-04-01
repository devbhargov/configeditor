# ️ ConfigEditor

> A web-based YAML configuration editor with a clean UI, role-based access control, and full DevOps automation — built as a learning project covering frontend, backend, systems design, and DevOps.

[![CI](https://github.com/devbhargov/configeditor/actions/workflows/ci.yml/badge.svg)](https://github.com/devbhargov/configeditor/actions/workflows/ci.yml)
[![Release](https://github.com/devbhargov/configeditor/actions/workflows/release.yml/badge.svg)](https://github.com/devbhargov/configeditor/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1.0-blue)

---

##  Project Purpose

Managing configuration files like `prometheus.yml`, `alertmanager.yml`, or any structured YAML config is a common but error-prone task — especially when done manually in a terminal. **ConfigEditor** solves this by providing a clean web console to view, validate, and edit YAML config files safely.

This project is also a **structured learning journey** — each phase introduces new concepts in software engineering, systems design, and DevOps. The goal is to build something real, useful, and production-grade incrementally.

---

##  Who This Is For

- **DevOps / Platform engineers** who manage config files across environments
- **Teams** who want a simple internal tool to safely edit configs with access control
- **Learners** who want a real-world project that covers the full stack: frontend → backend → auth → CI/CD

---

## ️ Phased Roadmap

This project is released in phases, each tagged with a semantic version.

### ✅ Phase 1 — YAML Viewer `v0.1.x`
**Goal:** Read and display a YAML config file as an interactive, collapsible tree in the browser.

- Parse YAML and render as a tree-of-contents UI
- Click to expand/collapse nested maps and lists
- Live search across keys and values
- Type-coloured values (strings, numbers, booleans)
- No backend required — runs entirely in the browser

**Learning focus:** React component design, recursive data structures, tree UI patterns

---

###  Phase 2 — Backend + File I/O `v0.2.x`
**Goal:** Introduce a real backend that reads and writes YAML files on disk.

- Python FastAPI backend with `GET /config` and `POST /config` endpoints
- Frontend fetches live config from the API
- Inline value editing in the tree
- Save with a diff preview before committing changes
- Docker Compose to run the full stack locally with one command

**Learning focus:** REST API design, HTTP methods, file I/O, frontend ↔ backend communication, Docker

---

###  Phase 3 — Full YAML Editor `v0.3.x`
**Goal:** Make the config fully editable from the browser.

- Add/delete keys and list items
- Rename keys
- Drag-and-drop reordering of list items
- YAML syntax validation before saving
- Undo/redo history

**Learning focus:** Complex state management, optimistic UI, data validation patterns

---

###  Phase 4 — RBAC + Auth `v1.0.x`
**Goal:** Production-grade access control — viewer vs editor roles.

- Login with username + password
- JWT tokens issued on login, validated on every API request
- Two roles: `viewer` (read-only) and `editor` (can modify)
- Audit log: who changed what and when
- UI respects role — edit controls hidden for viewers

**Learning focus:** Authentication, authorisation, JWT, security best practices, audit logging

---

## ️ Architecture

```
┌─────────────────────┐       REST API        ┌──────────────────────┐
│   Browser (React)   │ ◄───────────────────► │  Backend (FastAPI)   │
│                     │   GET /config          │                      │
│  - YAML tree UI     │   POST /config         │  - Parse YAML        │
│  - Search           │   POST /auth/login     │  - Write to disk     │
│  - Edit controls    │   (Phase 4+)           │  - JWT auth          │
└─────────────────────┘                        └──────────┬───────────┘
                                                          │ reads/writes
                                                ┌─────────▼───────────┐
                                                │   Config files       │
                                                │  prometheus.yml      │
                                                │  alertmanager.yml    │
                                                └─────────────────────┘
```

---

##  Repository Structure

```
configeditor/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml              # Lint + test + build on every PR
│   │   └── release.yml         # Docker build + publish on version tag
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── frontend/                   # React app
│   ├── src/
│   │   ├── components/
│   │   │   └── YamlTree.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── .eslintrc.json
│   └── Dockerfile
│
├── backend/                    # FastAPI server (Phase 2+)
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   └── models/
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
│
├── configs/                    # Sample YAML configs for testing
│   ├── prometheus.yml
│   └── alertmanager.yml
│
├── docs/
│   └── ARCHITECTURE.md
│
├── CHANGELOG.md                # Auto-generated from commits
├── VERSION                     # Single source of truth e.g. 0.1.0
├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

---

##  Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [Python](https://python.org/) >= 3.11 *(Phase 2+)*
- [Docker](https://docker.com/) *(optional but recommended)*

### Run Phase 1 (frontend only)

```bash
# Clone the repo
git clone https://github.com/devbhargov/configeditor.git
cd configeditor

# Install dependencies
cd frontend
npm install

# Start dev server
npm run dev

# Open http://localhost:5173
```

### Run with Docker (Phase 2+)

```bash
docker compose up
# Frontend → http://localhost:3000
# Backend  → http://localhost:8000
```

---

##  Branching Strategy

This project follows **GitHub Flow**:

| Branch | Purpose |
|---|---|
| `main` | Always deployable. Protected — no direct pushes. |
| `feature/phase-X-*` | New phase or feature work |
| `fix/*` | Bug fixes |
| `chore/*` | Dependency updates, config changes |

PRs must pass CI checks before merging into `main`.

---

##  Versioning

This project follows [Semantic Versioning](https://semver.org/):

- `MAJOR` — breaking changes (new auth model, API redesign)
- `MINOR` — new features (new phase, new capability)
- `PATCH` — bug fixes

Version is tracked in the `VERSION` file and as Git tags (`v0.1.0`, `v0.2.0`, ...).

---

##  Commit Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/) to enable automatic changelog generation:

```
feat: add collapsible list nodes to YAML tree
fix: search not resetting on new file load
docs: add architecture diagram to README
chore: upgrade eslint to v9
test: add unit tests for YAML parser
```

---

## ⚙️ CI/CD Pipeline

Every pull request triggers the CI pipeline:

1. **Lint** — ESLint (frontend), ruff (backend)
2. **Test** — Jest (frontend), pytest (backend)
3. **Build** — Docker image build (verify it compiles)

Every version tag (`v*`) triggers the release pipeline:

1. Full CI run
2. Docker images built and pushed to GitHub Container Registry
3. `CHANGELOG.md` auto-generated from commit messages
4. GitHub Release created with changelog and artifacts

---

## 欄 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit with conventional commits: `git commit -m "feat: add my feature"`
4. Push and open a PR against `main`
5. CI must pass before review

See [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) for the PR checklist.

---

##  License

MIT — see [LICENSE](LICENSE) for details.

---

##  Author

**Bhargov** — learning systems design and DevOps one phase at a time.

> "Build it properly from day one, and every phase gets easier."
