# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

**POSSDK_Pro_Demo** is intended to host sample code that uses the **POSSDK_Pro** SDK to produce industry sample printouts (“行业样张”) for POS receipt printers. See `README.md` for the one-line product description.

As of the current `main` branch, the repository contains **only** `README.md` (initial commit). There is no application source, build system, tests, or SDK integration in git yet.

## Cursor Cloud specific instructions

### What is in scope today

| Activity | Status |
|----------|--------|
| Lint | No linter config or source files |
| Unit/integration tests | None defined |
| Build | No build files (`package.json`, `Makefile`, etc.) |
| Run application | No runnable entrypoint in the repo |
| Docker / compose | Not present |

### Services

No local services (HTTP API, database, message queue, etc.) are defined. Nothing needs to be started for this checkout.

### VM update script behavior

The startup update script is intentionally a no-op (`true`). There are no lockfiles or dependency manifests to refresh. When real code and a package manager are added, **replace** the update script with the appropriate install command (for example `npm ci`, `pip install -r requirements.txt`).

### When application code lands

Future agents should:

1. Read whatever build/run instructions are added (`README.md`, `package.json` scripts, `Makefile`, etc.).
2. Obtain **POSSDK_Pro** binaries and documentation from the printer vendor (not in this repo today).
3. Start any demo app per those docs; printing demos typically require a compatible POS printer or vendor simulator.

### Quick repo health check

From the repository root:

```bash
git status
test -f README.md && head README.md
```

Expected: clean tree (or only agent doc changes), README describes POSSDK_Pro demo intent.

### Git

- Default branch: `main`
- Remote: `origin` → `https://github.com/zhaishuanji/POSSDK_Pro_Demo`
